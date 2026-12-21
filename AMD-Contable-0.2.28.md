# AMD Contable 0.2.28

> uso personal en este Mac; no notarizado por Apple.

- **Impuestos (Retención en la fuente e IVA): encabezado más simple.** «Importar declaración» ya no se repite en el menú «Más»; la importación sigue en el botón «Importar declaración o pago» de arriba.
- **Botón directo «No presentado».** Si el período se puede marcar, aparece el botón «No presentado»; si ya está marcado, el botón pasa a «Quitar marca». Si no se puede marcar, no aparece ninguno.
- **«Más» solo cuando hace falta.** El menú «Más» aparece únicamente si el período tiene historial de «No presentado», y contiene solo esa opción.
- **Validación reducida:** solo pruebas dirigidas de este cambio (núcleo, unitarias de Impuestos, pruebas de scripts y 7 pruebas de interfaz de «No presentado»). **Omitido:** las suites completas (núcleo, unitarias e interfaz), las demás pruebas de interfaz, el checklist manual, la prueba de actualización de Sparkle 0.2.27→0.2.28 y VoiceOver (los botones nuevos llevan etiqueta de accesibilidad, sin verificar con VoiceOver).
