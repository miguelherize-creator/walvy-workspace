# Catálogo de errores de carga documental · v1.2

Siguiente versión reconciliada que pidió Producto en BUG-123 (jrodriguez, 26-10). La v1.1 se conserva sin cambios en [`catalogo-errores-carga-documental.md`](catalogo-errores-carga-documental.md).

Incorpora:

- Las precisiones de Producto del 26-10.
- El V.º B.º de Desarrollo del 27-10 ([comentario 35065](https://kabeli.atlassian.net/browse/BUG-123?focusedCommentId=35065)).
- Lo que quedó implementado en `qa`: back-walvy#431 y front-walvy#368 (`633a0058`).
- La revisión de Producto del 28-10 ([comentario 35073](https://kabeli.atlassian.net/browse/BUG-123?focusedCommentId=35073)): `carga-003` vuelve al rechazo y `carga-004` se homologa con M1-DP-004.
- La conformidad de Producto del 28-10 ([comentario 35079](https://kabeli.atlassian.net/browse/BUG-123?focusedCommentId=35079)): los 13 códigos quedan alineados y se aprueban «Ya está en la lista» y «Listo para analizar».

Cada código mantiene la cadena **condición → significado → título y explicación → acción → estado posterior → regla**. Aplica a M01, M04, M05 y M06. Cuando el código todavía no hace lo que define el catálogo, se indica en **En código**.

## Qué cambió respecto de la v1.1

| Tema | v1.1 | v1.2 |
| --- | --- | --- |
| Imágenes (`carga-001`) | Pendiente 2 | Cerrado: JPG y PNG no se admiten en ningún módulo, tampoco en M05 |
| `error-003` | Estado posterior pendiente | Cerrado: vigencia no verificable con confianza limitada, sin rechazo |
| `error-004` | Título, acción y umbral pendientes | Cerrado: ventana de tres meses en la carga inicial, como regla de admisión |
| Período anterior dentro de la ventana | No existía | Aviso informativo «Documento admitido». No es uno de los 13 códigos |
| Lectura parcial y «Verificado» | Pendiente 4 | Cerrado: sin código nuevo. La etiqueta pasa a «Listo para analizar» (Producto, 28-10): acredita la admisión, no el análisis |
| Documento quitado y vuelto a subir | Pendiente 5 | Cerrado con el V.º B.º de «Quitar» |
| Sin documentos usables y tanda mixta (BUG-67) | Decisión PMO abierta | Cerrada por Producto |
| «Revisa tus documentos» en M06 | Decisión PMO abierta | Cerrada: M06 va directo a «Tus compromisos» |
| `carga-003` | Rechazo | Se mantiene el rechazo (Producto, 28-10). Sin cola de espera |
| `carga-004` | Documento ya procesado | Condición homologada con los tres casos de M1-DP-004 (Producto, 28-10) |
| Archivo que ya está en la lista | Recuadro rojo de duplicado | Aviso informativo en la fila: «Ya está en la lista» (aprobado por Producto el 28-10) |

## Cómo leer el catálogo

Hay 13 códigos y un aviso, en tres momentos del recorrido:

1. **Al elegir el archivo** (`carga-001`, `002`, `003`, `007`): el archivo no supera la admisión. No ocupa un cupo de los 15 (M1-BC-004).
2. **Durante la subida** (`carga-004`, `005`, `006`): el archivo está en la lista, pero todavía no se analiza.
3. **Después del análisis** (`error-001` a `006` y el aviso «Documento admitido»): el documento se analizó y quedó en un estado.

| Tipo | Qué significa | Cómo se ve | Códigos |
| --- | --- | --- | --- |
| Rechazo | El archivo no cumple una condición de admisión | Aviso al elegirlo; no ocupa cupo | `carga-001`, `002`, `003`, `007`, `error-004` |
| Falla recuperable | Algo falló en Walvy o en la red; el documento sirve | Señal de error con «Reintentar» en la fila | `carga-005`, `error-005` |
| Requiere acción | Falta algo del usuario para continuar | Campo de contraseña en la fila | `carga-006` |
| No procesable | El documento no entrega información utilizable | Señal de error, sin reintento | `error-001`, `error-006` |
| Parcial | Se conserva lo confiable; falta un dato | Señal distinta de error | `error-003` |
| Informativo | No es una falla | Sin rojo ni triángulo | `carga-004`, `error-002`, «Documento admitido» |

## Momentos de un documento

Producto pidió separar tres momentos (26-10, §4):

| Momento | Qué acredita | Dónde se ve |
| --- | --- | --- |
| **Admitido** | Pasó la admisión: formato, tamaño, documento financiero y contraseña. No se ha analizado | Pantalla de carga. Etiqueta **«Listo para analizar»**, aprobada por Producto el 28-10; reemplaza a «Verificado». No se usa «Admitido» porque choca con el aviso «Documento admitido» |
| **Analizado** | El análisis terminó y se sabe qué se obtuvo | Fila del documento en «Revisa tus documentos» |
| **Información utilizable** | Los datos cumplen las condiciones de uso, o quedan identificados como parciales | «Lo que detectamos» y el semáforo. Lo parcial se marca (por ejemplo `error-003`) sin sacar conclusiones financieras que los datos no sostienen (TR-M04-063) |

## Volver a elegir un archivo que ya está en la lista

- **Si ese archivo ya se leyó:** `carga-004` · «Ya tenemos este archivo».
- **Si está elegido sin analizar, o falló:** la fila muestra «Ya está en la lista», en teal y sin rojo. No es un código del catálogo. No se usa `carga-004` porque afirma que el documento ya se procesó, y esa fila no tiene resultado que reutilizar (Producto, 28-10). El texto es provisorio, pendiente de Producto.
- Aplica en Carga tus documentos, Revisa tus documentos y la carga de M04, M05 y M06.

## Qué hace «Quitar» (ícono de papelera)

| Momento | Dónde aparece la papelera | Qué hace |
| --- | --- | --- |
| Antes del análisis | Pantalla de carga de M01, M04, M05 y M06, en cada archivo | Lo saca de la selección. No hay resultado guardado: si se vuelve a elegir, no aplica `carga-004` |
| Documento fallido | Revisa tus documentos (M01) y revisión de M04, M05 y M06 | Cancela su import. Se puede volver a subir y reintentar (M1-DP-004) |
| Carga interrumpida | Analizando de M04, M05 y M06, solo en `carga-005` | Lo saca de la tanda |
| Documento analizado | En ninguna pantalla | Su resultado se conserva. Si se vuelve a subir el mismo archivo, aplica `carga-004` |

La eliminación definitiva de datos no se hace desde la carga; sigue su propio flujo.

## Figma

Frames de la carga documental por módulo, ya aprobados:

| Módulo | 1 · Carga | 2 · Analizando | 3 · Revisa tus documentos |
| --- | --- | --- | --- |
| M01 · Onboarding | [10536:38812](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-38812&m=dev) | [10536:38955](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-38955&m=dev) | [10536:35462](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-35462&m=dev) · [10536:35779](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-35779&m=dev) · [10536:36450](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-36450&m=dev) |
| M04 · Ruta Despeje | [12241:20344](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12241-20344&m=dev) | [12241:20616](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12241-20616&m=dev) | No existe |
| M05 · Presupuesto Vivo | [7714:19995](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=7714-19995&m=dev) | [7714:20507](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=7714-20507&m=dev) | No existe |
| M06 · Pagos | [8859:32166](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=8859-32166&m=dev) | [8859:32774](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=8859-32774&m=dev) | No aplica: va directo a «Tus compromisos» |

El listado de los 13 errores está en [12244:23468](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=12244-23468&m=dev). Cada error se muestra como una fila de documento con su etiqueta, la descripción debajo y la papelera. Los informativos no van en rojo. Las filas con acción («Cargar documento reciente», «Cargar otro documento») todavía no tienen frame.

## 1 · Al elegir el archivo

Regla común: si el archivo incumple una condición de admisión, no se incorpora al conjunto a analizar, se informa la causa y no se descuenta un cupo de los 15 (M1-BC-004, M01-RGL-009, TEC-M1-010).

### `carga-001` · Formato no admitido

- **Condición:** el contenido real del archivo no es PDF, Excel ni CSV. Incluye JPG y PNG en todos los módulos, también M05.
- **Significado:** rechazo de admisión.
- **Título · explicación:** **Formato no admitido** · Puedes subir archivos PDF, Excel o CSV.
- **Acción:** elegir otro archivo.
- **Estado posterior:** el archivo no entra al análisis y no ocupa cupo. El backend responde 400 sin crear el import.
- **Regla:** M1-RN-ONB-021 · TEC-M1-010 · M1-BC-004 · M01-RGL-009 · BUG-98.
- **En código:** en iOS el selector ya deja deshabilitados los archivos que no son PDF, Excel o CSV. En Android el selector abre cualquier archivo y aparece este aviso. El `.xls` binario se convierte a `.xlsx` en el dispositivo antes de subirlo.

### `carga-002` · Archivo muy grande

- **Condición:** el archivo pesa más de 30 MB.
- **Significado:** rechazo de admisión.
- **Título · explicación:** **Archivo muy grande** · El archivo supera el tamaño permitido.
- **Acción:** elegir otro archivo.
- **Estado posterior:** el archivo no entra al análisis y no ocupa cupo.
- **Regla:** M1-RN-ONB-021 · TEC-M1-010 · M1-BC-004.

### `carga-003` · Límite alcanzado

- **Condición:** ya hay 15 documentos admitidos.
- **Significado:** rechazo de admisión.
- **Título · explicación:** **Límite alcanzado** · Puedes agregar hasta 15 documentos.
- **Acción:** quitar uno de los admitidos y volver a elegir el archivo.
- **Estado posterior:** el archivo no entra a la lista y no queda en espera. Los admitidos no cambian.
- **Regla:** M1-RN-ONB-021 · M1-BC-004 · precisión de Producto del 28-10 (§2).

### `carga-007` · Documento no admitido

- **Condición:** la prevalidación, antes de enviar el archivo al análisis, determina que no es un documento financiero admitido (manual, carta, informe sin datos financieros). Pasa antes de consumir el servicio de análisis (BUG-17).
- **Significado:** rechazo de admisión. Se distingue de `error-001` por el momento: aquí el archivo nunca se analiza.
- **Título · explicación:** **Documento no admitido** · Puedes subir cartolas, estados de cuenta o informes de deuda CMF.
- **Acción:** elegir otro archivo.
- **Estado posterior:** «Rechazado»; no ocupa cupo.
- **Regla:** M1-BC-004 · M01-RGL-010 (Rechazado).

## 2 · Durante la subida

### `carga-004` · Ya tenemos este archivo

- **Condición:** la huella de contenido (no el nombre) coincide con un documento de este usuario cuyo análisis **terminó correctamente y tiene un resultado reutilizable**, en este u otro módulo. M1-DP-004 distingue tres casos según el resultado anterior:

  | Resultado anterior | Tratamiento |
  | --- | --- |
  | Procesado correctamente, con resultado reutilizable | `carga-004`: se reconoce el documento y se usa el resultado existente |
  | Falla técnica transitoria | No es `carga-004`: el archivo se procesa de nuevo |
  | Documento no procesable por sí mismo (no es un documento financiero, o no entrega ningún dato utilizable) | No es `carga-004`: se conservan temporalmente la huella, el motivo y la versión del procesador, y una nueva subida devuelve el mismo resultado sin volver a analizarlo |

  Que falte la fecha de cierre no vuelve no procesable un documento: es `error-003`, que conserva los movimientos con fecha confiable.

  Un archivo solo admitido, sin análisis, tampoco cuenta. Que un documento haya pasado por el analizador no significa que tenga un resultado válido que recuperar.
- **Significado:** informativo. No es un error.
- **Título · explicación:** **Ya tenemos este archivo** · Lo procesamos anteriormente. No necesitas volver a subirlo.
- **Acción:** ninguna. El resultado anterior se consulta en «Lo que detectamos» (M01) o en el paso siguiente de M04, M05 y M06.
- **Estado posterior:** no se reanaliza ni se duplican movimientos, deudas, compromisos o suficiencia.
- **Regla:** M1-DP-004 · M1-RN-ONB-024 · M1-V43 · precisión de Producto del 28-10 (§3).
- **En código:** el backend sigue los tres casos. La huella de un documento no procesable se conserva 30 días; todavía no hay versionado del procesador que la invalide antes (pendiente técnico, ver «Pendientes»). Cuando Kread no sabe clasificar un archivo (cobertura del clasificador, no propiedad del documento) se trata como falla transitoria y se puede reintentar. La acción para consultar el resultado espera el frame de Diseño.

### `carga-005` · Carga interrumpida

- **Condición:** la subida no terminó o no hubo respuesta del servidor (conexión cortada, tiempo agotado). El archivo no llegó y no existe un import que reanalizar.
- **Significado:** falla recuperable de transferencia.
- **Título · explicación:** **Carga interrumpida** · No terminamos de recibir el archivo. Puedes intentarlo nuevamente.
- **Acción:** **«Reintentar carga»** o quitar.
- **Estado posterior:** nunca se comunica que el archivo quedó listo. Al reintentar se vuelve a subir y, si se completa, queda admitido.
- **Regla:** M1-BC-003 · TEC-M1-010 · M01-RGL-009.

### `carga-006` · Archivo protegido

- **Condición:** el PDF tiene contraseña y no se abrió con las tres variantes automáticas del RUT del usuario.
- **Significado:** requiere acción del usuario.
- **Título · explicación:** **Archivo protegido** · Necesitamos una contraseña para abrirlo.
- **Acción:** ingresar la contraseña y tocar «Verificar», como en el frame aprobado de M01 ([10536:38812](https://www.figma.com/design/v45c4HTKnPnU0XABMa5vjY/Walvi-APP---Edificate-Inteligente?node-id=10536-38812&m=dev)). Si es incorrecta, el campo muestra «Contraseña inválida» y se puede corregir sin reiniciar el proceso.
- **Estado posterior:** el documento queda restringido hasta desbloquearlo. La contraseña no se guarda ni se registra.
- **Regla:** M1-DP-003 · M1-RN-ONB-022 · M1-V41 · TEC-M1-011 · M1-HU-034. Antes de pedirla, Walvy intenta una vez cada variante: RUT sin DV, últimos 4 dígitos y primeros 4 dígitos.

## 3 · Después del análisis

Mientras el análisis sigue en curso, la fila muestra **«Analizando»** y no un error anticipado (M01-RGL-014).

### Vigencia de la carga inicial

Regla que definió Producto el 26-10 y que aplican `error-004` y el aviso «Documento admitido»:

- La carga inicial admite **hasta tres meses calendario** de historial, contados por el **período de la cartola** (fecha de cierre). No es obligatorio cargar los tres meses.
- **No es una regla general de vigencia financiera.** M04-RGL-013 sigue igual: 30 días para datos críticos de deuda, 60 días para documentos y deuda informal, y ciclo vigente para tarjetas.
- **Tarjetas de crédito:** no usan esta ventana; se rigen por el ciclo de facturación. Una cuota de una compra antigua no rechaza la cartola.
- Cada movimiento se registra en el período de su propia fecha.
- Para M01, M05 y M06 no se trasladan umbrales de M04 (ver «Pendientes»).

| Período de la cartola | Resultado |
| --- | --- |
| Actual | Se procesa normal, sin aviso |
| Anterior, dentro de los tres meses | Se procesa con el aviso «Documento admitido» |
| Más de tres meses | `error-004` |
| Sin fecha de cierre | `error-003` |

### «Documento admitido» (aviso, no es un código de error)

- **Condición:** el período de la cartola es anterior al actual, pero está dentro de los tres meses.
- **Significado:** informativo.
- **Título · explicación:** **Documento admitido** · Usaremos sus datos en el período correspondiente.
- **Acción:** ninguna.
- **Estado posterior:** procesado; sus datos se usan en su período.
- **Regla:** precisión de Producto del 26-10 (BUG-123, §1).

### `error-001` · Documento sin datos extraíbles

- **Condición:** el documento pasó la admisión, pero el análisis no obtiene información utilizable, o el contenido no corresponde al tipo solicitado (boleta, factura, comprobante). También cuando un PDF no se pudo desbloquear por un motivo que no es la contraseña.
- **Significado:** no procesable. Se distingue de `carga-007` porque el archivo sí se analizó, y de `error-006` porque no es una estructura financiera conocida.
- **Título · explicación:** **Documento sin datos extraíbles** · No pudimos obtener información de este documento. Prueba con otro archivo.
- **Acción:** «Cargar otro documento».
- **Estado posterior:** «No procesable»; no habilita diagnóstico. Se guarda la huella con el motivo para no repetir el mismo análisis (M1-DP-004).
- **Regla:** M1-V40 · M01-RGL-010 (No procesable) · M04-RGL-010.
- **En código:** hoy se ofrece la papelera; el enlace «Cargar otro documento» espera el frame de Diseño.

### `error-002` · Sin movimientos

- **Condición:** el documento se leyó bien, pero no trae movimientos ni deudas.
- **Significado:** informativo. No es una falla.
- **Título · explicación:** **Sin movimientos** · Leímos el documento, pero no encontramos movimientos ni deudas.
- **Acción:** cargar otro documento; en M04, también «Agregar deuda manual».
- **Estado posterior:** el documento queda procesado y sin aporte; por sí solo no habilita el diagnóstico.
- **Regla:** M1-RN-ONB-007 (carga insuficiente no es error) · M04-RGL-010.
- **En código:** la fila muestra el aviso informativo sin acción propia; se usan «Cargar más documentos» y el ingreso manual de cada pantalla.

### `error-003` · Falta fecha de cierre

- **Condición:** se leyó la cartola, pero no la fecha de cierre del período.
- **Significado:** vigencia o ciclo no verificable, con confianza limitada. **No es un rechazo.**
- **Título · explicación:** **Falta fecha de cierre** · No encontramos la fecha de cierre de esta cartola. Revisa que aparezca en el documento.
- **Acción:** cargar la cartola completa, si la tiene.
- **Estado posterior:** procesado con aviso. Se conservan los movimientos con fecha confiable y se registran en su período; se descartan los que no tienen una fecha real. Queda pendiente solo el cierre o ciclo.
- **Regla:** M1-V42 · M04-RGL-013 · Anexo BDD M04 (vigencia desconocida) · precisión de Producto del 26-10 (§3).

### `error-004` · Documento desactualizado

- **Condición:** el período de la cartola, identificado de forma confiable, supera los tres meses de la carga inicial. No aplica a tarjetas de crédito.
- **Significado:** rechazo por vigencia de la carga inicial.
- **Título · explicación:** **Documento desactualizado** · Esta cartola supera los tres meses permitidos. Carga una más reciente.
- **Acción:** «Cargar documento reciente».
- **Estado posterior:** no aporta movimientos a la carga histórica inicial. No elimina información registrada antes.
- **Regla:** precisión de Producto del 26-10 (§1) · M01-RGL-010 (Desactualizado) · M1-RN-ONB-023 · M1-V42. M04-RGL-013 se mantiene aparte.
- **En código:** el enlace «Cargar documento reciente» espera el frame de Diseño.

### `error-005` · Análisis interrumpido

- **Condición:** falla de Walvy o del servicio de análisis después de recibir el documento: no respondió, tardó demasiado o el documento quedó sin bucket. También cuando la app pierde contacto con el servidor durante el análisis **en tres consultas seguidas**. Un corte breve mantiene «Analizando».
- **Significado:** falla recuperable de procesamiento. El documento sirve.
- **Título · explicación:** **Análisis interrumpido** · Tuvimos un problema al procesar el documento. Puedes intentarlo nuevamente.
- **Acción:** **«Reintentar análisis»**, reutilizando el archivo ya recibido. Antes de reintentar, la app consulta el estado en el servidor: si el análisis siguió y terminó, muestra ese resultado (leído, o su código real, por ejemplo `error-004`); solo llama a `/retry` cuando el fallo no es permanente.
- **Estado posterior:** no se genera diagnóstico; se conservan documentos, selección y avance. El reintento usa el mismo import y no duplica datos. Si ningún documento de la tanda se pudo analizar, la pantalla de análisis muestra «Archivos recibidos · Completado» y «Leyendo movimientos · No se completó», en vez de todas las etapas completadas.
- **Regla:** M1-DP-005 · M1-V47 · M1-RN-ONB-025 · M01-RGL-014.

### `error-006` · Estructura documental no reconocida

- **Condición:** el documento es financiero, pero su estructura todavía no está soportada (layout distinto al de referencia, banco que el servicio no reconoce). Es determinista: reintentar da lo mismo.
- **Significado:** no procesable por estructura. Si la falla es recuperable, el código es `error-005`, nunca este.
- **Título · explicación:** **Estructura documental no reconocida** · Todavía no podemos leer este formato de documento. Prueba con otro archivo, por ejemplo la cartola en PDF.
- **Acción:** «Cargar otro documento». Sin «Reintentar».
- **Estado posterior:** «No procesable», con motivo de estructura no soportada. El backend no acepta `/retry`.
- **Regla:** M1-V40 · M01-RGL-010 · BUG-87.
- **En código:** el enlace «Cargar otro documento» espera el frame de Diseño.

## Tanda mixta y sin documentos usables

Producto lo cerró el 26-10 (TR-M04-058, 063, 069, 070, 072; BUG-67):

- **Sin documentos usables:** se informa el problema y se ofrece cargar otro documento o ingresar la deuda manualmente. No se habilita diagnóstico ni conclusión financiera.
- **Tanda mixta:** se conservan los documentos procesados y sus datos. Los fallidos mantienen su estado y su recuperación, sin invalidar el resto. Esto vale también al retomar: si al volver a la app queda al menos un documento útil, los fallidos vuelven con su código. Si no queda ninguno, se descartan y se abre la carga vacía.
- **Continuación:** si hay deudas detectadas, se permite revisarlas. Lo pendiente no se convierte en conclusión por defecto.
- No se ofrece «Comenzar diagnóstico» para resolver un documento no procesable.

## Por módulo

- **M01:** aplica todo el catálogo. El diagnóstico queda bloqueado mientras no haya información suficiente (M01-RGL-010, M1-RN-ONB-006).
- **M04:** la frescura para evaluar deudas (M04-RGL-013) es una regla de evaluación, distinta de la ventana de tres meses de la carga.
- **M05:** solo la información admitida, procesada y validada entra a movimientos y cálculos. Los documentos rechazados o con falla no se incorporan como datos confirmados. Sin imágenes en el MVP.
- **M06:** al terminar el análisis se va directo a «Tus compromisos», sin «Comenzar diagnóstico» ni una pantalla «Revisa tus documentos» obligatoria. Los pagos detectados quedan por revisar y la carga no los confirma (M06-03, E04).

## Cobertura de QA

| Caso | Código |
| --- | --- |
| Archivo dañado que no se puede abrir | `error-001` si se recibió; `carga-005` si la subida no terminó |
| Contraseña incorrecta | `carga-006` |
| Documento ya procesado correctamente | `carga-004` |
| Documento no procesable vuelto a subir | El mismo resultado anterior, sin volver a analizarlo (M1-DP-004) |
| Documento número 16 con 15 admitidos | `carga-003`: rechazo, sin cola de espera |
| Documento quitado antes del análisis y vuelto a elegir | Se admite de nuevo, sin `carga-004` |
| Documento fallido quitado y vuelto a subir | Se procesa de nuevo (M1-DP-004) |
| Lectura parcial | Se conserva lo confiable y se marca como parcial (`error-003` cuando falta el cierre) |
| Tanda con varios resultados | Ver «Tanda mixta» |
| Corte breve de red durante el análisis | Sigue en «Analizando» |

| Código | Evidencia en BUG-123 |
| --- | --- |
| `carga-001` a `carga-007` | Video iOS del 27-10 |
| `error-003` | Captura del 27-10, forzada en el simulador: falta un archivo real sin fecha de cierre |
| `error-004` | Captura del 27-10: título y explicación aceptados por Producto. QA verifica la acción posterior, el estado y el contador |
| `error-005` | Video del 28-10 con la red cortada durante «Analizando» y «Reintentar análisis» funcionando. El video del 27-10 mostraba `carga-005` porque el corte fue antes de terminar la subida |
| `error-006` | Pendiente. Implementado y cubierto por la prueba del backend `statement-import-failure-purge.spec.ts`, pero no reproducible con archivos reales: Kread lee o rechaza todos los probados y no clasifica siempre igual el mismo archivo. Se pidió a Kread su lista de bancos y formatos soportados |
| `error-001` | Fixtures sintéticos `fixtures/error-001-cooperativa-ficticia.csv` y `.xlsx`: resultado estable. Ver [`fixtures/README.md`](fixtures/README.md) |
| `error-002` | Pendiente, con archivo real |

## Pendientes

1. **Huella de un documento no procesable (técnico, M1-DP-004):** hoy se conserva 30 días, sin invalidación anticipada cuando cambia la versión del procesador. No requiere decisión de Producto.
2. **Vigencia en M01, M05 y M06:** cómo se concilia el uso de los datos con sus reglas de suficiencia, período y ciclo. Producto pidió identificar cualquier criterio que todavía requiera precisión documental, sin trasladar umbrales de M04.
3. **Propagar a reglas y matrices** la ventana de tres meses y la semántica de «Listo para analizar», separando el uso histórico de la evidencia vigente.
4. **Diseño:** filas por estado con su acción («Cargar documento reciente», «Cargar otro documento», consulta del resultado en `carga-004`), etiqueta «Listo para analizar», tipos informativo y parcial distinguidos de los errores, y tanda mixta. Producto quiere revisar las variantes una vez hechas.
5. **Prueba funcional de `error-006` con Kread:** separada de la prueba automática del backend. Espera una condición reproducible o la respuesta de Kread sobre cómo clasifica los documentos.
