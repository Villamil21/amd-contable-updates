# AMD Contable 0.2.31

> uso personal en este Mac; no notarizado por Apple.

- **Inicio · «Sin datos» ya no se confunde con «Sin movimiento».** Corrige la 0.2.30, donde los meses cerrados de un módulo sin nada importado (por ejemplo Nómina o Cripto) se veían con ⊖ azul y parecían revisados. Ahora el ⊖ azul («Sin movimiento») es solo lo que marcaste («No presentado», «Sin facturas», «Sin planilla») y lo que aún no se ha importado se ve con un círculo punteado gris («Sin datos»).
- «Completo hasta» vuelve a decir «Sin datos» en los módulos donde no hay nada cargado, y la leyenda trae las dos entradas por separado.
- **Validación reducida:** solo pruebas dirigidas de este cambio (núcleo de Inicio y No presentado, unitarias de Inicio y pruebas de scripts), dos pruebas de interfaz de Inicio y revisión visual del propietario con datos reales. **Omitido:** las suites completas (núcleo, unitarias e interfaz), el checklist manual, la prueba de actualización de Sparkle 0.2.30→0.2.31 y VoiceOver (las etiquetas de las celdas, incluida la nueva «Sin datos», no se verificaron con VoiceOver).
