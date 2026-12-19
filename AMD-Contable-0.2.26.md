# AMD Contable 0.2.26

> uso personal en este Mac; no notarizado por Apple.

- **Retención en la fuente: lectura de la declaración 350.** En algunos PDF de la DIAN las casillas y los valores se leían mal y aparecía el aviso «no cuadran con la casilla 130», guardando solo los totales. Ahora, si la lectura normal no cuadra, se leen por su posición en la página.
- **Completar una declaración ya importada.** Si quedó solo con totales, vuelve a importar el mismo PDF y usa «Completar casillas». No se duplica la declaración, no cambia el pasivo ni se tocan los pagos.
- **Límite:** el control contra la casilla 130 comprueba las retenciones, no las bases. Conviene revisar las bases contra el PDF.
- **Validación reducida:** solo pruebas dirigidas de este cambio (núcleo, unitarias de Impuestos, pruebas de scripts y pruebas de interfaz). **Omitido:** las suites completas (núcleo, unitarias e interfaz), las demás pruebas de interfaz, el checklist manual, la prueba de actualización de Sparkle 0.2.25→0.2.26 y VoiceOver.
