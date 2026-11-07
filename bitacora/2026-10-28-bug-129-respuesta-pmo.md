@jrodriguez, gracias por el detalle. Revisamos los tres documentos que compartiste contra el código actual de `qa` y aquí va la devolución de Desarrollo, en el orden de tu §7.

**Antes, dos precisiones sobre nuestro comentario anterior:**

* **Precedencia TC/CMF.** Teníamos solo la `Walvy_M04_Matriz_Reconciliada_Producto_v1.0` sin la respuesta. Con `_respuesta.xlsx` confirmamos que `M4-RN-048`, `R-TC-002/003/004/007/008` y `R-CMF-001/002/003` están aprobadas (FP-09). No hay nada que redefinir.
* **«Cada cartola con un saldo diferente crea otra deuda».** Lo reportamos como un defecto observado en el código, no como una propuesta. Estamos de acuerdo en que no corresponde, y el punto 1 lo corrige.

## 1. Identidad de obligaciones

**Limitación actual.** Hoy la tabla `debts` no guarda nada que identifique el producto. Cuando llega un estado de cuenta, la deuda se compara por acreedor + tipo + saldo, y solo contra deudas sin confirmar. Por eso la misma tarjeta con otro saldo crea otra deuda. Además, el ciclo se identifica por la fecha de vencimiento, porque el extractor no entregaba el período.

**Qué cambió.** Desde el 23-10, el extractor de estados de cuenta entrega lo que el Anexo transversal TC (§3.2) define como cabecera documental:

* el emisor;
* los **últimos 4 dígitos** de la tarjeta (nunca el número completo);
* el período facturado (desde/hasta);
* la fecha de facturación.

**Cómo lo materializamos:**

* La deuda guarda los últimos 4 dígitos y una clave de producto: emisor normalizado + últimos 4. El Anexo §3 deja a criterio de BBDD/arquitectura cómo se guarda; usamos la propia tabla de deudas, sin una tabla nueva.
* El ciclo se identifica por el **período facturado**, con la fecha de facturación como respaldo. Ya no por el vencimiento.
* Cada ciclo conserva su procedencia: de qué documento salió (Anexo §10, último criterio).

## 2. Reutilización de vínculos

Aplicamos la distinción de tu §3 entre coincidencia probable y relación confirmada (`CT-M06-05`, `M06-D05`):

| Situación | Resultado |
| --- | --- |
| La cartola trae emisor + últimos 4 y coincide con **una** tarjeta confirmada | Se reconoce como la misma tarjeta. Se incorpora el ciclo y se actualizan sus datos (`CT-M06-11`), sin pedir confirmación. |
| Coincide con **más de una** tarjeta confirmada | Va a revisión de duplicados (`M04-RGL-008`, `TR-M04-067`). |
| La cartola **no trae los últimos 4** | No se asocia automáticamente. La deuda queda para revisión y el ciclo se incorpora cuando el usuario resuelve a qué tarjeta corresponde. |
| Se carga de nuevo un ciclo ya registrado | Se actualiza ese mismo ciclo, sin crear otra obligación. |
| Llega una cartola más antigua que la última registrada | No pisa los datos vigentes. |

Dos tarjetas del mismo banco tienen distintos últimos 4, así que no se confunden. La revisión usa el recorrido de duplicados que ya existe: no agregamos una pantalla nueva.

## 3. Integración M05–M06–M04: dónde se corta hoy

| Recorrido | Estado en `qa` | Ajuste |
| --- | --- | --- |
| Transferencia propia | Corregido en back-walvy#435, ya integrado. | Falta la evidencia de QA (punto 4). |
| Cartola → candidato en M06 | La cartola no generaba candidatos en M06. | En curso en back-walvy#437 y front-walvy#373. En la revisión pedimos que el candidato conserve su vínculo con el movimiento de M05 (`CT-M06-13`). |
| Recurrencia desde movimientos | No se construye. Hoy se comparan pagos contra pagos, solo al crearlos a mano. | Pendiente. No depende del punto 1. |
| Pago parcial de tarjeta | El cruce exige monto exacto, así que un abono menor al facturado no se vincula. | Pendiente. No depende del punto 1. |
| Ciclo de tarjeta → M04 (`CT-M06-12`, `M04-RGL-041`) | La lógica del ciclo está construida y probada, pero no conectada a la carga. | Se conecta con lo descrito en los puntos 1 y 2. |

Queda en una segunda fase la identidad de deudas no-TC del **Informe CMF**. El extractor no entrega el código de operación que menciona el Anexo §4.2, así que la clave sería institución + tipo de crédito + fecha de otorgamiento. Si te parece, lo tratamos aparte para no frenar la tarjeta.

## 4. Validación QA

La evidencia la entregamos a medida que cada recorrido quede en `qa`, con archivo, capturas y traza de cada paso (Documento → M05 → M06 → M04). Los casos son:

* **Transferencia propia:** una transferencia entre cuentas propias no aparece como pago probable, y un pago legítimo con el mismo monto sí se propone.
* **Identidad de tarjeta**, con los tres casos de tu §5:
  * dos cartolas sucesivas de la misma tarjeta: una deuda y dos ciclos, el anterior cerrado con su pago;
  * dos tarjetas del mismo emisor: dos deudas;
  * segunda carga del mismo ciclo: sin obligación nueva.
* **Cartola sin últimos 4:** queda en revisión y, al resolverla, el ciclo se incorpora a la tarjeta elegida.
* **Recurrencia** y **pago parcial**, cuando estén construidos.

## 5. Cobertura documental

Con el Anexo transversal TC, la reconciliación transversal M04–M05–M06 y la matriz reconciliada con respuesta, **podemos implementar y verificar el recorrido**. No necesitamos propagar reglas a otra matriz.

Lo único que no está en los documentos es la forma de guardar la identidad, y el propio Anexo §3 la deja en manos de Desarrollo. La describimos en el punto 1 para que quede trazable.
