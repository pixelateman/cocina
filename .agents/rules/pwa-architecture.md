---
description: Estándares de arquitectura PWA, modo offline-first, diseño mobile-first y seguridad frontend para Gestión Asador.
---

# Reglas de Arquitectura Frontend y PWA

1. **Identidad visual y mobile-first**
   - Mantener la paleta del prototipo (`brasa` `#C2410C` / `#EA580C` y `fondo` `#F8F7F4`) salvo decisión explícita de rediseño.
   - Diseñar prioritariamente para móviles de `360px` a `430px` con navegación inferior fija y objetivos táctiles ≥ `44×44 px`.
   - Prohibido bloquear el zoom del navegador (`user-scalable=no` / `maximum-scale=1.0`).

2. **Requisitos PWA de producción**
   - Usar un `public/manifest.webmanifest` estático en lugar de `Blob` URLs dinámicos.
   - Proveer iconos PNG `192×192`, `512×512` (normal y `maskable`) y `apple-touch-icon`.
   - Registrar un Service Worker con precaché del *App Shell* y actualización controlada que nunca descarte datos no guardados.
   - Compilar CSS y empaquetar fuentes/iconos localmente para operar sin red.

3. **Código modular y seguro**
   - Separar vistas (`src/modules/`), componentes (`src/components/`), servicios (`src/services/`) y utilidades (`src/utils/`).
   - No incrustar `onclick="..."` inline con IDs o textos interpolados; usar delegación de eventos con atributos `data-*`.
   - Generar identificadores con `crypto.randomUUID()` (con fallback seguro).
   - Usar `navigator.clipboard.writeText()` con fallback ordenado en lugar de depender exclusivamente de `document.execCommand('copy')`.

4. **Accesibilidad mínima (WCAG 2.1 AA)**
   - Modales con `role="dialog"`, `aria-modal="true"`, foco gestionado y cierre por tecla `Escape`.
   - Acordeones con `aria-expanded` y `aria-controls`.
   - Botones de solo icono con `aria-label` descriptivo en español.
