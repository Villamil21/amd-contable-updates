# AMD Contable 0.2.56

> uso personal en este Mac; no notarizado por Apple.

- **Cierre mensual: las filas ocultas ya no cuentan como casillas por llenar.** Una fila oculta de la plantilla que se llena a mano vale $0 mientras no se escriba otro valor, no suma en «Faltan» y se copia como `0`. Antes el aviso contaba casillas que no se veían en la tabla.
- **Filas ocultas con fórmula de Publicidad:** si falta el dato de Publicidad, se toma como 0. Al copiar la columna sigue saliendo la fórmula.
- **Lo que no cambia:** los valores escritos, los retiros de cartera, los ajustes y las casillas dejadas vacías se respetan. Una fila oculta que depende de un archivo sin importar (Dropi, bancos, planilla o declaraciones) sigue avisando, y las filas visibles sin llenar también. Para cambiar el 0, use «Mostrar filas ocultas».
- **Validación reducida:** núcleo `CierreServiceTests`, `CierrePlantillaTests`, `CierreColumnaCopiaTests`, `CierreComprasProveedorTests` y `CierreDevolucionesCarteraTests`; unitarias `CierreFormatoTests` y `SinPuntosSuspensivosEnControlesTests`; una prueba de interfaz de humo. **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz del Cierre mensual, el checklist manual, la prueba de actualización de Sparkle 0.2.55→0.2.56 y VoiceOver.
