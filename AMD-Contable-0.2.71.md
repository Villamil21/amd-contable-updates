# AMD Contable 0.2.71

> uso personal en este Mac; no notarizado por Apple.

- **Sección nueva «Vencimientos»**, debajo de Empresas, con las fechas de retención en la fuente, IVA, renta y exógena de todas las empresas según el calendario tributario 2027 de la DIAN. Las empresas nuevas entran solas.
- **Calendario semanal, de domingo a sábado**, con flechas, «Hoy» y filtros por empresa, obligación y estado. Los vencidos de semanas anteriores quedan en una franja roja hasta que se cumplan. «Lista» muestra todos los vencimientos agrupados por mes.
- **Cuándo se da por cumplido:** retención e IVA, con la declaración y el pago importados en PDF (o «No presentado»); renta y exógena se marcan a mano, con fecha y nota, y se pueden deshacer. Si falta el pago, queda en «Falta pagar».
- **Colores y número en la barra lateral:** rojo si venció o vence hoy, naranja si faltan de 1 a 7 días.
- **Inicio: tarjeta «Próximos vencimientos»** de la empresa activa.
- **Catálogos › Tributario › «Calendario tributario»:** las fechas se pueden corregir y se puede crear el año siguiente con las fechas vacías. Un cambio vale para todas las empresas.
- **Alerta «Actualiza el RUT»** si a una persona jurídica le falta la responsabilidad 14 (exógena) o la 55 (beneficiarios finales). Cuenta como pendiente de la empresa, sin bloquear nada. La exógena se muestra aunque falte la 14.
- **No incluye** fechas de Régimen Simple, impuesto al consumo ni beneficiarios finales. Los vencimientos de enero de 2027 (períodos de 2026) no se muestran.
- **Bases de datos:** esta versión actualiza las de empresa (`v86`) y la de catálogos (`v85`). La 0.2.70 y las anteriores pueden no enviar Compras con esas bases.

**Validación reducida** (no es una aprobación completa)

- Núcleo: `CalendarioTributarioTests`, `VencimientosTests`, `VencimientosMarcasTests`, `ResponsabilidadesRUTPendientesTests`, `NoPresentadoTests`, `MigrationTests`, `IsolationTests`, `CriptoMigracionTests`, `CriptoIntegracionTests`, `CierreDriveTests`, `CierreServiceTests`, `ComprasTipoDocumentalCompartidoTests`, `FichaResumenRedisenoTests`, `IvaPagoDistribucionTests`, `PersonRUTTests`, `CatalogReviewTests`, `ProveedorUsosListaTests`.
- Unitarias: `VencimientosCalendarioTests`, `VencimientosModeloTests`, `VencimientosVistaAnchoTests`, `VencimientosFiltrosMenuTests`, `CalendarioTributarioPanelTests`, `AsistenteFormatoTests`, `CamaraPendientesDestinoTests`, `InicioModeloTests`, `InicioVistaTests`, `CatalogosModelosTests`, `CatalogosRediseno15Tests`, `ImpuestosModelosTests`, `FichaModeloTests`, `AppModelCambioEmpresaTests`, `SinPuntosSuspensivosEnControlesTests`.
- Interfaz: `testSidebarShowsProvidersBetweenCompaniesAndCatalogsAndModulesCard`, `testVencimientosMuestraTodasLasEmpresasYFiltra`, `testIvaMarcarNoPresentadoYQuitarLaMarca`, `testInicioConPendientesMuestraLaFranjaYLaTabla`.
- Las 330 fechas del calendario se compararon con el PDF de la DIAN y con la tabla de exógena del usuario, y los vencimientos se calcularon sobre una copia de los datos.
- No se hicieron: suites completas, checklist manual, VoiceOver ni prueba de actualización de Sparkle. Sin prueba de interfaz: las marcas de renta y exógena, la edición de fechas y la creación del año siguiente en Catálogos, la tarjeta de Inicio y la alerta del asistente.
