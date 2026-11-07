# M04 · «Revisar confirmación»: plan

M04 = Ruta Despeje (numeración del cliente). Origen: correo de José Miguel (2026-11-04), en respuesta a «¿qué hace un usuario que confirmó una deuda por error?». Código revisado en `origin/develop` el 2026-11-05.

## Qué pide Producto

Separar tres decisiones:

| Acción | Significa | Efecto |
|---|---|---|
| Confirmar deuda | Estoy seguro de que es mía | `unconfirmed → confirmed` (existe) |
| Descartar deuda | Estoy seguro de que no es mía | `→ dismissed` (existe, M04-RGL-007) |
| **Revisar confirmación** | La confirmé, pero ahora tengo dudas | **`confirmed → unconfirmed`** (nuevo) |

Tres accesos, todos a la **misma** pantalla «Revisa tus deudas», sin un flujo aparte:

1. **Revisa tus deudas:** acción «Revisar confirmación» sobre una deuda confirmada.
2. **Resultado:** botón «Revisar deudas», junto a «Cargar nuevo documento», sin reiniciar el onboarding.
3. **Ruta Despeje → Resumen:** botón «Revisar deudas».

Efectos que pide:

- **Ruta activa que sigue siendo válida:** se recalcula sin esa deuda y conserva su historia.
- **Ruta que queda sin sustento:** ni se cierra ni muestra la proyección vieja. Queda «temporalmente en revisión».
- **M06:** el compromiso, los pagos y el historial se conservan, pero dejan de alimentar la Ruta. Falta el contrato M04→M06; hoy solo existe M06→M04 (INT-M06-05/06).

## Qué hay hoy en el código

| Pieza | Estado | Dónde |
|---|---|---|
| Transición `confirmed → unconfirmed` | ❌ No existe. `confirm`, `defer` y `dismiss` sí. | `back-walvy/src/debts/services/debts.service.ts` |
| La Ruta se recalcula en cada lectura | ✅ Síncrono, con las deudas actuales | `route.service.ts` → `evaluateAndPublish` |
| El plan de pago excluye las no confirmadas | ✅ `planSnowball` filtra `confirmed && !closed` | `snowball-plan.rule.ts` |
| El momento de activación no se pisa | ✅ `user_financial_profile.route_activated_at`, con `chk_ufp_route_activated_at` | `route.service.ts` → `publish` |
| El rollback de la simulación se invalida si cambian las deudas | 🟡 Cobertura parcial de `debtFingerprint`; hay que ver si incluye la confirmación | `route.service.ts` → `invalidateRollbackIfDebtsChanged` |
| «Revisar deudas» en Resultado | 🟡 Solo en la variante Atención sin pendientes. Falta en En Control y en las demás. | `front-walvy/expo/features/debts/ui/DebtResultScreen.tsx` |
| «Revisar deudas» en Ruta → Resumen | 🟡 Solo «Revisar deudas pendientes», cuando hay pendientes | `RouteConsideredScreen.tsx`, `DebtRouteScreen.tsx` |
| Estado de Ruta «en revisión» | ❌ No existe. `RouteState` = `no_activada \| activa \| cerrada`, y la base lo fija con `chk_ufp_route_state`. | `domain/vocabulary.ts`, migración `037` |

### Resultado de la Fase 0 (2026-11-05)

Se reprodujo con una prueba temporal sobre `runDebtEvaluation` y `evaluationChangesOf`: se activa la Ruta, se aplica a la deuda lo que persiste el writer y se vuelve a leer. Después se borró la prueba.

| Paso | Elegibilidad / estado de Ruta |
|---|---|
| Antes de activar | `elegible` / `no_activada` |
| `POST /debts/route/apply` (con el evento) | `activa` / `activa`, con `activatedAt` |
| Siguiente `GET /debts/route/current` | **`elegible` / `no_activada`** |
| Deuda vuelta a por confirmar (columna sin escribir, como hoy) | `pendiente_confirmacion` / `no_activada`, plan vacío |
| Deuda vuelta a por confirmar con `route_eligibility_status = 'activa'` | **`activa` / `activa`**, `activationAllowed = true`, plan vacío |

**1. Una Ruta activa no se sostiene entre lecturas.** La continuidad de la regla lee `debt.route_eligibility_status`, pero el writer no la persiste: guarda presión, completitud, cierre y prioridad, nada de Ruta. `GET /route/current` corre sin el evento, vuelve a `elegible` y `publish` reescribe `route_state = 'no_activada'` en el perfil. Solo `route_activated_at` sobrevive, porque `publish` nunca lo pisa. Es el pendiente abierto **FLOW-M04-022 · persistir `elegible→activa` y el momento inicial** en back-walvy#189: un pendiente conocido, no un defecto nuevo. Las pruebas de continuidad pasan porque arman la deuda con `routeEligibilityStatus: 'activa'` ya puesto.

**2. Cuando se arregle el punto 1, «Revisar confirmación» va a necesitar un cambio en la regla.** Con la columna en `activa`, la continuidad se evalúa antes que la confirmación: la deuda sigue «activa» con el plan vacío, que es justo la «proyección silenciosa» que José Miguel pide evitar. Además devolvería `activationAllowed = true` sobre una deuda no confirmada, lo que `chk_debt_route_activation_guardrail` rechaza si alguna vez se persiste. La regla tiene que mirar la confirmación antes que la continuidad, igual que ya mira el cierre.

**3. M06 nunca ve una Ruta activa.** `payments.service.ts` → `loadLinkedRouteActive` pregunta `debt.routeEligibilityStatus === 'activa'`, así que con la columna sin escribir siempre devuelve `false`. Se arregla con el punto 1.

**4. El rollback de la simulación no detecta cambios de confirmación.** `debtFingerprint` usa id, saldo, mínimo, estado y posible cierre, sin `confirmationStatus`. Hoy ya pasa con «Descartar»: descartar una deuda después de aceptar una simulación no invalida el rollback. La Fase 1 debe sumar `confirmationStatus` a la huella. Al cambiar la huella, cada simulación aceptada invalida su rollback una vez en la próxima lectura; antes de mezclar hay que confirmar si eso importa con los datos de `qa`.

**Qué cambia en el plan:**
- El caso «la Ruta sigue siendo válida» funciona hoy por la razón equivocada: la Ruta nunca queda activa, así que no hay nada que preservar. Recién se vuelve real cuando se cierre FLOW-M04-022.
- La Fase 3 (Ruta «en revisión») depende de FLOW-M04-022. Primero hay que persistir la activación por deuda.
- La Fase 1 suma dos tareas: `confirmationStatus` en `debtFingerprint`, y una prueba que fije que una deuda por confirmar no queda «activa».

## Plan por fases

### Fase 0 · Verificar ✅ (2026-11-05)

Resultado arriba. Pendiente: decidir con el equipo cuándo se cierra FLOW-M04-022 (back-walvy#189), porque la Fase 3 depende de eso.

### Fase 1 · Back: la transición (M, depende del contrato)

- [ ] `POST /debts/:id/review-confirmation` (nombre a confirmar): solo desde `confirmed`. Rechaza `dismissed`, una deuda cerrada y una que sobró por duplicado.
- [ ] Efecto: `confirmationStatus = unconfirmed`. No borra datos, pagos ni decisiones de duplicado por par (#468).
- [ ] La Ruta, el Resultado y la simulación se recalculan en la siguiente lectura, porque el recálculo ya es síncrono. Hay que verificar el rollback de la simulación (Fase 0).
- [ ] Sumar `confirmationStatus` a `debtFingerprint`, para que el rollback de una simulación aceptada se invalide al confirmar, revisar o descartar.
- [ ] Prueba que fije que una deuda por confirmar no queda «activa», aunque la columna diga `activa`: la confirmación va antes que la continuidad en `route-eligibility.rule.ts`.
- [ ] Tests de servicio y de controlador, y contrato en `docs/api/debts/debts.md`.
- [ ] Va en una rama nueva desde `develop` **después de mezclar #468**, porque toca `debts.service.ts`.

### Fase 2 · Front: los tres accesos (M, depende de Diseño y del copy)

- [ ] **Revisa tus deudas:** «Revisar confirmación» en la deuda confirmada, con un modal de confirmación (copy pendiente). Al aceptar, la deuda pasa al grupo «Por confirmar».
- [ ] **Resultado:** «Revisar deudas» en todas las variantes, no solo en Atención, hacia la Revisión sin reiniciar el onboarding.
- [ ] **Ruta → Resumen:** «Revisar deudas» secundario, junto a «Cargar nuevo documento».
- [ ] Tests de cada acceso y prueba en simulador contra `qa`.

### Fase 3 · Ruta «en revisión» (L, bloqueada)

- [ ] Contrato: cuándo una Ruta queda «sin sustento», qué ve el usuario y cómo sale de ese estado.
- [ ] Diseño: la Ruta en revisión (Resumen, Plan, Avance).
- [ ] Back: nuevo estado o código de razón, migración de `chk_ufp_route_state` y continuidad al reconfirmar sin pedir una activación nueva.
- [ ] Front: las pantallas de Ruta en ese estado.
- Depende de **FLOW-M04-022** (back-walvy#189): sin persistir la activación por deuda no hay Ruta activa que poner «en revisión».

### Fase 4 · M04 → M06 (M, bloqueada)

- [ ] Contrato M04→M06: qué pasa con un compromiso vinculado a una deuda que vuelve a «Por confirmar».
- [ ] Implementación según el contrato. Hoy M06 ya conserva el compromiso y los pagos; falta que deje de alimentar la Ruta, lo que depende del hallazgo sobre `loadLinkedRouteActive`.

## Lo que necesitamos de otros

| Quién | Qué | Bloquea |
|---|---|---|
| Walvy (José Miguel / PMO) | Regla y TR de la transición `confirmed → unconfirmed`; contrato M04→M06; definición de «Ruta sin sustento» | Fases 1, 3 y 4 |
| Diseño (Iván) | Dónde va «Revisar confirmación» en nuestra tarjeta, que hoy tiene «Descartar deuda · Ver detalles» (el mockup de JM pone un botón entero); el modal; la Ruta en revisión | Fases 2 y 3 |
| Producto | Copy del botón, del modal y del aviso después de revisar | Fase 2 |

## Historias enviadas a José Miguel para validar

Reemplazan las preguntas sueltas. Ver `2026-11-05-respuesta-jm-revisar-confirmacion.md`.

- **HU-1:** una confirmada revisada pasa a «Por confirmar», no a «Pendientes», sin borrar datos. **Implementación:** limpiar `reviewDeferredAt` en la transición. `confirm()` no lo limpia, así que una deuda que se guardó pendiente y después se confirmó caería en «Deudas pendientes».
- **HU-2:** la Ruta se recalcula sin esa deuda y conserva su activación; al reconfirmarla vuelve al plan sin una nueva activación. Depende de FLOW-M04-022.
- **HU-3:** la deuda manual se revisa igual que la detectada.
- **Trazabilidad:** decisión nuestra. Se guarda la fecha de la revisión en una columna; no se le pregunta a Producto.

## Orden sugerido

1. Mezclar #468 (back) y llevar el front de BUG-124 a `qa`.
2. Fase 0, en paralelo con el pedido de contrato y diseño.
3. Fases 1 y 2, cuando estén el contrato de la transición y los frames.
4. Fases 3 y 4, cuando Walvy defina la Ruta en revisión y el contrato M06.

## Seguimiento

- **2026-11-05, acuerdos con José Miguel:** «Mis deudas», «Quitar confirmación», lápiz + papelera; FLOW-M04-022 es implementación pendiente. Queda abierto Ruta sin condiciones y M06. Plan del día siguiente: `2026-11-06-plan-quitar-confirmacion.md`.
