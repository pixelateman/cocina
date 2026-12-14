---
description: Reglas de dominio de hostelería, operativa de asador y trazabilidad APPCC para Gestión Asador.
---

# Reglas de Dominio — Operativa de Asador y APPCC

1. **Estructura operativa**
   - Respetar las tres secciones principales: **Cocina** (elaboraciones, descongelados, congelados, lista de la compra), **Mostrador** (temperaturas de cámaras, productos acabados) y **Ajustes** (configuración, cámaras, historial, backups, instalación).
   - Mantener flujos de captura ultrarrápidos (chips de 1 toque + formulario mínimo) adaptados al ritmo real de servicio de un asador.

2. **Integridad de registros APPCC**
   - Las cámaras frigoríficas deben validar siempre `min < max` antes de guardarse y no permitir eliminar la última cámara activa.
   - Toda lectura de temperatura debe almacenar cámara, valor numérico en `°C`, rango aplicable en el momento del registro, estado (`ok` / fuera de rango) y sello horario local exacto.
   - Las alertas de temperatura fuera de rango deben mostrarse de forma inequívoca (color + icono + texto) y contemplar registro de acción correctiva cuando se apruebe en requisitos.
   - Las fechas de descongelación, congelación y partes diarios deben reflejar la **fecha/hora local** del establecimiento.

3. **Partes diarios e historial**
   - Guardar siempre el parte en el historial local antes de abrir los canales de envío (`mailto:`, WhatsApp, Web Share, portapapeles).
   - En el parte de Cocina, la lista de la compra debe priorizar claramente los artículos marcados como `Urgente` y omitir los ya comprados/tachados (`done`).
   - Limpiar el formulario tras enviar debe ser siempre una acción explícita y opcional del usuario, nunca automática ni destructiva sobre el historial.
