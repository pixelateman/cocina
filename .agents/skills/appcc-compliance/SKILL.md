---
name: appcc-compliance
description: >-
  Reviews and designs hospitality food-safety (APPCC/HACCP) workflows in Gestión Asador,
  including cold-storage temperature logs, thawing/freezing traceability, out-of-range alerts,
  and daily shift reports. Use this skill when refining or implementing APPCC requirements.
---

# Revisión de Cumplimiento APPCC — Gestión Asador

Procedimiento para validar que los flujos de **Cocina** y **Mostrador** cumplen buenas prácticas de trazabilidad y autocontrol sanitario (APPCC) en un asador.

## Pasos

1. **Revisar requerimientos vigentes**
   - Consultar [docs/01-requerimientos-funcionales.md](../../../docs/01-requerimientos-funcionales.md) y [.agents/rules/appcc-domain.md](../../rules/appcc-domain.md).

2. **Validar control de temperaturas (`Mostrador`)**
   - Verificar rangos por defecto y personalizables (`min < max`) para refrigeración (`0°C–4°C` / `2°C–6°C`) y congelación (`-22°C` a `-16°C`).
   - Confirmar que cada lectura registrada guarda: identificador y nombre de cámara, temperatura numérica, evaluación `ok` contra el rango vigente y sello horario local exacto.
   - Comprobar el tratamiento de incidencias fuera de rango: alerta visual clara y, si está activo en requisitos, campo de **acción correctiva** y responsable.

3. **Validar trazabilidad de frío (`Cocina`)**
   - En **Productos descongelados**: producto, cantidad, hora local de inicio y trazabilidad opcional/obligatoria (lote, caducidad secundaria).
   - En **Productos congelados**: producto, cantidad/unidad, fecha y hora local exacta (nunca UTC) y lote.

4. **Validar partes diarios e histórico**
   - Comprobar que `buildReportText` refleja fielmente lecturas `tempLogs` (marcando `OK` o `FUERA DE RANGO`), productos descongelados/congelados y artículos pendientes de compra con prioridad `URGENTE`.
   - Comprobar que los registros históricos exportados en CSV/JSON (y futuro PDF) son legibles para auditoría sanitaria.

5. **Documentar brechas y propuestas**
   - Actualizar los IDs `RF-*` o proponer preguntas de refinamiento cuando haya decisiones de negocio pendientes (ej. obligatoriedad de firma de empleado o retención mínima de registros).
