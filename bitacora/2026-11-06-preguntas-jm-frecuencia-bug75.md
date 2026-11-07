# 2026-11-06 · Preguntas a José Miguel: frecuencia de pago (BUG-75)

M04 = Ruta Despeje (numeración del cliente). Para WhatsApp. El análisis del código está en J13 de `2026-11-06-plan-quitar-confirmacion.md`.

---

José Miguel, revisé lo de la frecuencia contra el código. Me hace sentido y es viable: el campo ya existe para todas las deudas, y hoy solo la informal lo usa. Antes de cambiarlo necesito cerrar 4 puntos contigo:

*1. Pago único: ¿cómo cuenta en el compromiso mensual?*
La presión compara lo que pagas al mes contra tu ingreso. Mensual y anual se convierten solos (anual = monto / 12), pero un pago único no tiene equivalente mensual. Si no lo definimos, una sola deuda de pago único deja sin cálculo de presión a todo el usuario. Opciones:
a) Se reparte entre los meses que faltan hasta su vencimiento (pide la fecha obligatoria).
b) No suma al compromiso mensual. Solo cuenta en el saldo total.
c) Otra regla que tengas en mente.

*2. ¿Qué datos son obligatorios en cada deuda?*
- Para las formales (tarjeta, consumo, hipotecario…), propongo Frecuencia con "Mensual" marcado por defecto y no obligatoria. Si fuera obligatoria, todas las deudas leídas de documentos quedarían en "Faltan datos". ¿De acuerdo?
- La deuda informal hoy pide frecuencia *en vez de* próximo vencimiento, porque un préstamo de un familiar no tiene fecha pactada (M4-V09). Si sale la excepción:
  a) La informal pide próximo vencimiento como las demás. Si no lo tiene, queda en "Faltan datos" y fuera de la conclusión.
  b) A la informal le basta con frecuencia *o* fecha.

*3. Las otras frecuencias*
Hoy la informal ofrece semanal, quincenal, mensual, bimestral, trimestral, semestral y anual, y el sistema las convierte a mensual ("50.000 cada quincena" = 108.333 al mes). Con solo Mensual / Anual / Pago único, esa persona tendría que hacer la cuenta a mano. Propuesta: la app muestra las tres de M06, y el sistema sigue leyendo bien las deudas ya guardadas con las otras. ¿Te parece, o prefieres mantener alguna (quincenal, por ejemplo)?

*4. Copy de la informal*
Si se homologa, "Compromiso de pago" pasa a "Pago mínimo / Cuota base" como en las demás, y "¿Cada cuánto lo pagas?" pasa a "Frecuencia" como en M06. ¿Confirmas?

Dos aclaraciones:
- En nuestro comentario del ticket escribimos "las siete frecuencias de M06". Es un error: M06 tiene tres. Las siete eran solo de la informal en M04.
- En M06 la frecuencia hoy se guarda pero no cambia ningún cálculo. En M04 sí lo cambia (presión y Ruta). Por eso se homologan las opciones, pero la regla de cálculo hay que definirla aquí.

Si me reenvías el correo del 17-09 (hilo "M04 · Paso 3 — Alineación entre Figma y contrato…"), lo dejo citado en BUG-75.

---

## Qué cambia en el código según las respuestas

| Pregunta | Back | Front |
|---|---|---|
| 1 | Agregar `pago_unico` al enum y su regla en `monthlyEquivalentOf` | Opción en el selector; fecha obligatoria si es 1a |
| 2 | `materialFieldsFor` sin la excepción, o con «frecuencia o fecha»; quitar el borrado de frecuencia en `update` | `isComplete` y payload de `DebtManualForm` sin `esInformal` |
| 3 | Mantener las siete en el enum (sin migración) | Selector con tres; etiqueta para las antiguas al editar |
| 4 | — | Labels del formulario y del detalle (`DebtReviewScreen.tsx:988`) |

Diseño (Iván): Frecuencia en las cinco variantes del formulario y vencimiento en la informal, según la respuesta 2.
