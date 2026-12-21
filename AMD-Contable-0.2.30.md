# AMD Contable 0.2.30

> uso personal en este Mac; no notarizado por Apple.

- **Inicio · símbolos unificados.** En la tabla «Hasta dónde va cada módulo» cada estado tiene su propio icono y color: Completo (✓✓ verde), Sin movimiento (⊖ azul), Falta subir (flecha con borde ámbar), Por resolver (número naranja), Desactualizado (rojo suave) y No aplica / en espera («·» gris claro).
- **«Sin movimiento» y «No presentado» se ven igual en Inicio.** Los meses de Impuestos marcados «No presentado» y los meses sin facturas, sin planilla o sin movimientos usan el mismo ⊖. El botón «No presentado» de Impuestos y lo que guarda no cambian; los textos de Inicio dicen «sin movimiento».
- **Módulos sin datos en el año** (Nómina, Cripto, Estados financieros, etc.): los meses ya cerrados se ven como «sin movimiento» y «Completo hasta» dice «Sin movimiento». El titular «Información completa hasta…», «Lo que falta» y las rachas no cambian.
- La leyenda muestra una sola entrada «Sin movimiento» y cada celda tiene etiqueta de accesibilidad (por ejemplo «Mayo · Sin movimiento»).
- **Validación reducida:** solo pruebas dirigidas de este cambio (núcleo de Inicio y No presentado, unitarias de Inicio y pruebas de scripts) y revisión visual del propietario con datos reales. **Omitido:** las suites completas (núcleo, unitarias e interfaz), el checklist manual, la prueba de actualización de Sparkle 0.2.29→0.2.30 y VoiceOver (las etiquetas nuevas de las celdas no se verificaron con VoiceOver).
