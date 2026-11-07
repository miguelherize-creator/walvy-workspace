# Reconciliación de walvy-app-backend #164 y #167

Para la sesión con Erick. Estado al 2026-10-29:

- **#164** (Erick, `feat/phase1-subscription-foundation`, `adb65b0`): abierto, listo para revisión desde el 20-oct, sin reviews.
- **#167** (Kabeli, `feature/suscripcion-multicanal`, `76f6667`): draft, actualizado el 29-oct.

El CI del #167 falla por 4 vulnerabilidades altas (`body-parser`, `follow-redirects`, `multer`). **Ya están en el `main` de walvy-org con las mismas versiones**: no las introduce el #167. Las corrigen los PR de dependabot abiertos.

## Qué resuelve cada uno

Los dos atacan la misma etapa: **admitir un pago y no perderlo ni duplicarlo**. Pero cubren partes distintas.

| Pieza | #164 | #167 | Lectura |
|---|---|---|---|
| Recepción del aviso de pago | Webhook síncrono: consulta a Flow en la misma petición. Sin bandeja ni cola | Bandeja `billing_events` → cola SQS → worker (Lambda). El aviso se guarda antes de responder | **Manda #167.** Es la arquitectura aprobada por José Miguel el 29-oct (monolito + SQS/Lambda) |
| Canales | Flow web | Flow, App Store, Google Play | #167 |
| Cobro recurrente de Flow | Asociado por **correo del pagador** | Igual hoy; el ajuste a `flowSubscriptionId` está pendiente en los dos | Pendiente en ambos |
| Admisión de la compra | `purchase_intents` con **clave de idempotencia + hash de la solicitud**, `commerce_order` única, estados `created / provider_pending / provider_unknown / confirmed / failed / expired / cancelled`, `expires_at` | `purchase_intents` con `origin`, `external_ref` y estados `open / completed / abandoned`; un intento abierto por cuenta | **Más completo en #164.** Hay que unificar: la misma tabla con dos esquemas no puede convivir |
| Snapshot comercial | `subscription_contracts`: monto, moneda, periodicidad, versión de catálogo, versiones legales, canal | — | **#164.** No existe en #167 |
| Acceso del usuario | `effective_access`: una fila por usuario (`access_status`, `effective_until`, `revision`). Creada, **sin poblar** | `billing_sources`: una fila por canal; `/me` elige la vigente al leer | **Complementarios, no duplicados.** `billing_sources` son las fuentes; `effective_access` puede ser la proyección que se recalcula al escribir una fuente |
| Gracia web | `WEB_FLOW_GRACE_DAYS` (7) con `grace_started_at` / `grace_until` en `subscriptions` | — | **#164.** En el modelo unificado conviene que viva en la fuente (`billing_sources`), no en la tabla legacy |
| Trial al registrarse | `B2C_TRIAL_ON_REGISTER` + marcas `b2c_trial_consumed_at` y `b2c_trial_registration_blocked_at` en `app_user` | `TRIAL_DAYS_DEFAULT=0` | **#164 es más robusto**: evita volver a dar trial a una cuenta borrada y recreada |
| Error al crear el pago en Flow | Cualquier error (incluido un 400) queda `provider_unknown` y **bloquea** nuevos cobros | El rechazo explícito cierra la orden; solo el timeout bloquea | **Decisión** (ver abajo) |
| Admisión con acceso vigente | Rechaza cualquier acceso vigente, **incluido el trial** | Rechaza solo el mismo plan; mensual → anual y reactivación pasan (M2-V80, M2-V82) | **Decisión** (ver abajo) |
| Validación de la respuesta de Flow | Exige `token`, `url` y `flowOrder` válidos; compara monto, moneda y orden | Valida la respuesta, no compara monto | **#164** |
| Vínculos | `payment_orders.purchase_intent_id`, `user_legal_acceptance.purchase_intent_id` | — | **#164** |
| Atribución de canal | — | `acquisition_attribution` (`ios_app` / `android_app`) | **#167** |
| Pruebas | Invariantes de admisión en PostgreSQL y concurrencia con conexiones reales | e2e de consistencia de pagos, 337 unitarios | Sumar ambas |
| Migración | `1786000067000` | `1786000082000` y `1786000083000` | Unificar en una secuencia nueva después de `1786000066000` |

## Propuesta

**Una sola rama**, partiendo del #167 (que tiene la arquitectura aprobada) e incorporando lo del #164:

1. **`purchase_intents` unificada:** columnas del #164 (`idempotency_key`, `request_hash`, `commerce_order`, `provider_reference`, `provider_url`, `expires_at`, `contract_id`) más `origin` del #167, para distinguir web, Apple y Google. Estados del #164. Para las tiendas, `commerce_order` e `idempotency_key` se generan del lado del backend en el intent.
2. **`subscription_contracts`** del #164, referenciada desde el intent y desde la fuente.
3. **`effective_access`** del #164 como **proyección**: se recalcula en la misma transacción en que el worker escribe una fuente, y `/subscriptions/me` lee de ahí.
4. **Gracia** del #164, movida a la fuente: `billing_sources.grace_until`.
5. **Trial** con el mecanismo del #164 (`B2C_TRIAL_ON_REGISTER=false` y sus marcas), en lugar de `TRIAL_DAYS_DEFAULT`.
6. **`Idempotency-Key`** en el checkout, del #164.
7. **Validación de la respuesta de Flow** y **comparación de monto y moneda**, del #164, dentro del worker.
8. **Una migración** nueva que cree todo, después de `1786000066000`.
9. **Las pruebas de los dos.**

El #164 se cerraría a favor de esa rama, conservando la autoría de Erick en los commits que se porten, o se reescribe como PR base y el #167 se rehace encima. La diferencia es de orden, no de resultado.

## Decisiones para la sesión

1. **Error al crear el pago:** ¿un rechazo explícito de Flow (4xx con un motivo claro) bloquea al usuario 48 h, como en el #164, o lo deja reintentar, como en el #167? El #164 es más seguro ante un cobro doble. El #167 es mejor para el usuario si la tarjeta fue rechazada.
2. **Admisión con acceso vigente:** ¿se permite pagar otro plan teniendo uno vigente (mensual → anual)? La matriz M2-V80 lo pide. Con la suscripción recurrente de Flow, el cambio de plan iría por Flow y no por un segundo cobro.
3. **Trial:** ✅ **Resuelto** (2026-10-29, conversado con Jeannine por WhatsApp).
   - **Regla:** cada correo es una cuenta y cada cuenta tiene un solo trial de 30 días, en todos los canales. El trial es solo para quien contrata por su cuenta (Flow, App Store, Google Play). Si la cuenta ya tuvo acceso (prueba, pago o B2B), ningún canal le da otro: tendría que crear otra cuenta con otro correo. El acceso B2B nunca tiene trial; entra activo al activarse el beneficio. Cuenta personal y cuenta de empresa con correos distintos son independientes (tras una baja, la cuenta de empresa paga desde el primer mes).
   - **Implementación:** `TRIAL_DAYS_DEFAULT=0` (también en el SSM de qa y prod). El backend decide la elegibilidad: `/subscriptions/me` devuelve `trialEligible`, `true` solo si la cuenta nunca tuvo una fila en `billing_sources`. No hacen falta las marcas `b2c_trial_*` del #164. Flow: `trial_period_days` 30 o 0 en `subscription/create` (o un plan `_sin_trial`). Google Play: la app compra con la oferta de prueba o con el plan base. App Store: dos productos por plan, con y sin oferta de introducción, y la app muestra uno u otro.
   - **Fuera de alcance:** un Apple ID que ya usó la prueba con otro correo no recibe trial de Apple (más estricto que la regla); compra simultánea en dos canales en segundos.
   - **Pendiente:** confirmar `trial_period_days` por suscripción en el sandbox de Flow; configurar las ofertas en las consolas de Apple y Google con Erick; caso borde sin ruling: la empresa carga en la nómina el mismo correo que ya tiene plan personal (misma cuenta, el plan personal sigue cobrando: ¿aviso o cancelación automática?).
4. **Orden de trabajo:** ✅ **Resuelto**: una rama conjunta desde el #167. Walvy dejó el orden a criterio de Kabeli; se elige el #167 como base por la arquitectura aprobada y los tres canales.
5. **Quién porta qué:** ✅ **Resuelto**: Kabeli arma todo y deja la rama lista; Erick revisa, aprueba y mezcla.
