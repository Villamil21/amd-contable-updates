# AMD Contable 0.2.35

> uso personal en este Mac; no notarizado por Apple.

- **Cripto: el reporte UIAF (.txt) vuelve a importarse.** Algunos archivos UIAF rechazaban todo el reporte con «Archivo UIAF inválido: la cabecera no tiene la estructura esperada». Las operaciones estaban bien; el lector exigía una cabecera y un pie con espacios y un NIT corto, y estos archivos son de ancho fijo: un código largo de 18 o 19 dígitos, sin espacios, y el total con ceros a la izquierda. Ahora se leen ambas formas, incluida la cabecera con un dígito corrido que traía el archivo de enero. Se sigue comprobando que el código del pie sea el de la cabecera, que ambos totales coincidan y que el total sea el número de operaciones; si algo no cuadra, el archivo se rechaza completo.
- **Validación reducida:** solo pruebas dirigidas de este cambio (lector UIAF), una prueba de interfaz de Cripto y revisión del propietario importando enero y febrero reales de una empresa. **Omitido:** las suites completas (núcleo, unitarias e interfaz), el checklist manual, la prueba de actualización de Sparkle 0.2.34→0.2.35 y VoiceOver.
