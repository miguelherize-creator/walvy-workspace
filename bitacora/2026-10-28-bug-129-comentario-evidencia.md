@jrodriguez, avance del punto 4 de tu §7 (validación QA). Hoy quedaron mezclados a `qa` tres cambios del recorrido:

| PR | Qué resuelve | Reglas |
| --- | --- | --- |
| back-walvy#437 + front-walvy#373 | La cartola genera candidatos en M06 con sus gastos fijos | `CT-M06-04` |
| back-walvy#438 | Una tarjeta conserva su identidad entre estados de cuenta, y cada estado de cuenta abre su ciclo | `CT-M06-05/11/12`, `M04-RGL-008`, Anexo TC §3.2 y §10 |
| back-walvy#439 | Una sugerencia de pago deja de mostrarse si el movimiento se reclasifica como transferencia propia, se corrige, se borra o se vincula a otro compromiso | `CT-M06-05/13`, `RW-M05-033` |

**Cómo se probó.** El código mezclado en `qa` se levantó en local, con la app en el simulador iOS y una cuenta de prueba. Los documentos se procesaron por el mismo pipeline de importación que usa `qa`, con un resultado de lectura armado a mano: así cada caso es reproducible y no depende de cómo se lea un archivo real. Las pruebas automáticas del backend (1.702 unitarias y 125 de integración contra base de datos) pasan sobre los tres cambios juntos.

La prueba en el ambiente QA con documentos reales sigue el guion de transferencia propia ya preparado y queda para el próximo comentario, cuando termine el despliegue de hoy.

## 1. Transferencia propia (back-walvy#435 y #439)

| Paso | Esperado | Observado | Captura |
| --- | --- | --- | --- |
| Compromiso «Luz» por $127.990 y egreso «PAGO ENEL» del mismo monto y fecha | Se propone como posible pago | «Posible pago detectado» con PAGO ENEL, 28/10/2026, $127.990 | 01 |
| Compromiso «Arriendo» por $350.000 y egreso del mismo monto, que entró como egreso común | Se propone, porque todavía no está marcado como propio | Se propone | — |
| Ese egreso se reclasifica como transferencia propia | Deja de proponerse | «Arriendo» sin «Posible pago detectado». La evidencia del cruce se conserva en la base. | 02 |

Un pago legítimo con monto y fecha compatibles sigue proponiéndose, y la propuesta no marca el compromiso como pagado: el vínculo lo confirma el usuario.

## 2. Cartola → candidatos en M06 (back-walvy#437)

Cartola de octubre con cuatro cargos: Netflix $9.990, Enel $45.990, Spotify $5.490 y supermercado $82.340.

| Esperado | Observado | Captura |
| --- | --- | --- |
| Los gastos fijos quedan por revisar en Pagos | Netflix, Enel y Spotify en «Por revisar». En la captura se ve Spotify; los otros dos están en «Ver más». | 03 |
| El gasto variable no se propone como compromiso | El supermercado no aparece | 03 |
| Al revisar, se ve la fuente y se pide la fecha de vencimiento, que la cartola no trae | «Fuente: cartola…», monto precargado y vencimiento por completar | 04 |
| Los cuatro cargos llegan a Presupuesto Vivo | Cuatro movimientos de egreso | — |

## 3. La misma tarjeta en dos meses (back-walvy#438)

Dos estados de cuenta de una tarjeta Banco de Chile terminada en 4321. Agosto: facturado $450.000. Septiembre: facturado $520.000, con el pago de $450.000 del período anterior. La deuda se confirmó después del primero.

| Esperado | Observado | Captura |
| --- | --- | --- |
| Una sola deuda, aunque cambie el saldo | «Deudas confirmadas: 1» | 05 |
| La tarjeta toma los datos del estado de cuenta más reciente, sin volver a confirmarse | Saldo $520.000, pago mínimo $52.000, sigue confirmada | 06 |
| Cada estado de cuenta abre su ciclo; el anterior se cierra con el pago informado | Agosto cerrado como pago total ($450.000), evaluable. Septiembre abierto. | — |
| Cada ciclo conserva de qué documento salió | Sí | — |
| M06 registra la obligación de cada ciclo | Dos obligaciones: $450.000 y $520.000 | 03 |

El estado «Atrasado» de la captura 06 se debe a los datos de prueba: el vencimiento usado, 15-10, ya pasó.

## Pendiente

* Evidencia en el ambiente QA con documentos reales, cuando termine el despliegue.
* Recurrencia a partir de movimientos y pago parcial de tarjeta: siguen por construir.
* Vincular la obligación de cada ciclo en M06 con su deuda en M04.
