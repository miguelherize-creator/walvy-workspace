# M04 · Revisa tus deudas — estados, badges y acciones

Este documento describe cómo funciona hoy la tarjeta de cada deuda en «Revisa tus deudas» (`qa`) y qué falta para homologarla con Figma. Se actualizó el 25-10 con la revisión de Producto en BUG-124: cobertura de estados, conexiones, comparador de duplicados, semántica de BUG-73 y criterio de candidatos a duplicado.

## Vocabulario

- **Tarjeta contraída / desplegada:** la tarjeta de la deuda cerrada o abierta. Reemplaza a «Cerrado».
- **Por confirmar / Confirmada:** si el usuario reconoció la deuda. Es distinto del **Estado de pago** («Al día», «Atrasada»), que dice si la deuda está pagada a tiempo.
- **Faltan datos:** falta información. Se distingue lo **mínimo para registrar** la deuda de lo **necesario para evaluarla** (M04-RGL-012/043).
- **Duplicado probable:** dos deudas que podrían ser la misma. Es solo un candidato a revisión: la identidad la decide el usuario.

## De un vistazo

Una deuda **detectada en un documento** nace por confirmar y solo cuenta al confirmarla (M04-RGL-006). Una deuda **registrada manualmente** queda confirmada al guardarla, aunque falten datos para evaluarla (M04-RGL-005/006/012). Descartarla, o resolverla como la misma que otra, la saca de la lista y de los totales.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PorConfirmarCompleta: detectada en un documento
    [*] --> PorConfirmarFaltan: detectada en un documento
    [*] --> ConfirmadaFaltan: registrada manualmente con faltantes
    [*] --> Confirmada: registrada manualmente completa

    PorConfirmarCompleta: Por confirmar · datos completos · sin badge
    PorConfirmarFaltan: Por confirmar · faltan datos · badge amarillo
    Confirmada: Confirmada · cuenta en el resultado
    ConfirmadaFaltan: Confirmada · faltan datos · cuenta, limita solo las evaluaciones afectadas
    Fuera: Fuera de la lista y de los totales

    PorConfirmarCompleta --> Confirmada: Confirmar deuda
    PorConfirmarFaltan --> Confirmada: Completar datos → Guardar (queda completa)
    PorConfirmarFaltan --> PorConfirmarFaltan: Guardar pendiente · Guardar con datos parciales
    PorConfirmarCompleta --> PorConfirmarCompleta: Lápiz → Guardar (corrige sin confirmar)
    ConfirmadaFaltan --> Confirmada: Completar datos → Guardar
    Confirmada --> Confirmada: Lápiz → Guardar (corrige)

    PorConfirmarCompleta --> Fuera: Descartar deuda
    PorConfirmarFaltan --> Fuera: Descartar deuda
    Confirmada --> Fuera: Descartar deuda
    ConfirmadaFaltan --> Fuera: Descartar deuda
```

**Semántica de guardar (BUG-73, visto bueno de Kabeli el 25-10):**
- **Completar datos → Guardar:** confirma la deuda documental cuando los datos requeridos quedan completos.
- **Guardar información parcial:** la deuda queda pendiente y los datos se conservan.
- **Corregir (lápiz) → Guardar:** actualiza la información sin confirmar una deuda que estaba por confirmar.
- **Confirmar deuda:** sigue siendo el reconocimiento explícito.

## Duplicados

**Candidatos:** se proponen como «Duplicado probable» dos deudas con el mismo acreedor o contraparte, tipo compatible y saldos a menos de 10 % de diferencia. Cuando existen, también se consideran capital, cuota, plazo e identificadores compartidos. El 10 % solo genera candidatos a revisión; no confirma identidad (precisión de M04-RGL-008 y TR-M04-067). Nada se fusiona automáticamente.

**Resolución:** las dos deudas llevan el badge y bloquean «Ver resultado» hasta que el usuario decida en el comparador.

```mermaid
flowchart LR
    D["Duplicado probable<br/>badge morado · bloquea «Ver resultado»"] -->|Resolver duplicado| S{"Comparador (patrón M06):<br/>elegir y «Confirmar selección»"}
    S -->|Sí, es la misma deuda| A["Queda una sola obligación contabilizable;<br/>la otra se conserva trazada y no suma"]
    S -->|No, son deudas distintas| B["Siguen las dos<br/>y ambas cuentan"]
    S -.->|Cancelar| D
    A --> L["Vuelve a la lista"]
    B --> L
```

- **Comparador:** el de M06 con los datos de la deuda (acreedor, tipo, saldo, cuota, origen). Solo dos opciones; **«Descartar la nueva» sale del comparador** y descartar queda como acción propia de la tarjeta.
- **Decisión por par:** cada pareja se resuelve y se guarda por separado. Resolver A-B no cierra A-C ni oculta otras revisiones pendientes.
- **Duplicado y faltantes a la vez:** primero se resuelve el duplicado y después se completan los datos.
- **Deuda manual:** la detección incluye deudas manuales, usando «¿Con quién tienes esta deuda?» como acreedor. Hoy el alta manual del back no guarda un acreedor estructurado: hay que definir su normalización y persistencia, conservando el texto libre para deudas informales.
- **Estado actual del back (`qa`):** conviven dos criterios, `duplicate-detection.rule.ts` (10 %, acreedor y tipo) y `debt-review.rule.ts` (2 %, acreedor o nombre, sin tipo). Se unifican en una sola regla de candidatos.

## Figma

Los frames desplegados originales tienen **un botón principal y dos enlaces**:

![Frames desplegados de Figma: «Confirmar deuda» con Descartar deuda · Ver detalles, y «Completar datos» con Descartar deuda · Dejar pendiente](figma-deuda-desplegada.png)

Propuesta de diseño: [12318:44054](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12318-44054) · [12345:44931](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44931) · [12345:44932](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44932). En la propuesta, la edición se hace con el **lápiz** de la tarjeta, que reemplaza a «Corregir datos».

El video adjunto muestra la mayoría de estos casos en la app (`qa`, iPhone 16e, 21-10-2026): [Screen Recording iPhone 16e 21-10-2026 at 5.02.38 PM.mp4](Screen%20Recording%20iPhone%2016e%2021-10-2026%20at%205.02.38%20PM.mp4).

## 1 · Qué ve el usuario en cada caso

Cuatro datos deciden la tarjeta: el origen (documento o manual), si está confirmada, si le faltan datos y si tiene un duplicado sin resolver. Las combinaciones que aplican son 8:

| # | Origen | Estado | Faltan datos | Duplicado | Badge (tarjeta contraída) | Botón principal | Acciones secundarias | Figma |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Documento | Por confirmar | No | No | — | Confirmar deuda | Descartar deuda · Ver detalles · lápiz | [12318:36531](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12318-36531) |
| 2 | Documento | Por confirmar | No | Sí | Duplicado probable (morado) | Resolver duplicado | Descartar deuda · Ver detalles | [12345:44404](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44404) |
| 3 | Documento | Por confirmar | Sí | No | Faltan N datos (amarillo) | Completar datos | Descartar deuda · Guardar pendiente | [12318:35991](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12318-35991) |
| 4 | Documento | Por confirmar | Sí | Sí | Duplicado probable (morado) | Resolver duplicado | Descartar deuda · Guardar pendiente | [12345:44712](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44712) |
| 5 | Cualquiera | Confirmada | No | No | — · Estado de pago | — | Descartar deuda · Ver detalles · lápiz | [12345:44856](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44856) |
| 6 | Cualquiera | Confirmada | No | Sí | Duplicado probable (morado) | Resolver duplicado | Descartar deuda · Ver detalles | Sin frame: misma tarjeta que el caso 2 |
| 7 | Cualquiera | Confirmada | Sí | No | Faltan N datos (amarillo) · Estado de pago | Completar datos | Descartar deuda · Ver detalles | Sin frame (pendiente D1) |
| 8 | Cualquiera | Confirmada | Sí | Sí | Duplicado probable (morado) | Resolver duplicado | Descartar deuda | Sin frame: misma tarjeta que el caso 4 |

- **Origen manual:** al guardar queda confirmada, así que solo puede estar en los casos 5 a 8.
- **Casos 4 y 8:** gana el duplicado (se resuelve primero); el badge de faltantes aparece después de resolverlo.
- **Faltan N datos:** cuenta solo los datos necesarios e identificables; la tarjeta desplegada dice cuáles son y si son para registrar o para evaluar.
- **Estado de pago:** «Al día» o «Atrasada», solo en confirmadas.

## 2 · Qué hace cada acción

| Acción | ¿En Figma? | Historia · regla | Qué hace | Conexión |
| --- | --- | --- | --- | --- |
| Confirmar deuda | ✅ | Reconocer una deuda detectada para que cuente · M04-RGL-006, TR-M04-059 | La pasa a «Deudas confirmadas» con el aviso «Deuda confirmada con éxito». No activa la Ruta Despeje. | Vuelve a la lista con la tarjeta en confirmadas |
| Completar datos | ✅ | Completar lo que falta sin inventar datos · M04-RGL-012/043, TR-M04-059/060/061 | Abre el formulario marcando lo que falta. Guardar confirma una deuda detectada si queda completa; con datos parciales queda pendiente. | Sección B «Deudas detectadas, falta confirmación y completar información» → formulario → vuelve a la tarjeta |
| Guardar pendiente | ✅ | Dejar una deuda incompleta para después · TR-M04-062, BUG-71 | Guarda la decisión, distinguible de solo contraer la tarjeta; la deuda queda en el apartado de pendientes. | Se retoma desde el apartado de pendientes y desde Resultados |
| Lápiz (corregir) | ✅ propuesta | Corregir un dato leído mal, sin confirmar · TR-M04-059/061, BUG-73 | Abre el formulario completo; guarda sin confirmar una deuda por confirmar. | Tarjeta → formulario → al guardar o cancelar vuelve a la tarjeta |
| Ver detalles | ✅ | Consultar todos los datos | Solo lectura; no cambia el estado. | Modal de detalle → cerrar vuelve a la tarjeta |
| Resolver duplicado | ✅ propuesta | Decidir si dos deudas son la misma · M04-RGL-008, TR-M04-067 | Abre el comparador con las dos deudas; decide por par. | Tarjeta → comparador → al confirmar o cancelar vuelve a la lista |
| Descartar deuda | ✅ | Sacar una deuda que no corresponde · M04-RGL-007 | Pide confirmación; la deuda sale de la lista y de los totales. | Vuelve a la lista. En una confirmada, falta diferenciar «no corresponde» de «ya la pagué o se cerró» (D3) |

## 3 · Varias deudas en la lista

La pantalla se divide en dos tarjetas y la salida depende de lo que falta resolver (M04-RGL-011 · TR-M04-069).

- **«Deudas por confirmar: N»** (naranja) agrupa las sin confirmar. **«Deudas confirmadas: N»** (verde) agrupa las confirmadas. Las descartadas y las que quedaron como la misma que otra no se muestran.
- Un duplicado puede formarse entre una deuda por confirmar y una confirmada, y entre manual y documental.
- Con varios pares, cada uno se resuelve por separado.

| Situación | «Ver resultado» | «Ver resultado con datos parciales» | Aviso al pie |
| --- | --- | --- | --- |
| Todas confirmadas, sin duplicados | Habilitado | No aparece | «Tus deudas están confirmadas y listas para resultado.» |
| Hay pendientes y al menos una confirmada, sin duplicados | Deshabilitado | Habilitado | «Las deudas pendientes quedarán guardadas y no se considerarán en tu resultado hasta que las confirmes.» |
| Hay pendientes y ninguna confirmada | Deshabilitado | No aparece | El mismo aviso de pendientes |
| Hay al menos un duplicado sin resolver | Deshabilitado | Deshabilitado | «Resuelve los posibles duplicados para ver tu resultado…» |

## Estado de las decisiones

Revisión de Producto del 25-10 en BUG-124.

| # | Decisión | Estado | Qué queda |
| --- | --- | --- | --- |
| 1 | «Resolver duplicado» y «Corregir datos» en la tarjeta | Resuelta | Corregir pasa al lápiz; Resolver duplicado es el botón principal cuando hay duplicado |
| 2 | Confirmar o corregir con duplicado sin resolver | Resuelta | Primero se resuelve el duplicado |
| 3 | Duplicado y faltantes a la vez | Resuelta | Gana el duplicado; luego se completan los datos |
| 4 | Texto del badge de faltantes | Resuelta | «Faltan N datos», solo con datos necesarios e identificables |
| 5 | Deuda confirmada desplegada | Abierta | Frame del caso 7 (D1) |
| 6 | Comparador de duplicados M04 | Resuelta | Patrón M06 con datos de la deuda, sin «Descartar la nueva» |
| 7 | Varios pares de duplicados | Resuelta | Decisión por par |
| 8 | «Dejar pendiente» | Resuelta | Solución de Figma; QA verifica que se distinga de contraer |
| 9 | Aviso «Deuda confirmada con éxito» | Observación UX | Verificar perceptibilidad; no es incumplimiento |
| 10 | Mínimo para registrar vs. para evaluar | Abierta | Frame del formulario con esa distinción (D2) |
| 11 | ¿Corregir también confirma? | Resuelta | No; visto bueno de Kabeli, Walvy propaga a TR-M04-059/061 |
| 12 | Deuda informal | Resuelta | Compromiso + frecuencia con el selector de M06 (TR-M04-052) |

**Pendientes para Diseño:**
- **D1:** tarjeta confirmada con faltantes, desplegada (caso 7), con Estado de pago.
- **D2:** formulario que distinga lo mínimo para registrar de lo necesario para evaluar.
- **D3:** conectar en Figma el lápiz, la sección B y el comparador con sus retornos, y diferenciar en «Descartar deuda» de una confirmada «no corresponde» de «ya la pagué o se cerró» (M04-RGL-007).

**Trabajo de Kabeli:**
- Una sola regla de candidatos a duplicado en el back (10 % solo como candidato).
- Decisión de duplicado guardada por par.
- Comparador con datos de la deuda y sin «Descartar la nueva».
- Acreedor estructurado en el alta manual.
- Alinear la tarjeta a la propuesta de Figma (lápiz, Guardar pendiente, Tarjeta contraída, Estado de pago).
- Reejecutar TR-M04-067 y TC-M04-015 (manual-manual, manual-documento, documento-documento, varios pares, reingesta) y adjuntar la evidencia a BUG-72.

## Referencias: informe de validación M04 ↔ Jira

Hallazgos del [informe de validación Android M04 v0.12](https://docs.google.com/document/d/114jZ4QgdhyJojqklnoYaYQbvuTZYg-p0/edit). Estado en Jira al 2026-10-25.

| Hallazgo | Jira | Qué es | Estado | Relación con este documento |
| --- | --- | --- | --- | --- |
| M04-05 | [BUG-71](https://kabeli.atlassian.net/browse/BUG-71) | «Dejar pendiente» no comunica una decisión distinguible | Bloqueado | Guardar pendiente · decisión 8 |
| M04-06 | [BUG-72](https://kabeli.atlassian.net/browse/BUG-72) | «Es la misma deuda» deja dos obligaciones normales (TR-M04-067) | Bloqueado | Duplicados · decisiones 1, 2, 3, 6 y 7 |
| M04-07 | [BUG-73](https://kabeli.atlassian.net/browse/BUG-73) | Guardar confirma una deuda documental: diferencia contrato ↔ runtime | Bloqueado | Semántica de guardar · decisión 11 |
| M04-09 | [BUG-75](https://kabeli.atlassian.net/browse/BUG-75) | Deuda informal sin frame claro en Figma M04 | Bloqueado | Decisión 12 |
| M04-10 | [BUG-76](https://kabeli.atlassian.net/browse/BUG-76) | Snackbar inferior con baja saliencia | Bloqueado | Decisión 9 |
| M04-11 | [BUG-77](https://kabeli.atlassian.net/browse/BUG-77) | Señales de completitud aparecen tarde | Bloqueado | Faltantes · decisiones 4 y 10 |
