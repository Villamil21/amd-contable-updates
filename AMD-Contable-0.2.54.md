# AMD Contable 0.2.54

> uso personal en este Mac; no notarizado por Apple.

- **Compras: cuentas usadas con cada proveedor.** Al abrir una factura, la pestaña Productos muestra el cuadro «Cuentas usadas con este proveedor»: las cuentas PUC que ya se usaron en las demás facturas de ese proveedor en la empresa activa, con el número de facturas y la fecha del último uso. Incluye facturas enviadas y pendientes de cualquier año y las cuentas de los ajustes globales, como propinas y descuentos. No cuenta la factura abierta. Es solo de consulta: no asigna cuentas ni cambia las sugerencias.
- **Actualizaciones:** el componente que busca e instala las versiones nuevas queda fijo en la misma versión que ya usaba la app (Sparkle 2.10.0).
- **Validación reducida:** núcleo `ComprasCuentasProveedorTests`; unitarias `ComprasDetalleModeloTests`, `ComprasDetalleDisenoTests` y `SinPuntosSuspensivosEnControlesTests`; tres pruebas de interfaz (una de humo y dos del panel de sugerencias de Compras). **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz del cuadro nuevo, el checklist manual, la prueba de actualización de Sparkle 0.2.53→0.2.54 y VoiceOver.
