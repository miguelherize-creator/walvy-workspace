# Ingresos · estados y etiquetas

Cómo decide la app qué mostrar en la tarjeta **Ingresos** de «Tus categorías del
mes» (Presupuesto vivo, M05) y en su detalle.

Levantado del código el 2026-12-16: front en la rama
`fix/m05-ingresos-sin-presupuesto` ([front-walvy#636](https://github.com/KabeliDev/front-walvy/pull/636),
sin mezclar a esa fecha) y back en `develop`. Las capturas son del simulador con
montos de ejemplo, los mismos del Figma
[`8017:10741`](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=8017-10741).

## La idea

**Ingresos no tiene presupuesto.** No se mide cuánto se gastó de un tope, sino
cuánto entró comparado con cuánto se esperaba. Por eso nunca dice «Sin
presupuesto asignado» ni ofrece «Asignar presupuesto»: eso es de los egresos.

| Dato | De dónde sale |
|---|---|
| **Detectados** | Suma de los ingresos del mes en la categoría Ingresos (`CAT_01`). No cuenta los pendientes de validar, los descartados ni los reembolsos (`ING_04`). Si no hay ninguno, no hay dato: no es `$0`. |
| **Esperados** | El primero que exista: 1) objetivo asignado a Ingresos, 2) ingreso declarado por el usuario, 3) lo detectado del mes. |
| **Por validar** | Cantidad de ingresos del mes que esperan revisión del usuario (`pending` o `uncategorized`). |

## Cómo se elige el estado

El orden importa: gana la primera condición que se cumple.

```mermaid
flowchart TD
    A{"¿Hay ingresos<br/>por validar?"} -->|Sí| PV["Ingresos por validar"]
    A -->|No| B{"¿Hay detectado<br/>y esperado?"}
    B -->|No| SD["Sin dato"]
    B -->|Sí| C{"Detectado<br/>vs. esperado"}
    C -->|Menor| D["Déficit mensual"]
    C -->|Igual| E["Balanceado"]
    C -->|Mayor| F["Excedente"]
```

Lo pendiente de validar va primero porque el total todavía puede cambiar.

## Los estados

| Estado | Etiqueta | Cifra detectada | Barra | Aviso |
|---|---|---|---|---|
| Ingresos por validar | «Ingresos por validar», rosa | Roja | Roja si falta para lo esperado; azul si ya lo alcanza | «Hay ingresos que deben ser revisados y validados» |
| Déficit mensual | «Déficit mensual», roja | Roja | Roja, hasta lo detectado | «Ingresos detectados es menor a los ingresos esperados» |
| Balanceado | Sin etiqueta | Gris oscuro | Azul, completa | Sin aviso |
| Excedente | Sin etiqueta | Verde | Azul hasta lo esperado, verde el resto | «Ingresos detectados exceden los ingresos esperados y pueden ser destinados para la categoría más ajustada» |
| Sin dato | Sin etiqueta | Hueco gris | Vacía | Sin aviso |

«Revisar detalles» aparece en todos.

### Ingresos por validar

![Ingresos por validar](img/ingresos/por-validar.png)

Hay al menos un ingreso sin revisar. Ese ingreso **todavía no está sumado** en
Detectados. Cuando el usuario lo valida, la tarjeta se recalcula.

### Déficit mensual

![Déficit mensual](img/ingresos/deficit.png)

Entró menos de lo esperado. Es el único estado de Ingresos que además aparece en
la lista de categorías por revisar de la portada de Presupuesto vivo.

### Balanceado

![Balanceado](img/ingresos/balanceado.png)

Entró justo lo esperado. **También es lo que ve quien no declaró un ingreso**: el
esperado toma el valor de lo detectado y los dos montos siempre coinciden.

### Excedente

![Excedente](img/ingresos/excedente.png)

Entró más de lo esperado. La línea «Excedente» muestra la diferencia.

### Sin dato

| Con ingreso declarado | Sin ingreso declarado |
|---|---|
| ![Sin detectado](img/ingresos/sin-detectado.png) | ![Sin datos](img/ingresos/sin-datos.png) |

No hay ingresos reconocidos este mes. Figma no dibuja este caso: se usa el hueco
gris que la app ya emplea para cifras sin dato.

## Casos para entenderlo

| Situación | Resultado |
|---|---|
| Subió cartolas con $600.000 de sueldo y no declaró ingreso | Balanceado, $600.000 de $600.000 |
| Declaró $1.495.000 y entraron $1.330.000 | Déficit mensual |
| Igual que el anterior, con un abono pendiente de validar | Ingresos por validar |
| Declaró $1.495.000 y entraron $2.005.000 | Excedente de $510.000 |
| Declaró $1.495.000 y todavía no hay ingresos este mes | Sin dato, con «Esperados $1.495.000» |

## En el detalle de la categoría

«Revisar detalles» abre el detalle de Ingresos con las mismas cifras y la misma
regla de Esperados. Cambia la presentación: no lleva etiqueta, los detectados van
en el encabezado y cada subcategoría dice qué porcentaje de los ingresos
representa.

En un mes cerrado la regla es la misma, con los datos de ese mes. Si no hubo
ingresos, ni esperado, ni pendientes, la sección Ingresos no se muestra.

## Lo que no cierra

- **El detalle no conoce los ingresos por validar.** La tarjeta puede decir
  «Ingresos por validar» y, al abrir el detalle, verse un déficit o un balanceado
  sin aviso de que falta revisar.
- **Con ingreso declarado y sin nada detectado no hay «Déficit mensual».** Hoy se
  trata como falta de dato. Falta que Producto confirme si debería avisar.
- **Por validar sin ingreso declarado:** la cifra queda roja y la barra azul
  completa, porque el esperado sale de lo ya detectado. Figma no dibuja este caso.

## Dónde está en el código

| Qué | Archivo |
|---|---|
| Estado, etiqueta, aviso, colores y tarjeta | `expo/features/budget/ui/components/IncomeBudgetRow.tsx` (`incomeState`, `resolveExpectedIncome`) |
| Esperados y por validar de la tarjeta | `expo/features/budget/hooks/useIncomeRow.ts` |
| Esperados del detalle | `expo/features/budget/hooks/useCategoryDetail.ts` |
| Déficit en la portada | `expo/features/budget/hooks/useCategoriesToReview.ts` |
| Suma de Detectados | `back-walvy/src/budget/utils/monthly-movement-query.util.ts` (`computeIngresoMensual`) |
| Pruebas | `expo/features/budget/__tests__/IncomeBudgetRow.test.tsx`, `CategoryDetailIngresos.test.tsx` |
