# Plan BUG-36 · CERT-G4-001 · Debts y Payments dueños de su escritura

2026-10-21 · back-walvy `qa` · Miguel

## Qué pide Walvy

Fuente: informe consolidado de certificación CERT-GF-20261006-01 (07-10), ficha BUG-36.

- **Acción requerida:** extraer adaptadores/puertos por dominio destino y dejar `StatementImportService` como orquestador, con contratos idempotentes por capacidad.
- **Criterio de cierre:** la ingesta se cambia y se prueba sin escribir directamente entidades de múltiples dominios; cada efecto tiene owner y pruebas de contrato.
- **Quién cierra:** Walvy, revalidando sobre una identidad compatible con su baseline (`walvy-org/walvy-app-backend`). Un PR o un ticket no cierran nada. Nuestro estado final es `READY_FOR_REVALIDATION`.

## Dónde estamos (verificado en `qa`)

back-walvy#375 sacó la escritura del servicio a dos writers, pero **los dos viven en `src/imports/services/`** y reciben `Repository<Debt>` y `Repository<Payment>`. El dueño del efecto sigue siendo Imports.

| Pieza en Imports | Toca | Métodos |
|---|---|---|
| `ImportDebtWriter` | `Debt` (escribe y lee) | `hasUnconfirmedDuplicate`, `createUnconfirmed`, `countForImports`, `findConfirmed` |
| `ImportCommitmentWriter` | `Payment`, `PaymentStateHistory` (escribe en transacción y lee) | `findPriorFromDocument`, `createDetected`, `findDeclaredCommitments` + reglas puras `fuenteDelCandidato`, `claveDelCandidato`, `clasificarCandidatoPrevio` |
| `declared-evidence.ts` | tipo `Payment` (solo forma) | `paymentToDeclaredLine` |
| `StatementImportModule` | `forFeature([... Debt, User, Payment, PaymentStateHistory])` | — |

Ya correctos: movimientos (`FinancialMovementsService.create`, API del dueño) y `User` (solo lectura, titularidad).

Además, QA (17-10) encontró que **cancelar el análisis igual crea la deuda**. Es previo a #375: `finishProcessingAsDebt()` crea las deudas antes de leer `cancelled`. Está reproducido en `src/imports/services/statement-import-cancel.repro.spec.ts` (rojo, sin commitear). Es justo la parte «idempotente por capacidad» del hallazgo, así que entra acá.

## Diseño

El patrón ya existe en el repo: `DEBT_CYCLE_STORE` (`payment-tracking/ports/`) y `PRESSURE_INPUTS_PORT` (`debts/ports/`). Un `Symbol`, una interfaz en `ports/`, un adaptador TypeORM en `adapters/` y la exportación en `index.ts`.

### Debts: `DETECTED_DEBT_INTAKE`

`src/debts/ports/detected-debt-intake.port.ts`

- `registerDetected(input): Promise<'creada' | 'ya_registrada'>`. Junta el corte de duplicado y el alta en **una sola capacidad**: el orquestador no puede crear sin pasar por el corte. Repetir la misma llamada no crea una segunda fila.
- `countByImports(userId, importIds)`.
- `confirmedSignals(userId)`. Devuelve un DTO (`nextDueDate`, `currentBalance`, `routeEligibilityStatus`), no la entidad.
- La entrada es un tipo propio de Debts (`DetectedDebtInput`), no `DebtCandidate` de `imports/kread`. Imports traduce; la dependencia va de Imports a Debts y nunca al revés.
- La defensa `montoNoNegativo` contra los CHECK de `debts` pasa al adaptador: es una regla de la tabla, no de Kread.

Adaptador `src/debts/adapters/typeorm-detected-debt-intake.adapter.ts`.

### Payments: `DETECTED_COMMITMENT_INTAKE`

`src/payment-tracking/ports/detected-commitment-intake.port.ts`

- `priorFromDocument(...)`, `registerDetected(...)` (`Payment` + `PaymentStateHistory` en una transacción, dentro del adaptador) y `declaredCommitments(userId)`, que devuelve un DTO.
- `clasificarCandidatoPrevio` y `claveDelCandidato` deciden qué es un compromiso repetido: son reglas de M06 y pasan a `payment-tracking/rules/`. `fuenteDelCandidato` se queda en Imports si solo traduce el documento. Lo confirmo al moverlo.
- `declared-evidence.ts` deja de importar `Payment` y usa el DTO.

### Módulos: uno chico por dueño, sin arrastrar el módulo completo

`StatementImportModule` no importa `DebtsModule` ni `PaymentTrackingModule` enteros, por la misma razón que ya está escrita en su comentario (controladores, Ruta Despeje, Budget). Cada dueño expone un módulo de ingesta propio:

- `src/debts/debts-intake.module.ts`: `forFeature([Debt])` + provider del puerto, exporta solo el token.
- `src/payment-tracking/commitments-intake.module.ts`: `forFeature([Payment, PaymentStateHistory])` + provider, exporta solo el token.

`StatementImportModule` importa esos dos y su `forFeature` queda en `StatementImport`, `ImportLineItem`, `FileUpload` y `User` (solo lectura). Se borran `ImportDebtWriter` e `ImportCommitmentWriter`.

### El orquestador y la cancelación

`StatementImportService` inyecta los dos tokens. Antes de **cada** efecto en otro dominio (deudas, compromisos y el puente a movimientos), lee el estado del import y no escribe si ya es `cancelled`. El `return` del final se mantiene para no marcar `parsed`.

## Pruebas

| Prueba | Qué demuestra | Dónde |
|---|---|---|
| Contrato Imports → Debts | El puerto contra Postgres real: crear, repetir (una fila), mismo acreedor/tipo/saldo ya sin confirmar → `ya_registrada`, conteo por import y señales solo de confirmadas | `src/debts/contracts/imports-debts.contract.spec.ts` (e2e local, como el resto de e2e) |
| Contrato Imports → Payments | Lo mismo para compromisos, incluida la atomicidad pago + historial | `src/payment-tracking/contracts/imports-payments.contract.spec.ts` |
| Frontera de módulo | Falla si algo en `src/imports/` importa una entidad de `debts/` o `payment-tracking/` | `src/imports/imports-boundary.spec.ts` (lee los imports del árbol, mismo blindaje que los specs de drift de catálogos) |
| Caracterización | `statement-import-debts.spec.ts` y `statement-import-commitments.spec.ts` siguen verdes, ahora contra fakes en memoria de los puertos | existentes |
| Cancelación | Cancelado durante Kread → 0 deudas y 0 compromisos | la reproducción de hoy, renombrada a regresión |

La prueba de frontera es la que responde literalmente el criterio de cierre: «sin escribir directamente entidades de múltiples dominios» pasa a ser algo que el CI hace cumplir.

## ADR 0002

`back-walvy/docs/adr/0002-efectos-de-la-ingesta-por-dominio.md`, mismo formato que el 0001.

- **Contexto:** CERT-G4-001 y lo que hizo #375 (y por qué no alcanzaba).
- **Decisión:** tabla de efectos.

  | Efecto | Dueño | Puerto | Idempotencia | Contrato |
  |---|---|---|---|---|
  | Deuda detectada | Debts | `DETECTED_DEBT_INTAKE` | acreedor + tipo + saldo sobre sin confirmar | `imports-debts.contract.spec.ts` |
  | Compromiso detectado + historial | Payments (M06) | `DETECTED_COMMITMENT_INTAKE` | clave del candidato + estado previo | `imports-payments.contract.spec.ts` |
  | Movimiento financiero | Financial movements (M05) | `FinancialMovementsService.create` | dedup en dos capas existente | ya cubierto |
  | Import y líneas | Imports | propio | — | — |

- **Reglas:** Imports no registra entidades de otro dominio; un efecto nuevo entra con su puerto y su contrato en el mismo PR; ningún efecto corre sobre un import `cancelled`.
- **Consecuencias:** cambiar una firma de puerto es cambio de contrato. El tamaño del servicio (2.891 líneas, 43 imports) no es criterio de cierre: se deja anotado como deuda aparte, sin prometerlo.

## Cómo llega a walvy-org

- `walvy/main` (`05be3f0`, 15-10) **no tiene #375**: está 716 commits detrás de `qa`. Este cambio se apoya en el `StatementImportService` de `qa`, así que no viaja solo.
- Viaja en la serie qa → cliente que ya se usa (PRs por capas, checkout de archivos, nunca merge). Va en el PR de la capa que lleve `imports/`, con sus módulos de ingesta y el ADR.
- Paquete de retorno, tal como lo pide el informe (§7):
  1. PR y SHA en `walvy-org/walvy-app-backend`.
  2. Las pruebas de contrato, de frontera y de cancelación corridas **sobre ese SHA**, con la salida.
  3. CI verde de ese PR.
  4. ADR 0002.
  5. Comentario en BUG-36 con el criterio de cierre recorrido punto por punto y el estado `READY_FOR_REVALIDATION` · CERT-G4-001.

## Orden de trabajo

1. Rama `fix/bug36-puertos-ingesta` desde `qa`, en un worktree propio.
2. Arreglo de la cancelación + regresión. Va primero porque cambia comportamiento y QA ya lo reportó.
3. Puerto y adaptador de Debts + contrato. El orquestador pasa a usarlo y se borra `ImportDebtWriter`.
4. Lo mismo para Payments, incluido mover las reglas a `payment-tracking/rules/` y el DTO de `declared-evidence.ts`.
5. Limpieza del `forFeature` de `StatementImportModule` y prueba de frontera.
6. ADR 0002 y `docs/api/` sin cambios (no hay endpoint nuevo).
7. `pnpm exec jest` completo y e2e de contrato en local. PR → `qa`.
8. Regresión de QA con los 6 flujos del comentario del 15-10 y Jira de vuelta a revisión.
9. Entrada en la serie a walvy-org y paquete de retorno.

## Decisiones abiertas

- Cuándo sale la próxima entrega de la serie a walvy-org. Define cuándo se puede pedir la revalidación (Erick, release workflow).
- El botón «Editar» que tapa el texto en Android (QA, 17-10) no es de este hallazgo: va a un ticket de front aparte.
