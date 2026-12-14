# 00 — Análisis del prototipo base (`index.html`)

Este documento recoge el análisis técnico y funcional del archivo [index.html](../index.html) (1.435 líneas, ~81 KB) **en su estado original sin modificar**. Sirve como línea base (*baseline*) para refinar los requerimientos del proyecto.

---

## 1. Resumen ejecutivo

- **Tipo de aplicación:** Single-Page Application (SPA) monolítica en un único archivo HTML con enfoque *mobile-first* (`max-w-2xl mx-auto`), barra de navegación inferior fija de 3 pestañas y estilo visual cálido (paleta personalizada `brasa` `#C2410C` / `#EA580C` sobre fondo `#F8F7F4`).
- **Tecnologías actuales:**
  - HTML5 + JavaScript vanilla (sin empaquetador ni framework).
  - Tailwind CSS cargado dinámicamente vía CDN (`https://cdn.tailwindcss.com`) con `tailwind.config` inline.
  - Fuente `Inter` cargada desde Google Fonts.
  - Persistencia **100 % local** en `localStorage` bajo la clave `gestion_asador_local_v2`.
- **Estado PWA actual:** Parcial. Inyecta un *Web App Manifest* dinámico mediante `Blob` + `URL.createObjectURL`, escucha `beforeinstallprompt` y ofrece instrucciones manuales para Chrome (Android) y Safari (iOS), pero **no incluye Service Worker ni recursos locales para funcionar offline**.

---

## 2. Inventario funcional detectado

### 2.1 Encabezado fijo (`<header>`)
- Icono SVG corporativo (llama) en contenedor `bg-brasa-700`.
- Nombre del asador editable desde Ajustes (`state.config.asadorName`, por defecto `"Gestión Asador"`).
- Fecha actual formateada en español (`toLocaleDateString('es-ES', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' })`).

### 2.2 Sección 1: Cocina (`#tab-cocina`)
Compuesta por 4 bloques en formato acordeón (`toggleBlock`) y un botón inferior de **«Guardar y enviar»**:

| Bloque | Estado inicial | Accesos rápidos (chips) | Campos de entrada | Acciones / Estado |
| :--- | :--- | :--- | :--- | :--- |
| **Crear elaboraciones** | Abierto | 6 chips fijos (`Pollos adobados 30 uds`, `Patatas asadas 10 kg`, `Salsa chimichurri 2 L`, `Alioli 3 L`, `Croquetas 80 uds`, `Costillas 10 uds`) | Nombre (req.), Cantidad, Nota opcional | Marcar completada (`done`), contador `completadas/total`, eliminar. |
| **Productos descongelados** | Abierto | 5 chips fijos (`Pollo entero 10 uds`, `Costillar 6 uds`, `Alitas 4 kg`, `Croquetas 2 bolsas`, `Empanadillas 2 cajas`) | Producto (req.), Cantidad (req.), Lote/Nota | Sello automático de hora (`HH:MM`), contador total, eliminar. |
| **Productos congelados** | **Plegado** | Ninguno | Producto (req.), Cantidad/Unidad (req.), Fecha/Lote opcional | Sello automático `YYYY-MM-DD HH:MM`, contador total, eliminar. |
| **Lista de la compra** | Abierto | Ninguno | Artículo (req.), Cantidad numérica (`step 0.5`, min `0.5`), Unidad (`uds`, `kg`, `cajas`, `L`), Prioridad (`Normal`, `Urgente`) | Marcar comprada/tachada (`done`), badge rojo `URGENTE`, contador de pendientes, eliminar. |

### 2.3 Sección 2: Mostrador (`#tab-mostrador`)
Compuesta por 2 bloques en formato acordeón y un botón inferior de **«Guardar y enviar»**:

1. **Temperatura de la cámara (APPCC)**:
   - 4 cámaras preconfiguradas por defecto:
     - `Cámara Pollos` (`0°C` a `4°C`, valor inicial `2.5°C`)
     - `Cámara Bebidas` (`2°C` a `6°C`, valor inicial `4.0°C`)
     - `Congelador` (`-22°C` a `-16°C`, valor inicial `-19.0°C`)
     - `Vitrina Mostrador` (`0°C` a `4°C`, valor inicial `3.0°C`)
   - Controles por cámara: botones táctiles `-0.5` / `+0.5`, input numérico `step="0.1"`, validación visual en tiempo real (`✓ Correcta` en verde vs `⚠ Fuera de rango` en rojo con animación `animate-pulse`).
   - Botón **«Registrar lectura (X°C) con hora actual»** que añade una entrada inmutable al listado `tempLogs` del día con `cameraId`, `cameraName`, `value`, `ok` y `time`, con opción de borrar lecturas individuales.
2. **Productos acabados**:
   - 6 chips rápidos con emoji (`Pollos asados`, `Ración patatas`, `Costillas`, `Croquetas`, `Pan`, `Bebidas`).
   - Formulario manual (`name` req., `note` opcional).
   - Registra automáticamente la hora exacta del agotamiento (`HH:MM`) y permite eliminar elementos.

### 2.4 Sección 3: Ajustes (`#tab-ajustes`)
1. **Configuración general**:
   - Edición de nombre del asador y correo electrónico destinatario (usado en `mailto:`).
   - Gestión de cámaras frigoríficas APPCC: alta (nombre, mín °C, máx °C) y baja (protección que impide quedarse con 0 cámaras).
2. **Historial de partes locales**:
   - Lista filtrable (`Todos`, `Cocina`, `Mostrador`) con scroll interno (`max-h-80`).
   - Acciones por parte: *Ver / Enviar* (reabre el modal sin opción de limpiar formulario) y *Eliminar*.
3. **Backup y datos locales**:
   - Indicador en tiempo real del espacio usado en `localStorage` (en KB).
   - Exportación de backup completo en JSON (`backup_asador_YYYY-MM-DD.json`).
   - Importación de backup JSON con fusión defensiva contra `getDefaultState()`.
   - Exportación del historial a CSV con BOM UTF-8 (`historial_asador_YYYY-MM-DD.csv`).
   - «Limpiar datos del día» (vacía Cocina, `tempLogs` y `acabados`, conservando historial y config).
   - «Restablecer todos los datos locales» (elimina `STORAGE_KEY` y restaura defaults).
   - Ambas acciones destructivas pasan por `#confirm-modal`.
4. **Instalar como App (PWA)**:
   - Botón `#btn-install-pwa` visible si el navegador dispara `beforeinstallprompt`.
   - Instrucciones de instalación para Android (Chrome) e iOS (Safari).

### 2.5 Generación y envío de partes (`#report-modal`)
- Al pulsar **«Guardar y enviar»** en Cocina o Mostrador:
  1. Construye un informe estructurado en texto plano (`buildReportText(section)`).
  2. Guarda una copia en `state.history` (al principio del array, con `timestamp`).
  3. Abre el modal de vista previa con 4 canales de salida:
     - **Correo (`mailto:`)** usando `state.config.email`, asunto y cuerpo codificados.
     - **WhatsApp (`https://wa.me/?text=...`)** sin número predefinido.
     - **Compartir nativo (`navigator.share`)** con fallback a copiar al portapapeles.
     - **Copiar texto** al portapapeles.
  4. Ofrece un botón opcional para limpiar los registros de la sección recién enviada.

---

## 3. Hallazgos técnicos, riesgos y deudas identificadas

| Categoría | Severidad | Hallazgo en `index.html` | Impacto / Recomendación |
| :--- | :--- | :--- | :--- |
| **PWA / Offline** | Alta | Dependencia de `cdn.tailwindcss.com` y Google Fonts sin Service Worker (`sw.js`). | Sin conexión a internet la app pierde los estilos y no cumple los criterios de instalabilidad offline. Compilar CSS localmente y añadir Service Worker con estrategia *cache-first* para el *App Shell*. |
| **PWA / Manifest** | Alta | Manifest generado dinámicamente con `URL.createObjectURL(blob)` e icono único SVG `data:`. | Fallos frecuentes en iOS Safari y en heurísticas de instalación de Chrome/Edge. Usar `public/manifest.webmanifest` estático + iconos PNG `192x192`, `512x512` y `maskable`. |
| **Fechas / Zona horaria** | Media | `todayISO()` usa `new Date().toISOString().split('T')[0]` (UTC). | En España (UTC+1 / UTC+2), entre las 00:00 y las 01:59 registra la fecha del día anterior en congelados, partes y backups. Usar fecha local explícita. |
| **Validación de datos** | Media | `addCameraConfig` no valida `min < max` ni rangos coherentes; `importBackupJSON` no valida esquema ni versión. | Puede crear cámaras con rango invertido (siempre fuera de rango) o corromper el estado al importar un JSON malformado. |
| **Seguridad / DOM** | Media | Renderizado con `innerHTML` y handlers `onclick="fn('${item.id}')"` inline. | Si un backup importado contiene IDs manipulados, existe riesgo de XSS. Migrar a delegación de eventos (`data-*`) y/o nodos DOM seguros. |
| **Accesibilidad (a11y)** | Media | `<meta name="viewport" ... maximum-scale=1.0, user-scalable=no">` bloquea el zoom; modales sin `role="dialog"`, `aria-modal`, foco atrapado ni cierre con `Escape`; botones de borrar (`✕`) sin `aria-label` consistente. | Incumple WCAG 2.1 AA (especialmente en entornos de cocina con poca luz o presbicia). Permitir zoom y añadir atributos ARIA y soporte de teclado. |
| **APIs obsoletas / IDs** | Baja | `copyReportText()` usa `document.execCommand('copy')`; `uid()` usa `Math.random()`. | Actualizar a `navigator.clipboard.writeText()` (con fallback) y `crypto.randomUUID()`. |
| **Exportación / Envío** | Media | `mailto:` tiene límites de longitud en varios clientes móviles; WhatsApp no permite preconfigurar teléfono de destino; no existe envío directo a servidor/webhook. | Evaluar número de WhatsApp configurable en Ajustes y/o backend ligero de envío si el negocio lo requiere. |
| **Mantenibilidad** | Media | 1.435 líneas en un único archivo sin pruebas automatizadas ni separación de capas. | Refactorizar hacia arquitectura modular (`src/modules`, `src/services`, `src/components`, `tests/`) manteniendo build sencillo y ligero. |
