# AMD Contable 0.2.41

> uso personal en este Mac; no notarizado por Apple.

- **Impuestos: columna «Base» en la lista de documentos.** En Retención en la fuente y en IVA, la lista «Documentos del borrador» (y la del período presentado) muestra ahora la base de cada factura de compra, junto a la retención o el IVA, en las pestañas Compras y Excluidos.
- Solo se muestra la base que la factura lleva a la declaración. En ReteFuente es la base de las casillas del 350: si la compra no llega a la base mínima se ve $0, y una factura de un régimen sin retención o una devolución muestra «—» (el 350 no declara la base de una devolución; solo su valor va a la casilla 129). En IVA es la base de las casillas 50 a 54; una devolución la muestra en negativo (casilla 56).
- Una factura excluida muestra, tachada, la base que aportaría si se incluyera. Los totales y las casillas de los formularios no cambian.
- **Validación reducida:** pruebas dirigidas de la base (`DocumentosBaseTests`) y de los cálculos del 350 y del 300 que la usan, más pruebas de interfaz dirigidas de la lista de documentos. **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz que compruebe la columna «Base», el checklist manual, la prueba de actualización de Sparkle 0.2.40→0.2.41 y VoiceOver.
