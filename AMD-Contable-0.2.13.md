# AMD Contable 0.2.13

> uso personal en este Mac; no notarizado por Apple.

- **Bancos: autoclasificación de conceptos bancarios.** GMF, intereses, comisiones, cuotas de manejo, IVA y retenciones se clasifican solos cuando el historial de la misma empresa y cuenta es suficiente y coherente: al menos dos meses anteriores con la misma descripción y el mismo signo, todos con el mismo concepto y su cuenta PUC. Ahora también alcanza a los extractos que ya estaban importados antes de clasificar los meses anteriores, al abrir Bancos o un extracto. El origen se muestra como «Historial».
- **Antes de abrir Bancos por primera vez:** los movimientos que dejaste «Sin clasificar» (o cuya clasificación deshiciste) antes de esta mejora podrían clasificarse automáticamente la primera vez, porque no tienen la marca que conserva esa decisión. Revisa los que quieras mantener pendientes y vuelve a dejarlos «Sin clasificar»: desde entonces se respeta, también al cerrar y volver a abrir.
- **Cuándo queda pendiente:** si hay una clasificación distinta para esa descripción en cualquier mes de la cuenta, si una regla da otro concepto o dos reglas se cruzan, si falta evidencia o cuenta PUC. No cambia lo ya clasificado ni los meses enviados (aunque el envío esté desactualizado). La compra y la venta de cripto ya no se clasifican por historial.
- **Cómo cambiarlo o deshacerlo:** elige otro concepto o «Sin clasificar» en el menú del movimiento.
- **Iris Bank:** «IVA», «Comisión por transferencia a otros bancos», «Comisiones Payouts», «IVA comisiones Payouts» y «Retención en la fuente» ya no se separan porque cambie el número inicial.
- **Otros cambios:** el historial de un egreso ya no clasifica un ingreso con el mismo texto, ni al contrario. Al clasificar un movimiento, la copia automática a los iguales no toca los que dejaste «Sin clasificar»; «Clasificar los N» sí los incluye.
- **Límites:** «No aplica» sigue funcionando por historial al importar, pero no se completa sobre lo que ya estaba importado.
- **Validación reducida:** no se realizaron la suite completa de interfaz ni el checklist manual.
