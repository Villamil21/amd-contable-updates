# AMD Contable 0.2.62

> uso personal en este Mac; no notarizado por Apple.

- **Bancos: ya se ve qué está seleccionado en «Por descripción».** En modo selección, cada descripción tiene su casilla: marcada si están elegidos todos sus movimientos pendientes y con un guion si solo hay algunos. Lo elegido se pinta de morado, también en «Lista».
- **Elegir movimiento por movimiento.** Al desplegar una descripción, cada movimiento tiene su propia casilla para quitarlo o agregarlo.
- **«Seleccionar sin clasificar visibles» respeta el buscador.** Elige solo lo que se ve. Si después cambia la búsqueda o el filtro, la barra avisa cuántos de los seleccionados no están visibles.
- «Clasificar los N», a la derecha de cada descripción, sigue clasificando la descripción completa. Las descripciones que ya tienen concepto y solo les falta la cuenta PUC no llevan casilla.
- **Dependencias.** La biblioteca de base de datos (GRDB) queda fija en 7.11.1, la misma versión que ya se usaba.
- **Validación reducida:** núcleo `BankingClasificacionMasivaTests`, `BankingPropagacionTests`, `BankingHistoryClassificationTests`, `BankingIrisRecaudosTests`, `BankingCoopcentralPautaTests`, `IsolationTests` y `MigrationTests`; unitarias `SeleccionMasivaTests`, `BusquedaYAgrupacionExtractoTests`, `ExtractoRendimientoTests`, `BancosIrisPistasTests` y `SinPuntosSuspensivosEnControlesTests`; tres pruebas de interfaz (una de humo y dos de Bancos, incluida la selección en «Por descripción»). **Omitido:** las suites completas (núcleo, unitarias e interfaz), el checklist manual, la prueba con un extracto grande, la prueba de actualización de Sparkle 0.2.61→0.2.62 y VoiceOver.
