# 04 — Roadmap y Plan de Refinamiento

Este documento organiza la evolución del proyecto desde el prototipo intacto [index.html](../index.html) hasta una PWA robusta lista para producción en el asador.

---

## 1. Fases propuestas

### Fase 0 — Análisis y preparación (actual)
- [x] Análisis completo de `index.html` sin modificarlo.
- [x] Creación de estructura de carpetas del proyecto (`docs/`, `src/`, `public/`, `tests/`, `.agents/`).
- [x] Creación de requerimientos iniciales (`RF`, `RNF`, arquitectura, ADR).
- [x] Creación de reglas (`AGENTS.md`, `.agents/rules/`), skills (`.agents/skills/`) y subagentes (`.agents/subagents/`).
- [ ] **Refinamiento interactivo** de requisitos, subagentes y skills con el propietario del proyecto.

### Fase 1 — Consolidación PWA offline y calidad base
- Elegir stack de build (p. ej. Vite + Tailwind compilado, manteniendo 0 dependencias externas en runtime).
- Crear `manifest.webmanifest`, iconos PNG y Service Worker real (funcionamiento 100 % offline).
- Migrar `index.html` a la estructura modular en `src/` manteniendo **paridad funcional completa** con el prototipo.
- Corregir hallazgos críticos del análisis: fecha local (no UTC), validación `min < max`, migración segura desde `gestion_asador_local_v2`, eliminación de `onclick` inline y mejoras WCAG.
- Añadir suite inicial de pruebas unitarias y E2E móvil.

### Fase 2 — Mejoras operativas del asador y APPCC
- Implementar decisiones aprobadas en refinamiento: turnos/empleados, chips rápidos configurables, acciones correctivas APPCC, número de WhatsApp destino, detección de cambio de día y/o exportación PDF.

### Fase 3 — Sincronización y automatización (opcional según refinamiento)
- Evaluar e implementar sincronización multi-dispositivo (Cocina ↔ Mostrador ↔ Gerencia).
- Evaluar envío automático de partes por correo/webhook sin depender de clientes locales.

---

## 2. Guion para las próximas sesiones de refinamiento

Orden sugerido para ir cerrando decisiones una a una:

1. **Refinamiento de negocio y operación diaria** (con apoyo de `appcc-domain-analyst`):
   - Confirmar los bloques de Cocina y Mostrador, campos obligatorios/opcionales y chips rápidos.
   - Definir si hay turnos, empleados y exigencias concretas de inspección sanitaria (APPCC).
2. **Refinamiento de canales de envío y sincronización** (con apoyo de `sync-backend-engineer`):
   - Decidir entre 100 % local-first o sincronización multi-dispositivo.
   - Definir destino y formato final de los partes (Correo, WhatsApp, PDF, CSV, webhook).
3. **Refinamiento de stack técnico y PWA** (con apoyo de `frontend-pwa-architect`):
   - Confirmar stack (`Vite + Vanilla TS/JS` vs framework), estrategia de caché y hosting (GitHub Pages u otro).
4. **Refinamiento de criterios de prueba y aceptación** (con apoyo de `qa-accessibility-tester`):
   - Fijar dispositivos objetivo (Android/iOS), escenarios offline y checklist de aceptación antes de pasar a código.
5. **Ajuste de subagentes y skills**:
   - Afinar los prompts de `.agents/subagents/`, las reglas de `.agents/rules/` y los procedimientos de `.agents/skills/` según las decisiones cerradas.
