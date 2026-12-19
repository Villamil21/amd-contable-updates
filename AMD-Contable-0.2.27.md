# AMD Contable 0.2.27

> uso personal en este Mac; no notarizado por Apple.

- **Compras y Ventas: facturas con IVA e INC en filas distintas.** Algunas facturas (por ejemplo, de hoteles) se rechazaban con «El IVA de las filas leídas ($0) no coincide con el IVA del PDF». Ahora, cuando no todas las filas son IVA ni todas INC, cada valor se asigna según la columna donde está impreso, y solo si el reparto cuadra con los totales del PDF. Para una factura rechazada, vuelve a importar el mismo PDF.
- **Mensaje más claro.** Si no se puede determinar, la factura se sigue rechazando, pero se indica en qué filas no se sabe si el impuesto es IVA o INC.
- Las filas con impuesto $0 al 0 % ya no quedan «por confirmar».
- **Límite:** el PDF debe traer los encabezados «IVA» e «INC» en la tabla de productos y las columnas deben cuadrar con los totales.
- **Validación reducida:** solo pruebas dirigidas de este cambio (núcleo, unitarias de importación y detalle, pruebas de scripts y pruebas de interfaz). **Omitido:** las suites completas (núcleo, unitarias e interfaz), las demás pruebas de interfaz, el checklist manual, la prueba de actualización de Sparkle 0.2.26→0.2.27 y VoiceOver.
