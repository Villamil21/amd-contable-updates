# AMD Contable 0.2.29

> uso personal en este Mac; no notarizado por Apple.

- **Ventas · empresas con «Opera con criptoactivos»: conceptos por línea.** Cada línea de una factura de venta puede ir a una cuenta propia: «Comisión» (cuenta de ingresos de clase 4) o «Ingreso para terceros» (730501 · No aplica, la misma cuenta que usa Compras).
- **Reglas recordadas.** Al clasificar una línea, la app recuerda el concepto (la descripción sin tildes, mayúsculas ni números como el de la operación). Las facturas nuevas y las ya importadas sin enviar con el mismo concepto toman la cuenta solas, sin preguntar. Hay una hoja «Reglas recordadas» para consultarlas o quitarlas.
- **Lo que va a 730501 no va a ningún lado.** Ni su valor ni su IVA entran en Estados financieros, formulario 300, autorretención, totales de Ventas ni la lectura de Estados financieros. La conciliación contra el total del PDF sigue con los valores completos de la factura. Los ajustes globales y el IVA de empresas no responsables se quedan en la cuenta del documento.
- **Envío.** Solo en empresas cripto, una línea sin cuenta ni regla bloquea el envío del mes («Falta la cuenta de la línea N: elige Comisión o Ingreso para terceros»). Al enviar se guarda la cuenta de cada línea; las facturas ya enviadas no cambian.
- **Empresas que no operan con cripto:** sin cambios.
- **Validación reducida:** solo pruebas dirigidas de este cambio (núcleo, unitarias de Ventas y pruebas de scripts), y un recorrido visual con datos inventados. **Omitido:** las suites completas (núcleo, unitarias e interfaz), el checklist manual, la prueba de actualización de Sparkle 0.2.28→0.2.29 y VoiceOver (los selectores «Comisión»/«Ingreso para terceros», «Regla recordada» y la hoja de reglas llevan etiqueta de accesibilidad, sin verificar con VoiceOver).
