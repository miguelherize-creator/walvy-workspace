# BUG-129 · Guion para probar y grabar en QA

2026-10-28. Ambiente QA (`api-qa.sonark.tech`), con todo lo de hoy desplegado:

| Repo | PR | Commit en `qa` |
| --- | --- | --- |
| back | #435, #437, #438, #439 | `bc4bc678` (deploy OK 28-10 18:31 hora Chile: migraciones, deploy y verificación posterior) |
| front | #373 | `32c8e30c` |

Seguimiento: KabeliDev/back-walvy#440.

Un video por caso es más fácil de revisar y de adjuntar en Jira. Son tres casos:

| Caso | Prueba | Necesita | Duración aproximada |
| --- | --- | --- | --- |
| A | Transferencia propia: #435 y #439 | Nada; todo se registra a mano | 3 min |
| B | Cartola → pagos por revisar: #437 y front #373 | Una cartola con gastos fijos (suscripciones, servicios) | 3 min |
| C | La misma tarjeta en dos meses: #438 | Dos estados de cuenta seguidos de **la misma** tarjeta | 4 min |

---

## 0. Preparación

### Opción 1 · Simulador iOS (recomendada: usa el código de `qa` de hoy)

El front de `qa` con #373 se carga desde Metro. Una build instalada en el teléfono no lo trae hasta que se publique otra versión.

```bash
cd /Users/miguelherize/Documents/Walvy/front-walvy && git fetch origin qa && git worktree add ../.wt-front-qa origin/qa
```

```bash
ln -s /Users/miguelherize/Documents/Walvy/front-walvy/expo/node_modules /Users/miguelherize/Documents/Walvy/.wt-front-qa/expo/node_modules && cp /Users/miguelherize/Documents/Walvy/front-walvy/expo/.env /Users/miguelherize/Documents/Walvy/.wt-front-qa/expo/.env
```

Revisa que en ese `.env` diga `EXPO_PUBLIC_BACKEND_BASE_URL=https://api-qa.sonark.tech`. Así está hoy tu `.env`.

```bash
cd /Users/miguelherize/Documents/Walvy/.wt-front-qa/expo && bun x expo start --clear
```

Con Metro arriba, reabre la app en el simulador (la primera carga tarda un par de minutos):

```bash
xcrun simctl terminate booted com.walvy.app; xcrun simctl launch booted com.walvy.app
```

- **Cuenta:** el simulador quedó con la cuenta de prueba local, que no existe en QA. Toca «Cambiar de usuario» y entra con tu cuenta de QA.
- **Documentos (casos B y C):** arrastra los PDF a la ventana del simulador y guárdalos en Archivos. Así el selector de la app los encuentra.

**Grabar**, en otra terminal. Se detiene con `Ctrl+C`:

```bash
xcrun simctl io booted recordVideo --codec=h264 ~/Desktop/bug129-qa-casoA.mp4
```

### Opción 2 · Teléfono con la build de QA

- **Grabar:** usa la grabación de pantalla del Centro de Control.
- **Limitación:** sirve para los casos A y C. El caso B solo muestra el texto nuevo de #373 si la build ya tiene ese cambio.

---

## Caso A · Transferencia propia (#435, #439)

Comprueba dos cosas:
- Una transferencia entre cuentas propias no se propone como pago.
- Si se marca como propia **después** de haberse propuesto, la sugerencia desaparece.

Montos de ejemplo. Deben ser distintos entre sí y no repetirse en otros compromisos de la cuenta.

1. **Pagos** → crea dos compromisos manuales con vencimiento **hoy**:
   - «Prueba BUG-129 · Luz», por **$127.990**.
   - «Prueba BUG-129 · Arriendo», por **$350.000**.
2. **Presupuesto Vivo** → «Registrar movimiento manualmente»:
   - «PAGO ENEL», **$127.990**, fecha de hoy, categoría de gasto (por ejemplo Servicios) → **Guardar**.
   - «TRANSFERENCIA A MI CUENTA», **$350.000**, fecha de hoy, **sin categoría** → **Guardar pendiente**. Queda como egreso por clasificar.
3. **Pagos** → «Luz» → «Ver detalles».
   - **Esperado:** tarjeta «Posible pago detectado» con PAGO ENEL, la fecha de hoy y $127.990.
4. **Pagos** → «Arriendo» → «Ver detalles».
   - **Esperado:** también aparece «Posible pago detectado», con la transferencia. Es el «antes»: todavía nadie dijo que es propia.
5. **Presupuesto Vivo** → aviso de movimientos por clasificar → «Movimientos por clasificar» → la transferencia → categoría **Finanzas y bancos** → subcategoría **Transferencias entre cuentas propias** → confirmar.
6. **Pagos** → «Arriendo» → «Ver detalles».
   - **Esperado (#439):** **ya no** aparece «Posible pago detectado».
7. **Pagos** → «Luz» → «Ver detalles».
   - **Esperado:** sigue apareciendo PAGO ENEL. Un pago legítimo se sigue proponiendo.
8. **Pagos** → crea «Prueba BUG-129 · Arriendo 2», por **$350.000**, con vencimiento hoy.
   - **Esperado (#435, orden inverso):** sin «Posible pago detectado». La transferencia ya es propia y no se ofrece.

Opcional: en «Luz», toca «Vincular». El compromiso **no** pasa a pagado solo.

## Caso B · Cartola → pagos por revisar (#437, front #373)

1. **Pagos** → «Cargar nuevo documento» → sube la cartola, por ejemplo la de Mercado Pago → espera «Analizando».
2. En «Revisa tus documentos», la fila de la cartola.
   - **Esperado (#373):** el texto «N pagos por revisar en Pagos.».
   - Si no detectó gastos fijos, dice «No encontramos gastos fijos en esta cartola.».
3. **Pagos** → «Por revisar».
   - **Esperado (#437):** un candidato por cada comercio con cargo fijo (suscripciones, servicios, seguros, arriendo). **No** aparecen el supermercado, la bencina ni la farmacia, que son gasto variable, ni las transferencias propias ni los pagos de tarjeta o deudas.
4. «Revisar pago detectado» en uno de ellos.
   - **Esperado:**
     - «Fuente:» con el nombre del archivo.
     - Nombre y monto precargados.
     - **Fecha de vencimiento vacía y obligatoria**, porque la cartola trae la fecha del cargo, no la del vencimiento.
5. **Presupuesto Vivo**.
   - **Esperado:** todos los movimientos de la cartola, también los variables. M05 no pierde nada.

**Al narrar:** qué queda como fijo o variable depende de cómo Kread categorice cada línea. Si un comercio que esperabas no sale, anota su glosa y su categoría.

## Caso C · La misma tarjeta en dos meses (#438)

Necesitas **dos estados de cuenta de la misma tarjeta** y de **meses seguidos**. Súbelos **en orden**: primero el más antiguo.

1. **Ruta despeje** → carga el estado de cuenta del **mes 1**.
2. En «Revisa tus deudas»:
   - **Esperado:** una deuda «<banco> · Tarjeta de crédito», con el saldo igual al **monto facturado** del mes 1.
   - **Confírmala.**
3. Carga el estado de cuenta del **mes 2**.
4. En «Revisa tus deudas»:
   - **Esperado:** sigue habiendo **una sola** deuda, todavía **confirmada**, ahora con el saldo, el pago mínimo y el vencimiento del mes 2.
   - **Antes de #438** aparecía una segunda deuda sin confirmar.
5. Opcional, para la traza: **Pagos** → «Por revisar» → aparece una obligación por cada estado de cuenta, la del mes 1 y la del mes 2.

**Si en el paso 4 aparecen dos deudas:**
- Una es la confirmada y otra nueva sin confirmar.
- Puede pasar si el estado de cuenta no trae los **últimos 4 dígitos** de la tarjeta, o si el extractor de QA todavía no es la v2.
- El comportamiento esperado en ese caso: la revisión de duplicados te ofrece las dos. Al elegir «Es la misma», el ciclo pasa a la tarjeta confirmada.
- Graba ese camino y anótalo: es el caso «ambigua» del diseño.

**Si quieres la traza técnica,** pásame el correo de la cuenta y la hora de las cargas. Con el panel de QA o con la base de QA te armo el detalle de ciclos (`debt_cycle`) y de procedencia.

---

## Qué adjuntar en BUG-129

- Los tres videos, por ejemplo `bug129-qa-casoA.mp4`, `bug129-qa-casoB.mp4` y `bug129-qa-casoC.mp4`.
- Los documentos usados en los casos B y C, o una captura de las líneas relevantes con los datos personales tapados.
- El comentario: parte del borrador `2026-10-28-bug-129-comentario-evidencia.md`. Cambia «en local» por «en el ambiente QA» y quita la nota sobre los datos de prueba.

## Al terminar

```bash
cd /Users/miguelherize/Documents/Walvy && rm /Users/miguelherize/Documents/Walvy/.wt-front-qa/expo/node_modules && git -C front-walvy worktree remove --force /Users/miguelherize/Documents/Walvy/.wt-front-qa
```
