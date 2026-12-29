# AMD Contable 0.2.61

> uso personal en este Mac; no notarizado por Apple.

- **Bancos: «Recaudos IrisPay» de Iris Bank.** Los recaudos que solo se diferencian en el número del principio ahora se tratan como un mismo concepto. Quedan en un solo grupo en «Por descripción», al clasificar uno se clasifican los demás pendientes del mismo mes (se puede deshacer) y la app ofrece aplicar lo mismo a los otros meses que no estén enviados, salvo si es un concepto de cripto.
- **Extractos nuevos de Iris Bank.** Esos recaudos se clasifican solos cuando al menos dos meses anteriores coinciden. La compra y la venta de cripto siguen sin clasificarse por historial.
- Los movimientos que solo traen el número, sin texto, siguen separados. Lo ya clasificado no cambia.
- **Validación reducida:** núcleo `BankingIrisRecaudosTests`, `BankingIrisPautaTests`, `BankingIrisAgrupacionPuraTests`, `BankingIrisEquivalentesTests`, `BankingCoopcentralPautaTests`, `BankingHistoryClassificationTests`, `BankingHistorialPendienteTests`, `BankingHistorialMayoriaTests`, `BankingPropagacionTests`, `BankingEquivalentesTests` y `CriptoBancosPropagacionTests`; unitarias `BancosIrisPistasTests`, `BusquedaYAgrupacionExtractoTests`, `PropagacionResumenTests`, `ExtractoRendimientoTests` y `SinPuntosSuspensivosEnControlesTests`; tres pruebas de interfaz (una de humo y dos de Bancos). **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz de la agrupación nueva de recaudos, el checklist manual, la prueba de actualización de Sparkle 0.2.60→0.2.61 y VoiceOver.
