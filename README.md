# Generador de Proformas

Aplicación web de una sola página para llenar documentos de venta y descargarlos en PDF (A4), con vista previa en vivo.

**Úsala aquí:** https://alexanderhob.github.io/generador-proformas/

> **Importante:** esta herramienta solo genera un PDF. No emite ni declara comprobantes ante SUNAT, así que el documento generado no reemplaza a un comprobante electrónico válido.

## Qué hace

- **Datos de tu empresa una sola vez:** se guardan solos y la sección queda plegada.
- **Clientes frecuentes:** al escribir el nombre o el RUC/DNI de un cliente ya usado, se completan sus datos.
- **Productos frecuentes:** las descripciones usadas aparecen como sugerencia con su último precio.
- **Numeración automática:** el correlativo avanza por serie al descargar; la serie cambia según el tipo (F001, B001, NV01).
- **Validaciones:** detecta RUC (11 dígitos) o DNI (8 dígitos) y marca los campos obligatorios antes de descargar.
- **Importe en letras** en soles o dólares.
- **Borrador automático:** si cierras la pestaña, lo recuperas al volver.

## Cómo usarla

1. Completa los datos de **Tu empresa** (solo la primera vez).
2. Escribe el **cliente** y los **ítems**. Con `Enter` pasas a la siguiente fila.
3. Revisa tipo, fecha, moneda y condición de pago.
4. Pulsa **Descargar PDF**.
5. Pulsa **Nueva** para el siguiente documento.

## Privacidad

Todos los datos (empresa, clientes, productos y borrador) se guardan en el `localStorage` de tu navegador. Nada se envía a un servidor ni a este repositorio. Por eso:

- Cada navegador y equipo tiene sus propios datos.
- Si borras los datos del sitio, se pierden.

## Desarrollo

Es un único archivo, `index.html`, sin dependencias de compilación. El PDF se genera con [html2pdf.js](https://github.com/eKoopmans/html2pdf.js), que se carga desde CDN.

Para probarla localmente, abre `index.html` en el navegador o sírvela con:

```bash
python3 -m http.server 8000
```

Los cambios en `main` se publican automáticamente en GitHub Pages.
