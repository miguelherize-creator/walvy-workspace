# Release 007 → main → walvy-org

Suscripción y pagos multicanal. Rama `release-007` en KabeliDev/back-walvy y KabeliDev/front-walvy, cortada de `origin/main` el 2026-10-24 (back `6cc6339`, front `4e7ea2d`), igual que `release-006`. Seguimiento funcional y matriz M02: KabeliDev/front-walvy#308.

## Recorrido

1. **Trabajo en `qa`** (PRs ya mezclados, 2026-10-16): la tabla de abajo.
2. **`release-007` desde `origin/main`**, sin merge de qa: se copiaron los archivos de suscripción desde qa y, en los archivos compartidos con otros features (auth, users, app-entities, dev.controller, package.json), solo los hunks de suscripción. Front: cherry-pick de #300, #303 y #304.
3. **Limpieza para el cliente**: cada rama quedó en un solo commit conventional con IDs de regla (M2-V68..V83), sin `#NN` ni trailers de cherry-pick; docs sin nombres internos; `subscriptions.md` con los 13 endpoints (incluye App Store y Google Play).
4. **PR espejo en walvy-org (draft)**: rama rehecha sobre el `main` de walvy-org (diverge del nuestro en ~433 archivos), probada contra sus dependencias y su cadena de migraciones.

## PRs trabajados en qa

| PR | Qué hizo |
|---|---|
| [KabeliDev/back-walvy#344](https://github.com/KabeliDev/back-walvy/pull/344) | Acceso multicanal: `billing_sources`, `billing_events` (bandeja única, reemplaza `flow_callback_inbox` de BUG-22) y `purchase_intents`. Flow con cola y worker, Apple y Google, atribución de canal, trial 0 por defecto, admisión (cambio de plan y reactivación pasan), `/dev/flow` |
| [KabeliDev/front-walvy#300](https://github.com/KabeliDev/front-walvy/pull/300) | El registro envía `registrationChannel` (`ios_app` / `android_app`) |
| [KabeliDev/front-walvy#303](https://github.com/KabeliDev/front-walvy/pull/303) | Rehabilita Mi suscripción (estaba «en construcción» desde #99) y estado «Aún no tienes un plan» (M2-V68) |
| [KabeliDev/front-walvy#304](https://github.com/KabeliDev/front-walvy/pull/304) | Vistas cancelada y vencida; se retira «Actualizar forma de pago» (M2-V82, M2-V83) |
| [KabeliDev/back-walvy#388](https://github.com/KabeliDev/back-walvy/pull/388) | La vuelta de Flow muestra el resultado antes de abrir la app |

## PRs de release y de walvy-org

| Repo | PR | Base | Estado |
|---|---|---|---|
| Back | [KabeliDev/back-walvy#417](https://github.com/KabeliDev/back-walvy/pull/417) | `release-007` | Abierto, un commit `546d551` |
| Front | [KabeliDev/front-walvy#344](https://github.com/KabeliDev/front-walvy/pull/344) | `release-007` | Abierto, un commit `a4b496e` |
| Back | [walvy-org/walvy-app-backend#167](https://github.com/walvy-org/walvy-app-backend/pull/167) | `main` de walvy-org | Draft, rama `feature/suscripcion-multicanal` (`af848de`) |
| Front | [walvy-org/walvy-app-frontend#134](https://github.com/walvy-org/walvy-app-frontend/pull/134) | `main` de walvy-org | Draft, rama `feature/suscripcion-estados` (`b0dc897`) |

Respaldo en KabeliDev: `feature/release-007-suscripcion-walvy` (back) y `feature/suscripcion-estados-walvy` (front).

## Decisiones al armarlo

- **No entra** `flow_callback_inbox` ni su migración (BUG-22): la reemplaza `billing_events`.
- **No entra** el registro legal de PD-CTRL-37 (`legalPresentedAt`, `channel`, `appVersion`): está en qa pero no en main; va en otra release.
- Migraciones `1786000082000` (acquisition_attribution) y `1786000083000` (multicanal), probadas arriba/abajo/arriba contra la cadena de `main` (72) y la de walvy-org (45).
- En walvy-org: `@aws-sdk/client-sqs` alineado a `^3.1149.0`; stage `billing-worker` con `public.ecr.aws/lambda/nodejs:22` (su API corre en Node 24, confirmar con Erick); el e2e `payment-consistency` se adaptó al flujo de worker y pasa contra Postgres.

## Verificación

| | Back | Front |
|---|---|---|
| release-007 | tsc limpio, 335 tests (37 suites) | tsc 0, 976 tests (115 suites) con deps de main |
| walvy-org | tsc limpio, 335 tests, e2e de pagos 2/2 | tsc 0, 987 tests (119 suites) con deps de su main |

## Pendientes

- **Coordinar con Erick** antes de sacar del draft: walvy-org/walvy-app-backend#164 (*subscription foundation*) crea `purchase_intents` con otro esquema y choca en 13 archivos. Diferencias: admisión (rechaza cualquier acceso vigente vs. solo el mismo plan), error de Flow (todo indeterminado vs. rechazo explícito cierra), trial (`B2C_TRIAL_ON_REGISTER` vs. `TRIAL_DAYS_DEFAULT`), gracia de 7 días (solo en #164), `effective_access` vs. `billing_sources`.
- **Orden de mezcla**: el front #134 depende del back #167 (el back de walvy-org rechaza `registrationChannel` hasta entonces).
- **Infra (Erick)**: `FLOW_CONFIRM_URL` y `FLOW_RETURN_URL` apuntan a `localhost:3000` en el CDK; variables de Apple y Google; cola y Lambda.
- **Mezclar** back#417 y front#344 en `release-007`.
- Worktrees locales para rehacer después de la conversación: `.wt-back-walvy`, `.wt-front-walvy`, `.wt-front-r007`.
