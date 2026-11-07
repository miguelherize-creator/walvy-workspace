# M04 · Revisa tus deudas: estado consolidado de la app

Numeración del cliente: M04 = Ruta Despeje.

Este documento describe cómo funciona «Revisa tus deudas» con los cambios de BUG-124. Reemplaza a la versión del 21-10 (actualizada el 25-10) y responde a los entregables 1 y 2 de la revisión de Producto: las variantes que aplican y sus acciones, y las conexiones de edición, completitud y duplicados.

**Qué código describe.** El comportamiento es el de `qa` al 30-10, con estos cuatro PR ya mezclados:

| PR                                                                   | Qué trae                                                                                                               | Estado al 30-10 |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | --------------- |
| [back-walvy#436](https://github.com/KabeliDev/back-walvy/pull/436)   | «Guardar pendiente» se guarda en el back                                                                               | Mergeado        |
| [front-walvy#380](https://github.com/KabeliDev/front-walvy/pull/380) | Avisos del sheet, detalle sin equis, «Falta 1 dato», retorno al detalle, «Estado de pago», comparador con dos opciones | Mergeado        |
| [back-walvy#445](https://github.com/KabeliDev/back-walvy/pull/445)   | Una sola regla de duplicados                                                                                           | Mergeado        |
| [front-walvy#381](https://github.com/KabeliDev/front-walvy/pull/381) | Los pares de duplicado vienen del back                                                                                 | Mergeado        |

## Vocabulario

- **Tarjeta contraída / desplegada:** la tarjeta de la deuda, cerrada o abierta. Reemplaza a «Cerrado».
- **Por confirmar / Confirmada:** si el usuario reconoció la deuda.
- **Estado de pago:** «Al día», «Atrasado» o «Sin información». Dice si la deuda está pagada a tiempo, y es independiente de la confirmación.
- **Pendiente:** una deuda por confirmar que el usuario dejó para después con «Guardar pendiente».
- **Faltan datos:** falta información para **evaluar** la deuda (materialidad por tipo, M04-RGL-012/043).
- **Duplicado probable:** dos deudas que podrían ser la misma. Es solo un candidato a revisión: la identidad la decide el usuario.

## De un vistazo

- **Detectada en un documento:** nace por confirmar y solo cuenta al confirmarla (M04-RGL-006).
- **Registrada manualmente:** con nombre, tipo y saldo queda confirmada al guardarla, aunque falten datos para evaluarla (M04-RGL-005/006/012). Con menos que eso queda como borrador por confirmar, y se confirma sola cuando se completa ese mínimo.
- **Fuera de la lista y de los totales:** la deuda descartada, y la que se resolvió como la misma que otra.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PorConfirmar: detectada en un documento
    [*] --> Borrador: manual sin nombre, tipo o saldo
    [*] --> Confirmada: manual con nombre, tipo y saldo

    PorConfirmar: Por confirmar · con o sin faltantes
    Borrador: Por confirmar · borrador manual
    Pendiente: Pendiente · sigue por confirmar
    Confirmada: Confirmada · cuenta en el resultado (con o sin faltantes)
    Fuera: Fuera de la lista y de los totales

    PorConfirmar --> Confirmada: Confirmar deuda
    PorConfirmar --> Confirmada: Completar datos → Guardar (queda completa)
    PorConfirmar --> PorConfirmar: Completar parcial · Lápiz → Guardar
    PorConfirmar --> Pendiente: Guardar pendiente
    Pendiente --> Confirmada: Confirmar deuda · Completar datos (queda completa)
    Borrador --> Confirmada: Completar nombre, tipo y saldo
    Confirmada --> Confirmada: Completar datos · Lápiz → Guardar

    PorConfirmar --> Fuera: Descartar deuda
    Pendiente --> Fuera: Descartar deuda
    Confirmada --> Fuera: Descartar deuda
```

### Semántica de guardar (BUG-73)

Ana María Soto dio el visto bueno de Kabeli el 29-10. Probada en la app el 29-10: los seis casos pasan.

| # | Caso | Resultado |
| --- | --- | --- |
| 1 | Completar todos los datos de una detectada | Se confirma: «Deuda confirmada con éxito.» |
| 2 | Completar solo una parte | Sigue por confirmar, con «Falta 1 dato» |
| 3 | Corregir con el lápiz una por confirmar | Se guarda el cambio y sigue por confirmar |
| 4 | Corregir con el lápiz una confirmada | Se guarda el cambio y sigue confirmada |
| 5 | Completar una ya confirmada | Sigue confirmada: «Datos actualizados.» |
| 6 | «Confirmar deuda» en una completa | Se confirma |

## 1 · La tarjeta en cada caso

Tres datos deciden la tarjeta: si está confirmada, si le faltan datos y si tiene un duplicado sin resolver.

**Badges (tarjeta contraída y desplegada, debajo de «Detección»):** «Duplicado probable» (morado) y «Falta 1 dato» o «Faltan N datos» (amarillo). Si aplican los dos, **se muestran los dos**. El chip cuenta y no nombra el dato: cuál falta se ve en el detalle.

**Botón principal, uno solo, en este orden de prioridad:**

1. «Resolver duplicado», si hay duplicado sin resolver. Mientras tanto la deuda no se puede confirmar, ni desde la fila ni desde el detalle (TR-M04-067).
2. «Completar datos», si faltan datos, esté o no confirmada.
3. «Confirmar deuda», si está por confirmar y completa.
4. Ninguno, si está confirmada y completa.

**Enlaces de la tarjeta desplegada, siempre los mismos:** «Descartar deuda» · «Ver detalles».

**Datos de la tarjeta desplegada:** saldo actual, pago mínimo si existe, y «Estado de pago» si no le faltan datos (sin la fecha de vencimiento el estado no se conoce).

| # | Estado | Faltan datos | Duplicado | Badges | Botón principal | Figma |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Por confirmar | No | No | — | Confirmar deuda | [12318:36531](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12318-36531) |
| 2 | Por confirmar | No | Sí | Duplicado probable | Resolver duplicado | [12345:44404](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44404) |
| 3 | Por confirmar | Sí | No | Faltan N datos | Completar datos | [12318:35991](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12318-35991) |
| 4 | Por confirmar | Sí | Sí | Duplicado probable · Faltan N datos | Resolver duplicado | [12345:44712](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44712) |
| 5 | Confirmada | No | No | — | — | [12345:44856](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44856) |
| 6 | Confirmada | No | Sí | Duplicado probable | Resolver duplicado | Sin frame: igual al caso 2 |
| 7 | Confirmada | Sí | No | Faltan N datos | Completar datos | Sin frame (D1) |
| 8 | Confirmada | Sí | Sí | Duplicado probable · Faltan N datos | Resolver duplicado | Sin frame: igual al caso 4 |

Una deuda **pendiente** se ve como los casos 1 a 4, pero en el grupo «Deudas pendientes».

## 2 · El detalle («Ver detalles»)

- **Cabecera:** nombre, tipo, detección, los mismos badges y el **lápiz**. **No lleva equis**: se cierra tocando fuera o con atrás, y el fondo se anuncia como «Cerrar detalle» al lector de pantalla.
- **Datos:** los ocho del frame. Los que faltan llevan la etiqueta en **ámbar**.
- **Acciones:** el mismo botón principal de la tarjeta (con «Confirmar deuda» como «Confirmar»), más «Descartar deuda» y, solo si está por confirmar y no es pendiente, «Guardar pendiente».

## 3 · Qué hace cada acción

| Acción | Dónde | Historia · regla | Qué hace | A dónde vuelve |
| --- | --- | --- | --- | --- |
| Confirmar deuda | Tarjeta y detalle | M04-RGL-006, TR-M04-059 | Pasa la deuda a confirmadas y muestra «Deuda confirmada con éxito.» No activa la Ruta Despeje | A la lista |
| Completar datos | Tarjeta y detalle | M04-RGL-012/043, TR-M04-059/060/061 | Abre el sheet con los campos que faltan. Si quedan completos, confirma una por confirmar; si no, la deja por confirmar con sus datos | A la lista |
| Lápiz (corregir) | Detalle | TR-M04-059/061, BUG-73 | Abre el sheet con todos los campos. Guarda sin cambiar la confirmación y muestra «Datos actualizados.» | **Al detalle**, al guardar, cancelar o arrastrar (acordado con Diseño) |
| Guardar pendiente | Detalle | TR-M04-062, BUG-71 | Guarda en el back que el usuario dejó la deuda para después; pasa al grupo «Deudas pendientes». Sigue sin confirmar | A la lista |
| Ver detalles | Tarjeta | — | Solo lectura; no cambia el estado | — |
| Resolver duplicado | Tarjeta y detalle | M04-RGL-008, TR-M04-067 | Abre el comparador con las dos deudas | A la lista |
| Descartar deuda | Tarjeta y detalle | M04-RGL-007 | Pide confirmación; la deuda sale de la lista y de los totales | A la lista |

### Aviso al pie del sheet

Propuesta de Kabeli, **pendiente de visto bueno de Producto** en BUG-124.

| Se abre desde | Aviso |
| --- | --- |
| Carga (alta manual) | «Podrás revisar, corregir o completar esta deuda en el siguiente paso.» |
| Completar datos, deuda por confirmar | «Completa los datos marcados en amarillo. Al guardarlos todos, la deuda queda confirmada.» |
| Completar datos, deuda confirmada | «Completa los datos marcados en amarillo.» |
| Lápiz | «Tus cambios se guardan sin cambiar si la deuda está confirmada.» |

## 4 · Duplicados

**Regla común (back-walvy#445).** El motor y la pantalla usan la misma regla, `duplicate-detection.rule.ts`. Se propone «Duplicado probable» cuando dos deudas cumplen todo esto:

- **Mismo acreedor**, presente en las dos.
- **Mismo tipo.**
- **Saldos a menos del 10 %.** En tarjetas de crédito con clave de identidad en las dos, decide la clave y no el saldo (BUG-129).

No participan las descartadas ni las que ya tienen su duplicado resuelto. La regla todavía no usa capital inicial, cuota ni plazo, que el punto 4 menciona como atributos combinables. El 10 % solo propone candidatos a revisión: no confirma identidad y nada se fusiona solo (puntos 4 y 7.5 de la revisión de Producto). La lista trae `duplicateCandidateIds` y la pantalla no tiene una copia de la regla. Después de completar o corregir una deuda, la lista se relee, porque cambiar un saldo puede crear o romper un par.

```mermaid
flowchart LR
    D["Duplicado probable<br/>badge morado · bloquea «Ver resultado»"] -->|Resolver duplicado| S{"Comparador (patrón M06):<br/>elegir y «Confirmar selección»"}
    S -->|Sí, es la misma deuda| A["Queda una sola obligación contabilizable;<br/>la otra se conserva trazada y no suma"]
    S -->|No, son deudas distintas| B["Siguen las dos<br/>y ambas cuentan"]
    S -.->|Cancelar| D
    A --> L["Vuelve a la lista"]
    B --> L
```

**Comparador hoy:**

- Sigue el patrón del sheet de M06 «Revisar posible pago duplicado»: dos columnas («Deuda nueva» y «Tu deuda registrada») y un radio por opción.
- Cada columna muestra saldo, nombre, acreedor, tipo y origen.
- Ofrece **dos** opciones: «Sí, es la misma deuda» y «No, son deudas distintas». «Descartar la nueva» salió (#380): descartar es una acción de la tarjeta y del detalle.

**Duplicado y faltantes a la vez:** se muestran los dos badges; primero se resuelve el duplicado y después se completan los datos.

## 5 · Varias deudas en la lista

La pantalla agrupa las deudas en tres tarjetas, en este orden:

- **«Deudas por confirmar: N»** (naranja).
- **«Deudas confirmadas: N»** (verde).
- **«Deudas pendientes: N»** (amarillo): las que el usuario dejó con «Guardar pendiente». Siguen contando como por confirmar.

No se muestran las descartadas ni las que quedaron como la misma que otra. La pendiente se conserva al salir y volver, porque se guarda en el back.

| Situación | «Ver resultado» | «Ver resultado con datos parciales» | Aviso al pie |
| --- | --- | --- | --- |
| Todas confirmadas, sin duplicados | Habilitado | No aparece | «Tus deudas están confirmadas y listas para resultado.» |
| Hay por confirmar o pendientes y al menos una confirmada, sin duplicados | Deshabilitado | Habilitado | «Las deudas pendientes quedarán guardadas y no se considerarán en tu resultado hasta que las confirmes.» |
| Hay por confirmar o pendientes y ninguna confirmada | Deshabilitado | No aparece | El mismo aviso de pendientes |
| Hay al menos un duplicado sin resolver | Deshabilitado | Deshabilitado | «Resuelve los posibles duplicados para ver tu resultado…» |

## Estado de las decisiones (revisión de Producto del 25-10)

| # | Decisión | Estado al 30-10 |
| --- | --- | --- |
| 1 | «Resolver duplicado» y «Corregir datos» en la tarjeta | **Hecho.** Corregir pasó al lápiz; «Resolver duplicado» es el botón principal |
| 2 | Confirmar con duplicado sin resolver | **Hecho.** No se puede: primero se resuelve el duplicado |
| 3 | Duplicado y faltantes a la vez | **Hecho.** Los dos badges, y el botón resuelve el duplicado |
| 4 | Texto del badge de faltantes | **Hecho.** «Falta 1 dato» / «Faltan N datos», solo con datos para evaluar |
| 5 | Deuda confirmada desplegada | App hecha (caso 7). **Falta el frame (D1)** |
| 6 | Comparador M04 | **Hecho.** Patrón M06 con los atributos de la deuda (saldo, nombre, acreedor, tipo, origen) y dos opciones, sin «Descartar la nueva» (#380) |
| 7 | Varios pares de duplicados | Regla común lista (#445). **Falta:** guardar la decisión por par; hoy se guarda por deuda |
| 8 | «Guardar pendiente» | **Hecho y probado:** se guarda en el back, arma el grupo y sigue ahí al volver |
| 9 | Aviso «Deuda confirmada con éxito» (BUG-76) | Observación UX. Evidencia: tapa el borde de «Ver resultado con datos parciales» |
| 10 | Mínimo para registrar vs. para evaluar | **Abierta (D2)** |
| 11 | ¿Corregir también confirma? (BUG-73) | **Resuelta y probada.** No confirma. Visto bueno de Kabeli el 29-10 |
| 12 | Deuda informal (BUG-75) | Compromiso y frecuencia funcionan desde el 17-09 (TR-M04-052). **Falta** usar el selector visual de M06 |

**Pendientes para Diseño (Iván):**

- **D1:** tarjeta confirmada con faltantes, desplegada (caso 7).
- **D2:** formulario que distinga lo mínimo para registrar de lo necesario para evaluar.
- **D3:** reflejar en Figma lo que ya está en la app:
  - «Estado de pago:» en lugar de «Estado:».
  - El grupo «Deudas pendientes».
  - El detalle sin equis.
  - El retorno del lápiz al detalle.
  - Los avisos del sheet, cuando se aprueben.
- **D4:** en «Descartar deuda» de una confirmada, diferenciar «no corresponde» de «ya la pagué o se cerró» (M04-RGL-007).

**Pendientes de Producto:**

- Visto bueno de los avisos del sheet.
- Acreedor en el alta manual: texto libre o normalizado, y qué pasa con las deudas informales. Sin esto, las deudas manuales no se detectan como duplicado.

**Trabajo de Kabeli:**

- Opcional: sumar capital inicial, cuota o plazo al criterio de candidatos (punto 4).
- Decisión de duplicado guardada por par (requiere migración).
- BUG-75: selector de frecuencia de M06 en la deuda informal.
- Reejecutar TR-M04-067 y TC-M04-015 cuando estén la regla común y el acreedor manual (manual-manual, manual-documento, documento-documento, varios pares, reingesta), y adjuntar la evidencia a BUG-72.

## Referencias: informe de validación M04 ↔ Jira

Hallazgos del [informe de validación Android M04 v0.12](https://docs.google.com/document/d/114jZ4QgdhyJojqklnoYaYQbvuTZYg-p0/edit).

| Hallazgo | Jira | Qué es | Relación con este documento |
| --- | --- | --- | --- |
| M04-05 | [BUG-71](https://kabeli.atlassian.net/browse/BUG-71) | «Dejar pendiente» no comunica una decisión distinguible | Decisión 8 · hecho |
| M04-06 | [BUG-72](https://kabeli.atlassian.net/browse/BUG-72) | «Es la misma deuda» deja dos obligaciones normales (TR-M04-067) | Duplicados · decisiones 1, 2, 3, 6 y 7 |
| M04-07 | [BUG-73](https://kabeli.atlassian.net/browse/BUG-73) | Guardar confirma una deuda documental: diferencia contrato ↔ runtime | Semántica de guardar · decisión 11 · resuelta y probada |
| M04-09 | [BUG-75](https://kabeli.atlassian.net/browse/BUG-75) | Deuda informal sin frame claro en Figma M04 | Decisión 12 |
| M04-10 | [BUG-76](https://kabeli.atlassian.net/browse/BUG-76) | Snackbar inferior con baja saliencia | Decisión 9 |
| M04-11 | [BUG-77](https://kabeli.atlassian.net/browse/BUG-77) | Señales de completitud aparecen tarde | Decisiones 4 y 10 |
