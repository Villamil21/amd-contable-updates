# AMD Contable 0.2.25

> uso personal en este Mac; no notarizado por Apple.

- **Compras: selectores de PUC y concepto de retención.** Al abrirlos ya no se superpone el texto del botón con el campo de búsqueda.
- **Impuestos: importes del formulario.** Un importe como 11.577.000 ya no se parte en dos líneas.
- **Retención en la fuente: casillas que se declaran en $0.** Un aviso muestra las casillas cuya suma del mes no llega a $500 y las facturas que las componen. Es informativo: no se quita ninguna retención ni su base.
- **Corregir una factura enviada desde Impuestos.** «Revisar y corregir» guarda la corrección como pendiente, sin cambiar cifras. Compras la muestra como «Desactualizada»; allí se revisa el antes y después y se envía una versión nueva o se descarta. La versión anterior se conserva; las declaraciones, los pagos y los PDF registrados no se modifican.
- **Antes de enviar desde Compras**, Retención en la fuente explica qué falta para mostrar el borrador.
- La comparación de una corrección muestra el nombre del concepto de retención y no su código interno.
- **Sin cambios:** las facturas enviadas no se excluyen desde Impuestos ni se trasladan a otro período. Quedan pendientes de revisión.
- **Aviso sobre los datos:** esta versión agrega una tabla a la base de cada empresa para las correcciones pendientes.
- **Validación reducida:** solo pruebas dirigidas de estos cambios (núcleo, unitarias de Compras e Impuestos, pruebas de scripts y pruebas de interfaz). **Omitido:** las suites completas (núcleo, unitarias e interfaz), las demás pruebas de interfaz, el checklist manual, la prueba de actualización de Sparkle 0.2.24→0.2.25 y VoiceOver.
