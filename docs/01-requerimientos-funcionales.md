# 01 — Requerimientos Funcionales (Borrador v0.1)

> **Nota:** Este catálogo parte de lo observado en [index.html](../index.html) (**Estado: Base**) y añade requisitos candidatos (**Estado: Por refinar**) para validar con el usuario en las siguientes iteraciones.

---

## Convención de estados
- **Base (`index.html`)**: Ya existe en el prototipo y debe mantenerse o mejorarse.
- **Mejora propuesta**: Detectada al analizar el prototipo; requiere confirmación de alcance.
- **Por definir**: Decisión de negocio pendiente para la fase de refinamiento.

---

## 1. Navegación y contexto global

| ID | Requisito | Prioridad | Estado |
| :--- | :--- | :--- | :--- |
| `RF-GEN-01` | La app debe mostrar un encabezado fijo con el nombre del asador y la fecha actual en formato español local. | Alta | Base (`index.html`) |
| `RF-GEN-02` | La app debe ofrecer una barra de navegación inferior fija con 3 secciones principales: **Cocina**, **Mostrador** y **Ajustes**, recordando la pestaña activa. | Alta | Base (`index.html`) |
| `RF-GEN-03` | Gestión de **turnos** (ej. Mañana / Tarde / Único) y **empleado activo** seleccionables desde el encabezado e incluidos en cada parte. | Baja | Descartado (solo separación por rol Cocina / Mostrador, sin nombre ni PIN) |
| `RF-GEN-04` | Detección automática de **cambio de día**: si al abrir la app hay datos operativos de una fecha anterior sin archivar, ofrecer guardar el parte anterior o limpiar para empezar el nuevo día. | Media | Mejora propuesta |

---

## 2. Sección Cocina

### 2.1 Crear elaboraciones
| ID | Requisito | Prioridad | Estado |
| :--- | :--- | :--- | :--- |
| `RF-COC-01` | Permitir añadir elaboraciones mediante chips rápidos predefinidos y mediante formulario manual (nombre obligatorio, cantidad y nota opcionales). | Alta | Base (`index.html`) |
| `RF-COC-02` | Permitir marcar/desmarcar cada elaboración como completada (`done`), mostrando contador `completadas/total` y permitiendo eliminar registros. | Alta | Base (`index.html`) |
| `RF-COC-03` | Permitir editar una elaboración existente (cantidad/nota) y personalizar (añadir, editar y eliminar) la lista de chips rápidos desde Ajustes. | Media | Aprobado |

### 2.2 Productos descongelados
| ID | Requisito | Prioridad | Estado |
| :--- | :--- | :--- | :--- |
| `RF-COC-04` | Registrar productos sacados a descongelar mediante chips rápidos o formulario (producto, cantidad obligatoria, lote/nota opcional) con hora automática. | Alta | Base (`index.html`) |
| `RF-COC-05` | Trazabilidad APPCC de descongelación: registrar fecha/hora de inicio, lote/proveedor y fecha límite de consumo secundario (caducidad secundaria). | Media | Por definir |

### 2.3 Productos congelados
| ID | Requisito | Prioridad | Estado |
| :--- | :--- | :--- | :--- |
| `RF-COC-06` | Registrar productos pasados a congelación (producto, cantidad/unidad, nota/lote opcional) con fecha y hora local automática. | Alta | Base (`index.html`) |
| `RF-COC-07` | Añadir chips rápidos configurables para congelados frecuentes y cálculo opcional de fecha de consumo preferente. | Baja | Por definir |

### 2.4 Lista de la compra
| ID | Requisito | Prioridad | Estado |
| :--- | :--- | :--- | :--- |
| `RF-COC-08` | Añadir artículos a pedir con nombre, cantidad numérica (paso `0.5`), unidad (`uds`, `kg`, `cajas`, `L`) y prioridad (`Normal` / `Urgente`). | Alta | Base (`index.html`) |
| `RF-COC-09` | Permitir tachar artículos ya pedidos/comprados, mostrar contador de pendientes y resaltar visualmente los artículos `Urgente`. | Alta | Base (`index.html`) |
| `RF-COC-10` | Incluir solo los artículos pendientes en el parte diario de Cocina, con opción de enviar la lista de compra por separado o agrupada por proveedor. | Baja | Por definir |

---

## 3. Sección Mostrador

### 3.1 Temperatura de la cámara (APPCC)
| ID | Requisito | Prioridad | Estado |
| :--- | :--- | :--- | :--- |
| `RF-MOS-01` | Mostrar cada cámara configurada con su rango óptimo (`min` °C a `max` °C), controles táctiles `-0.5` / `+0.5`, entrada numérica decimal (`0.1`) e indicador visual en tiempo real (Correcta / Fuera de rango). | Alta | Base (`index.html`) |
| `RF-MOS-02` | Permitir registrar lecturas puntuales con sello horario exacto en el listado «Lecturas registradas hoy» y eliminar lecturas erróneas. | Alta | Base (`index.html`) |
| `RF-MOS-03` | Cuando una lectura quede **fuera de rango**, solicitar o permitir registrar una **acción correctiva** (obligatoria en auditorías APPCC) y resaltarla en el informe. | Alta | Mejora propuesta |
| `RF-MOS-04` | Recordatorio visual del número mínimo de lecturas diarias por cámara (ej. apertura y cierre). | Baja | Por definir |

### 3.2 Productos acabados
| ID | Requisito | Prioridad | Estado |
| :--- | :--- | :--- | :--- |
| `RF-MOS-05` | Registrar productos agotados durante el servicio con un toque mediante chips rápidos o formulario manual (producto + nota opcional), guardando automáticamente la hora exacta. | Alta | Base (`index.html`) |
| `RF-MOS-06` | Permitir personalizar (añadir, editar y eliminar) los chips rápidos de productos acabados desde Ajustes. | Media | Aprobado |

---

## 4. Generación, guardado y envío de partes

| ID | Requisito | Prioridad | Estado |
| :--- | :--- | :--- | :--- |
| `RF-ENV-01` | Tanto **Cocina** como **Mostrador** deben disponer al final de la página de un botón **«Guardar y enviar»** que genere un informe estructurado, lo almacene en el historial local y abra el modal de vista previa y envío. | Alta | Base (`index.html`) |
| `RF-ENV-02` | Soportar 4 canales locales de envío desde el modal: Correo (`mailto:`), WhatsApp (`wa.me`), Web Share API (`navigator.share`) y copiar al portapapeles. | Alta | Base (`index.html`) |
| `RF-ENV-03` | Permitir limpiar opcionalmente el formulario de la sección recién guardada desde el propio modal, sin afectar al historial. | Alta | Base (`index.html`) |
| `RF-SEG-01` | Permitir corregir o borrar registros del día en curso libremente, pero **bloquear la edición y el borrado del historial** de partes ya guardados/enviados. | Alta | Aprobado |
| `RF-SEG-02` | Al pulsar «Guardar y enviar», realizar **envío directo en segundo plano** (o con PDF/hash verificable) y conservar una **copia inmutable** en el historial local para evitar alteraciones en el envío. | Alta | Aprobado |
| `RF-SEG-03` | **Control de reloj hacia atrás**: si `Date.now()` es anterior al último timestamp persistido (`lastKnownTimestamp`), guardar el registro marcado con `[⚠ POSIBLE MANIPULACIÓN DE RELOJ]` en pantalla, en el informe y en el hash de integridad. | Alta | Aprobado |
| `RF-SEG-04` | **Detección de saltos en sesión**: comparar `Date.now()` contra el reloj monotónico (`performance.now()`) desde el inicio de sesión; si el desfase supera **±5 minutos**, marcar con `[⚠ POSIBLE MANIPULACIÓN DE RELOJ]` en pantalla, informe y hash. | Alta | Aprobado |
| `RF-ENV-04` | Configurar un **número de WhatsApp destinatario** opcional en Ajustes para abrir directamente el chat de gerencia/grupo o destinatario habitual. | Media | Mejora propuesta |
| `RF-ENV-05` | Evaluar un **canal de envío automático** (correo vía API/SMTP, webhook, Telegram o Google Sheets) para no depender únicamente de la app de correo instalada en el móvil. | Media | Por definir |

---

## 5. Sección Ajustes, historial y copias de seguridad

| ID | Requisito | Prioridad | Estado |
| :--- | :--- | :--- | :--- |
| `RF-AJU-01` | Configurar nombre del asador y correo electrónico destinatario. | Alta | Base (`index.html`) |
| `RF-AJU-02` | Gestionar (añadir, editar y eliminar) cámaras frigoríficas con validación `min < max` y protección para mantener al menos una cámara activa. | Alta | Base + Mejora (`min < max`) |
| `RF-AJU-03` | Consultar historial de partes guardados filtrable por `Todos | Cocina | Mostrador` (y futuramente por rango de fechas), pudiendo re-visualizar, re-enviar o eliminar entradas. | Alta | Base (`index.html`) |
| `RF-AJU-04` | Mostrar uso de almacenamiento local, exportar/importar backup completo en JSON (validando versión de esquema), exportar historial en CSV y ofrecer acciones protegidas con confirmación para limpiar datos del día o restablecer todos los datos. | Alta | Base (`index.html`) |
| `RF-AJU-05` | Sincronización de datos entre dispositivos (ej. móvil de cocina + tablet de mostrador + gerencia) o permanencia en modo 100 % local-first con backup manual. | Alta | Por definir |
| `RF-AJU-06` | Mostrar botón nativo de instalación PWA cuando esté disponible e instrucciones claras para Android e iOS. | Alta | Base (`index.html`) |

---

## 6. Preguntas abiertas para la siguiente sesión de refinamiento

1. **Multi-dispositivo vs. 100 % local:** ¿La app se usará en un solo dispositivo por zona o deben sincronizarse los datos entre varios móviles/tablets (p. ej. Supabase, Firebase o Google Drive)?
2. **Turnos y empleados:** ¿Se necesita registrar qué empleado y en qué turno realizó cada parte o basta con un registro general del local?
3. **Rigurosidad APPCC:** ¿Los registros de temperatura y descongelación deben servir como evidencia oficial ante inspección sanitaria (requiriendo acciones correctivas, retención histórica y exportación PDF)?
4. **Envío de partes:** ¿Es suficiente con `mailto:` / WhatsApp / compartir nativo o hace falta envío automático en segundo plano por email/webhook?
5. **Catálogo editable:** ¿Los chips rápidos de elaboraciones, descongelados y acabados deben ser editables desde Ajustes?
