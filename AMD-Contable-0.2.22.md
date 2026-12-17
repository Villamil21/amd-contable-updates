# AMD Contable 0.2.22

> uso personal en este Mac; no notarizado por Apple.

- **Proveedores: restaurar desde «Archivados».** La lista pasa a «Todos» con la ficha abierta sobre el proveedor restaurado; antes la ficha quedaba sobre una lista con «Sin resultados».
- **Proveedores: detalles visuales.** «Bogotá, D.C.» ya no se repite como municipio y departamento; los marcadores de Departamento, Municipio y País caben en su campo; al elegir «Natural» se sugiere CC si seguía seleccionado NIT, y cualquier otro tipo de documento elegido se respeta.
- **Catálogos · Regímenes fiscales.** En un código con más de una versión, el triángulo de texto antes de «v2 · desde 01/01/2026» pasa a un chevron (hacia abajo plegado, hacia arriba desplegado). Su etiqueta de accesibilidad es «Versiones de O-13» con valor «plegado» o «desplegado».
- **Novedades de la actualización.** El texto de las notas conserva los asteriscos de las negritas y no muestra el título «# AMD Contable x.y.z» como si fuera una novedad.
- **Corrección a las notas de 0.2.21:** decían que «Eliminar un proveedor no mira las facturas de Compras». Es incorrecto: esa protección existe desde 0.2.10 (comprueba facturas, vigencias, conflictos, efectos e importaciones en curso de todas las empresas y no elimina si alguna empresa no se puede leer). Se verificó con pruebas dirigidas.
- **Autorretención.** Sin cambios de fechas ni tarifas. La reactivación del Decreto 0572 (desde 01/07/2026) sigue como «Fecha por confirmar»: el Concepto DIAN 17683 de 2026 (numerales 14 y 20) nombra el 1 de julio de 2026 como fecha de efectos de la revocatoria de la suspensión (auto del 2 de junio de 2026), pero el auto no se leyó directamente.
- **Validación reducida:** solo pruebas dirigidas (núcleo, unitarias, de scripts y de interfaz sobre Proveedores, Catálogos, socios y errores al guardar). **Omitido:** las suites completas (núcleo, unitarias e interfaz), las demás pruebas de interfaz, el checklist manual y la prueba de actualización de Sparkle 0.2.21→0.2.22. El indicador de versiones de Regímenes se comprobó en el árbol de accesibilidad de macOS y **no se escuchó con VoiceOver**; esa prueba sigue pendiente, junto con la del botón «Excluir» de Impuestos.
- **Pendiente para después (opcional):** ajustes de alineación señalados por la revisión de diseño, los iconos de «Líneas de Estados financieros» y el aviso de Nómina.
