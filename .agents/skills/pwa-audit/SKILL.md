---
name: pwa-audit
description: >-
  Audits the Gestión Asador PWA for installability, offline readiness, Service Worker caching,
  manifest correctness, mobile UX, and WCAG accessibility. Use this skill when the user asks to
  review PWA quality, prepare for production deployment, or check offline/mobile compliance.
---

# Auditoría PWA — Gestión Asador

Procedimiento estructurado para evaluar la calidad PWA del prototipo o de la versión modular de **Gestión Asador**.

## Pasos

1. **Verificar contexto y alcance**
   - Leer [docs/00-analisis-prototipo.md](../../../docs/00-analisis-prototipo.md) y [docs/02-requerimientos-no-funcionales.md](../../../docs/02-requerimientos-no-funcionales.md).
   - Confirmar si se audita `index.html` (solo lectura salvo orden explícita) o el código modular en `src/` y `public/`.

2. **Checklist de instalabilidad y offline**
   - Comprobar existencia y validez de `public/manifest.webmanifest` (`name`, `short_name`, `start_url`, `display: "standalone"`, `theme_color`, `background_color`, iconos `192×192`, `512×512` y `maskable`).
   - Comprobar ausencia de dependencias críticas de red en runtime (`cdn.tailwindcss.com`, fuentes remotas sin fallback/precaché).
   - Verificar registro de Service Worker (`sw.js`), precaché del *App Shell* y manejo de actualizaciones sin pérdida de datos.
   - Verificar metadatos iOS (`apple-mobile-web-app-capable`, `apple-touch-icon`, `theme-color`).

3. **Checklist de UX móvil y accesibilidad**
   - Confirmar que `<meta name="viewport">` no bloquea zoom (`user-scalable=no` ni `maximum-scale=1.0`).
   - Revisar tamaños táctiles mínimos (`44×44 px`) en botones de temperatura (`-0.5` / `+0.5`), chips, checkboxes y botones de cierre/borrado.
   - Revisar atributos ARIA en modales (`role="dialog"`, `aria-modal`), acordeones (`aria-expanded`, `aria-controls`) y botones de icono (`aria-label`).

4. **Checklist de seguridad frontend**
   - Buscar usos de `innerHTML` con interpolación no sanitizada o atributos `onclick` inline con IDs dinámicos.
   - Verificar uso de APIs modernas (`navigator.clipboard.writeText`, `crypto.randomUUID`).

5. **Entregar informe de auditoría**
   - Clasificar hallazgos por severidad (`Alta`, `Media`, `Baja`) vinculados a los IDs `RNF-*` correspondientes y proponer acciones concretas priorizadas.
