# Plan de parche ejecutable en Base44

## A) Importaciones masivas

### Entidades requeridas

#### 1) `ImportJob`
Campos:
- `id` (uuid)
- `empresa_id` (string, requerido, indexed)
- `tipo` (enum: PRODUCTOS, CLIENTES, PRECIOS)
- `origen_archivo` (string)
- `checksum_archivo` (string, indexed)
- `estado` (enum: STAGING, VALIDATING, COMMITTING, DONE, FAILED, PARTIAL)
- `batch_size` (number, default 200)
- `total_rows` (number)
- `ok_rows` (number)
- `error_rows` (number)
- `started_at` (datetime)
- `finished_at` (datetime)
- `created_by` (user_id)
- `error_summary` (long_text)

Índices:
- `(empresa_id, created_at)`
- `(estado, created_at)`
- `(empresa_id, checksum_archivo)`

#### 2) `ImportJobItem`
Campos:
- `id` (uuid)
- `import_job_id` (fk ImportJob, indexed)
- `row_num` (number)
- `raw_payload` (json)
- `normalized_payload` (json)
- `dedupe_key` (string, indexed) // `${empresa_id}:${sku}`
- `validation_status` (enum: PENDING, OK, ERROR)
- `commit_status` (enum: PENDING, OK, ERROR, SKIPPED_DUPLICATE)
- `error_code` (string)
- `error_detail` (long_text)
- `attempt_count` (number, default 0)
- `last_attempt_at` (datetime)

Índices:
- `(import_job_id, row_num)`
- `(dedupe_key)`
- `(validation_status, commit_status)`

#### 3) `SystemEventLog`
Campos:
- `id` (uuid)
- `scope` (enum: IMPORT, BUTTON_ACTION)
- `entity_id` (string)
- `event` (string)
- `severity` (enum: INFO, WARN, ERROR)
- `payload` (json)
- `created_at` (datetime)

### Flujo obligatorio (Automation)

#### Paso 1. Staging
1. Crear `ImportJob` con estado `STAGING`.
2. Parsear archivo y generar `ImportJobItem` por fila con `validation_status=PENDING`, `commit_status=PENDING`.
3. Calcular `dedupe_key = empresa_id + ':' + sku`.
4. Guardar `total_rows`.
5. Log: `IMPORT_STAGING_COMPLETED`.

#### Paso 2. Validación
1. Mover `ImportJob.estado=VALIDATING`.
2. Validar esquema requerido (`sku`, `nombre`, `precio`, etc.).
3. Validar tipos y reglas de negocio (precio >= 0, sku no vacío).
4. Marcar cada item `OK` o `ERROR` con `error_code`.
5. Log: `IMPORT_VALIDATION_COMPLETED` con conteos.

#### Paso 3. Commit idempotente por batch
1. Mover `ImportJob.estado=COMMITTING`.
2. Iterar items `validation_status=OK` en lotes de `batch_size`.
3. Por fila:
   - buscar registro destino por `(empresa_id, sku)`.
   - si existe y payload hash idéntico -> `SKIPPED_DUPLICATE`.
   - si existe y difiere -> actualizar (`UPSERT`).
   - si no existe -> crear.
4. Guardar resultado por fila (`commit_status`, `error_detail`).
5. Reintento seguro: máximo 3 intentos solo para errores transitorios.
6. Si hay errores parciales -> `ImportJob.estado=PARTIAL`; si no -> `DONE`.
7. Log final: `IMPORT_COMMIT_FINISHED`.

### Panel de errores recientes
Vista Base44 `ImportErrorsRecent`:
- filtros: `empresa_id`, `tipo`, `últimas 24h`.
- columnas: `import_job_id`, `row_num`, `error_code`, `error_detail`, `last_attempt_at`.
- acción rápida: “Descargar CSV de errores”.

### Métricas del job (obligatorias)
- `import_job_duration_ms`
- `import_rows_total`
- `import_rows_ok`
- `import_rows_error`
- `import_rows_skipped_duplicate`
- `import_retry_count`

---

## B) Botones/acciones que fallan

### Patrón obligatorio de handler Base44

```javascript
async function onClickAction(ctx) {
  const tx = await db.beginTransaction();
  const actionId = crypto.randomUUID();

  try {
    await validatePermisos(ctx.user, ctx.entity, ctx.action);
    await validateEstado(ctx.entity);
    await validateDatos(ctx.payload);

    const result = await ejecutarAccion(ctx, tx);

    await tx.commit();
    await ui.toast.success(`Acción completada: ${ctx.action}`);
    await ui.refresh();

    await logs.create({
      scope: 'BUTTON_ACTION',
      event: 'ACTION_OK',
      severity: 'INFO',
      entity_id: ctx.entity?.id,
      payload: { actionId, action: ctx.action, result }
    });
  } catch (error) {
    await tx.rollback();

    await ui.toast.error(`Error en ${ctx.action}: ${error.message}`);

    await logs.create({
      scope: 'BUTTON_ACTION',
      event: 'ACTION_FAILED',
      severity: 'ERROR',
      entity_id: ctx.entity?.id,
      payload: {
        actionId,
        action: ctx.action,
        message: error.message,
        stack: error.stack
      }
    });

    throw error; // prohibido error silencioso
  }
}
```

### Validaciones mínimas obligatorias
- Permisos (`role`/`policy`) antes de mutar estado.
- Estado válido para transición.
- Datos obligatorios antes de ejecutar.
- Commit/rollback explícito.
- Toast visible siempre (éxito/error).
- Log persistente siempre.
