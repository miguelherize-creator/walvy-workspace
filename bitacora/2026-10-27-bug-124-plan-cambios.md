# BUG-124 · Plan de cambios en código — «Revisa tus deudas» (M04 cliente)

Fuente: descripción de BUG-124 y revisión funcional de jrodriguez (comentario del 2026-10-25).
Numeración: la del cliente (M04 = Ruta Despeje, M06 = Pagos).

## Bloqueos antes de tocar código

| # | Qué falta | Quién | Bloquea |
|---|---|---|---|
| B1 | Visto bueno de Kabeli a la semántica de BUG-73 (punto 3 del comentario) | Miguel | Fase 2 |
| B2 | El comentario se contradice: en el §4 «mantener el 10 %» y en el §7.5 «eliminar el 10 % como umbral no aprobado». Pedir que se aclare antes de escribir la regla común | jrodriguez | Fase 3 |
| B3 | Figma final con el lápiz, la conexión al comparador y las variantes (por ahora solo existen los nodos 12345-44931 y 12345-44932) | Diseño | Fase 1 y Fase 4 |
| B4 | Normalización del acreedor manual (texto libre o catálogo) | PMO | Fase 3 |

## Fase 1 · Tarjeta y acciones (front) — BUG-72, BUG-77

Archivo: `front-walvy/expo/features/debts/ui/DebtReviewScreen.tsx` (`renderRow`, ~l.440–580).

1. Reemplazar el enlace «Corregir datos» (l.554) por el **lápiz** de la propuesta de Figma. Abre el mismo sheet en modo `manual`. Al guardar o cancelar vuelve a la tarjeta.
2. «Ver detalles» solo consulta y no cambia el estado.
3. Homologar el CTA como «Confirmar deuda». Hoy el CTA alterna entre `Completar datos` y `Confirmar deuda` (l.510): se mantiene así para la sección B.
4. Prioridad de badges: si la deuda tiene un **duplicado probable y además le faltan datos, gana el duplicado**. Primero se resuelve el par y después se completan los datos.
5. Badge de faltantes (`Faltan N datos`, l.89): contar solo los campos necesarios para evaluar la deuda (materialidad por tipo, ya implementada en 17.c). Al desplegar la tarjeta, separar «para registrar» de «para evaluar».
6. Renombrar «Cerrado» a «Tarjeta contraída» y usar «Estado de pago: Al día».
7. Tests: `__tests__/DebtReviewScreen.test.tsx` con las combinaciones por confirmar/confirmada × faltantes × duplicado.

## Fase 2 · Semántica de guardar (front + back) — BUG-73 · depende de B1

- **Completar datos → Guardar** confirma la deuda si quedan completos los datos requeridos. Es lo que hace hoy.
- **Guardar parcial** deja la deuda pendiente.
- **Corregir (lápiz) → Guardar** actualiza los datos y **no confirma** una deuda que estaba por confirmar. Hay que revisar `DebtReviewScreen.tsx` ~l.751–760 y el `update` del service para que no cambie `status`.
- El spec de back va en el mismo PR. Commit con la regla `M04-RGL-006`.

## Fase 3 · Regla común de duplicados (back) — BUG-72 · depende de B2 y B4

Hoy hay dos criterios distintos:
- `src/debts/rules/duplicate-detection.rule.ts`: tolerancia del 10 %, mismo `creditorLabel` y mismo tipo. Lo usa `debts.service.ts:739`.
- `src/debts/rules/debt-review.rule.ts:8,111`: tolerancia del 2 %, compara `creditorLabel ?? name` y no mira el tipo.

Plan:
1. Una sola `rules/duplicate-candidate.rule.ts` (función pura) que defina normalización, tolerancia (la que fije B2), tipo compatible, moneda, campos faltantes, identificadores compartidos y decisiones previas por par. `evaluateBatchReview` y el service pasan a usarla.
2. El alta manual no recibe acreedor: `create-debt.dto.ts` no tiene `creditorLabel`, aunque la entidad sí lo tiene (`debt.entity.ts:53`). Agregarlo al DTO, opcional y como texto libre, y mapearlo desde «¿Con quién tienes esta deuda?». No requiere migración.
3. Persistir la decisión **por par**: resolver A-B no cierra A-C. Revisar `resolve-duplicate.dto.ts` y su servicio.
4. «Misma deuda» deja una sola obligación contabilizable y mantiene la trazabilidad. «Distintas» deja ambas activas. Nada se fusiona solo.
5. Specs: los casos manual-manual, manual-documental y documental-documental, falsas alertas, reingesta, idempotencia y la prueba de no doble conteo (`TR-M04-067`).
6. Actualizar el contrato en `back-walvy/docs/api/` dentro del mismo PR.

## Fase 4 · Comparador M04 (front) — BUG-72

- `ui/components/DuplicateSheet.tsx`: copiar el formato comparativo de `features/payments/ui/PaymentResolveSheet.tsx` con los atributos de deuda (acreedor, tipo, saldo, cuota, plazo). Se copia el formato y no se importa el componente, porque las reglas no permiten imports cross-feature.
- Con varios pares, cada uno abre su comparador y el aviso al pie cuenta los pares pendientes.

## Fase 5 · Complementos

- **BUG-71 «Guardar pendiente»:** ya está distinguido de contraer la tarjeta (l.308). Solo queda pedir la evidencia de QA.
- **BUG-75 deuda informal:** `paymentFrequency` ya existe en el DTO. Falta el campo de compromiso de pago y usar en el form manual de M04 un selector de frecuencia como el de M06 (`TR-M04-052`).
- **BUG-76 aviso de confirmación:** queda como observación UX. Conviene revisar accesibilidad (`accessibilityLiveRegion` y anuncio).
- **Descartar una deuda confirmada (`M04-RGL-007`):** separar «no corresponde» de «pagada o cerrada». Está sin ruling y no se implementa todavía.

## Orden y PRs

Un PR por bug, contra `qa`, sin apilar:
1. Fase 1 → BUG-77 y la parte visual de BUG-72.
2. Fase 2 → BUG-73, cuando llegue B1.
3. Fase 3 + Fase 4 → BUG-72, en un PR de back y otro de front, cuando lleguen B2, B3 y B4.
4. Fase 5 → BUG-75 y BUG-76.
