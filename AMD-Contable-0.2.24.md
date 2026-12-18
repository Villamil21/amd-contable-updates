# AMD Contable 0.2.24

> uso personal en este Mac; no notarizado por Apple.

- **Compras: facturas que se rechazaban con «filas de producto aparecieron fuera de secuencia».** Pasaba cuando el segundo renglón de una descripción empezaba por un número («…OCT. 2» y debajo «7 2026 - …»): se tomaba por otra fila. Ahora se lee como parte de la descripción, unida como está en el PDF («OCT. 27 2026»). Se comprobó con tres facturas reales de un mismo proveedor, que antes se rechazaban y ahora coinciden en productos, importes e IVA con el documento.
- **Cuándo se acepta:** solo si las filas, el subtotal y los impuestos cuadran al centavo con los totales del PDF. Si no cuadran, el archivo se sigue rechazando completo y no se guarda nada.
- **Para recuperar las facturas rechazadas:** vuelve a importar la carpeta; las que ya estaban importadas salen como duplicadas.
- **Sin cambios (pendiente para después):** algunas facturas que ya se importaban conservan palabras partidas en la descripción, como «mensu al». Sus importes no se ven afectados.
- **Validación reducida:** solo pruebas dirigidas (lectura de facturas e importación en el núcleo, unitarias de la importación de Compras, pruebas de scripts y una prueba de interfaz de este caso). **Omitido:** las suites completas (núcleo, unitarias e interfaz), las demás pruebas de interfaz, el checklist manual, la prueba de actualización de Sparkle 0.2.23→0.2.24 y VoiceOver.
