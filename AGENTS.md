---
description: Reglas globales del proyecto Gestión Asador (PWA de gestión diaria, APPCC y partes de cocina/mostrador).
---

# Reglas del proyecto — Gestión Asador (PWA)

Este repositorio contiene el prototipo y la especificación de la PWA **Gestión Asador** para gestionar tareas diarias de **Cocina**, **Mostrador** y **Ajustes**.

## 1. Protección del prototipo y ciclo de trabajo
- **No modificar `index.html`** sin autorización explícita del usuario mientras el proyecto esté en fase de análisis y refinamiento de requerimientos.
- Antes de implementar nuevas funcionalidades o refactorizar código, verificar los documentos en `docs/`:
  - `docs/00-analisis-prototipo.md`
  - `docs/01-requerimientos-funcionales.md`
  - `docs/02-requerimientos-no-funcionales.md`
  - `docs/03-arquitectura-y-datos.md`
  - `docs/04-roadmap-y-refinamiento.md`
- Toda decisión arquitectónica relevante debe registrarse como un ADR numerado en `docs/adr/`.

## 2. Principios técnicos obligatorios
- **Local-first y offline real:** La aplicación debe operar sin conexión en entornos de cocina. No introducir dependencias obligatorias de CDN en tiempo de ejecución en la versión de producción.
- **Idioma y localización:** Interfaz, mensajes de usuario, informes y documentación en **español (`es-ES`)**. Calcular siempre fechas y horas en **zona horaria local** (nunca `toISOString().split('T')[0]` para fechas operativas).
- **Compatibilidad de datos:** Cualquier evolución sobre la clave `gestion_asador_local_v2` debe incluir `schemaVersion` y migración automática sin pérdida de datos ni ruptura de backups JSON existentes.
- **Seguridad y accesibilidad:** Evitar handlers `onclick` inline con datos interpolados; escapar o usar nodos DOM seguros; mantener áreas táctiles ≥ `44×44 px`, zoom habilitado y semántica ARIA en modales y acordeones.

## 3. Reglas detalladas, skills y subagentes del proyecto
- **Reglas temáticas:** `.agents/rules/pwa-architecture.md` y `.agents/rules/appcc-domain.md`.
- **Skills descubribles automáticamente (`.agents/skills/`):**
  - `pwa-audit`: auditoría técnica PWA, manifest, Service Worker, offline y rendimiento móvil.
  - `appcc-compliance`: revisión de trazabilidad sanitaria APPCC (temperaturas, lotes, acciones correctivas, partes).
  - `state-migration`: diseño y verificación de cambios de esquema en `localStorage`/IndexedDB y backups JSON/CSV.
  - `requirements-refinement`: flujo estructurado para refinar `RF-*`, `RNF-*` y actualizar ADRs/roadmap.
- **Subagentes especializados (`.agents/subagents/`):**
  - `frontend-pwa-architect`: arquitectura modular frontend, Tailwind compilado, Service Worker y UX móvil.
  - `appcc-domain-analyst`: operación de asador, requisitos de negocio, flujos Cocina/Mostrador y APPCC.
  - `qa-accessibility-tester`: pruebas unitarias, E2E móvil, escenarios offline y accesibilidad WCAG 2.1 AA.
  - `sync-backend-engineer`: persistencia local/IndexedDB, backups, exportación y futura sincronización/envío automático.
