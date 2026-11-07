# BUG-129 · corte 4 — identidad de tarjeta y ciclo (diseño)

2026-10-28 · Propuesta, sin código. Numeración del cliente: M04 Deudas, M05 Presupuesto Vivo, M06 Pagos.
Base: `origin/qa` de back-walvy y de Kread-Kartolas al 28-10.

## 1. Problema

El PMO (comentario 35072) pide que una tarjeta conserve su identidad aunque cambie el saldo. Hoy:

- `registerDetected` deduplica por acreedor + tipo + **saldo**, y solo entre deudas sin confirmar
  (`typeorm-detected-debt-intake.adapter.ts`). Cada estado de cuenta con otro saldo crea otra deuda.
- `DebtCycleWriterService.registrarCartola` y `cicloDeEstadoCuenta` están escritos y probados,
  pero nadie los llama: falta saber a qué `debt` pertenece la cartola.
- El ciclo se identifica por `proximoVencimiento` porque «Kread no trae período» (bloqueo 2 de #369).

## 2. Qué cambió y qué lo permite

- **Kread v2 del estado de cuenta** (Kread PR #1, mezclado a `qa` el 23-10) ya extrae:
  - `name`: el emisor.
  - `numeroTarjeta`: solo los últimos 4 dígitos; el schema recorta el resto.
  - `moneda`.
  - `periodoDesde` y `periodoHasta`.
  - `fechaFacturacion`.

  back-walvy no los tipa (`KreadEstadoCuentaData`), así que hoy solo quedan en `metadata.raw`.
- **Anexo TC §3.2** lista como campos de cabecera `issuer_name`, `card_last4`, `operation_code`,
  `billing_period_from/to` y `statement_date`. §3 deja la forma física a criterio de BBDD/arquitectura.
- **CT-M06-05 / M06-D05**:
  - El match busca candidatos por referencias, monto, descripción y período.
  - Nunca vincula por una sola señal.
  - Puede reutilizar una referencia ya confirmada.
- **R-CMF-001**: está aprobado. Para TC, el CMF es complemento o respaldo cuando no hay estado de cuenta.
- **M04-RGL-008 / TR-M04-067**: la revisión de duplicados ya existe y la usaremos tal cual.
  - Columnas: `duplicate_of`, `duplicate_resolution_status`.
  - Lógica: `resolveDuplicate`.
  - Regla: `RESOLUCIONES_SOBRANTES`.

## 3. Decisiones

### D1 · La identidad vive en `debts`, no en una tabla nueva

Una tarjeta es una deuda (`debt_type = tarjeta_credito`). Se agregan dos columnas:

| Columna | Tipo | Para qué |
|---|---|---|
| `card_last4` | `varchar(4) null` | Mostrar «Tarjeta ···1234» (Anexo §4.2, campo *Tipo*). Es lo único de la tarjeta que se guarda, igual que `payment_method.card_last4`. |
| `identity_key` | `varchar(160) null` | Clave de producto: `tc:<emisor_normalizado>:<last4>`. `null` = el documento no la permite construir. |

- Índice: `(user_id, identity_key) WHERE identity_key IS NOT NULL AND deleted_at IS NULL`.
- No es `UNIQUE`: dos tarjetas que el usuario resolvió como `distintas` pueden compartir clave.
  En ese caso un caso raro quedaría bloqueado por la base en vez de ir a revisión.

Descarté una tabla `financial_product` aparte. Para el MVP sería la misma fila 1:1 con la deuda.
Además obligaría a migrar el motor M04, que lee `debts`.

Normalización del emisor:
- Se aplica NFKC, trim, casefold, sin tildes y sin las palabras «banco» ni «tarjeta», igual que DER-M06-MATCH-01.
- Va en una regla pura `debts/rules/debt-identity.rule.ts`.
- Si el emisor viene con dos grafías, el resultado es que no se reconoce la tarjeta y se manda a revisión.
  Nunca se vincula mal.

### D2 · Resolver la deuda al recibir un estado de cuenta de tarjeta

En `registerDetected`, solo en Debts (ADR 0002), con la deuda candidata `c`:

| Caso | Resultado | Efecto |
|---|---|---|
| `c.identity_key` existe y hay **una** deuda confirmada viva con esa clave (no sobrante, sin `deleted_at`) | `reconocida` | No se crea deuda. Se devuelve el `debtId` existente. |
| Clave existe y hay **más de una** confirmada | `ambigua` | Se crea sin confirmar, con `duplicate_resolution_status = 'pendiente'`. El ciclo espera. |
| Clave existe, 0 confirmadas, 1 sin confirmar con la misma clave | `ya_registrada` | Se reutiliza esa fila sin confirmar. El ciclo se registra sobre ella. |
| Clave existe, sin coincidencias | `creada` | Se crea la deuda nueva, sin confirmar, con su clave. |
| **Sin clave** (falta `numeroTarjeta` o `name`) | Igual que hoy | Se deduplica por acreedor + tipo + saldo. El ciclo **no** se asocia solo (ver D4). |

- Dos tarjetas del mismo banco tienen distinto `last4`, así que dan claves distintas y nunca se confunden.
- La ambigüedad solo aparece si falta el `last4`. Es el caso que pide el PMO en su §4, pregunta 3.

### D3 · Clave del ciclo: el período facturado, no el vencimiento

En `cicloDeEstadoCuenta`:

- `cycle_period_end` = `periodoHasta`, o si falta, `fechaFacturacion`.
- `cycle_period_start` = `periodoDesde`.
- `billing_cycle_close_date` = `fechaFacturacion`.
- Si no hay ni período ni fecha de facturación → `sin_clave_ciclo`. **No** se cae a `proximoVencimiento`.
  Mezclar claves de distinto origen haría que la misma cartola, extraída dos veces con datos distintos,
  abra dos ciclos. `registrarCartola` solo detecta reimportaciones por igualdad de clave.

El escritor ya resuelve los demás casos de ciclo y no cambia:

| Caso | Resultado |
|---|---|
| Reimportar el mismo ciclo | `actualizado` o `sin_cambios` |
| Cartola más antigua que el último ciclo | `ignorada_antigua` |
| Ciclos intermedios que nunca llegaron | Huérfanos, `no_evaluable` |
| Cierre de N−1 con el pago que informa N | Lo hace el escritor |

### D4 · Ciclo diferido cuando no hay identidad confiable

- Si la deuda queda `ambigua` o sin clave, los datos del ciclo (`CicloDeCartola`) se guardan en
  `debts.metadata.cicloPendiente` de la fila nueva.
- Cuando el usuario resuelve el duplicado en `resolveDuplicate`:
  - `vinculada` o `actualizada` contra X → se llama a `registrarCartola` sobre X con ese ciclo y se limpia `cicloPendiente`.
  - `distintas` o `es_la_original` → se registra sobre la propia fila.
- No hace falta pantalla nueva. Se reutiliza la revisión TR-M04-067, como pide el PMO:
  «si hay ambigüedad, debe resolverse utilizando el recorrido de revisión correspondiente».

### D5 · Una deuda reconocida actualiza su foto solo si el ciclo es el más nuevo

- Con `reconocida` y `registrarCartola` = `abierto`, la deuda confirmada toma del documento:
  - `current_balance` = `montoActualAPagar` (R-TC-002).
  - `minimum_payment`.
  - `next_due_date`.
  - `principal_initial` = cupo utilizado (R-TC-003).
- `metadata.ultimoEstadoCuenta` guarda `{ importId, cycleKey }` como procedencia (Anexo §10, último criterio).
- Con `actualizado` se repite la actualización: es el mismo ciclo, reimportado.
- Con `sin_cambios` o `ignorada_antigua` la foto **no** se toca. Una cartola vieja no pisa una nueva.
- Se apoya en CT-M06-11 («el documento de tarjeta más específico gobierna los datos de su ciclo»).
- No reabre la confirmación del usuario: la deuda sigue confirmada.

### D6 · Quién llama a quién

```
statement-import.service (Imports)
  ├─ mapEstadoCuentaFile ──► DetectedDebt { …, identity: {issuer, last4} | null }
  ├─ cicloDeEstadoCuenta ──► CicloDeCartola | sin_clave_ciclo
  ├─ DETECTED_DEBT_INTAKE.registerDetected(userId, debt, origin, ciclo)
  │     └─ (Debts) resuelve D2, aplica D5, guarda cicloPendiente si aplica
  │        devuelve { resultado, debtId, cicloListo: boolean }
  └─ si cicloListo: DEBT_CYCLE_INTAKE.registrarCartola({ debtId, ...ciclo })   (M06)
```

- `DEBT_CYCLE_INTAKE` es un puerto nuevo de payment-tracking sobre `DebtCycleWriterService`.
  Sigue el mismo patrón que `DETECTED_COMMITMENT_INTAKE`: Imports no importa servicios de otros módulos.
- D5 necesita saber si el ciclo es el más nuevo, así que hay dos opciones:
  - **(a)** Debts consulta el resultado del escritor y luego actualiza la foto. Es un segundo paso del puerto: `applyStatementSnapshot`.
  - **(b)** Debts lee el último `cycle_period_end` antes de decidir.

  **Recomiendo (a).** El escritor ya tiene el bloqueo por deuda y es el único que sabe si el ciclo es nuevo.
- La deuda se escribe primero y el ciclo después, cada uno con su propio bloqueo.
- Si `registrarCartola` falla, la deuda queda bien y el ciclo se puede reintentar con `/retry`, que es idempotente por la clave.

### D7 · Fuera de este corte

- **CMF**:
  - Kread no trae código de operación. Una clave posible es `cmf:<institución>:<tipo>:<grantDate>`.
  - Una TC en el CMF, si ya hay una TC del mismo emisor identificada por estado de cuenta, se adjunta como contraste
    (R-CMF-001) sin crear deuda. Si hay más de una, va a revisión.
  - Va en una segunda fase: no bloquea el ciclo de la tarjeta.
- **M06**: `linkedDebtId` en el `Payment` que el estado de cuenta crea como obligación del ciclo.
  Hoy queda en `null` (`typeorm-detected-commitment-intake.adapter.ts`). Se conecta después de D2, que da el `debtId`.
  Hay que coordinarlo con back#437, de Leonardo.
- **Pago parcial por movimiento M05** (corte 5): no depende de esto.

## 4. Datos, API, auth, status_domain

| Eje | Impacto |
|---|---|
| Datos | 1 migración: `debts.card_last4` y `debts.identity_key` con `COMMENT ON COLUMN`, más el índice parcial. `debt_cycle` sin cambios de esquema (opcional: `source_import_id`, ver §6). Sin backfill (BD sin datos productivos: verificar antes de migrar). |
| API | `GET /debts` y su detalle exponen `cardLast4`. El contrato se actualiza en `docs/api/` en el mismo PR. Sin endpoints nuevos: la resolución usa el de duplicados. |
| Auth | Sin cambios. Todo filtra por `user_id`. |
| status_domain | Sin estados nuevos. `reconocida` y `ambigua` son resultados internos del puerto, no se persisten. Se reutilizan `duplicate_resolution_status` y `payment_status_cycle`. |
| Privacidad | Solo los últimos 4 dígitos (PP-02/PP-10). `identity_key` no va a logs. |

## 5. Pruebas (mismo PR)

- `debt-identity.rule.spec.ts`:
  - Normalización del emisor.
  - Clave `null` sin last4.
  - Mismo emisor con dos grafías.
- Contrato del intake (`test/debts/detected-debt-intake.contract.e2e-spec.ts`), uno por fila de D2.
  Además, «saldo distinto, misma tarjeta → reconocida» (hoy crea).
- `kread-debt-cycle.mapper.spec.ts`:
  - Clave por `periodoHasta`, luego `fechaFacturacion`.
  - Sin ninguno → `sin_clave_ciclo`.
- Los casos de QA que pide el PMO:
  - Dos cartolas seguidas de la misma tarjeta → una deuda y dos ciclos, con N−1 cerrado.
  - Dos tarjetas del mismo banco → dos deudas.
  - Segunda carga del mismo ciclo → `actualizado`, sin fila nueva.
  - Cartola sin last4 → `pendiente`, se resuelve como `vinculada` y el ciclo se registra en la referencia.

## 6. Dudas antes de implementar

1. ~~**D5**: actualizar la foto de una deuda confirmada sin preguntar.~~ **Resuelto (Miguel, 2026-10-28):**
   se actualiza sin revisión. En una tarjeta, un saldo distinto cada mes es lo esperable, no un conflicto.
   La revisión queda para los casos ambiguos de D2 (sin last4, o varias confirmadas con la misma clave).
2. ~~**`debt_cycle.source_import_id`**~~ **Comprometido** en BUG-129 (comentario 35076, 2026-10-28): «cada ciclo conserva su procedencia». Original:: el Anexo §10 pide procedencia en toda señal a M04, y la tabla no tiene origen
   (Anexo BDD M04 §12). Es una columna nullable.
3. **CMF en fase 2**, o junto con este corte.

## 7. Implementación (2026-10-28, rama `fix/bug-129-identidad-tarjeta-ciclo` de back-walvy)

Dos ajustes respecto del diseño, al ver el código:

- **D4: cómo aflora la ambigüedad.** No se usa `duplicate_resolution_status = 'pendiente'`, porque `findPotentialDuplicates` excluye las filas con resolución y la deuda dejaría de ofrecerse. En su lugar, `arePotentialDuplicates` trata distinto a las tarjetas:
  - Con clave en las dos, decide la clave.
  - Si una tiene `cicloPendiente`, basta el mismo emisor.
  - En el resto sigue la regla de saldo de siempre.
- **D6: quién llama al escritor de ciclos.** Lo llama Debts (`registerDetected` recibe el ciclo), no Imports. Así la foto (D5) y el ciclo quedan en el mismo lugar. Se usa el puerto `DEBT_CYCLE_INTAKE` (`DebtCycleIntakeModule`), que también usa `resolveDuplicate` para registrar el ciclo pendiente.

Sin verificar: la e2e de contrato contra Postgres. La cadena de migraciones necesita `pg_partman` y pgvector, que el Postgres local no tiene. La migración nueva sí se probó: up, una segunda corrida idempotente y down.
