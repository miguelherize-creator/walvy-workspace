# Catálogo de errores de carga documental · versión reconciliada

Responde a la revisión funcional de Producto en BUG-123 (jrodriguez, 24-10). Cada código se define con la cadena que pidió Producto: **condición → significado → título y explicación → acción → estado posterior → regla**. Aplica a M01, M04, M05 y M06.

Las reglas se contrastaron con la Matriz de Trazabilidad M01 v2.7, la Matriz de Validación Técnica M01 v1.1 y el contrato M04 v1.3 (Documentación Funcional v1.1, Anexo BDD v1.3 y Guía Backend v1.3). Los títulos y explicaciones son los que propuso Producto; donde Producto no propuso texto se mantiene el del frame [«Listado de errores» 12244:23468](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12244-23468&m=dev). Lo que la documentación no resuelve queda en «Pendientes para cerrar».

## Cómo leer el catálogo

Hay 13 códigos en tres momentos del recorrido:

1. **Al elegir el archivo** (`carga-001`, `002`, `003`, `007`): el archivo se rechaza en la admisión. No entra a la lista y no ocupa un cupo de los 15 (M1-BC-004).
2. **Durante la subida** (`carga-004`, `005`, `006`): el archivo está en la lista, pero todavía no se analiza.
3. **Después del análisis** (`error-001` a `006`): el documento se analizó y quedó en un estado.

Cada código tiene un **tipo**, que define cómo se ve:

| Tipo | Qué significa | Cómo se ve |
| --- | --- | --- |
| Rechazo | El archivo no cumple una condición de admisión | Aviso al elegirlo; no entra a la lista |
| Falla recuperable | Algo falló en Walvy o en la red; el documento sirve | Señal de error con «Reintentar» en la fila |
| Requiere acción | Falta algo del usuario para continuar | Señal neutra con la acción en la fila |
| No procesable | El documento no entrega información utilizable | Señal de error con «Quitar» y «Cargar otro» |
| Informativo | No es una falla: el documento se leyó o ya se tenía | Señal neutra, sin rojo |

## Figma aprobados y cerrados entregados a Desarrollo

Frames de la carga documental por módulo, ya aprobados.

| Módulo                 | 1 · Carga                                                                                                                      | 2 · Analizando                                                                                                                 | 3 · Revisa tus documentos                                                                                                                                                                                                                                                                                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| M01 · Onboarding       | [10536:38812](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-38812&m=dev) | [10536:38955](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-38955&m=dev) | [10536:35462](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-35462&m=dev) · [10536:35779](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-35779&m=dev) · [10536:36450](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-36450&m=dev) |
| M04 · Ruta Despeje     | [12241:20344](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12241-20344&m=dev) | [12241:20616](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12241-20616&m=dev) | No existe                                                                                                                                                                                                                                                                                                                                                                                        |
| M05 · Presupuesto Vivo | [7714:19995](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=7714-19995&m=dev)   | [7714:20507](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=7714-20507&m=dev)   | No existe                                                                                                                                                                                                                                                                                                                                                                                        |
| M06 · Pagos            | [8859:32166](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=8859-32166&m=dev)   | [8859:32774](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=8859-32774&m=dev)   | No existe                                                                                                                                                                                                                                                                                                                                                                                        |

El listado de los 13 errores, común a todos los módulos, está en [12244:23468](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12244-23468&m=dev). Cada error se muestra como una fila de documento con su etiqueta en rojo, la descripción debajo y la papelera.

## 1 · Al elegir el archivo

Regla común: si el archivo incumple una condición de admisión, no se incorpora al conjunto a analizar, se informa la causa y se permite reemplazarlo (M1-BC-004, M01-RGL-009, TEC-M1-010). El rechazo no descuenta un cupo de los 15.

### `carga-001` · Formato no admitido

- **Condición:** el tipo real del archivo (MIME, no la extensión) no es PDF, Excel ni CSV.
- **Significado:** rechazo de admisión.
- **Título · explicación:** **Formato no admitido** · Puedes subir archivos PDF, Excel o CSV.
- **Acción:** elegir otro archivo.
- **Estado posterior:** el archivo no entra a la lista.
- **Regla:** M1-RN-ONB-021 · TEC-M1-010 · M1-BC-004 · M01-RGL-009.

### `carga-002` · Archivo muy grande

- **Condición:** el archivo pesa más de 30 MB.
- **Significado:** rechazo de admisión.
- **Título · explicación:** **Archivo muy grande** · El archivo supera el tamaño permitido.
- **Acción:** elegir otro archivo.
- **Estado posterior:** el archivo no entra a la lista.
- **Regla:** M1-RN-ONB-021 · TEC-M1-010 · M1-BC-004.

### `carga-003` · Límite alcanzado

- **Condición:** ya hay 15 documentos admitidos en la lista.
- **Significado:** rechazo de admisión.
- **Título · explicación:** **Límite alcanzado** · Puedes agregar hasta 15 documentos.
- **Acción:** quitar un documento para agregar otro.
- **Estado posterior:** el archivo nuevo no entra a la lista; los admitidos no cambian.
- **Regla:** M1-RN-ONB-021 · M1-BC-004.

### `carga-007` · Documento no admitido

- **Condición:** la prevalidación de elegibilidad, antes de enviar el archivo al análisis, determina que no es un documento financiero admitido (manual, carta, informe sin datos financieros). Pasa antes de consumir el servicio de análisis (BUG-17).
- **Significado:** rechazo de admisión. Se distingue de `error-001` por el momento: aquí el archivo nunca llega a analizarse.
- **Título · explicación:** **Documento no admitido** · Puedes subir cartolas, estados de cuenta o informes de deuda CMF.
- **Acción:** elegir otro archivo.
- **Estado posterior:** «Rechazado»; el archivo no entra a la lista.
- **Regla:** M1-BC-004 · M01-RGL-010 (Rechazado).

## 2 · Durante la subida

### `carga-004` · Ya tenemos este archivo

- **Condición:** la huella de contenido (no el nombre) coincide con un documento que este usuario ya procesó bien, en este u otro módulo.
- **Significado:** informativo. No es un error.
- **Título · explicación:** **Ya tenemos este archivo** · Lo procesamos anteriormente. No necesitas volver a subirlo.
- **Acción:** ninguna; la fila muestra el resultado anterior.
- **Estado posterior:** no se reprocesa ni se duplican datos o suficiencia.
- **Regla:** M1-DP-004 · M1-RN-ONB-024 · M1-V43. Si el intento anterior falló por un problema temporal, el archivo **sí** se procesa de nuevo. Si el anterior fue no procesable, se conserva la huella para no repetir un análisis idéntico.

### `carga-005` · Carga interrumpida

- **Condición:** la subida del archivo no terminó (por ejemplo, se cortó la conexión).
- **Significado:** falla recuperable de transferencia. Pasa antes de saber si el documento sirve.
- **Título · explicación:** **Carga interrumpida** · No terminamos de recibir el archivo. Puedes intentarlo nuevamente.
- **Acción:** **«Reintentar carga»** o quitar.
- **Estado posterior:** nunca se comunica que el archivo quedó listo para analizar. Al reintentar se completa la recepción.
- **Regla:** M1-BC-003 · TEC-M1-010 · M01-RGL-009.

### `carga-006` · Archivo protegido

- **Condición:** el PDF tiene contraseña y no se abrió con las tres variantes automáticas del RUT del usuario.
- **Significado:** requiere acción del usuario.
- **Título · explicación:** **Archivo protegido** · Necesitamos una contraseña para abrirlo.
- **Acción:** ingresar la contraseña y tocar «Verificar», como en el frame aprobado de M01 ([10536:38812](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-38812&m=dev)). Si es incorrecta, el campo muestra «Contraseña inválida» y se puede corregir o cargar otro documento, sin reiniciar el proceso.
- **Estado posterior:** el documento queda restringido hasta desbloquearlo. La contraseña no se guarda ni se registra.
- **Regla:** M1-DP-003 · M1-RN-ONB-022 · M1-V41 · TEC-M1-011 · M1-HU-034. Antes de pedirla, Walvy intenta una vez cada variante: RUT sin DV, últimos 4 dígitos y primeros 4 dígitos.

## 3 · Después del análisis

Si el análisis sigue en curso, la fila muestra **«Analizando»** y no un error anticipado (M01-RGL-014).

### `error-001` · Documento sin datos extraíbles

- **Condición:** el documento pasó la admisión, pero el análisis no obtiene información utilizable, o el contenido no corresponde al tipo solicitado (boleta, factura, comprobante).
- **Significado:** no procesable. Se distingue de `carga-007` porque el archivo sí se analizó, y de `error-006` porque no es una estructura financiera conocida.
- **Título · explicación:** **Documento sin datos extraíbles** · No pudimos obtener información de este documento. Prueba con otro archivo.
- **Acción:** quitar y cargar otro.
- **Estado posterior:** «No procesable»; no habilita diagnóstico. Se guarda la huella con el motivo para no repetir el mismo análisis (M1-DP-004).
- **Regla:** M1-V40 · M01-RGL-010 (No procesable) · M04-RGL-010.

### `error-002` · Sin movimientos

- **Condición:** el documento se leyó bien, pero no trae movimientos ni deudas (por ejemplo, una cartola de un mes sin movimientos).
- **Significado:** informativo. No es una falla.
- **Título · explicación:** **Sin movimientos** · Leímos el documento, pero no encontramos movimientos ni deudas.
- **Acción:** cargar otro documento; en M04, también «Agregar deuda manual».
- **Estado posterior:** el documento queda leído y sin aporte; por sí solo no habilita el diagnóstico.
- **Regla:** M1-RN-ONB-007 (carga insuficiente no es error) · M04-RGL-010.

### `error-003` · Falta fecha de cierre

- **Condición:** se leyó la cartola, pero no la fecha de cierre del período (por ejemplo, una cartola recortada).
- **Significado:** vigencia desconocida.
- **Título · explicación:** **Falta fecha de cierre** · No encontramos la fecha de cierre de esta cartola. Revisa que aparezca en el documento.
- **Acción:** cargar la cartola completa.
- **Estado posterior:** pendiente de definir (pendiente 3). M04 indica que un dato con vigencia desconocida se usa con baja confianza o pide confirmación; no lo trata como rechazo.
- **Regla:** M1-V42 · M04-RGL-013 · Anexo BDD M04 (vigencia desconocida, motivo `documento_antiguo`).

### `error-004` · Documento desactualizado

- **Condición:** el período del documento queda fuera de la vigencia que se exige **para el uso que se le dará**. No es una condición de admisión.
- **Significado:** desactualizado. El documento se conserva con su estado, pero no cuenta como evidencia vigente.
- **Título · explicación:** pendiente de la regla (pendiente 1), como pidió Producto.
- **Acción:** pendiente de la regla; M04 pide corrección o confirmación antes de concluir.
- **Estado posterior:** «Desactualizado»; conserva trazabilidad y no mejora la suficiencia.
- **Regla:** M01-RGL-010 (Desactualizado) · M1-RN-ONB-023 · M1-V42 · M04-RGL-013. Lo que dicen las fuentes:
  - **M01:** reconoce el estado, pero la Matriz v2.7 no fija un umbral; M01-RGL-010 solo pide el «parámetro de vigencia» como evidencia.
  - **M04:** documento de deuda, 60 días si tiene fecha clara; datos críticos (saldo, cuota), 30 días; tarjetas, ciclo vigente. Un dato no vigente degrada o bloquea según su impacto.
  - **90 días:** no aparecen como vigencia de documentos en ninguna de las fuentes revisadas. En M04 corresponden al ingreso mensual declarado. Se retiran del catálogo.

### `error-005` · Análisis interrumpido

- **Condición:** falla de Walvy o del servicio de análisis después de admitir el documento: no respondió, tardó demasiado o falló al guardar los datos.
- **Significado:** falla recuperable de procesamiento. El documento sirve.
- **Título · explicación:** **Análisis interrumpido** · Tuvimos un problema al procesar el documento. Puedes intentarlo nuevamente.
- **Acción:** **«Reintentar análisis»**, reutilizando el archivo ya recibido. Acción secundaria: volver a la revisión para reemplazar o agregar documentos.
- **Estado posterior:** no se genera diagnóstico; se conservan documentos, selección y avance. El reintento mantiene la relación con el análisis original y no duplica documentos ni datos.
- **Regla:** M1-DP-005 · M1-V47 · M1-RN-ONB-025 · M01-RGL-014.

### `error-006` · Estructura documental no reconocida

- **Condición:** el documento es financiero, pero su estructura todavía no está soportada (por ejemplo, un Excel con un layout distinto al de referencia, o un banco que el servicio no reconoce). Es un resultado determinista: reintentar da lo mismo.
- **Significado:** no procesable por estructura. Si la falla es recuperable, el código es `error-005`, nunca este.
- **Título · explicación:** **Estructura documental no reconocida** · Todavía no podemos leer este formato de documento. Prueba con otro archivo, por ejemplo la cartola en PDF.
- **Acción:** cargar otro documento. Sin «Reintentar».
- **Estado posterior:** «No procesable», con motivo de estructura no soportada.
- **Regla:** M1-V40 · M01-RGL-010 · BUG-87 (el layout de referencia PF1075/C1075 se admite; una estructura no soportada debe recibir un rechazo semántico, no un falso error temporal).

## Por módulo

- **M01:** aplica todo el catálogo. El diagnóstico queda bloqueado mientras no haya información suficiente (M01-RGL-010, M1-RN-ONB-006).
- **M04:** la frescura de los datos para evaluar deudas (M04-RGL-013) es una regla de evaluación, distinta de la admisión de documentos. Una tanda sin documentos usables o mixta se resuelve en la decisión 2 (BUG-67).
- **M05:** solo la información admitida, procesada y validada entra a movimientos y cálculos. Los documentos rechazados o con falla no se incorporan como datos confirmados. No se trasladan a M05 los umbrales de vigencia de M04.
- **M06:** «Revisa tus documentos» depende de la decisión 3 (observación E04 de M06-03).

## Cobertura de QA

Los 13 códigos cubren los casos que pidió Producto, salvo dos que quedan como pendientes:

| Caso | Código |
| --- | --- |
| Archivo dañado que no se puede abrir | `error-001` (si se recibió); `carga-005` (si la subida no terminó) |
| Contraseña incorrecta | `carga-006` |
| Documento ya procesado | `carga-004` |
| Documento previamente descartado | Pendiente 5 |
| Lectura parcial | Pendiente 4 |
| Tanda con varios resultados | Decisión 2 (BUG-67) |

## Pendientes para cerrar

1. **Vigencia de documentos por módulo** (Producto): qué antigüedad se acepta en cada módulo para usar un documento como evidencia vigente. M04 ya la define (60 días para documentos de deuda con fecha clara); M01, M05 y M06 no. Con eso se fija el título, la explicación y la acción de `error-004`.
2. **Formatos admitidos** (Producto con Sergio, BUG-98): la regla M01 dice PDF, Excel y CSV, pero en M05 se admitieron JPG y PNG. Definir si las imágenes se admiten; si no, `carga-001` las rechaza al elegirlas.
3. **Estado de `error-003`** (Producto): ¿«No procesable», o vigencia desconocida con baja confianza, como indica M04?
4. **Lectura parcial** (Producto): ¿un documento del que se obtuvo solo una parte de la información se muestra como «Verificado» con un aviso, o necesita su propio código?
5. **Documento previamente descartado** (Producto): si el usuario quitó un documento y lo vuelve a subir, ¿se procesa de nuevo o aplica `carga-004`?
6. **Variantes de Diseño:** filas por estado con su acción, avisos de rechazo al elegir el archivo (sin ocupar cupo en el contador), recuperación cuando el análisis no deja nada usable y tandas mixtas. Los tipos «Informativo» y «Requiere acción» se distinguen visualmente de los errores.

## Decisiones que siguen abiertas

1. **PMO · CTA sin documentos usables:** qué se ofrece en la revisión de M04 cuando no hay nada usable, y en una tanda mixta (BUG-67).
2. **PMO · «Revisa tus documentos» en M06:** si la pantalla va en M06, o si el flujo pasa directo a «Tus compromisos» (observación E04 de M06-03).
3. **Diseño · Variantes de Figma:** las del pendiente 6, con los títulos y explicaciones de este catálogo.
