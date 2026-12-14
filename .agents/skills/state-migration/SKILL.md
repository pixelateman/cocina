---
name: state-migration
description: >-
  Designs, validates, and tests backward-compatible schema migrations for localStorage
  (gestion_asador_local_v2 and future IndexedDB/v3 schemas) and JSON/CSV backups.
  Use this skill whenever modifying state structure, backup export/import, or persistence layers.
---

# Migración Segura de Estado y Backups — Gestión Asador

Procedimiento para evolucionar el esquema de datos persistidos sin romper datos existentes de usuarios que ya usan la clave `gestion_asador_local_v2`.

## Pasos

1. **Inspeccionar el esquema actual y objetivo**
   - Leer [docs/03-arquitectura-y-datos.md](../../../docs/03-arquitectura-y-datos.md) y localizar `STORAGE_KEY` / `getDefaultState()` / `loadState()` / `importBackupJSON()`.

2. **Definir la migración por versión**
   - Asignar un entero incremental en `schemaVersion` (el prototipo `gestion_asador_local_v2` sin `schemaVersion` se trata como versión `2`).
   - Escribir una función pura `migrateState(rawState)` que transforme `v2 -> v3 -> ... -> latest` de forma **idempotente**.
   - Preservar todos los registros de `history`, `config.cameras`, `cocina` y `mostrador` aplicando valores por defecto solo a campos nuevos ausentes.

3. **Validar importación de backups JSON**
   - Validar que el JSON importado es un objeto válido y que las colecciones (`cameras`, `elaboraciones`, `descongelados`, `congelados`, `compra`, `tempLogs`, `acabados`, `history`) son arrays bien formados.
   - Validar `min < max` en cada cámara y sanitizar IDs/tipos numéricos antes de persistir.
   - Mantener copia de seguridad en memoria del estado previo para hacer rollback automático si falla el guardado.

4. **Verificar exportación CSV/JSON**
   - Confirmar que el JSON exportado incluye `schemaVersion` y fecha local en el nombre de archivo (`backup_asador_YYYY-MM-DD.json`).
   - Confirmar que el CSV conserva BOM UTF-8 (`\uFEFF`) y escapado correcto de comillas y saltos de línea.

5. **Validación obligatoria**
   - Ejecutar pruebas (o script de verificación) con un payload real de `v2`, un JSON corrupto y un JSON parcial, comprobando cero pérdida de datos y cero excepciones no controladas.
