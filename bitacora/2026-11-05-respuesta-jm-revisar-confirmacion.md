Asunto: RE: M04 · Revisión de deudas confirmadas

José Miguel,

Gracias por el análisis. Estamos de acuerdo con la propuesta: «Revisar confirmación» como tercera decisión, separada de confirmar y descartar, y una sola superficie (Revisa tus deudas) a la que se llega desde Revisión, Resultado y Ruta Despeje → Resumen.

Revisamos el código para ver qué parte se apoya en lo que ya existe y qué parte es nueva.

**Lo que ya ayuda**

- La Ruta y el Resultado se recalculan cada vez que se consultan, con las deudas vigentes.
- El plan de pago ya considera solo las deudas confirmadas. Una deuda que vuelve a «Por confirmar» deja de entrar al plan sin trabajo adicional.
- El momento de activación de la Ruta no se sobrescribe, así que se conserva su historia.
- Resultado ya tiene «Revisar deudas» en la variante Atención. Se extiende a las demás variantes.

**Lo que es nuevo**

- La transición «Confirmada → Por confirmar» en el backend.
- Los tres accesos en la app: «Revisar confirmación» en la deuda confirmada, «Revisar deudas» en Resultado y «Revisar deudas» en el Resumen de la Ruta.

**Una dependencia para el caso de Ruta activa**

Al revisarlo encontramos que la continuidad de una Ruta activa entre consultas todavía no está persistida: es la actividad FLOW-M04-022 (persistir «elegible → activa» y el momento inicial), que teníamos abierta. Sin ella no hay una Ruta activa que preservar ni que dejar «temporalmente en revisión». Por eso proponemos este orden:

1. **Primero:** la transición y los tres accesos. Con esto el usuario ya puede corregir una confirmación, y la Ruta y el Resultado se recalculan sin esa deuda.
2. **Después:** cerrar FLOW-M04-022 y, sobre eso, el estado «Ruta temporalmente en revisión». Al implementarlo, la regla va a verificar la confirmación antes que la continuidad, para que una deuda en revisión nunca siga alimentando la Ruta.
3. **Al final:** el efecto sobre M06, cuando esté el contrato M04 → M06 que mencionas.

**Lo que necesitamos para avanzar**

- **De Walvy:** la regla y el TR de la transición «Confirmada → Por confirmar», el contrato M04 → M06, y la definición de cuándo una Ruta queda sin sustento y cómo sale de ese estado.
- **De Diseño:** dónde va «Revisar confirmación» en la tarjeta. Hoy la deuda confirmada tiene «Descartar deuda · Ver detalles», y tu propuesta muestra un botón completo. También el modal de confirmación y la Ruta en revisión.

**Comportamiento esperado, para que lo valides**

En lugar de preguntas sueltas, te propongo tres historias con el comportamiento que esperamos. Si alguna no calza con lo que tienes en mente, la ajustamos sobre el caso concreto.

*HU-1 · Revisar una confirmación*
- **Dado** un usuario con 6 deudas: 2 por confirmar, 2 confirmadas y 2 guardadas como pendientes.
- **Cuando** toca «Revisar confirmación» en una de las confirmadas y lo acepta.
- **Entonces** esa deuda pasa a «Por confirmar»: quedan 3 por confirmar, 1 confirmada y 2 pendientes. No pasa a «Pendientes», porque guardar pendiente es una decisión explícita del usuario (BUG-71). No se borra ningún dato, y la deuda cuenta en «Tienes deudas por confirmar». Desde ahí puede confirmarla, descartarla o guardarla como pendiente.

*HU-2 · La Ruta se recalcula*
- **Dado** una Ruta activa con 2 deudas confirmadas.
- **Cuando** el usuario revisa la confirmación de una de ellas.
- **Entonces** la Ruta se recalcula solo con la otra (monto, orden y compromiso mensual) y conserva su momento de activación.
- **Y cuando** vuelve a confirmarla, la deuda vuelve a entrar al plan de esa misma Ruta, sin pedir una nueva activación.

*HU-3 · Deuda ingresada manualmente*
- **Dado** una deuda ingresada a mano, que quedó confirmada al guardarla.
- **Cuando** el usuario revisa su confirmación.
- **Entonces** pasa a «Por confirmar» como cualquier otra, y para volver a confirmarla usa «Confirmar deuda».

Con tu validación de estas historias y la regla de la transición podemos partir con el primer paso.

Saludos,
Miguel
