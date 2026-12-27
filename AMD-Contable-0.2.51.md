# AMD Contable 0.2.51

> uso personal en este Mac; no notarizado por Apple.

- **ReteFuente: declaraciones con sanción.** Al importar algunas declaraciones con sanción, como una corrección, la app tomaba el total (casilla 138) como si fuera la sanción (137) y lo volvía a sumar a la retención. Ahora lee cada total en su casilla y comprueba que la 136 sea igual a 130 + 134 + 135 y que la 138 sea igual a 136 + 137.
- **Recibos de pago (490) con sanción, de ReteFuente y de IVA.** La sanción quedaba como intereses y el impuesto salía con otro valor. Ahora se leen por separado la sanción, los intereses y el impuesto, y deben sumar el pago total.
- **Si los totales no cuadran, no se importa.** En las declaraciones de ReteFuente y en los recibos de pago, la app dice qué comprobación falló y no guarda nada, en vez de acomodar los valores.
- **«Corregir lectura».** Si un documento ya importado quedó mal leído, vuelva a importar el mismo PDF: la app muestra el antes y el después y corrige el registro existente, sin duplicarlo ni cambiar los demás. Aplica a las declaraciones de ReteFuente vigentes y a los recibos de ReteFuente y de IVA, de a un archivo por vez. Los documentos ya guardados no cambian solos.
- **Estados financieros** se actualiza al importar o corregir un documento de Impuestos. Los PDF ya generados no cambian: hay que generar uno nuevo.
- **Validación reducida:** núcleo `ReteFuenteSancionYCorreccionTests`, `ReteFuenteLectorTests`, `ReteFuentePosicionYReparacionTests`, `ComprasEtapa07Tests`, `ComprasEtapa08Tests`, `EstadosFinancierosImpuestosTests` y `CierreServiceTests`; unitarias `ImpuestosModelosTests` y `SinPuntosSuspensivosEnControlesTests`; una prueba de interfaz de humo. **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz de «Corregir lectura», el checklist manual, la prueba de actualización de Sparkle 0.2.50→0.2.51 y VoiceOver.
