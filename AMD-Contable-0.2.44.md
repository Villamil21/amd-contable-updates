# AMD Contable 0.2.44

> uso personal en este Mac; no notarizado por Apple.

- **Inicio muestra las ventas «Sin factura».** Debajo de Ventas aparece la línea «Sin factura» (solo en empresas que tienen ingresos sin factura en el año): ✓✓ en los meses enviados, el número de ingresos pendientes en naranja en los meses con valores sin enviar y «·» en los meses vacíos, que no cuentan como faltante. Al hacer clic se abre Ventas › Sin factura.
- La fila Ventas ahora resume facturas e ingresos sin factura: una empresa que solo tiene ingresos sin factura ya no aparece «sin movimiento» en los meses enviados, y un mes con ingresos por enviar queda pendiente. Si un mes tiene facturas sin importar, sigue contando como faltante.
- Los ingresos sin factura siguen sin contar para Impuestos.
- **Validación reducida:** pruebas del núcleo de Inicio (`InicioResumenTests`, con cinco casos nuevos) y de ingresos sin factura. **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz de la nueva línea y de su clic, el checklist manual, la prueba de actualización de Sparkle 0.2.43→0.2.44 y VoiceOver.
