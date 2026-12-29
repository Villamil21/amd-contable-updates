# AMD Contable 0.2.60

> uso personal en este Mac; no notarizado por Apple.

- **Bancos: movimientos de Coopcentral que solo cambian de número.** Los «TDB-POS» con distinto número de documento ahora se tratan como un mismo concepto, igual que cada tipo de transferencia «TRETN». Quedan en un solo grupo en «Por descripción», al clasificar uno se clasifican los demás pendientes del mismo mes (se puede deshacer) y la app ofrece aplicar lo mismo a los otros meses que no estén enviados. La descripción se sigue viendo completa, con su número.
- **Extractos nuevos de Coopcentral.** Esos movimientos se clasifican solos cuando al menos dos meses anteriores coinciden. La compra y la venta de cripto siguen sin clasificarse por historial.
- **Tenga en cuenta:** al clasificar una transferencia «TRETN» se marcan todas las pendientes de ese tipo en el mes. Si alguna es de otro concepto, clasifíquela primero: lo ya clasificado no se cambia.
- Los demás bancos y lo ya clasificado quedan igual.
- **Validación reducida:** núcleo `BankingCoopcentralPautaTests`, `BankingIrisPautaTests`, `BankingHistoryClassificationTests`, `BankingHistorialPendienteTests`, `BankingHistorialMayoriaTests`, `BankingPropagacionTests`, `BankingEquivalentesTests` y `BankingClasificacionMasivaTests`; unitarias `BusquedaYAgrupacionExtractoTests`, `PropagacionResumenTests`, `ExtractoRendimientoTests`, `SeleccionMasivaTests` y `SinPuntosSuspensivosEnControlesTests`; tres pruebas de interfaz (una de humo y dos de Bancos). **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz de la agrupación nueva de Coopcentral, el checklist manual, la prueba de actualización de Sparkle 0.2.59→0.2.60 y VoiceOver.
