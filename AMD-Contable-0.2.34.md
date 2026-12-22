# AMD Contable 0.2.34

> uso personal en este Mac; no notarizado por Apple.

- **Estados financieros: el saldo bancario solo vale para el mes del corte.** Antes, si Bancos no tenía envío del mes del corte, «Disponible» arrastraba el último saldo enviado de un mes anterior (con corte al 30/11, el saldo de agosto). Ahora el saldo sale únicamente del envío de Bancos del último mes cerrado al corte; si ese mes no tiene envío, no aparece ningún saldo. Cuando la empresa ya enviaba Bancos en meses anteriores y falta el del mes del corte, Bancos queda como faltante de ese mes: lo cubres enviando el mes o con la omisión justificada ya existente. Las cuentas cerradas antes de ese mes no lo exigen. Un mes con «Extracto no recibido» se comporta como antes.
- **Validación reducida:** solo pruebas dirigidas de este cambio (lectura de Bancos en Estados financieros, extracto no recibido y conciliación cripto), una prueba de interfaz de Estados financieros y revisión del propietario con datos reales. **Omitido:** las suites completas (núcleo, unitarias e interfaz), el checklist manual, la prueba de actualización de Sparkle 0.2.33→0.2.34 y VoiceOver.
