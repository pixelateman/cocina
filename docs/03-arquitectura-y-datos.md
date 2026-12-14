# 03 — Arquitectura y Modelo de Datos (Propuesta inicial)

Este documento describe el modelo de datos actual extraído de [index.html](../index.html) y la arquitectura modular propuesta para la evolución del proyecto.

---

## 1. Modelo de datos actual (`gestion_asador_local_v2`)

Actualmente todo el estado vive serializado en `localStorage` bajo la clave `gestion_asador_local_v2`:

```json
{
  "activeTab": "cocina",
  "historyFilter": "Todos",
  "config": {
    "asadorName": "Gestión Asador",
    "email": "",
    "cameras": [
      { "id": "cam1", "name": "Cámara Pollos", "min": 0, "max": 4 },
      { "id": "cam2", "name": "Cámara Bebidas", "min": 2, "max": 6 },
      { "id": "cam3", "name": "Congelador", "min": -22, "max": -16 },
      { "id": "cam4", "name": "Vitrina Mostrador", "min": 0, "max": 4 }
    ]
  },
  "cocina": {
    "elaboraciones": [
      { "id": "string", "name": "string", "qty": "string", "note": "string", "done": false }
    ],
    "descongelados": [
      { "id": "string", "name": "string", "qty": "string", "time": "HH:MM", "note": "string" }
    ],
    "congelados": [
      { "id": "string", "name": "string", "qty": "string", "date": "YYYY-MM-DD HH:MM", "note": "string" }
    ],
    "compra": [
      { "id": "string", "name": "string", "qty": 1, "unit": "uds|kg|cajas|L", "priority": "Normal|Urgente", "done": false }
    ]
  },
  "mostrador": {
    "temperaturas": {
      "cam1": { "value": 2.5 }
    },
    "tempLogs": [
      { "id": "string", "cameraId": "cam1", "cameraName": "Cámara Pollos", "value": 2.5, "ok": true, "time": "HH:MM" }
    ],
    "acabados": [
      { "id": "string", "name": "string", "time": "HH:MM", "note": "string" }
    ]
  },
  "history": [
    { "id": "string", "section": "Cocina|Mostrador", "date": "YYYY-MM-DD", "time": "HH:MM", "text": "string", "timestamp": 0 }
  ]
}
```

### Evolución prevista hacia `schemaVersion: 3` (sujeta a refinamiento)
- Añadir `schemaVersion: 3` y `updatedAt` (ISO local + epoch) en la raíz.
- Añadir metadatos opcionales de jornada: `workingDate` (para detección de cambio de día), `shift` (turno) y `employee` (responsable).
- En `config`: `whatsappPhone`, catálogos configurables de chips rápidos (`quickChips.elaboraciones`, `quickChips.descongelados`, `quickChips.acabados`).
- En `tempLogs`: campo opcional `correctiveAction` cuando `ok === false` y `recordedAt` completo.
- En `history`: conservar tanto el `text` formateado como un `snapshot` estructurado JSON del parte para permitir re-exportar a PDF/CSV analítico sin parsear texto plano.

---

## 2. Arquitectura modular objetivo

```mermaid
flowchart TD
  UI["Capas UI Mobile-First<br/>src/modules/{cocina,mostrador,ajustes}<br/>src/components/*"] --> STORE["Gestor de Estado & Migraciones<br/>src/services/store.js"]
  UI --> REPORTS["Generador de Partes y Envío<br/>src/services/reports.js"]
  STORE --> STORAGE["Adaptador Persistencia Local<br/>localStorage / IndexedDB"]
  STORE -. "Opcional (Fase futura)" .-> SYNC["Servicio de Sincronización<br/>src/services/sync.js"]
  REPORTS --> CHANNELS["Canales: mailto / WhatsApp / Web Share / Clipboard / Webhook"]
  SW["Service Worker + Manifest<br/>public/sw.js + manifest.webmanifest"] --> UI
```

### Responsabilidades por carpeta (`src/` y `public/`)

| Carpeta | Responsabilidad |
| :--- | :--- |
| `public/` | `manifest.webmanifest`, `sw.js`, iconos PNG (`192`, `512`, `maskable`), favicon. |
| `src/modules/cocina/` | Vistas, eventos y lógica de elaboraciones, descongelados, congelados y lista de la compra. |
| `src/modules/mostrador/` | Control táctil de cámaras APPCC, registro de lecturas, acciones correctivas y productos acabados. |
| `src/modules/ajustes/` | Configuración del asador, CRUD de cámaras, historial filtrable, backup/importación e instalación PWA. |
| `src/components/` | Componentes reutilizables accesibles: acordeón, modal, confirmación, toast, barra de navegación. |
| `src/services/` | Persistencia (`storage`), migraciones de esquema (`migrations`), generador de partes (`reports`), exportadores JSON/CSV/PDF (`export`) y futura sincronización (`sync`). |
| `src/styles/` | Tailwind CSS compilado en build (sin CDN en runtime) + tokens de diseño (`brasa`, `fondo`). |
| `src/utils/` | Fechas/horas locales, `uid()` seguro, validadores y helpers de sanitización DOM. |
| `tests/` | Pruebas unitarias (`tests/unit/`) y E2E móvil (`tests/e2e/`). |

---

## 3. Opciones tecnológicas para decidir en refinamiento

| Aspecto | Opción A (Ligera, recomendada para inicio) | Opción B (Escalable multi-dispositivo) |
| :--- | :--- | :--- |
| **Stack frontend** | Vite + Vanilla JS/TypeScript (ESM) + Tailwind CSS compilado + `vite-plugin-pwa` | Vite + Preact/React/Vue + TypeScript + `vite-plugin-pwa` |
| **Persistencia** | `localStorage` (config/estado) + IndexedDB (historial) | IndexedDB (Dexie.js) con cola de sincronización offline |
| **Sincronización** | 100 % local-first + Backup JSON/CSV manual | Local-first + Backend (Supabase / Firebase / API propia) |
| **Despliegue** | GitHub Pages / Netlify / Cloudflare Pages (estático HTTPS) | Hosting estático + Backend gestionado |
