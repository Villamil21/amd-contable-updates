# AMD Contable 0.2.45

> uso personal en este Mac; no notarizado por Apple.

- **Nuevo módulo «Cierre mensual» para empresas de comercio electrónico que venden por Dropi.** Se activa en la ficha de la empresa con «Lleva cierre mensual e-commerce». Reproduce la hoja de cierre de la empresa (se importa su Excel en «Plantilla y orígenes»), llena cada mes con:
  - las órdenes de Dropi (valor facturado, canceladas, devoluciones, en proceso, siniestros, indemnizaciones, costos de producto y flete, pedidos despachados y entregados, fecha del reporte);
  - el historial de cartera de Dropi (4×1000 de los retiros);
  - los extractos del módulo Bancos (cuota de manejo, GMF, otros cobros);
  - la seguridad social de Nómina por período de pensión, con mora.

  Las casillas que faltan quedan en rojo.
- **Copiar columna:** copia un mes para pegarlo en la hoja de Google. Las filas con fórmula se copian como fórmula y cada valor cae en su fila, incluidas las ocultas.
- **Estados de Dropi nuevos:** se preguntan una vez y la respuesta queda guardada.
- **Reimportar un mes** muestra qué cambió.
- **Plantillas de otras empresas:** al importarlas se proponen los orígenes por el nombre de la fila, con la marca «propuesto».
- **Aviso al importar:** si ninguna fila usa los datos de Dropi, se avisa.
- **Historial de cartera:**
  - cada retiro va a una fila del cierre por su valor neto (retiro menos su 4×1000);
  - el retiro puede ir a otro mes, para pagos de meses anteriores, o marcarse «No va al cierre»;
  - un contador indica los retiros sin revisar.
- **Ajustes con descripción en cualquier casilla de valor**, con traslado opcional a otra fila y mes. La descripción queda como trazabilidad.
- **Edición como en una hoja de cálculo:**
  - un clic para escribir;
  - salir de la casilla guarda;
  - Tab cambia de mes;
  - Esc descarta;
  - el clic derecho muestra las acciones del cierre;
  - el encabezado de meses queda fijo.
- **Base de datos:** se actualiza (migraciones `v72` del catálogo y `v73` a `v75` de cada empresa), sin borrar nada. Con esta versión vuelve a funcionar «Enviar» en Compras en las bases que ya se habían abierto con la versión de desarrollo.
- **Validación reducida:**
  - **Hecho:** pruebas del núcleo del cierre, de los lectores de Dropi y de las migraciones; unitarias de formato del cierre; dos pruebas de interfaz de la barra lateral y de la ficha de la empresa.
  - **Omitido:** las suites completas (núcleo, unitarias e interfaz), pruebas de interfaz del módulo nuevo (la tabla, la edición, los menús, el recuadro de ajuste y el encabezado fijo los revisó a mano el usuario, igual que el pegado en Google Sheets), el checklist manual, la prueba de actualización de Sparkle 0.2.44→0.2.45 y VoiceOver.
