# AMD Contable 0.2.15

> uso personal en este Mac; no notarizado por Apple.

- **Inicio rediseñado.** Arriba, una tarjeta con «Información completa hasta <mes>» y la ficha (validada o con pendientes). Debajo, «Lo que falta», con lo que hay que subir o resolver, del más antiguo al más reciente y con el botón de cada cosa. Y la tabla «Hasta dónde va cada módulo» con los meses de Bancos (por cuenta), Compras, Ventas, Nómina, Impuestos (IVA y retención), Cripto y Estados financieros. Cada botón y cada fila abren el módulo en el mes que toca; ninguno cambia datos por sí solo.
- **Inicio solo lee.** Reutiliza lo que ya calculan los módulos, se recalcula cuando un módulo avisa de un cambio y muestra «Calculando el estado de la empresa» la primera vez. En una prueba con una empresa sintética pequeña, la primera carga tardó unos 185 ms y abrirlo con el resumen ya calculado, unos 4 ms; no se midió una empresa grande con todos los módulos.
- **Impuestos no afirma plazos.** La app no tiene calendario tributario, así que no dice que una declaración esté atrasada. Muestra las declaraciones importadas y marca «Sin comprobar» (con «?») los meses terminados con facturas y sin declaración importada. Una empresa sin facturas ni declaraciones también queda «Sin comprobar» en Impuestos, y mientras haya algo sin comprobar Inicio no dice «Nada pendiente» ni «Todo al día».
- **Si un módulo no se puede leer**, Inicio lo dice («No se pudo comprobar …») en lugar de darlo por al día.
- **Bancos en Inicio puede diferir hasta que abras Bancos.** Inicio no escribe nada: no clasifica por historial como hace Bancos al abrirse, así que puede mostrar más movimientos por resolver que los que Bancos mostrará.
- **Lo que Inicio no pide:** «Enviar a Estados financieros», proveedores y el aviso de cuenta PUC de saldo siguen en sus módulos; Cripto nunca marca meses faltantes.
- **«Sin planilla» desde Inicio** solo se abre donde Nómina lo permite (mes sin planilla importada ni marca vigente); si no, lleva a Nómina en ese mes.
- **Validación reducida:** no se realizaron la suite completa de interfaz ni el checklist manual.
