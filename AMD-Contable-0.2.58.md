# AMD Contable 0.2.58

> uso personal en este Mac; no notarizado por Apple.

- **Nómina: planillas con personas de documento PT.** Al guardar una planilla con alguien identificado con Permiso por Protección Temporal (PT) salía «El tipo de documento no existe.» y no se guardaba nada. Ahora la persona se guarda con el código 48 de la DIAN y aparece como «PT» en su ficha, las provisiones y la exógena 2276. Si una planilla se rechazó por esto, impórtela de nuevo.
- **Catálogos: dos tipos de documento nuevos.** Se agregan 47 (Permiso Especial de Permanencia) y 48 (Permiso por Protección Temporal). Si alguno ya existía, no se cambia. En socios y representantes legales todavía no se pueden elegir.
- **Validación reducida:** núcleo `PlanillaDocumentoPTTests`, `CatalogsAmpliacionTests`, `CatalogTests`, `ProvidersTests`, `PlanillaTests`, `EmpleadoTests`, `ProvisionTests`, `EnvioTests`, `NominaTests` y `MigrationTests`; unitarias `NominaImportacionTextosTests`, `NominaPlanillasTests`, `NominaEmpleadosTests` y `SinPuntosSuspensivosEnControlesTests`; dos pruebas de interfaz (una de humo y una de importación de planillas). **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz con una persona PT, el checklist manual, la prueba de actualización de Sparkle 0.2.57→0.2.58 y VoiceOver.
