# 2026-11-06 · Reunión con José Miguel (30 min): agenda por prioridad

M04 = Ruta Despeje (numeración del cliente). Fuentes: comentario 35215 de BUG-124, acuerdos del 05-11 (`2026-11-06-plan-quitar-confirmacion.md`) y preguntas de frecuencia (`2026-11-06-preguntas-jm-frecuencia-bug75.md`).

**Objetivo:** validar los flujos de Iván y cerrar lo que bloquea el desarrollo. Cada tema se muestra en Figma y se cierra con su pregunta en el mismo momento. Lo que ya dio por conforme no se reabre: estructura del comparador, variantes de confirmadas, duplicados, BUG-72, y pagada/cerrada como cierre.

## Apertura (1 min)

- **OK a Walvy:** damos el OK para propagar BUG-73 y las reglas de duplicados. Es lo que él espera; se dice primero y se escribe en el ticket después.

## Prioridad 1 · Bloquea el desarrollo de esta semana (14 min)

**1. Quitar confirmación (7 min).** Flujo: detalle de la confirmada → botón → modal → la deuda vuelve a «Por confirmar» con sus datos.
- Decidir el copy del modal. Propuesta: «¿Quieres quitar la confirmación? La deuda volverá a "Por confirmar" con sus datos, y no se considerará en tu resultado ni en tu Ruta hasta que la confirmes de nuevo.» Botones «Volver» / «Quitar confirmación».
- Informar: para que la Ruta se recalcule y conserve su activación (HU-2), primero hay que cerrar FLOW-M04-022 (hoy una Ruta activa no se sostiene entre lecturas). Lo estamos implementando. Con eso, una deuda por confirmar nunca sigue alimentando la Ruta.
- Preguntar: ¿para cuándo tiene el delta de «Ruta sin condiciones» y el efecto en M06?

**2. Frecuencia, BUG-75 (7 min).** Flujo: los formularios con Frecuencia y «Pago único».
- ¿Cómo cuenta «Pago único» en el compromiso mensual? Sin regla, una sola deuda así deja sin presión al usuario. Propuesta: repartirlo entre los meses hasta el vencimiento, con fecha obligatoria.
- En las formales, «Mensual» por defecto y no obligatoria.
- En la informal, sin la excepción: ¿pide próximo vencimiento como las demás, o le basta frecuencia **o** fecha?
- ¿Solo las tres opciones de M06, o se conserva alguna (quincenal)? Las deudas ya guardadas se siguen leyendo.
- Copy: «Compromiso de pago» → «Pago mínimo/Cuota base»; «¿Cada cuánto lo pagas?» → «Frecuencia».
- Aclarar el error del 35212: decía «las siete frecuencias de M06», y M06 tiene tres.

## Prioridad 2 · Validar flujos ya acordados (10 min)

**3. Menú de opciones en lugar de lápiz + papelera (3 min).** Propuesta de Iván (2026-11-06): tres puntos en la cabecera del detalle con «Editar» y «Eliminar», por falta de espacio. Cambia un acuerdo explícito del 35215 (punto 7), así que José Miguel tiene que aprobarlo.
- Decidir: ¿«Quitar confirmación» va en ese mismo menú en la deuda confirmada? Resuelve dónde ponerlo sin otro botón en el pie, y evita tocarlo por error.
- «Eliminar» sigue con el modal de confirmación antes de ejecutar.
- La tarjeta contraída conserva «Eliminar · Ver detalles».

**4. «Mis deudas» (3 min).** Acceso desde Resultado y desde Ruta → Resumen.
- Decidir: «Revisar deudas pendientes» de la Ruta con pendientes, ¿también pasa a «Mis deudas»?

**5. Comparador y formularios (4 min).** Solo mostrar que se aplicaron sus ajustes:
- Comparador: «Le debes a:», bajadas de Sí y No, ejemplo válido (mismo banco, consumo, manual + documental).
- Formularios: títulos y cuatro avisos, «Guardar y agregar otra deuda» solo en el alta, y «Podrás completarlo más adelante».

## Prioridad 3 · Detalles (3 min, o por WhatsApp)

**6. Sexta entrada al formulario.** El lápiz de la lista manual en Carga y onboarding abre «Editar deuda» con el aviso del alta. ¿Lleva el del lápiz («Al guardar, la confirmación de esta deuda no cambia») o se queda?

**7. Fecha en el comparador.** ¿Cuál fecha («Próximo vencimiento» o la del documento), y solo si las dos deudas la tienen?

## Cierre (2 min)

- Iván: ajustes de los flujos según lo decidido.
- Kabeli: back «Quitar confirmación» y FLOW-M04-022; front copys, papelera y «Mis deudas».
- José Miguel: delta de Ruta sin condiciones y M06.
- Después: un comentario en BUG-124 con las decisiones, que reemplaza el correo pendiente.

## Si falta tiempo

La prioridad 3 pasa a WhatsApp. La prioridad 2 se puede reducir a «Iván lo dejó en Figma, revísalo y comenta en el ticket». La prioridad 1 no se suelta.

La antigua decisión «Resultado sin pendientes» salió el 2026-11-06: el aviso de Resultado solo aparece si hay pendientes (`hasPending`), y Revisión con todo confirmado ya coincide con Figma `12429:44536`. Dónde va «Mis deudas» en Resultado sin pendientes lo resuelve Iván (D4).
