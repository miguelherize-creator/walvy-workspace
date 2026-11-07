# 2026-11-06 · M04 «Quitar confirmación»: plan del día

M04 = Ruta Despeje (numeración del cliente). Sigue al plan general `2026-11-05-m04-revisar-confirmacion-plan.md`, con los acuerdos de la reunión y el correo de José Miguel del 2026-11-05.

## Acuerdos con José Miguel (2026-11-05)

- Alineados con el flujo y con HU-1, HU-2 y HU-3.
- **«Revisar deudas» pasa a llamarse «Mis deudas».**
- **«Revisar confirmación» pasa a llamarse «Quitar confirmación».** La deuda vuelve a «Por confirmar» y conserva sus datos.
- **Donde haya lápiz de edición, se agrega una papelera al lado,** que reemplaza el texto «Descartar deuda». Se mantiene la confirmación antes de descartar.
- **HU-2:** al quitar la confirmación, la Ruta se recalcula sin esa deuda. Si se vuelve a confirmar, se recalcula y la deuda se reincorpora si corresponde.
- **FLOW-M04-022:** la continuidad de la Ruta ya está en el contrato vigente. Si no está persistida, es implementación pendiente nuestra.
- **Queda abierto (José Miguel escribe el delta de la regla):** qué pasa cuando la Ruta queda sin condiciones para continuar, y el efecto en M06. **No entra mañana.**

## Comentario de José Miguel en BUG-124 (35215, 2026-11-05 20:02)

Cierra la revisión de los frames. **Conforme:** la estructura del comparador, las cinco variantes del formulario, los frames de deuda confirmada, la detección de duplicados (BUG-124), la resolución por pares (BUG-72) y tratar «pagada o cerrada» como cierre, no como eliminación. Lo que pide ajustar:

| # | Tema | Ajuste | Dónde en el código |
|---|---|---|---|
| J1 | Comparador | «Acreedor:» → **«Le debes a:»** | `DuplicateSheet.tsx:63` |
| J2 | Comparador | Bajada de «Sí, es la misma deuda» → **«Quedará una sola deuda.»** La de «No» ya coincide. | `DuplicateSheet.tsx:45` |
| J3 | Comparador | Mostrar fecha o período **solo si es comparable y confiable**, diciendo qué representa. Lo quitamos en #403 siguiendo el frame; vuelve con rótulo. Lo define Iván. | `DuplicateSheet.tsx` |
| J4 | Comparador (Figma) | Ejemplo con datos que realmente cumplan la regla: mismo acreedor, tipo y moneda, saldos comparables; por ejemplo, un crédito de consumo manual y otro documental del mismo banco. | Solo Figma |
| J5 | Completar (por confirmar y confirmada) | Título **«Completar datos de la deuda»** | `capture/registry.ts:90` (`titleCompletar` de deudas) |
| J6 | Completar por confirmar | Aviso → **«Completa los campos marcados con (\*) para confirmar esta deuda.»** | `NOTA_COMPLETAR_CONFIRMA` en `DebtReviewScreen.tsx` |
| J7 | Completar confirmada | Aviso «Completa los datos marcados en amarillo.» Ya está. | — |
| J8 | Lápiz | Aviso → **«Al guardar, la confirmación de esta deuda no cambia.»** | `NOTA_CORREGIR` en `DebtReviewScreen.tsx` |
| J9 | Formulario | «Guardar y agregar otra deuda» **solo en el alta**, no al completar ni al editar. Verificar qué hace hoy. | `CaptureManualSheet.tsx:355` |
| J10 | Formulario | «Podrás completarlo en el siguiente paso» → **«Podrás completarlo más adelante»** | `DebtManualForm.tsx:575` |
| J11 | Acciones | Donde hay lápiz, **papelera** al lado. Donde **no** hay lápiz (la tarjeta), el texto **«Eliminar»** en lugar de «Descartar deuda». Confirmación previa en los dos. | `DebtReviewScreen.tsx:611` (tarjeta) y `:1047` (detalle) |
| J12 | Guardar pendiente | No quita una confirmación existente; no confundir con «Quitar confirmación». Ya funciona así. | — |

**Queda en discusión (no entra mañana):** J13 · **Frecuencia (BUG-75).** Propone reusar la de M06 (Mensual, Anual, Pago único) y ofrecer «Frecuencia» en **todas** las variantes del formulario M04, sin la excepción de la informal. Por WhatsApp (2026-11-06) lo enmarca como retomar un acuerdo del hilo del 17-09 («M04 · Paso 3 — Alineación entre Figma y contrato…»).

Análisis del código (`develop`, 2026-11-06): **viable, y el cambio es chico**. El DTO ya acepta `paymentFrequency` en cualquier tipo, `null` se lee como mensual (`debts.service.ts` → `monthlyEquivalent`, `foto-estado-cuenta.rule.ts`), y las filas detectadas no cambian. Hoy la excepción vive en cuatro lugares: `materialFieldsFor` (frecuencia en lugar de vencimiento), el `update` que borra la frecuencia al dejar de ser informal, y en front el payload y `isComplete` de `DebtManualForm`.

Antes de codificar hay que cerrar tres puntos:
1. **«Pago único» no tiene equivalente mensual.** `monthlyEquivalentOf` devuelve `null` para un valor fuera del mapa, y `totalMonthlyCommitment` devuelve `null` si **una** deuda es `null`: una sola deuda de pago único deja sin presión al usuario entero. Necesita una regla de Producto (prorrateo hasta el vencimiento, fuera del servicio mensual, etc.).
2. **Qué es material en la informal sin la excepción.** Si pasa a pedir «Próximo vencimiento» como las demás, una informal sin fecha nunca queda completa, que es lo que `M4-V09` evitaba. Para las formales, la frecuencia **no** puede ser material (con mensual por defecto), o toda deuda detectada pasaría a «faltan datos».
3. **Se pierden semanal, quincenal, bimestral, trimestral y semestral**, que eran el motivo de la conversión pedida por Producto el 17-09 («50.000 cada quincena»). Propuesta: el back sigue aceptando las siete más `pago_unico` (sin migración, y las filas de `qa` se siguen leyendo), y el front ofrece tres.

Además, en M06 la frecuencia es decorativa (`metadata.frequency`, el back no la usa: `PaymentManualForm.tsx:93`). En M04 sí cambia el cálculo: se homologan las opciones, no la semántica. Y nuestro comentario 35212 decía «las siete frecuencias de M06», que es falso: M06 tiene tres. Probablemente de ahí viene la confusión.

**Walvy espera nuestro OK** para propagar BUG-73 y las reglas de duplicados a la documentación. Responder en el ticket.

### Mapa de copys del formulario de deuda (para F6, verificado en `develop` 2026-11-06)

Un solo sheet (`CaptureManualSheet` + `DebtManualForm`) en cinco variantes:

| Elemento | Alta (Carga, onboarding, Tus documentos) | Alta informal | Completar · por confirmar | Completar · confirmada | Lápiz (detalle) |
|---|---|---|---|---|---|
| Título | «Ingresar deuda manualmente» | igual | **«Completar datos de la deuda»** (J5) | **igual** (J5) | «Editar deuda» |
| Intro | «Para préstamos personales, deudas informales…» | igual | «Faltan datos para evaluar esta deuda…» | igual | igual que alta |
| Cabecera nombre · Tipo · Detección | — | — | sí | sí | — |
| Asteriscos | nombre, tipo, saldo | + compromiso | + cuota y vencimiento | igual | nombre, tipo, saldo |
| Checkbox «No sé la cuota…» + **«Podrás completarlo más adelante»** (J10) | sí | no | no | no | no |
| Compromiso / frecuencia (J13 pendiente) | «Pago mínimo/Cuota base» | «Compromiso de pago» + «¿Cada cuánto lo pagas?» | según tipo | según tipo | según tipo |
| Aviso al pie | «Podrás revisar, corregir o completar…» | igual | **«Completa los campos marcados con (\*) para confirmar esta deuda.»** (J6) | «Completa los datos marcados en amarillo.» (J7, ya está) | **«Al guardar, la confirmación de esta deuda no cambia.»** (J8) |
| «Guardar y agregar otra deuda» | sí | sí | no | no | no (J9: ya es así, `!isEditing && !candidato`) |
| Primario | «Guardar pendiente» sin nombre+tipo+saldo; «Guardar» con ellos | igual | «Guardar» | «Guardar» | igual que alta |

Frames de Iván con los cuatro avisos (captura del 2026-11-06): los cuatro muestran «Guardar y agregar otra deuda» (choca con J9; el código ya lo oculta) y la frecuencia con «Pago único», o sea, Figma ya refleja la propuesta J13. El código todavía no.

El «Editar deuda» de la lista de Carga u onboarding (lápiz de `ManualDebtRow`) usa el aviso del alta, no el de J8. Hay que confirmar con José Miguel si es una sexta variante.

## Diseño (Iván)

| # | Cambio | Frame |
|---|---|---|
| D1 | «Revisar confirmación» → **«Quitar confirmación»** | Detalle de deuda confirmada, `12902:21357` |
| D2 | **Lápiz + papelera** en el encabezado del detalle, en **todos** los estados (por confirmar, duplicado, faltan datos, confirmada, confirmada con faltantes). Quitar el enlace «Descartar deuda» del pie. | Frames «Detalle» de la sección Propuesta (`12345:44931`) y `12822:21177` |
| D3 | Modal de «Quitar confirmación». Copy propuesto: «¿Quieres quitar la confirmación? La deuda volverá a «Por confirmar» con sus datos, y no se considerará en tu resultado ni en tu Ruta hasta que la confirmes de nuevo.» Botones: «Volver» / «Quitar confirmación». | Nuevo, mismo formato que el modal de descarte (`5897:14526`) |
| D4 | «Revisar deudas» → **«Mis deudas»** en Resultado. Ubicar «Mis deudas» en la variante sin pendientes. El aviso de pendientes ya se oculta sin pendientes (`hasPending`), y hoy «Revisar deudas» solo aparece en Atención. | `12429:44325` |
| D6 | Ajustes J1–J4 del comparador y J5–J10 de los formularios (títulos, avisos, «Guardar y agregar otra deuda» solo en el alta). | `12818:21054`, `12822:21800` |
| D7 | Tarjeta: «Descartar deuda» → «Eliminar» (J11). | Frames de la sección Propuesta |
| D5 | «Mis deudas» en Ruta → Resumen. **Pasar el link del frame:** el que fue en el correo (`3361:1601`) abre la página completa. | Por definir |

**Preguntas para Iván:**
1. ~~La tarjeta sin lápiz conserva «Descartar deuda»?~~ **Resuelto por José Miguel (J11):** la tarjeta dice «Eliminar · Ver detalles».
2. Sin «Descartar deuda», ¿cómo queda el pie del detalle?
   - Por confirmar: [Confirmar] + «Guardar pendiente».
   - Confirmada: «Quitar confirmación».
   - Confirmada con faltantes: [Completar datos] + «Quitar confirmación».
3. «Revisar deudas pendientes» de `RouteConsideredScreen` (Ruta con pendientes): ¿también pasa a «Mis deudas»?

## Desarrollo (Kabeli)

### Back · PR 1: «Quitar confirmación» (no depende de Diseño, se empieza en la mañana)

**Hecho en back-walvy#474, mezclado a `develop` el 2026-11-06 después de #468 (#468: develop al día y migración por par renumerada a `095`).** Trazabilidad en `metadata.confirmacionQuitadaAt`, sin migración. Hallazgo: `update()` reconfirmaba sola una deuda manual con registro básico, así que corregirla con el lápiz habría deshecho «Quitar confirmación». Ahora la marca lo impide, y `confirm` la borra. Front (F2) en front-walvy#412: enlace + modal en el detalle de la confirmada. El modo completar ya llama a `confirm` para cualquier deuda que queda completa (el comentario de `CaptureManualSheet` dice «solo detectadas», pero el código no filtra), así que una manual sin confirmación se reconfirma al completarla.

- [ ] `POST /debts/:id/remove-confirmation` (nombre a cerrar). Solo desde `confirmed`: rechaza `dismissed`, cerrada y sobrante de duplicado. Efecto: `confirmationStatus = unconfirmed`.
- [ ] Limpiar `reviewDeferredAt`. Si la deuda se guardó pendiente antes de confirmarla, no tiene que caer en «Deudas pendientes» (HU-1).
- [ ] Conservar datos, pagos y decisiones de duplicado por par.
- [ ] Trazabilidad: guardar la fecha en una columna nueva (`confirmation_removed_at`, migración `095`) o dejarlo para después. Se decide al empezar.
- [ ] `debtFingerprint` + `confirmationStatus`: el rollback de una simulación aceptada se invalida al confirmar, quitar la confirmación o descartar.
- [ ] `route-eligibility.rule.ts`: la confirmación se evalúa **antes** que la continuidad, igual que el cierre. Prueba: una deuda por confirmar nunca queda «activa», aunque la columna diga `activa`.
- [ ] Tests de servicio, controlador y regla. Contrato en `docs/api/debts/debts.md`.

### Back · PR 2: FLOW-M04-022, continuidad de la Ruta (contrato vigente)

- [ ] **Antes de codificar:** leer FLOW-M04-022 y TR-M04-118 a 124. Cerrar dos puntos:
  - **Reincorporación (HU-2):** una deuda que vuelve a confirmarse con la Ruta activa, ¿entra como `activa` sin el evento de activación? Hoy la continuidad es por deuda, y una deuda reconfirmada llega con `previousEligibility = pendiente_confirmacion`, no `activa`.
  - **Deuda nueva** confirmada con la Ruta activa: mismo caso.
- [ ] Persistir en el writer (`evaluationChangesOf`) `route_eligibility_status`, `functional_debt_state` y `route_activation_allowed`.
- [ ] Verificar `chk_debt_route_activation_guardrail`: `route_activation_allowed = true` exige `confirmed`, `minimum_data_ready` y `pressure_rule_met`. Revisar que `pressure_rule_met` se persista igual, o el writer va a fallar.
- [ ] Con esto, M06 (`loadLinkedRouteActive`) empieza a ver la Ruta activa: correr los tests de `payment-tracking`.
- [ ] Usuarios de `qa` que ya activaron (`route_activated_at` con el estado perdido): decidir si se recuperan con un backfill o se reactivan a mano.
- [ ] Reproducir el caso de la Fase 0: activar, volver a leer y que siga `activa`.

**Base de las ramas de back:** si #468 todavía no está en `develop`, las dos salen de `fix/bug-124-back-unificado`, porque tocan `debts.service.ts` y la regla de duplicados. Se mueven a `develop` cuando #468 entre.

### Front · un PR (con los frames de Iván; la tarde)

- [ ] F1 · **Hecho en front-walvy#412 (2026-11-06, base develop), espera el OK de José Miguel.** Menú «Editar / Eliminar» (13048:22278), detalle con borde teal e ícono de Figma (13060:24121), «Confirmar deuda». Sin «Quitar confirmación», que espera el back. Nota original: **Propuesta de Iván (2026-11-06): menú de tres puntos con «Editar» / «Eliminar» (y quizá «Quitar confirmación») en vez de lápiz + papelera. Espera el OK de José Miguel en la reunión.** No hay componente de menú en el front: hay que hacer uno anclado al botón (Modal transparente + posición medida), con área táctil de 44 pt y `accessibilityLabel` «Opciones de la deuda». Si no se aprueba: lápiz + papelera (reusar `trash-can-xmark.png`, igual que `ManualDebtRow`). La papelera abre el modal de descarte actual. Sale el enlace «Descartar deuda» del pie del detalle; la tarjeta lo conserva, salvo que Iván diga otra cosa.
- [ ] F2 · «Quitar confirmación» en el detalle de una confirmada, con modal → `POST /debts/:id/remove-confirmation` → recarga; la deuda aparece en «Por confirmar».
- [ ] F3 · «Mis deudas» en todas las variantes de Resultado (hoy «Revisar deudas» solo existe en Atención), hacia `debts-review` sin `captura=1` y sin reiniciar el onboarding.
- [ ] F4 · «Mis deudas» en Ruta → Resumen (`DebtRouteScreen.tsx`).
- [ ] F6 · Ajustes de copy J1, J2, J5, J6, J8 y J10, y «Eliminar» en la tarjeta (J11). No dependen de frames nuevos: se pueden hacer en la mañana.
- [ ] F7 · J9: «Guardar y agregar otra deuda» solo en el alta. Verificar primero qué hace hoy.
- [ ] F8 · J3: fecha en el comparador, cuando Iván defina cuál y con qué rótulo.
- [ ] F5 · Método en `api/debtsService.ts` y tests de cada acceso.
- [ ] Trabajar en un worktree: el checkout de front está en `feature/front-release-006-a-main`, de otra sesión.

**Prueba en simulador:** el endpoint nuevo no va a estar en `qa` mañana. Para probar de punta a punta hay que levantar el back local con la rama del PR 1, o probar en `qa` después del merge. Los tests unitarios cubren mientras tanto.

## Orden del día

1. **Primera hora:** pasarle a Iván la lista D1–D7 con las preguntas 2 y 3. El correo a José Miguel espera a que esté el diseño. En Jira: dar el OK a Walvy para propagar BUG-73 y las reglas de duplicados.
2. **Mañana:** Back PR 1, y en front los ajustes de copy F6 (no dependen de Diseño). En paralelo, leer FLOW-M04-022 para el PR 2.
3. **Tarde:** Front con los frames de Iván. Si no llegan, F3 y F4 se pueden hacer con «Mis deudas» como texto, porque no dependen del diseño nuevo. Después, Back PR 2.
4. **Fuera de mañana:** Ruta sin condiciones y efecto en M06 (delta de José Miguel).
