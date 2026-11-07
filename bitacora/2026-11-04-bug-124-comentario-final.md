@jrodriguez, este comentario reúne en un solo lugar el estado de BUG-124 al 04-11, siguiendo los cinco temas de tu tabla del 30-10.

**1. Comparador de duplicados (Figma)**

* Frame M04: [Figma 12818:21054](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12818-21054). Mantiene la base de M06 (dos columnas, selección y «Confirmar selección») con los atributos de la deuda: saldo, nombre, acreedor, tipo y origen.
* Opciones: «Sí, es la misma» («Quedará una sola deuda. La nueva se vincula a tu registro y no suma al total.») y «No, son distintas».
* La app ya está alineada con el frame (front-walvy#403, en `develop`).

**2. Variantes y formularios (Figma)**

* **Formularios:** las cinco variantes, con su historia, copy, asterisco y amarillo, en [Figma 12822:21800](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12822-21800):

    1. Alta manual desde Carga.
    2. Completar datos de una deuda por confirmar.
    3. Completar datos de una deuda ya confirmada.
    4. Edición con el lápiz.
    5. Deuda informal.

* **Registrar vs. evaluar:** el asterisco marca lo mínimo para registrar (nombre, tipo y saldo). En «Completar datos» también llevan asterisco el pago mínimo y el vencimiento, porque son los que faltan para confirmarla. El amarillo marca lo que falta en una deuda que ya existe.
* **Deuda confirmada con faltantes, desplegada:** [Figma 12822:21177](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12822-21177). Tarjeta con «Faltan N datos», solo «Saldo actual», «Completar datos» con borde y los enlaces «Descartar deuda» y «Ver detalles». El detalle marca en amarillo lo que falta. Implementado en front-walvy#403 y #406 (en `develop`).

**3. Detección de duplicados (precisión contractual)** ✅ Implementado en back-walvy#468, falta mezclar

| Punto 4 | Estado | Detalle |
| --- | --- | --- |
| Identificadores confiables aunque el saldo difiera más del 10 % | ✅ En tarjetas | Si las dos tienen clave de identidad (emisor + últimos 4 dígitos, BUG-129), decide la clave y no el saldo. Los demás tipos no tienen un identificador compartido entre documento y alta manual. |
| Datos faltantes | ✅ | Si a una de las dos le falta el acreedor o el saldo, no se propone el par. |
| Decisiones previas | ✅ Por pareja | Ver el punto 4. |
| Moneda | ✅ | Dos deudas en distinta moneda no se proponen como par. |
| Acreedor manual | ✅ Alternativa A | «¿Con quién tienes esta deuda?» se guarda como acreedor al crear y al corregir. La comparación se normaliza para todos los tipos: sin tildes, sin mayúsculas y sin palabras que no distinguen, como «banco» o «tarjeta». **Limitación aceptada para el MVP:** «Juan» y «Juan Pérez» no se reconocen como la misma persona. |
| Plazo y capital inicial | ✅ Cuando están en las dos | No cambian durante la vida del crédito. Si las dos deudas tienen el plazo y no coincide (por ejemplo, 24 y 36 cuotas), o tienen el capital inicial y difiere más del 10 %, no se propone el par aunque el saldo calce. El capital lleva la misma tolerancia que el saldo porque en un alta manual se escribe redondeado. Si falta en una, no se usa y no resta candidatos. |
| Cuota | ❌ No se compara | En tarjetas el campo guarda el pago mínimo, que cambia cada mes. En créditos la cuota se deduce del capital y el plazo, que ya se comparan. |

**4. Varios duplicados (BUG-72)** ✅ Implementado en back-walvy#468, falta mezclar

* La decisión ahora se guarda **por pareja**, en una tabla propia con migración. Las decisiones que ya existían se trasladan a la tabla.
* Resolver A-B no cierra A-C. «Son distintas» y «es la original» siguen comparándose con las demás deudas. Solo la que se vincula, se descarta o se reemplaza deja de contarse, así que no hay doble conteo.
* Se aplica igual en la lista, en el comparador, en la revisión del motor, en la Ruta y en la simulación.
* Probado contra PostgreSQL, incluida la migración de las decisiones existentes.

**5. Deuda informal y descarte (Diseño)**

* **Deuda informal (BUG-75)** ✅ [Figma 12822:22320](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12822-22320): «Compromiso de pago» y «¿Cada cuánto lo pagas?» con las siete frecuencias de M06, sin próximo vencimiento. Implementado en el formulario y en el detalle (front-walvy#400, en `develop`).
* **Descartar una deuda confirmada (M04-RGL-007)** 🟡 Diseño lo resolvió con el mismo «Descartar deuda» de las demás, en la tarjeta y en el detalle. En «Revisa tus deudas», descartar significa «esta deuda no corresponde»: sale de la lectura y de la Salud de Deuda. La app ya lo hace (front-walvy#406). **Proponemos** que el caso «pagada o cerrada» no se trate como descarte en esta pantalla, sino como cierre de la obligación. ¿Estás de acuerdo?

**Avisos del sheet** 🟡 Los cuatro avisos se ven en los formularios de [Figma 12822:21800](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12822-21800). Esperamos tu visto bueno del copy.

**Pendientes**

| Quién | Qué |
| --- | --- |
| **Producto** | Visto bueno del copy de los avisos del sheet. Confirmar que «pagada o cerrada» se trata como cierre de la obligación y no como descarte (punto 5). «Guardar pendiente» en deudas ya confirmadas, y cómo vuelve atrás un usuario que confirmó por error. Hoy solo se ofrece en deudas por confirmar, y una confirmada solo se puede descartar. Te lo consulté por WhatsApp. |
| **Walvy** | Propagar BUG-73 a TR-M04-059/061. Incorporar la precisión del 10 % a M04-RGL-008 / TR-M04-067. |
| **Kabeli** | Mezclar back-walvy#468 (acreedor, moneda, plazo, capital inicial, decisión por pareja y «Guardar pendiente» de BUG-71) en `develop`, y llevar back y front a `qa`. Reejecutar TR-M04-067 / TC-M04-015 (manual-manual, manual-documento, documento-documento, varios pares, reingesta, idempotencia y doble conteo) y adjuntar la evidencia a BUG-72. |
