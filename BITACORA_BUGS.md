# BITÁCORA DE BUGS

## BUG_ID: BUG-0001
- **Módulo:** Importaciones masivas
- **Síntoma:** Importaciones duplican productos o dejan filas sin trazabilidad de error.
- **Causa raíz confirmada:** Falta de dedupe key idempotente y ausencia de resultado por fila.
- **Parche aplicado:** Definición de `ImportJob` + `ImportJobItem` + pipeline Staging/Validación/Commit con `dedupe_key`.
- **Solución robusta:** UPSERT por `(empresa_id, sku)` + `SKIPPED_DUPLICATE` + reintentos transitorios acotados.
- **Riesgo residual:** Inconsistencias históricas previas al despliegue del parche.
- **Fecha:** 2026-02-23
- **Impacto técnico:** Alto (datos maestros de ERP).

## BUG_ID: BUG-0002
- **Módulo:** Botones/acciones
- **Síntoma:** Botones fallan sin feedback y sin registro de causa.
- **Causa raíz confirmada:** Handler sin rollback, sin toast de error y sin logging persistente.
- **Parche aplicado:** Patrón `onClick -> validar -> ejecutar -> commit/rollback -> toast -> refresh -> log`.
- **Solución robusta:** Plantilla única de handler con `ACTION_OK`/`ACTION_FAILED` y `actionId` trazable.
- **Riesgo residual:** Botones legacy aún no migrados al patrón.
- **Fecha:** 2026-02-23
- **Impacto técnico:** Alto (operación diaria y soporte).
