# AMD Contable 0.2.40

> uso personal en este Mac; no notarizado por Apple.

- **Retención en la fuente: CIIU de autorretención por mes.** Ahora se puede elegir con qué CIIU se calcula la autorretención (casillas 59, 68 y 129). La opción está en la línea «CIIU · tarifa», debajo de «Autorretención · 68» en el resumen, que ahora es un desplegable, y en el botón «Cambiar» de la tarjeta «Autorretención de ventas». Solo se ofrecen las actividades del RUT de la empresa (principal, secundaria y otras), cada una con su tarifa vigente. El código elegido vale para ese mes y los siguientes, hasta que se elija otro en un mes posterior. Si no se elige ninguno, se usa la actividad principal del RUT, como antes. «Quitar el cambio de este mes» devuelve el mes al código anterior.
- No se puede cambiar el CIIU de un mes que tiene declaración de ReteFuente presentada, ni hacer un cambio que alcance un mes posterior ya presentado: la app dice qué meses lo impiden.
- El código elegido lo usan el borrador del 350, Ventas (detalle, pendientes y cobertura), la revisión de naturaleza y Estados financieros. El mes que cuenta es el mes en que se importó el documento en Ventas.
- **Limitación:** las revisiones de naturaleza que ya estaban guardadas conservan la tarifa con la que se guardaron; no se recalculan si después se cambia el CIIU del mes.
- **Validación reducida:** pruebas dirigidas del CIIU por mes (`AutorretencionCiiuPorMesTests`), de la corrección del 4911 y de la revisión de naturaleza, más la revisión en pantalla del desplegable que hizo la firma. **Omitido:** las suites completas (núcleo, unitarias e interfaz), pruebas de interfaz del selector de CIIU, el checklist manual, la prueba de actualización de Sparkle 0.2.39→0.2.40 y VoiceOver.
