# AMD Contable 0.2.64

> uso personal en este Mac; no notarizado por Apple.

- **Compras: historial de IVA y retención con cada proveedor.** En la pestaña Productos de una factura, el cuadro «Cuentas usadas con este proveedor» pasa a llamarse «Historial con este proveedor» y muestra, además de las cuentas PUC, el tipo de IVA y los conceptos de retención de las demás facturas de ese proveedor en la empresa activa, con el número de facturas y la fecha del último uso. La retención cuenta el concepto elegido aunque el valor haya sido $0 por no llegar a la base mínima, y muestra la tarifa de la factura más reciente que lo usó. No entran las líneas sin clasificar ni las de la cuenta 730501 · No aplica. Es solo de consulta: no asigna nada ni cambia las sugerencias.
- **Nombres completos:** en ese cuadro, los nombres largos continúan en el renglón siguiente en vez de cortarse.
- **Validación reducida:** núcleo `ComprasCuentasProveedorTests`; unitarias `ComprasDetalleModeloTests`, `ComprasDetalleDisenoTests` y `SinPuntosSuspensivosEnControlesTests`; tres pruebas de interfaz (una de humo y dos del panel de sugerencias de Compras, incluida la del ancho mínimo). **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz del cuadro nuevo, el checklist manual, la prueba de actualización de Sparkle 0.2.63→0.2.64 y VoiceOver.
