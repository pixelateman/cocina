# Subagentes del Proyecto — Gestión Asador

Esta carpeta almacena las definiciones versionadas de los subagentes especializados del proyecto. Cada archivo contiene los parámetros exactos (`Name`, `Description`, permisos de herramientas y `SystemPrompt`) para instanciarlos mediante `define_subagent` e invocarlos con `invoke_subagent` en cualquier sesión de Antigravity.

## Catálogo de subagentes

| Nombre (`Name`) | Rol principal | Permisos sugeridos | Archivo |
| :--- | :--- | :--- | :--- |
| `frontend-pwa-architect` | Arquitectura modular, PWA offline, Service Worker, Tailwind compilado y UX móvil. | Escritura: Sí | [frontend-pwa-architect.md](frontend-pwa-architect.md) |
| `appcc-domain-analyst` | Operativa de asador, refinamiento de requisitos Cocina/Mostrador y cumplimiento APPCC. | Solo lectura (investigación/análisis) | [appcc-domain-analyst.md](appcc-domain-analyst.md) |
| `qa-accessibility-tester` | Pruebas unitarias, E2E móvil, escenarios offline y auditoría WCAG 2.1 AA. | Escritura: Sí (tests y reportes) | [qa-accessibility-tester.md](qa-accessibility-tester.md) |
| `sync-backend-engineer` | Persistencia local/IndexedDB, migraciones de esquema, backups y sincronización/envío. | Escritura: Sí | [sync-backend-engineer.md](sync-backend-engineer.md) |

## Flujo de refinamiento

A medida que se cierren decisiones en `docs/`, estos archivos pueden editarse directamente para ajustar responsabilidades, stack tecnológico, herramientas habilitadas y criterios de calidad de cada subagente.
