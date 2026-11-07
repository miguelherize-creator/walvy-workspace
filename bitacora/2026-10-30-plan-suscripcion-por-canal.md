# Plan de trabajo: suscripción por canal

Para coordinar con Jeannine. Estado al 2026-10-30, verificado contra el código de walvy-org/walvy-app-backend#167 (`76f6667`) y walvy-org/walvy-app-frontend#134 (`b0dc897`).

La web es la entrada principal de los leads. Las tiendas son obligatorias para quien llega directo a la app. La app **nunca** manda a pagar a Flow: quien paga en la web entra a la app con su cuenta ya pagada.

Marcas: ✅ existe · 🟡 parcial · ❌ falta. Responsables: **Kabeli**, **Walvy** (Jeannine / José Miguel), **Erick** (consolas, AWS), **Luis** (Odoo).

## 1. Web (Flow): llega desde afuera

**Captación y contratación**

| Paso | Estado | Qué falta | Responsable |
|---|---|---|---|
| Presentar beneficios y planes mensual / anual | ❌ | No hay web de captación (Expo tiene destino web, pero no se construyó). Precios definidos (decisión 5); falta la regla del precio de lanzamiento | Web: **a definir**. Lanzamiento: Walvy |
| Seleccionar el plan | 🟡 | El backend lista los planes; falta la pantalla web | Web: a definir |
| Crear cuenta o recuperar una existente | 🟡 | Backend listo (registro, recuperar contraseña); falta la pantalla web | Web: a definir |
| Aceptar Términos y Política de Privacidad | 🟡 | Backend listo (aceptación legal versionada); falta la pantalla web | Web: a definir |
| Verificar correo con código | 🟡 | Backend listo (el registro queda pendiente de verificación); falta la pantalla web | Web: a definir |
| Autorizar suscripción y medio de pago en Flow | ❌ | Hoy es un cobro único. Falta: cliente en Flow, registro de tarjeta, suscripción recurrente con 30 días de prueba o sin prueba según `trialEligible` (decisión 3) | Kabeli. Planes recurrentes creados en Flow: Walvy |
| Backend confirma y registra los 30 días | 🟡 | Bandeja, cola y worker listos. Falta asociar los cobros recurrentes por `flowSubscriptionId` (hoy se asocian por correo) | Kabeli |

**Uso del producto**

| Paso | Estado | Qué falta | Responsable |
|---|---|---|---|
| Confirmación con enlaces a App Store y Google Play | ❌ | Pantalla web | Web: a definir |
| Iniciar sesión en la app con la cuenta de la web | ✅ | — | — |
| La app reconoce la cuenta pagada | ✅ | `/subscriptions/me` lee la fuente web | — |
| Cobro mensual, rechazo, gracia de 7 días, vencido | ❌ | Depende de la suscripción recurrente. La gracia se toma del #164 | Kabeli |
| Cancelar | 🟡 | El backend cancela al fin del período. Falta definir dónde cancela una suscripción web: en la web o también en la app | Walvy decide, Kabeli implementa |

## 2. App iOS (App Store): llega directo a la app

| Paso | Estado | Qué falta | Responsable |
|---|---|---|---|
| Descargar, crear cuenta, verificar correo, aceptar términos | ✅ | El registro guarda el canal `ios_app` | — |
| Ver planes | 🟡 | La pantalla existe, pero **hoy abre el pago de Flow**: hay que sacarlo | Kabeli (#134) |
| Comprar en App Store, con o sin prueba | ❌ | Compras integradas en la app (no hay librería instalada). Dos productos por plan, con y sin oferta de 30 días (decisión 3) | App: Kabeli. Productos y ofertas en App Store Connect: Erick |
| Backend verifica la compra y da acceso | ✅ | Falta `APPLE_APP_ID` en producción | Erick |
| Renovación, cancelación y reembolso por notificación | ✅ | Falta configurar la URL de notificaciones en App Store Connect | Erick |
| Conciliación periódica con Apple | ❌ | Comprometida con José Miguel | Kabeli |
| Cancelar | 🟡 | Se cancela en la tienda; el backend rechaza cancelar una suscripción de tienda. Falta que la app lleve a la tienda | Kabeli |

## 3. App Android (Google Play): llega directo a la app

Igual que iOS, con estas diferencias:

| Paso | Estado | Qué falta | Responsable |
|---|---|---|---|
| Comprar en Google Play, con o sin prueba | ❌ | Compras integradas en la app. Plan base con oferta de prueba; la app elige la oferta según `trialEligible` | App: Kabeli. Productos y ofertas en Play Console: Erick |
| Backend verifica la compra | 🟡 | El cliente de la API de Google Play no está configurado: falta la cuenta de servicio | Cuenta: Erick. Integración: Kabeli |
| Notificaciones de Google | 🟡 | El endpoint existe; falta el tema de Pub/Sub con envío al backend | Erick |
| Reembolsos | ❌ | Consulta de compras anuladas | Kabeli |

## 4. Empresas (B2B, Odoo)

Las tres operaciones de Luis, frente a lo que ya existe:

| Operación | Estado | Qué se reutiliza | Qué falta | Responsable |
|---|---|---|---|---|
| Odoo → Backend: contratos, pagos, licencias, renovaciones, estados | ❌ | Origen `b2b` del acceso (ya existe en el modelo, nada lo escribe). Tabla `company_benefit_contract` (sin código). Idempotencia por canal + identificador, como en la bandeja de pagos | Endpoint, licencias, ids de Odoo, estado del pago | Contrato y backend: Kabeli. Envío desde Odoo: Luis |
| Odoo → Backend: beneficiarios (altas, bajas, cambios) | ❌ | Tabla `company_eligible_employee` (sin código) | Endpoint, estado activo / baja, fecha de baja, id de Odoo | Kabeli / Luis |
| Invitación al beneficiario | ❌ | Tabla `benefit_invitation` (sin código) | Definir quién envía el correo: Walvy u Odoo | Walvy decide |
| El beneficiario entra a la app | 🟡 | Registro e inicio de sesión. Sin trial (decisión 3) | Vincular la cuenta con la nómina por correo y darle el acceso de la empresa | Kabeli |
| Backend → Odoo: activación | ❌ | — | URL y campos que espera Odoo, y los reintentos si no responde | Formato: Luis. Envío: Kabeli |
| Autenticación entre los dos sistemas | ❌ | — | API key, firma u OAuth, en ambos sentidos | Kabeli + Luis. Credenciales en Secrets Manager: Erick |

Además, de Walvy: los planes recurrentes creados en Odoo y el usuario técnico.

## Decisiones abiertas

| # | Tema | Estado |
|---|---|---|
| 1 | Un rechazo de Flow: ¿bloquea o deja reintentar? | Abierta |
| 2 | Cambio de plan: propuesta de aplicarlo al fin del período, sin prorrateo, solo en el canal donde paga | Propuesta, sin confirmar |
| 3 | Trial: uno por correo, en todos los canales; B2B sin trial | ✅ Resuelta (2026-10-29) |
| 4 | Quién construye la web de captación | Abierta |
| 5 | Precio comercial: Pro Mensual $6.990, lanzamiento $4.990/mes, Pro Anual $59.880 (Walvy, 2026-10-30). En el back son `PLAN_PRO_MONTHLY_PRICE` y `PLAN_PRO_ANNUAL_PRICE` (configuración, hoy 5.000 / 50.000 por defecto). Falta definir cómo funciona el lanzamiento (para quién, por cuánto tiempo, en qué canales) y configurarlo en Flow | Parcial |
| 6 | Cómo probar cobros recurrentes (el sandbox de Flow no los tiene) | Abierta |
| 7 | Dónde cancela una suscripción web: ¿también desde la app? | Abierta |
| 8 | Mismo correo como cuenta personal y en la nómina de la empresa | Abierta (Jeannine) |
| 9 | Quién envía la invitación B2B | Abierta |

## Precio de lanzamiento y App Store (en pausa)

Preguntas a Walvy, sin respuesta al 2026-10-30:

1. ¿El lanzamiento ($4.990) es para quien contrata antes de una fecha, o dura N meses y después sube?
2. ¿Empieza después de los 30 días de prueba?
3. Con el mensual a $4.990, el anual ($59.880 = 12 × $4.990) no ahorra nada, y la app mostraría «Ahorra 0 CLP al año», porque ese texto lo calcula `subscription-seed.service.ts`. ¿El anual también tiene precio de lanzamiento?
4. ¿Aplica igual en la web, en App Store y en Google Play?

**Restricción de App Store:** cada producto admite una sola oferta de introducción, y de un solo tipo (prueba gratis, pago rebajado por período o pago por adelantado). Si la prueba de 30 días usa esa oferta, no se puede encadenar «gratis → $4.990 por N meses → $6.990». Google Play sí admite ofertas en varias etapas, y Flow puede usar la prueba más un cupón (por confirmar). La salida que funciona en los tres canales es que el lanzamiento sea **el precio base**: $4.990 mientras dure; al terminar, los nuevos pagan $6.990 y los existentes conservan su precio. Funciona solo si la respuesta a la pregunta 1 es «antes de una fecha». Erick debe confirmarlo en App Store Connect, junto con que esos montos existan como precios en CLP de Apple.

**Foco acordado (2026-10-30):** solo la web. Que el flujo de `/dev/flow` funcione contra nuestro backend con la suscripción recurrente de Flow, y crear los planes en la cuenta Flow de Walvy.

## Orden propuesto

1. **Base (Kabeli, ya):** rama unificada del #167 con las piezas del #164, y sacar el pago con Flow de la app en el #134.
2. **Web recurrente con Flow (Kabeli):** suscripción, prueba, `trialEligible`, cobros, gracia. Necesita las decisiones 1, 2 y 6 y los planes creados en Flow.
3. **Compras en la app (Kabeli + Erick):** App Store y Google Play. Necesita los productos y ofertas en las consolas y la cuenta de servicio de Google.
4. **B2B con Odoo (Kabeli + Luis):** Kabeli propone el contrato de las tres operaciones, Luis lo revisa y después se implementa.
5. **En paralelo:** la web de captación, cuando se defina quién la hace (decisión 4). Usa los endpoints que ya existen más el pago del paso 2.
6. **Después del paso 3:** la conciliación con las tiendas y los reembolsos de Google.

## Prueba del flujo web contra el sandbox de Flow (2026-10-30)

Código en la rama del walvy-org/walvy-app-backend#167 (`.wt-back-walvy`), sin commit. Corrido en local contra el sandbox:

- **Flow valida que el correo exista:** rechaza casillas inexistentes con `email is not valid`. Para pruebas hace falta un correo real.
- **Flow rechaza un `externalId` repetido** y no permite buscar por él. Se corrigió: el cliente se crea con `<cuenta>:<intento>`.
- **Bloqueante:** `customer/register` responde `7001 Commerce has not automatic charge contract`. El comercio tiene que tener contratado el **cargo automático** de Flow. Pasa en nuestro sandbox y va a pasar en la cuenta de Walvy si no lo tiene. Hasta que Flow lo active no se puede registrar la tarjeta ni crear la suscripción.
- Planes `pro_monthly` (6.990, mensual) y `pro_annual` (59.880, anual) creados en el sandbox, con trial 0 en el plan (el trial lo decide el backend por suscripción).
- El aviso del cobro recurrente necesita una URL pública (túnel o qa); no se probó.
- **Resuelto el mismo día:** Miguel activó el cargo automático en el sandbox. Recorrido completo en local: registro de tarjeta en Webpay OneClick (integración), vuelta de Flow por el navegador a `/subscriptions/return`, suscripción `sus_s982d9c1c1` en trial de 30 días (Flow `status 2`), fuente web `trialing` hasta el 29-11, `trialEligible` pasa a `false`, «Ya registré la tarjeta» idempotente, otro checkout bloqueado con 409 y la cancelación queda en Flow con `cancel_at_period_end=1` y sin próximo cobro.
- **Corregido (`7e5f3e8d`):** al cancelar, el acceso termina en el `cancel_at` de Flow y no en el `next_invoice_date`, que en prueba es un día después. **Corregido también:** las fechas de Flow (hora de Chile sin offset) se leen en `America/Santiago` aunque el servidor corra en UTC.
- **Pendiente para Walvy:** confirmar o contratar el cargo automático en su cuenta de producción.
