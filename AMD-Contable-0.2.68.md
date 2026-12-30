# AMD Contable 0.2.68

> uso personal en este Mac; no notarizado por Apple.

- **Catálogos › Retención en la fuente: «Editar vigencia».** Una vigencia ya activada se puede corregir: fecha inicial, UVT, conceptos, bases, tarifas y casillas. Se guarda todo junto o nada. La fecha inicial debe ser del mismo año y no cruzarse con la de otra vigencia.
- **Lo enviado no cambia.** Si la corrección altera la retención de una compra enviada o la autorretención de una venta enviada, no se guarda y dice cuál. Las compras cuya retención quedó fija al enviarlas no cambian ni bloquean. Si solo recalcula documentos sin enviar, dice cuántos y pide confirmar. No se puede quitar un concepto que usen facturas de esa vigencia.
- **«Activar vigencia» toma lo que esté escrito**, sin tener que pulsar Enter. Si la UVT es igual a la de la vigencia anterior, muestra el valor y pide confirmar. La UVT admite puntos de miles y rechaza decimales.
- **Estado según la fecha de hoy.** Una vigencia que aún no empieza aparece como «Programada», con su fecha inicial en la lista, y la que rige hoy sigue como «Vigente». El cálculo no cambia: cada factura usa la vigencia de su fecha de emisión.
- El encabezado se acomoda en dos filas cuando no cabe y los nombres largos de conceptos continúan en otro renglón al editar.
- **Límites:** salir de la pantalla durante la edición descarta lo no guardado. Activar una vigencia nueva revisa las compras enviadas, pero no las ventas enviadas.
- **Validación reducida:** núcleo `RetencionVigenciaEdicionTests`, `ComprasImpuestosEtapa01Tests`, `AutorretencionCuantiasMinimasTests`, `ComprasVersionesTests`, `ComprasEnviadaRutasIndirectasTests` y `VentasEtapa03Tests`; unitarias `RetencionEdicionModeloTests`, `RetencionPanelAnchoTests`, `CatalogosModelosTests`, `ImpuestosModelosTests` y `SinPuntosSuspensivosEnControlesTests`; tres pruebas de interfaz (una de humo, una de crear y activar una vigencia y una de la retención de una factura de Compras). **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz de «Editar vigencia», el checklist manual, la prueba de actualización de Sparkle 0.2.67→0.2.68 y VoiceOver.
