# AMD Contable 0.2.10

> uso personal en este Mac; no notarizado por Apple.

- **Bancos: extractos de Coopcentral con el formato nuevo de la banca digital.** La app reconoce los extractos de 2026 (cabecera con tildes, sin dirección web) y también los de meses sin movimientos, que solo se importan si los saldos y los totales cuadran. Los extractos que no cuadran o no se reconocen se siguen rechazando, y el formato nuevo no se confunde con el de otros bancos. Limitación: el recuadro inferior de los PDF reales de ese formato no pudo leerse, así que la app no usa su contenido.
- **Bancos: movimientos equivalentes de Iris Bank.** En Iris Bank, el identificador de siete dígitos que antecede a «Gravamen movimientos financieros», «Devolución gravamen movimientos financieros», «Intereses pagados», «IVA comisión recaudo Iris pay» y «Comisión recaudo Iris pay» ya no impide reconocer los equivalentes (propagación, otros meses, historial y agrupación). Cada texto forma su propio grupo y respeta su signo; no se asigna concepto automáticamente, las transferencias y depósitos quedan fuera y no cambia ninguna clasificación existente.
