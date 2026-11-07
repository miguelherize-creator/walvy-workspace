# BUG-124 · Pendientes al 2026-11-03

M04 = Ruta Despeje (numeración del cliente). Base: comentario de José Miguel del 30-10 y lo hecho hasta hoy.

## Ya cerrado

- Estados y acciones, conexiones, BUG-73 y la unificación del 10 %: JM los dio por respondidos el 30-10.
- Avisos del sheet: capturas y comentario con las historias por formulario subidos. Falta el visto bueno de JM.
- PRs mezclados a `qa`: back-walvy#436, #445; front-walvy#380, #381.

> **2026-11-04:** comentario final publicado en BUG-124 (35212). Miguel lo editó y borró sus comentarios del 02-11 y 03-11. Al editarlo quitó todos los pendientes de Iván (sección B, conexiones del comparador, «Estado de pago:», erratas), es decir, ya están en Figma. El borrador original está en `2026-11-04-bug-124-comentario-final.md` y ya no coincide con lo publicado.

## 1 · Miguel: responder a José Miguel (destraba el resto)

Un solo comentario en BUG-124, con el texto ya redactado:

- [ ] **Precisión del 10 %:**
  - Identificadores confiables solo en tarjetas (BUG-129).
  - Datos faltantes ✅.
  - Decisiones previas, parcial: hoy por deuda.
  - Capital, cuota y plazo fuera del MVP.
  - Moneda: se agrega.
- [ ] **Acreedor manual:** alternativa **A** (texto libre + normalización en back).
- [ ] **Estado de Figma:**
  - Entregado: formularios (asterisco, amarillo, 4 copys) e informal (BUG-75).
  - Viene: comparador, D1, sección B y descarte.
  - D2 (registrar vs evaluar) queda resuelto con asterisco + amarillo.

## 2 · Iván: Figma pendiente

- [x] Comparador de duplicados M04: frame 12818:21054, con dos opciones y los atributos de la deuda. Falta dibujar sus conexiones en el diagrama: desde la tarjeta, y el retorno a la lista al confirmar o cancelar.
  - Alineado en front-walvy#403 (2026-11-04), junto con los últimos 4 dígitos del D1.
  - Diferencias con la app al 2026-11-04: la app tiene el subtítulo «Esta deuda podría estar duplicada.» y «Vence: …» bajo cada columna, que el frame no tiene. El texto de «Sí» también cambia: el frame dice «Quedará una sola deuda. La nueva se vincula a tu registro y no la suma total.» y la app, «Queda una sola: la nueva se vincula a tu registro y no suma al total.».
- [x] D1: deuda confirmada con faltantes, desplegada. Frame 12822:21177, «Estado 6 - Confirmada y Faltan datos», que es el caso 7 de nuestra tabla. La app ya coincide: badge en la tarjeta contraída y en la desplegada, solo «Saldo actual», sin estado de pago, «Completar datos» con borde y los links «Descartar deuda · Ver detalles».
  - Diferencias del Figma: en el «Estado 5» la fila dice «Estado:», no «Estado de pago:». El Figma muestra «Tarjeta de crédito 1234», con los últimos 4 dígitos, y la app no los muestra aunque el back ya manda `cardLast4`. Junto al chevron del Estado 6 hay una línea vertical suelta.
- [ ] Sección B en el diagrama: «Deudas detectadas, falta confirmación y completar información».
- [x] Descartar una deuda confirmada: «no corresponde» vs «pagada o cerrada» (M04-RGL-007).
  - 2026-11-04, Iván: el mismo «Descartar deuda» que las demás, en la fila y en el detalle, sin distinguir «pagada o cerrada». La app ya lo hacía.
  - Alineado en front-walvy#406 (`fix/bug-124-detalle-confirmada`, sobre develop con #404 y #405): en el detalle de una confirmada, «Completar datos» va con borde, y el estado de pago desconocido se muestra con raya. Probado en simulador contra qa.
  - El asterisco de «Próximo vencimiento» en «Completar datos» se queda: lo piden las variantes 2 y 3 del comentario del 11-03.
  - No se siguió: «Cuota» en ámbar (las cuotas no son dato material para el back) ni quitar el chip «Faltan N datos» del detalle (los frames de deudas sin confirmar sí lo llevan). Hay que confirmarlo con Iván.
- [ ] Reflejar lo que la app ya hace: «Estado de pago:», grupo «Deudas pendientes», detalle sin equis y retorno del lápiz al detalle.
- [ ] Corregir el typo «Cada senama» en 12822:22489.

## 3 · Kabeli (desarrollo), en este orden

1. [x] **Revisar y mezclar en `develop`:** front-walvy#400 (formulario según Figma) y #401 (saltar «Tus documentos» si la lectura sale limpia). Probar en simulador: alta, informal y lápiz.
   - 2026-11-04: #400, #401 y #403 (comparador y últimos 4 dígitos) mezclados a `develop` (94123126). #401 se puso al día con el recorte de BUG-91 antes de mezclar.
   - 2026-11-04: también en `develop` #404, #405 y #406 (detalle de la confirmada con faltantes), hasta e841a02c. Todo el front de BUG-124 está en `develop`; falta llevarlo a `qa`.
   - 2026-11-04: #400 probado en simulador contra `qa`, los cinco casos. Se sumó el detalle de la informal: «Compromiso de pago:» y «Cada cuánto lo pagas:», sin vencimiento. Espera el visto bueno del copy de JM.
2. [ ] **PR back: acreedor manual + moneda.** Depende del comentario de la sección 1.
   - Guardar «¿Con quién tienes esta deuda?» como acreedor al crear y al corregir.
   - `normalizarEmisor` para todos los tipos en `arePotentialDuplicates`.
   - Comparar `currency`.
3. [ ] **Decisión de duplicado por par (BUG-72):** tabla de pares + migración. Resolver A-B no cierra A-C.
   - 2026-11-04: back-walvy#466 (draft), apilado sobre #463. Tabla `debt_duplicate_decision`, migración `093` con backfill; front sin cambios. Falta mezclar y reejecutar el punto 4.
   - 2026-11-04: back-walvy#468, rama unificada `fix/bug-124-back-unificado` sobre develop (730cea40), en `.wt-back-unificado`. Junta #463 + #466 y #464 (equivale a #436 de qa). La migración por par pasa de `093` a `094` para no chocar con `093-ConfiguracionDePlataformaVersionada`. Se agregan plazo y capital inicial a la regla, cada uno solo si está en las dos deudas: si `installmentsTotal` difiere, o `principalInitial` difiere más del 10 %, no se propone el par (68211e7d). La cuota queda fuera: en tarjetas el campo guarda el pago mínimo, y en créditos se deduce de capital y plazo. 999 tests en verde; la única suite que falla (`debt-cycle-writer`, por `.at`) también falla en develop. Migraciones probadas en una base desechable, en orden y fuera de orden.
4. [ ] **Reejecutar TR-M04-067 / TC-M04-015** después de 2 y 3: manual-manual, manual-documento, documento-documento, varios pares, reingesta, idempotencia y doble conteo. Evidencia a BUG-72.
5. [x] **Descartar una deuda confirmada:** el diseño de Iván no agrega nada a lo que ya hacía la app. El cierre por pago sigue en la Ruta.

## 4 · Esperando a otros

- JM: visto bueno del copy de los avisos del sheet.
- JM (consultado por WhatsApp el 2026-11-04):
  - **Alcance de «Guardar pendiente»:** su redacción de TR-M04-062 habla de «revisión o completitud» y de no «revertir una confirmación»; la app lo ofrece solo en deudas por confirmar.
  - **Confirmar por error:** cómo vuelve atrás el usuario. Hoy no hay forma de desconfirmar; solo puede descartar.
  - Mientras tanto, no se cambia nada.
  - **2026-11-04, respuesta por correo:** propone «Revisar confirmación» (`confirmed → unconfirmed`) y «Revisar deudas» en Resultado y en Ruta → Resumen. Reemplaza la idea de «Guardar pendiente» en deudas confirmadas. Plan en `2026-11-05-m04-revisar-confirmacion-plan.md`.
- Walvy: propagar BUG-73 a TR-M04-059/061, y la precisión del 10 % a M04-RGL-008 / TR-M04-067.
- QA de entrega del módulo: validación funcional (JM la dejó para ahí).
