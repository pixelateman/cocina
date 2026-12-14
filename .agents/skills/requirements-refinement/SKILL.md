---
name: requirements-refinement
description: >-
  Guides structured refinement sessions to update functional requirements, non-functional
  requirements, ADRs, roadmap, and project agent definitions in Gestión Asador.
  Use this skill when the user wants to refine requirements, clarify scope, or update subagents/skills.
---

# Refinamiento de Requerimientos y Agentes — Gestión Asador

Procedimiento para iterar con el propietario del proyecto sobre los requerimientos funcionales, no funcionales, arquitectura y personalizaciones de agentes.

## Pasos

1. **Cargar estado actual de la documentación**
   - Leer las secciones relevantes en:
     - [docs/01-requerimientos-funcionales.md](../../../docs/01-requerimientos-funcionales.md)
     - [docs/02-requerimientos-no-funcionales.md](../../../docs/02-requerimientos-no-funcionales.md)
     - [docs/03-arquitectura-y-datos.md](../../../docs/03-arquitectura-y-datos.md)
     - [docs/04-roadmap-y-refinamiento.md](../../../docs/04-roadmap-y-refinamiento.md)

2. **Focalizar el bloque a refinar**
   - Agrupar las preguntas abiertas en bloques pequeños (3–5 decisiones máximo por iteración) sobre un tema concreto: operativa Cocina/Mostrador, APPCC, sincronización/envío, stack PWA o configuración de agentes.
   - Presentar opciones claras con una recomendación fundamentada y su impacto en complejidad/offline.

3. **Consolidar decisiones aprobadas**
   - Actualizar los IDs `RF-*` y `RNF-*` cambiando su estado de *Por definir* / *Mejora propuesta* a **Aprobado** o **Descartado** (con justificación).
   - Crear un nuevo ADR en `docs/adr/XXXX-titulo.md` para cada decisión estructural (stack, sincronización, almacenamiento, canal de envío).
   - Actualizar `docs/04-roadmap-y-refinamiento.md` reflejando el alcance cerrado.

4. **Sincronizar reglas, skills y subagentes**
   - Si una decisión introduce nuevas restricciones (p. ej. backend Supabase, exportación PDF, turnos), actualizar `.agents/rules/`, `.agents/skills/` y `.agents/subagents/` para que todo el equipo de agentes trabaje alineado.

5. **Confirmación final**
   - Resumir los cambios documentales realizados, confirmar que `index.html` sigue intacto (si aún no empieza la implementación) y proponer el siguiente bloque de refinamiento.
