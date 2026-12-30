# NovaCruz POS — Demo de Supermercado

Interfaz punto de venta y gestión administrativa perfeccionada para **NovaCruz**, diseñada como aplicación web ligera de un solo archivo (`index.html`) con persistencia local (`localStorage`).

## Credenciales de prueba

- **Administrador:** usuario `admin` · contraseña `admin123`
- **Vendedores:** pueden crearse desde *Vendedores y accesos* (con soporte opcional de biometría WebAuthn en HTTPS).

## Mejoras principales

- **Diseño editorial NovaCruz:** paleta verde esmeralda profundo, dorado cepillado y tipografía *Plus Jakarta Sans*, con fotografía editorial integrada en pantalla de acceso dividida y banner del panel.
- **Panel con analítica:** gráfico de ventas de los últimos 7 días, distribución por método de pago, margen bruto estimado y alertas de reposición.
- **Caja y cobro ágil:** filtro por categorías, escáner por cámara (`BarcodeDetector`) o lector USB/Bluetooth, descuento en `Bs` o `%`, botones rápidos de efectivo y ticket térmico imprimible (`NC-0001`).
- **Inventario, finanzas y respaldos:** categorías, margen por producto, exportación a CSV (inventario y ventas), respaldo/restauración JSON, personalización de identidad/portada y corrección de fecha local (evita desfase UTC en Bolivia).
