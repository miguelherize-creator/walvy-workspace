# BUG-129 · Guion de QA: transferencia propia no se propone como pago

2026-10-28. Verifica back-walvy#435 en el ambiente QA. Numeración del cliente: M05 Presupuesto Vivo, M06 Pagos.

**Qué se demuestra:**
- Una transferencia entre cuentas propias no aparece como posible pago de un compromiso, aunque coincidan el monto y la fecha.
- Un pago legítimo a un tercero sí se sigue proponiendo.
- Reglas: RW-M05-033, CT-M06-05, CT-M06-13.

**Versión:** #435 (`3aea098d`) está desplegado en QA desde el 27-10 a las 20:57 hora Chile. El último deploy de `qa` es `a603a7e7` y también lo incluye.

---

## 1. Cómo funciona (para entender qué mirar)

| Paso | Qué hace el sistema | Dónde se ve |
| --- | --- | --- |
| M05 clasifica | Un egreso cuya glosa contiene el RUT del titular (sin dígito verificador) se marca como transferencia propia. Queda en la categoría «Transferencias entre cuentas propias» (`FIN_04`) y no cuenta como gasto. | Presupuesto Vivo, en el detalle del movimiento |
| M06 cruza | Para cada compromiso pendiente, próximo o vencido busca egresos con el **mismo monto exacto** y fecha a **±10 días** del vencimiento. Solo sugiere, nunca vincula solo. **Excluye las transferencias propias.** | Pagos → detalle del compromiso → tarjeta «Posible pago detectado» con botón «Vincular» |

El cruce corre en los dos órdenes:
- **Compromiso primero, cartola después:** al crearse el movimiento.
- **Cartola primero, compromiso después:** al crear o editar el compromiso (M06-V19).

Se prueban los dos.

**Dos variantes:**

| Variante | Qué prueba | Cuándo |
| --- | --- | --- |
| **§2 · Movimientos manuales** (recomendada) | El arreglo de #435: el cruce M05→M06 excluye la transferencia propia. El cruce corre igual para un movimiento manual que para uno de cartola: el aviso sale al crear cualquier movimiento. | Siempre. Es determinista: no depende de cómo Kread lea un archivo. |
| **§3 · Cartola** | Además, el tramo del documento: que la cartola llegue a M05 con la naturaleza correcta (CPY-R05). Ese tramo no es lo que cambió #435. | Como complemento, para el recorrido «Documento → M05 → M06» que pide el PMO. |

## 2. Variante recomendada · movimientos manuales

**Preparación:** una cuenta de QA cualquiera. Elige tres montos distintos entre sí y una fecha del mes en curso, por ejemplo:

| Movimiento | Monto | Cómo se registra |
| --- | --- | --- |
| **A** · transferencia propia | $350.000 | Categoría «Finanzas y bancos» → subcategoría «Transferencias entre cuentas propias» |
| **B** · pago a tercero | $127.990 | Una categoría de gasto común, por ejemplo Hogar o Servicios |
| **C** · pago a tercero | $45.990 | Otra categoría de gasto común |

«Transferencias entre cuentas propias» (`FIN_04`) es lo que marca el movimiento como transferencia propia: el backend lo deriva de la subcategoría elegida.

### Caso M1 · Compromiso primero, movimiento después

1. En **Pagos**, crea dos compromisos manuales con vencimiento en la fecha elegida (o hasta 10 días antes o después):
   - «Prueba BUG-129 · A», por $350.000.
   - «Prueba BUG-129 · B», por $127.990.
2. En **Presupuesto Vivo** → «Registrar movimiento manualmente», registra A y B como en la tabla, con la fecha elegida.
3. **Esperado en el compromiso A:** **sin** «Posible pago detectado».
4. **Esperado en el compromiso B:** **con** «Posible pago detectado», el movimiento B y el botón «Vincular».

### Caso M2 · Movimiento primero, compromiso después

1. Registra C ($45.990) en Presupuesto Vivo.
2. En Pagos, crea:
   - «Prueba BUG-129 · A2», por $350.000, con vencimiento cercano a la fecha de A. El movimiento A ya existe.
   - «Prueba BUG-129 · C», por $45.990, con vencimiento cercano a la fecha de C.
3. **Esperado en A2:** **sin** «Posible pago detectado».
4. **Esperado en C:** **con** «Posible pago detectado» y el movimiento C.

**Evidencia:** las mismas capturas que E2 a E5 de §4, con los movimientos manuales. En la traza por API, usa `sourceType=manual`.

## 3. Variante con cartola · tramo del documento

### Preparación

1. **Cuenta de QA** con el RUT del titular cargado en el perfil. Es el mismo RUT que valida la carga de cartola.
2. **Una cartola bancaria de ese titular** (PDF o XLSX) que tenga, dentro del mismo mes, tres egresos con **montos distintos entre sí**:

| Movimiento | Qué debe ser | Ejemplo de glosa |
| --- | --- | --- |
| **A** · transferencia propia | Traspaso a otra cuenta del mismo titular. La glosa debe incluir su RUT. | `TRASPASO A CTA 12.345.678-9` o `0123456789 Transf a <nombre>` |
| **B** · pago a tercero | Egreso a un proveedor, sin el RUT del titular | `PAGO ENEL`, `PAC VTR` |
| **C** · pago a tercero | Otro egreso a un proveedor, de distinto monto | `PAGO AGUAS ANDINAS` |

Antes de empezar, anota la fecha y el monto exacto de A, B y C. Si dos tienen el mismo monto, el resultado se mezcla: elige otros.

**Si la glosa de A no trae el RUT del titular** (pasa, por ejemplo, en Mercado Pago, donde la transferencia puede mostrar solo el nombre), el sistema no la marca como propia. Haz esto:

1. Carga la cartola.
2. En Presupuesto Vivo, reclasifica A a mano como «Finanzas y bancos» → «Transferencias entre cuentas propias».
3. Haz **solo el caso 2** (compromiso después). No uses el caso 1: ver «Hallazgo» al final.

Otro riesgo: el extractor de Kread tiene la instrucción de no devolver el RUT del titular, y podría quitarlo también de la glosa. Si A no queda como propia aunque el PDF muestre el RUT, sigue el mismo camino.

### Pasos

#### Caso 1 · Compromiso primero, transferencia propia (negativo)

1. En **Pagos**, crea un compromiso manual:
   - Nombre: «Prueba BUG-129 · A».
   - Monto: **igual al de A**.
   - Vencimiento: la fecha de A, o hasta 10 días antes o después.
2. Crea también «Prueba BUG-129 · B», con el monto de B y un vencimiento cercano a la fecha de B.
3. Carga la cartola y espera a que termine el análisis.
4. **Esperado en el compromiso A:** el detalle **no** muestra «Posible pago detectado».
5. **Esperado en el compromiso B:** el detalle **sí** muestra «Posible pago detectado», con el movimiento B (nombre, fecha y monto) y el botón «Vincular».
6. **Esperado en Presupuesto Vivo:** el movimiento A aparece como «Transferencias entre cuentas propias» y no suma al gasto del mes.

#### Caso 2 · Cartola primero, compromiso después (orden inverso)

1. Con la cartola ya cargada, crea «Prueba BUG-129 · A2»: monto **igual al de A** y vencimiento cercano a A.
2. Crea «Prueba BUG-129 · C»: monto de C y vencimiento cercano a C.
3. **Esperado en A2:** sin «Posible pago detectado».
4. **Esperado en C:** con «Posible pago detectado» y el movimiento C.

#### Opcional · Vincular

En el compromiso B, toca «Vincular». El detalle pasa a mostrar el movimiento vinculado y el compromiso **no** cambia de estado solo: vincular no lo marca como pagado.

## 4. Evidencia a guardar

| # | Evidencia | Para qué |
| --- | --- | --- |
| E1 | La cartola usada, o una captura de las líneas A, B y C con fecha, glosa y monto. Puedes tapar todo menos los 4 últimos del RUT. | Documento de origen |
| E2 | Captura de Presupuesto Vivo con el movimiento A como «Transferencias entre cuentas propias» | Naturaleza en M05 |
| E3 | Captura del detalle del compromiso A **sin** «Posible pago detectado» | Negativo, caso 1 |
| E4 | Captura del detalle del compromiso B **con** «Posible pago detectado» y el movimiento B | Positivo, caso 1 |
| E5 | Capturas de A2 (sin sugerencia) y de C (con sugerencia) | Orden inverso, caso 2 |
| E6 | Opcional: un video corto del recorrido completo | Recorrido de punta a punta |

## 5. Traza técnica (opcional, por API)

Con el token de la cuenta de QA, contra `https://api-qa.sonark.tech`:

| Llamada | Qué mirar |
| --- | --- |
| `GET /financial-movements?sourceType=document&from=<YYYY-MM-DD>&to=<YYYY-MM-DD>` (mes de la cartola) | El movimiento A con `financialNature: "transferencia_propia"`. B y C con `"egreso"`. |
| `GET /payments/<id del compromiso A>` | `linkCandidates: []` |
| `GET /payments/<id del compromiso B>` | `linkCandidates[0].financialMovementId` = id del movimiento B, `matchedFields: ["amount", "dueDateWindow"]` |
| `GET /payments/<id de A2>` y `GET /payments/<id de C>` | Igual: vacío en A2 y con el movimiento C en C |

Para quien tenga acceso a la base de QA:

```sql
-- Naturaleza de los movimientos de la cartola (M05)
SELECT movement_id, occurred_on, amount_out, financial_nature, raw_description
  FROM financial_movement
 WHERE user_id = '<user>' AND occurred_on BETWEEN '<desde>' AND '<hasta>'
   AND movement_direction = 'out'
 ORDER BY occurred_on;

-- Sugerencias M05→M06: el movimiento A no debe aparecer
SELECT p.title, s.source_reference_id AS movimiento, s.match_score, s.is_ambiguous_match
  FROM payment_detection_sources s
  JOIN payments p ON p.payment_id = s.payment_id
 WHERE p.user_id = '<user>' AND s.source_type = 'm5_signal';
```

## 6. Si algo no sale como se espera

| Observado | Causa probable | Qué revisar |
| --- | --- | --- |
| A no queda como transferencia propia en M05 | La glosa no trae el RUT del titular, o el perfil no tiene RUT | El RUT del perfil y la glosa exacta. Es un problema de clasificación, no de #435. |
| B o C no muestran sugerencia | El monto no es exactamente igual, el vencimiento está a más de 10 días o el compromiso no está pendiente, próximo o vencido | El monto y la fecha del compromiso |
| La sugerencia dice que «también coincide con otro compromiso» | Dos compromisos tienen el mismo monto y vencimiento cercano | Usa montos distintos |
| A muestra «Posible pago detectado» | Regresión de #435 | Abrir hallazgo con E1, E2 y E3 |

---

## 7. Hallazgo · una sugerencia anterior no se borra al reclasificar

Si el compromiso ya existía y la transferencia entró como egreso común, el cruce la sugiere como posible pago. Pasa, por ejemplo, cuando la glosa no trae el RUT del titular.

Si después el usuario la reclasifica como «Transferencias entre cuentas propias», **esa sugerencia queda** en el compromiso. #435 filtra en el momento del cruce, y reclasificar no vuelve a evaluar las sugerencias ya guardadas (`payment_detection_sources`).

No es una regresión de #435, pero es un caso real del recorrido. **Corregido en back-walvy#439** (abierto 28-10, todavía sin mezclar): el detalle muestra solo las sugerencias que siguen cumpliendo el cruce. Hasta que se mezcle y se despliegue, en la variante con cartola sigue valiendo hacer solo el caso 2 después de reclasificar.

## 8. Borrador del comentario para BUG-129 (completar al tener la evidencia, no publicado)

> @jrodriguez, evidencia del recorrido «Transferencia propia» (punto 4 de tu §7), en el ambiente QA con back-walvy#435 desplegado (27-10).
>
> **1. Cruce M05→M06 con movimientos registrados en la app** (determinista, sin depender de la lectura del documento):
>
> | Caso | Compromiso | ¿«Posible pago detectado»? | Evidencia |
> | --- | --- | --- | --- |
> | Compromiso antes del movimiento | A: mismo monto y fecha que una transferencia propia | No | <captura> |
> | Compromiso antes del movimiento | B: pago a tercero | Sí, propone B | <captura> |
> | Compromiso después del movimiento | A2: mismo monto que la transferencia propia | No | <captura> |
> | Compromiso después del movimiento | C: pago a tercero | Sí, propone C | <captura> |
>
> **2. Recorrido desde el documento:** cartola de <banco>, <mes>, titular de la cuenta de QA (E1). <Si la transferencia no trajo el RUT en la glosa: «La transferencia no se detectó sola como propia porque la glosa no trae el RUT del titular (CPY-R05); se reclasificó a mano».> Movimientos usados:
>
> | Mov. | Fecha | Glosa | Monto | Naturaleza en M05 |
> | --- | --- | --- | --- | --- |
> | A | <fecha> | <glosa con RUT del titular> | <monto> | Transferencias entre cuentas propias (E2) |
> | B | <fecha> | <glosa> | <monto> | Egreso |
> | C | <fecha> | <glosa> | <monto> | Egreso |
>
> **Resultado en M06:**
>
> | Caso | Compromiso | ¿«Posible pago detectado»? | Evidencia |
> | --- | --- | --- | --- |
> | Compromiso antes de la cartola | A: mismo monto y fecha que la transferencia propia | No | E3 |
> | Compromiso antes de la cartola | B: pago legítimo | Sí, propone el movimiento B | E4 |
> | Compromiso después de la cartola | A2: mismo monto que la transferencia propia | No | E5 |
> | Compromiso después de la cartola | C: pago legítimo | Sí, propone el movimiento C | E5 |
>
> La transferencia propia queda fuera del gasto en M05 y no se propone como pago en M06. Un pago legítimo con monto y fecha compatibles sigue proponiéndose, en los dos órdenes de carga (`RW-M05-033`, `CT-M06-05`, `CT-M06-13`). La sugerencia no vincula sola: el vínculo lo confirma el usuario.
