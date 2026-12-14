# 02 — Requerimientos No Funcionales (Borrador v0.1)

Este documento define los criterios de calidad técnica, operativa y normativa que deberá cumplir la PWA **Gestión Asador** al evolucionar desde el prototipo `index.html`.

---

## 1. Progressive Web App (PWA) y modo offline

| ID | Requisito | Criterio de aceptación |
| :--- | :--- | :--- |
| `RNF-PWA-01` | **Instalabilidad estándar** | Disponer de `public/manifest.webmanifest` estático válido, iconos PNG `192x192`, `512x512` (y versión `maskable`) y `apple-touch-icon` para iOS. |
| `RNF-PWA-02` | **Funcionamiento 100 % offline** | Registrar un Service Worker (`sw.js`) que precachee todo el *App Shell* (HTML, CSS compilado, JS y fuentes/iconos locales) sin depender de CDNs externos (`cdn.tailwindcss.com`, Google Fonts remotos) para operar en cocina sin cobertura. |
| `RNF-PWA-03` | **Actualización controlada** | Cuando exista una nueva versión del Service Worker, notificar al usuario de forma no intrusiva sin perder datos no guardados en pantalla. |
| `RNF-PWA-04` | **Lighthouse PWA / Performance** | Puntuación ≥ 90 en Performance, Accessibility y Best Practices en perfil móvil. |

---

## 2. Usabilidad móvil y entorno de hostelería

| ID | Requisito | Criterio de aceptación |
| :--- | :--- | :--- |
| `RNF-UX-01` | **Diseño *mobile-first* y tablet 10.1" (`800×1280`)** | Flujo principal optimizado para tablet de **10,1" (`800×1280` px)** en vertical (y adaptable a `1280×800` en horizontal) así como móviles de `360px`–`430px`, con navegación inferior fija y botones críticos en zona cómoda. |
| `RNF-UX-02` | **Áreas táctiles amplias** | Todos los botones interactivos (especialmente `-0.5`, `+0.5`, chips rápidos, checkboxes y borrar) con tamaño mínimo de `44×44 px` para uso rápido en cocina (manos húmedas o con prisa). |
| `RNF-UX-03` | **Feedback inmediato y prevención de errores** | Cada acción relevante debe dar feedback visual (*toast* o cambio de estado en < 100 ms) y toda acción destructiva debe exigir confirmación explícita. |

---

## 3. Accesibilidad (WCAG 2.1 AA)

| ID | Requisito | Criterio de aceptación |
| :--- | :--- | :--- |
| `RNF-A11Y-01` | **Zoom habilitado** | Eliminar `maximum-scale=1.0, user-scalable=no` del `<meta name="viewport">`. |
| `RNF-A11Y-02` | **Semántica y lectores de pantalla** | Modales con `role="dialog"`, `aria-modal="true"`, gestión de foco y cierre con `Escape`; acordeones con `aria-expanded` y `aria-controls`; todos los botones de icono con `aria-label`. |
| `RNF-A11Y-03` | **Contraste y no dependencia exclusiva del color** | Ratio de contraste mínimo 4.5:1 en texto normal y 3:1 en texto grande/controles. Las alertas de temperatura fuera de rango deben combinar color + icono + texto. |

---

## 4. Persistencia, integridad y fiabilidad de datos

| ID | Requisito | Criterio de aceptación |
| :--- | :--- | :--- |
| `RNF-DAT-01` | **Fecha y hora local exacta** | Todas las fechas ISO (`YYYY-MM-DD`) y horas (`HH:MM`) deben calcularse en la zona horaria local del dispositivo, nunca mediante `toISOString()` en UTC. |
| `RNF-DAT-02` | **Versionado de esquema y migraciones** | Incluir `schemaVersion` en el estado persistido y en los backups JSON. Toda migración desde `gestion_asador_local_v2` debe ser automática, idempotente y sin pérdida de datos. |
| `RNF-DAT-03` | **Capacidad y retención** | Controlar el límite de `localStorage` (~5 MB). Si se habilita historial largo, firmas o adjuntos, migrar el almacenamiento principal a **IndexedDB** manteniendo compatibilidad de importación JSON. |
| `RNF-DAT-04` | **Validación estricta de backups** | Al importar un JSON, validar estructura, tipos y rangos antes de sobrescribir el estado actual, creando un punto de restauración automático en memoria si falla. |

---

## 5. Seguridad y privacidad

| ID | Requisito | Criterio de aceptación |
| :--- | :--- | :--- |
| `RNF-SEC-01` | **Prevención de XSS** | Prohibir `onclick="..."` inline con interpolación de datos del usuario o backups importados. Utilizar delegación de eventos (`addEventListener` + `data-id`) y creación segura de nodos o escapado estricto. |
| `RNF-SEC-02` | **Identificadores robustos** | Generar IDs mediante `crypto.randomUUID()` (con fallback seguro si el entorno no lo soporta). |
| `RNF-SEC-03` | **Privacidad y minimización** | En modo local-first, ningún dato operativo sale del dispositivo salvo acción explícita del usuario (enviar parte o exportar backup). Si en el futuro se añade sincronización en la nube, exigir HTTPS/TLS, autenticación y control de acceso por establecimiento. |
| `RNF-SEC-04` | **Integridad de partes (antifraude)** | Los partes guardados en el historial son inmutables (sin edición ni borrado libre) y deben incluir huella de integridad (hash/timestamp) verificable en el envío directo, incorporando banderas de anomalía temporal (`lastKnownTimestamp` y deriva > 5 min respecto a `performance.now()`). |

---

## 6. Mantenibilidad y calidad de ingeniería

| ID | Requisito | Criterio de aceptación |
| :--- | :--- | :--- |
| `RNF-MNT-01` | **Modularidad** | Separar capa de estado/persistencia, lógica de negocio (APPCC, generador de informes, exportadores) y capa de interfaz por sección (`cocina`, `mostrador`, `ajustes`). |
| `RNF-MNT-02` | **Cobertura de pruebas** | Pruebas unitarias para lógica crítica (validación de temperaturas APPCC, migración de estado, generación de partes, exportación CSV/JSON, cálculo de fechas locales) y pruebas E2E móviles para los flujos principales. |
| `RNF-MNT-03` | **Compatibilidad de navegadores** | Soporte garantizado en las dos últimas versiones estables de Chrome Android, Safari iOS y navegadores de escritorio modernos (Chrome, Edge, Safari, Firefox). |
