# AMD Contable 0.2.67

> uso personal en este Mac; no notarizado por Apple.

- **Catálogos › Cuentas de impuestos: la búsqueda explica qué falta.** Al asignar una cuenta en un grupo sin auxiliares (por ejemplo, IVA por pagar, 2408, o Sanción por pagar, 2495), la lista muestra el grupo, dice que aún no tiene cuentas auxiliares y ofrece crear una. Antes decía «No hay cuentas de nivel 4 o superior que empiecen por 2», aunque el PUC sí las tiene en otros grupos.
- **Aviso inmediato si el código no corresponde.** Si escribes un código de otro grupo, dice por cuál debe empezar la cuenta: «Para Sanción por pagar (pasivo), la cuenta debe empezar por 2495.».
- **«Nueva cuenta» desde Cuentas de impuestos** indica para qué uso es la cuenta, avisa desde el primer dígito que no corresponde, muestra las cuentas que ya existen en el grupo (también las archivadas) y propone el siguiente código libre con un botón que solo llena el campo. En los usos de capital no se propone código. Desde las demás pantallas, la hoja no cambia.
- Las reglas para asignar cuentas no cambian y ninguna cuenta se crea sola.
- **Validación reducida:** núcleo `CuentasImpuestosBusquedaTests`, `PUCJerarquiaTests` y `ComprasImpuestosEtapa01Tests`; unitarias `CatalogosRediseno15Tests`, `CatalogosModelosTests` y `SinPuntosSuspensivosEnControlesTests`; cuatro pruebas de interfaz (una de humo, una de la búsqueda en Cuentas de impuestos y dos de «Nueva cuenta» desde Compras). **Omitido:** las suites completas (núcleo, unitarias e interfaz), una prueba de interfaz de los elementos nuevos (grupo sin auxiliares, cuentas existentes y código propuesto), la revisión a mano en pantalla, el checklist manual, la prueba de actualización de Sparkle 0.2.66→0.2.67 y VoiceOver.
