# Gestión Asador — PWA de Tareas Diarias

Aplicación Web Progresiva (*Progressive Web App*, mobile-first) orientada a la gestión operativa diaria de un asador: producción en **Cocina**, control de temperaturas APPCC y agotados en **Mostrador**, y configuración, historial y copias de seguridad en **Ajustes**.

> **Estado actual:** El archivo [index.html](index.html) contiene el prototipo funcional monolítico de referencia y se conserva **sin modificaciones** mientras se definen y refinan los requerimientos, la arquitectura objetivo y los agentes del proyecto.

---

## Estructura del repositorio

```text
cocina/
├── index.html                          # Prototipo original de referencia (intacto)
├── AGENTS.md                           # Reglas raíz del proyecto para el asistente
├── README.md                           # Este documento
├── .agents/                            # Personalizaciones del proyecto (Antigravity)
│   ├── rules/                          # Reglas de arquitectura PWA y dominio APPCC
│   ├── skills/                         # Skills activables bajo demanda (SKILL.md)
│   └── subagents/                      # Especificaciones versionadas de subagentes
├── docs/                               # Análisis, requerimientos y decisiones técnicas
│   ├── 00-analisis-prototipo.md        # Auditoría técnica y funcional de index.html
│   ├── 01-requerimientos-funcionales.md# Catálogo de RF por módulo y dudas abiertas
│   ├── 02-requerimientos-no-funcionales.md # RNF: PWA, offline, seguridad, a11y, APPCC
│   ├── 03-arquitectura-y-datos.md      # Arquitectura modular y modelo de datos v2 → v3
│   ├── 04-roadmap-y-refinamiento.md    # Fases de evolución y guion de refinamiento
│   └── adr/                            # Registros de decisiones de arquitectura (ADR)
├── public/                             # Recursos estáticos futuros (manifest, iconos, SW)
├── src/                                # Código modular futuro (Cocina, Mostrador, Ajustes)
└── tests/                              # Pruebas unitarias y E2E móviles futuras
```

## Documentación principal

| Documento | Contenido |
| :--- | :--- |
| [00-analisis-prototipo.md](docs/00-analisis-prototipo.md) | Inventario funcional y técnico completo de `index.html`, hallazgos y deudas técnicas. |
| [01-requerimientos-funcionales.md](docs/01-requerimientos-funcionales.md) | Requisitos funcionales (`RF-*`) actuales y propuestos, listos para refinar. |
| [02-requerimientos-no-funcionales.md](docs/02-requerimientos-no-funcionales.md) | Requisitos de calidad (`RNF-*`): instalabilidad PWA, offline real, APPCC, accesibilidad y seguridad. |
| [03-arquitectura-y-datos.md](docs/03-arquitectura-y-datos.md) | Esquema de `localStorage` (`gestion_asador_local_v2`), evolución propuesta y diseño modular. |
| [04-roadmap-y-refinamiento.md](docs/04-roadmap-y-refinamiento.md) | Hoja de ruta por fases y agenda de decisiones para las sesiones de refinamiento. |
| [AGENTS.md](AGENTS.md) | Reglas globales del proyecto y catálogo de skills y subagentes disponibles. |
