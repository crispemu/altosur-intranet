# Altosur — Intranet de Trabajadores (Prototipo MVP)

Prototipo HTML interactivo y 100% autocontenido de la **Intranet de Trabajadores** y el panel de **Gerencia / RR. HH. / Finanzas** para **Altosur**.

## Cómo probarlo

- **Demo online (GitHub Pages):** https://crispemu.github.io/altosur-intranet/
- **Uso local / offline:** abre [intranet_altosur_prototipo.html](intranet_altosur_prototipo.html) directamente con doble clic en cualquier navegador moderno (Windows o móvil). No requiere servidor, instalación ni conexión a internet (sin CDN externas; incluye cálculo `SHA-256` en JS puro compatible con protocolo `file://`).

## Vistas incluidas

- **Vista Trabajador (selector Móvil / PC):**
  - Login sin contraseña por **RUT** (validación matemática Módulo 11) + **OTP** (WhatsApp/Correo simulado) o **Magic Link**.
  - **Inicio:** resumen del turno del día, próxima subida, KPIs personales y pendientes.
  - **Mis Documentos (OneDrive por RUT):** descarga segura con flujo de URL firmada temporal (60s) y auditoría; subida de **Cédula de Identidad** y **Certificado de Estudios** (`PDF/JPG/PNG`, máx. `10 MB`) con vista previa, `SHA-256` y nomenclatura automática.
  - **Rendición de Boletos de Pasajes:** anti-duplicados con 4 llaves (`SHA-256`, `N° boleto + Empresa` cruzado entre RUTs, `RUT + Fecha + Valor`, OCR/metadatos), validación de rango `$ CLP` por faena, cruce automático con turnos y 3 botones de escenario (**Verde / Amarillo / Rojo**).
  - **Calendario de Turnos (Diciembre 2026):** vista mensual interactiva con cruce de pasajes y acceso directo para rendir por fecha.
- **Vista Gerencia / RR. HH. / Finanzas:**
  - KPIs ejecutivos (incluye **ahorro por duplicados bloqueados**), estado de sincronización Módulo 2 WebControl (Caserones, Los Bronces y Las Tórtolas).
  - Cola de revisión de rendiciones con observaciones, aprobación/rechazo en vivo y exportación **CSV para Finanzas** (UTF-8 con BOM, separador `;`).
  - Verificación documental, bitácora de auditoría en tiempo real e importador simulado de turnos Excel (`.xlsx` → PostgreSQL).

## Trabajadores demo (RUT válido Módulo 11)

| Trabajador | RUT | Faena | Turno |
| :--- | :--- | :--- | :--- |
| Carlos Andrés Morales Vega | `17.482.910-1` | Minera Caserones (WebControl Clásica) | 7x7 |
| María Fernanda Rojas Pinto | `18.934.221-7` | Anglo American — Los Bronces (WebControl Moderna) | 7x7 |
| Jorge Ignacio Castillo Soto | `16.205.887-8` | Anglo American — Las Tórtolas (WebControl Moderna) | 10x10 |

> **Nota:** Todos los datos del prototipo son ficticios y residen en memoria. Usa el botón **Reiniciar datos demo** en la barra superior para volver al estado inicial.
