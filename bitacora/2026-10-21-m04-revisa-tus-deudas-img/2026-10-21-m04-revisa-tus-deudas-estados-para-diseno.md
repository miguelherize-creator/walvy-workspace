# M04 · Revisa tus deudas — estados, badges y acciones

Una deuda en «Revisa tus deudas» tiene 8 combinaciones posibles (por confirmar o confirmada × faltan datos × duplicado pendiente) y Figma hoy dibuja 2 desplegadas. Además, **Figma siempre muestra 3 acciones** (un botón principal y dos enlaces), mientras que la app llega a mostrar hasta 5. Este documento muestra cómo funciona la app hoy en `qa` para pedirle a Diseño los frames y decisiones que faltan.

## De un vistazo

Una deuda detectada en un documento nace por confirmar y solo cuenta al confirmarla. Descartarla, o resolverla como duplicado, la saca de la lista y de los totales.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PorConfirmarCompleta: detectada en un documento
    [*] --> PorConfirmarFaltan: detectada en un documento

    PorConfirmarCompleta: Por confirmar · datos completos · sin badge
    PorConfirmarFaltan: Por confirmar · faltan datos · badge amarillo
    Confirmada: Confirmada · cuenta en el resultado
    Fuera: Fuera de la lista y de los totales

    PorConfirmarCompleta --> Confirmada: Confirmar deuda
    PorConfirmarFaltan --> Confirmada: Completar datos → Guardar (queda completa)
    PorConfirmarFaltan --> PorConfirmarFaltan: Dejar pendiente · Guardar con datos parciales
    Confirmada --> Confirmada: Completar o corregir datos

    PorConfirmarCompleta --> Fuera: Descartar deuda
    PorConfirmarFaltan --> Fuera: Descartar deuda
    Confirmada --> Fuera: Descartar deuda
```

Si dos deudas parecen la misma (mismo acreedor, mismo tipo, saldo a menos de 10%), las dos llevan «Duplicado probable» y bloquean «Ver resultado» hasta que se resuelva:

```mermaid
flowchart LR
    D["Duplicado probable<br/>badge morado · bloquea «Ver resultado»"] -->|Resolver duplicado| S{{"Sheet: elegir y «Confirmar selección»"}}
    S -->|Sí, es la misma deuda| A["Queda una sola;<br/>la otra sale y no suma"]
    S -->|No, son deudas distintas| B["Siguen las dos<br/>y ambas cuentan"]
    S -->|Descartar la nueva| C["La detección no corresponde;<br/>la nueva sale"]
    S -.->|Cancelar| D
```

## Figma: siempre 3 acciones

Los dos frames desplegados de Figma (por confirmar con datos completos, y por confirmar con «Faltan datos») tienen la misma estructura: **un botón principal y dos enlaces**.

![Frames desplegados de Figma: «Confirmar deuda» con Descartar deuda · Ver detalles, y «Completar datos» con Descartar deuda · Dejar pendiente](figma-deuda-desplegada.png)

Propuesta diseño https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12318-44054&t=X6WGdrsVwsg1Jebk-1 

La app tiene 7 acciones posibles en la tarjeta; Figma dibuja 5. **«Resolver duplicado» y «Corregir datos» no existen en Figma** (marcadas con ❌ abajo), y la deuda confirmada desplegada no tiene frame. Con esas dos acciones la tarjeta llega a 5 (caso 2), que en pantallas chicas no caben: es el punto 1 de lo que pedimos a Diseño.

El video adjunto muestra la mayoría de estos casos en la app (`qa`, iPhone 16e, 21-10-2026): [Screen Recording iPhone 16e 21-10-2026 at 5.02.38 PM.mp4](Screen%20Recording%20iPhone%2016e%2021-10-2026%20at%205.02.38%20PM.mp4).

## 1 · Qué ve el usuario en cada caso

Tres datos deciden la tarjeta: si la deuda está confirmada, si le faltan datos y si tiene un duplicado sin resolver.

| #   | Estado        | Faltan datos | Duplicado | Badge en la fila                         | Botón principal    | Enlaces                                                    | En Figma                                                                                                                                                                                                                                                         |
| --- | ------------- | ------------ | --------- | ---------------------------------------- | ------------------ | ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Por confirmar | No           | No        | —                                        | Confirmar deuda    | Descartar deuda · ❌ ver detalles -> edicion                | [https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12318-36531&t=X6WGdrsVwsg1Jebk-1](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12318-36531&t=X6WGdrsVwsg1Jebk-1) |
| 2   | Por confirmar | No           | Sí        | Duplicado probable (morado)              | Resolver duplicado | Descartar deuda Ver detalles                               | [https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44404&t=X6WGdrsVwsg1Jebk-1](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44404&t=X6WGdrsVwsg1Jebk-1) |
| 3   | Por confirmar | Sí           | No        | Faltan N datos / Falta ‹dato› (amarillo) | Completar datos    | Descartar deuda ver detalles -> edicion                   | [https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12318-35991&t=X6WGdrsVwsg1Jebk-1](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12318-35991&t=X6WGdrsVwsg1Jebk-1) |
| 4   | Por confirmar | Sí           | Sí        | Duplicado probable (morado)              | Completar datos    | ❌ Resolver duplicado · Descartar deuda · Guardar pendiente | [https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44712&t=X6WGdrsVwsg1Jebk-1](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44712&t=X6WGdrsVwsg1Jebk-1) |
| 5   | Confirmada    | No           | No        | —                                        | —                  | Descartar deuda Corregir datos · Ver detalles             | [https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44856&t=X6WGdrsVwsg1Jebk-1](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12345-44856&t=X6WGdrsVwsg1Jebk-1) |
|     |               |              |           |                                          |                    |                                                            |                                                                                                                                                                                                                                                                  |

## 2 · Qué hace cada acción

Cada fila es una historia de usuario: para qué la usa el usuario, qué hace la app hoy (criterio de aceptación) y qué falta definir, que remite a la tabla final.

| Acción | ¿En Figma? | Historia · regla | Qué hace hoy | Por definir |
| --- | --- | --- | --- | --- |
| Confirmar deuda | ✅ | Confirmar una deuda que Walvy encontró, para que cuente en el resultado · M04-RGL-003, TR-M04-059 | Una deuda detectada nace «por confirmar» y no cuenta hasta confirmarla. Con datos completos, la pasa a «Deudas confirmadas» con el aviso «Deuda confirmada con éxito». No activa la Ruta Despeje. | — |
| Completar datos | ✅ (solo por confirmar) | Completar lo que falta sin inventar datos, para poder evaluarla · M04-RGL-012/014, TR-M04-059 | El badge dice qué falta. «Guardar» confirma una deuda detectada si queda completa; con datos parciales queda pendiente y se conservan. En una confirmada solo la completa («Datos actualizados.»). | Puntos 4, 5 y 10 |
| Dejar pendiente | ✅ | Dejar para después una deuda incompleta, para seguir con las demás · TR-M04-062 | Cierra la tarjeta con un aviso; la deuda sigue sin confirmar. | Punto 8 |
| Descartar deuda | ✅ | Descartar una deuda que no le corresponde · M04-RGL-007 | Pide confirmación; la deuda sale de la lista y de todos los totales. | — |
| ❌ Resolver duplicado | No | Decidir si dos deudas parecidas son la misma, para que no se cuenten dos veces · M04-RGL-008, TR-M04-067, patrón M06 CT-M06-05 | Abre el sheet con las dos deudas lado a lado: misma, distintas o descartar la nueva. Elegir no guarda hasta «Confirmar selección»; «Cancelar» no decide. «Es la misma» deja una sola deuda. | Puntos 1, 2, 3 y 6 |
| ❌ Corregir datos | No | Corregir un dato que Walvy leyó mal, sin confirmar la deuda | Abre el formulario completo; guarda sin confirmar. Solo aparece cuando no falta nada. | Puntos 1 y 11 |
| Ver detalles | ✅ (solo por confirmar) | Ver todos los datos sin cambiar el estado | Abre el modal de detalle; abrir o cerrar la tarjeta no confirma nada. | Punto 5 |

## 3 · Varias deudas: el lote

Con varias deudas, la pantalla se divide en dos tarjetas y la salida depende de lo que falta resolver en el lote (M04-RGL-011 · TR-M04-069).

- **«Deudas por confirmar: N»** (naranja) agrupa las sin confirmar, completas o no. **«Deudas confirmadas: N»** (verde) agrupa las confirmadas. Las descartadas y las que sobraron al resolver un duplicado no se muestran.
- Un duplicado puede formarse entre una deuda por confirmar y una confirmada: las dos llevan el badge.

| Situación del lote | «Ver resultado» | «Ver resultado con datos parciales» | Aviso al pie |
| --- | --- | --- | --- |
| Todas confirmadas, sin duplicados | Habilitado | No aparece | «Tus deudas están confirmadas y listas para resultado.» |
| Hay pendientes y al menos una confirmada, sin duplicados | Deshabilitado | Habilitado | «Las deudas pendientes quedarán guardadas y no se considerarán en tu resultado hasta que las confirmes.» |
| Hay pendientes y ninguna confirmada | Deshabilitado | No aparece | El mismo aviso de pendientes |
| Hay al menos un duplicado sin resolver | Deshabilitado | Deshabilitado | «Resuelve los posibles duplicados para ver tu resultado…» |

- **Por definir:** punto 7.

## Referencias: informe de validación M04 ↔ Jira

Estos son los hallazgos del [informe de validación Android M04 v0.12](https://docs.google.com/document/d/114jZ4QgdhyJojqklnoYaYQbvuTZYg-p0/edit) que dependen de las respuestas de abajo. Estado en Jira al 2026-10-21.

| Hallazgo | Jira | Qué es | Estado | Relación con este documento |
| --- | --- | --- | --- | --- |
| M04-05 | [BUG-71](https://kabeli.atlassian.net/browse/BUG-71) | «Dejar pendiente» no comunica una decisión distinguible | Bloqueado | «Dejar pendiente» · caso 3 · punto 8 |
| M04-06 | [BUG-72](https://kabeli.atlassian.net/browse/BUG-72) | «Es la misma deuda» deja dos obligaciones normales (TR-M04-067) | Bloqueado | «Resolver duplicado» · casos 2, 4, 6 y 8 · puntos 1, 2, 3, 6 y 7 |
| M04-10 | [BUG-76](https://kabeli.atlassian.net/browse/BUG-76) | Snackbar inferior con baja saliencia | En corrección | aviso «Deuda confirmada con éxito» / «Datos actualizados.» · punto 9 |
| M04-11 | [BUG-77](https://kabeli.atlassian.net/browse/BUG-77) | Señales de completitud aparecen tarde | En corrección | «Completar datos» y badge de faltantes · puntos 4 y 10 |
| M04-07 | [BUG-73](https://kabeli.atlassian.net/browse/BUG-73) | Guardar confirma una deuda documental: diferencia contrato ↔ runtime | En corrección | «Completar datos» y «Corregir datos» · punto 11 |
| M04-09 | [BUG-75](https://kabeli.atlassian.net/browse/BUG-75) | Deuda informal: compromiso + frecuencia sin frame claro en Figma M04 | En corrección | Formulario de deuda informal · punto 12 |

## Respuesta que esperamos de PMO y Diseño

Para cerrar los tickets necesitamos una respuesta concreta por punto: un frame de Figma (con su nodo) o una decisión escrita. **Diseño responde todos los puntos y PMO los aprueba.** Cada respuesta queda como comentario en el ticket que desbloquea, y Kabeli la implementa desde ahí.

| # | Pregunta | Responde · aprueba | Respuesta esperada | Desbloquea | Qué hace Kabeli con la respuesta |
| --- | --- | --- | --- | --- | --- |
| 1 | ¿Cómo entran «Resolver duplicado» y «Corregir datos» en el molde de 3 acciones? | Diseño · aprueba PMO | Frame de la tarjeta desplegada con la ubicación de cada una (o la indicación de quitar «Corregir datos») | BUG-72 | Reordena los botones y enlaces de la tarjeta según el frame |
| 2 | ¿Se puede confirmar o corregir una deuda con un duplicado sin resolver? | Diseño · aprueba PMO | Regla sí/no | BUG-72 | Si es no: deshabilita u oculta «Confirmar deuda» y «Corregir datos» hasta resolver |
| 3 | Duplicado y faltantes a la vez: ¿dos badges o cuál gana? | Diseño · aprueba PMO | Frame de la fila cerrada (casos 4 y 8) | BUG-72 · BUG-77 | Ajusta el badge de la fila |
| 4 | Texto del badge de faltantes: «Faltan datos» o «Faltan N datos» / «Falta ‹dato›» | Diseño · aprueba PMO | Texto final | BUG-77 | Cambia el texto del badge |
| 5 | ¿Cómo se ve la deuda confirmada desplegada, completa y con faltantes? | Diseño · aprueba PMO | Frames de los casos 5 a 8 | — | Alinea la tarjeta confirmada al frame |
| 6 | Sheet de duplicados para deudas | Diseño · aprueba PMO | Frame canónico M04 (hoy se usa el de pagos de M06, `8859:34869`, más «Descartar») | BUG-72 | Ajusta el sheet al frame M04 |
| 7 | Lote largo con varios pares duplicados | Diseño · aprueba PMO | Frame de la lista y del aviso (¿cuántos pares faltan?) | BUG-72 | Ajusta la lista y el aviso al pie |
| 8 | «Dejar pendiente»: A (aviso actual), B (señal persistente) o C (solo «Guardar pendiente») | Diseño · aprueba PMO | Opción elegida, más el frame si es B | BUG-71 | A: cierra con el fix actual · B: chip persistente y cambio en el back · C: quita el enlace |
| 9 | Aviso inferior («Deuda confirmada con éxito») poco visible en listas largas | Diseño · aprueba PMO | Posición y estilo del aviso | BUG-76 | Mueve o rediseña el aviso |
| 10 | Distinguir al crear una deuda lo mínimo para registrarla de lo que falta para evaluarla | Diseño · aprueba PMO | Frame del formulario con esa distinción | BUG-77 | Ajusta las señales del formulario |
| 11 | «Completar datos → Guardar» confirma la deuda; «Corregir datos → Guardar» no. ¿Corregir también debe confirmar? | Diseño · aprueba PMO | Regla sí/no, incluida en la actualización de TR-M04-059 y TR-M04-061 | BUG-73 | Si es sí: «Corregir datos → Guardar» también confirma. Si es no: se mantiene como hoy |
| 12 | Deuda informal: compromiso de pago + frecuencia, reutilizando el selector de frecuencia de M06 | Diseño · aprueba PMO | Frame canónico de la variante informal en M04 | BUG-75 | Alinea el formulario de deuda informal al frame |
