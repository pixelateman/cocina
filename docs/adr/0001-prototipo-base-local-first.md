# ADR-0001: Conservación del prototipo `index.html` como línea base local-first

- **Estado:** Aceptada
- **Fecha:** 2026-12-14

## Contexto

El repositorio dispone de un prototipo funcional completo en [index.html](../../index.html) (1.435 líneas) generado para la PWA **Gestión Asador** con tres secciones (**Cocina**, **Mostrador**, **Ajustes**), persistencia local en `localStorage` (`gestion_asador_local_v2`) y generación de partes diarios.

El equipo necesita organizar la documentación de requisitos, la arquitectura objetivo y el entorno de personalizaciones de agentes (reglas, skills y subagentes) antes de iniciar la refactorización o añadir nuevas capacidades.

## Decisión

1. **Conservar `index.html` intacto** como referencia funcional y visual mientras se realizan las sesiones de refinamiento de requerimientos.
2. **Adoptar una arquitectura *local-first* como base**, garantizando que la aplicación siga funcionando sin conexión a internet incluso si en fases posteriores se añade sincronización en la nube.
3. **Preparar la estructura modular (`src/`, `public/`, `tests/`) y de agentes (`.agents/`, `AGENTS.md`)** desde el inicio para evitar deuda técnica al escalar.
4. **Mantener compatibilidad retroactiva** con la clave de almacenamiento `gestion_asador_local_v2` y con su formato de backup JSON mediante migraciones automáticas cuando se introduzca `schemaVersion: 3`.

## Consecuencias

- **Positivas:** Cero regresiones sobre el prototipo actual; documentación trazable por requisito (`RF-*`, `RNF-*`); agentes especializados listos para refinar e implementar de forma coordinada.
- **Compromisos:** La refactorización hacia `src/` y la compilación de activos PWA se ejecutarán en la Fase 1 una vez validados los requerimientos y el stack técnico definitivo.
