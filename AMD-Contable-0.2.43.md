# AMD Contable 0.2.43

> uso personal en este Mac; no notarizado por Apple.

- **Ventas › Sin factura: ⌘V vuelve a funcionar en «Agregar cliente y concepto».** En 0.2.42, si una casilla de la tabla tenía el cursor al abrir la hoja, ⌘V no pegaba en el NIT ni en la razón social; si lo copiado era un número, se guardaba como valor en esa casilla de la tabla. Ahora el pegado de la tabla solo actúa en su propia ventana, y al abrir «Agregar cliente y concepto», «Conceptos» o «Enviar [mes]» la casilla suelta el cursor y guarda lo escrito.
- «Enviar [mes]» espera a que termine de guardarse el último valor escrito antes de abrir la confirmación.
- Si usaste ⌘V en esa hoja con 0.2.42, revisa que ninguna casilla de la tabla haya quedado con un NIT como valor.
- **Validación reducida:** prueba unitaria dirigida de la regla de pegado (`VentasSinFacturaPegadoTests`) y pruebas del núcleo de ingresos sin factura. **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz del pegado en las hojas, el checklist manual, la prueba de actualización de Sparkle 0.2.42→0.2.43 y VoiceOver.
