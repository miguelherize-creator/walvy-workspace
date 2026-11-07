# Plan · BUG-123 · Errores de carga documental (Kread)

Fecha: 2026-10-26. Base: catálogo reconciliado v1.1 (`bitacora/2026-10-22-catalogo-errores-carga-documental/`) y las precisiones de Producto (jrodriguez) del 26-10 en BUG-123. Código revisado: back `origin/qa` a5ebadcd, front `origin/qa` 6c19aa33.

## Qué cerró Producto el 26-10

| Tema | Decisión | ¿Pide V.º B.º de Kabeli? |
| --- | --- | --- |
| Vigencia (`error-004`) | Carga inicial con hasta **3 meses** de historial. Período actual: normal. Anterior dentro de 3 meses: se procesa con aviso informativo «Documento admitido · Usaremos sus datos en el período correspondiente». Más de 3 meses: `error-004` «Documento desactualizado · Esta cartola supera los tres meses permitidos. Carga una más reciente.» No es regla de vigencia financiera: M04-RGL-013 no cambia; en tarjetas manda el ciclo, no la fecha de la compra | Sí |
| Formatos (`carga-001`) | **No** se admiten JPG ni PNG en ningún módulo, incluido M05. Solo PDF, Excel y CSV, rechazados al elegir y sin ocupar cupo | No (coordinar con Ana y Sergio, BUG-98) |
| `error-003` | Sin fecha de cierre **no** rechaza la cartola: se conservan los movimientos con fecha confiable y el estado dice «ciclo no verificable, confianza limitada» | No |
| «Verificado» y lectura parcial | Distinguir archivo admitido, documento analizado e información utilizable. Si «Verificado» solo significa admitido, la etiqueta debe decirlo. Resultado parcial con señal propia (TR-M04-063), sin código nuevo | Sí |
| «Quitar» y `carga-004` | `carga-004` solo si el documento ya se analizó bien (permite recuperar el resultado). Admitido sin analizar: no aplica. Falla transitoria: reintenta. No procesable: huella temporal (M1-DP-004). Quitar de la selección no borra datos ya incorporados; la eliminación definitiva no se restaura | Sí |
| BUG-67 · M04 | Sin usables: cargar otro o deuda manual, sin diagnóstico. Tanda mixta: se conservan los válidos; los fallidos mantienen su recuperación. Nunca «Comenzar diagnóstico» para resolver un no procesable | No |
| M06 · E04 | Tras el análisis se va a **«Tus compromisos»**, sin «Revisa tus documentos» obligatorio. Los pagos detectados se revisan desde su sección | No |

## Qué hay hoy en el código

- **Back** ya clasifica la falla en dos ejes en `statement_imports`: `failureReason` (`non_processable` / `outdated` / `transient`, decide si `/retry` acepta) y `failureCause` (`incompatible_file` / `insufficient_data` / `reading_failure` / `outdated_document`). El `errorMessage` conserva prefijos (`[NOT_USEFUL_DOCUMENT]`, `[UNSUPPORTED_BANK]`, `[SERVICE_ERROR]`, `[OUTDATED_DOCUMENT]`, `[WRONG_PASSWORD]`, `[UNKNOWN_ERROR]`).
- **Vigencia:** `MAX_STATEMENT_AGE_DAYS = 90` (`src/imports/statement-currency.ts`), con fallo `[OUTDATED_DOCUMENT]`.
- **Fecha de cierre no encontrada:** hoy falla como `[UNSUPPORTED_BANK] No pudimos determinar el período…`, o sea se rechaza toda la cartola.
- **Admisión:** el back acepta PDF, Excel, CSV y `octet-stream` con sniffing, hasta 30 MB (`statement-import.controller.ts`). Hay elegibilidad pre-Kread (BUG-17). Dedup por `sha256` con memoria de rechazos en Dynamo (`findRejection`).
- **Front** decide la pantalla por el prefijo (`features/auth/utils/importErrorCode.ts`: `parseImportErrorCode` + `failedDocumentRow`), con textos viejos («No procesable», «Tiene más de 90 días», «No verificable», «Error temporal»). La fila dice «Verificado» al admitir (`components/StatementDocRow.tsx`). `utils/statementFile.ts` sabe aceptar imágenes con `acceptImages`; hoy ningún módulo lo activa.
- **Reintento:** `POST /statement-imports/:id/retry` existe para fallas `transient`.

## Plan

Una sola fuente de verdad: el back devuelve el **código del catálogo** y el front pinta título, explicación, tipo visual y acción desde una tabla única. Los prefijos de `errorMessage` se mantienen mientras haya builds viejos.

### Fase 0 · Cierre funcional (sin código)

1. Responder a Producto en BUG-123 con el V.º B.º de Kabeli a: ventana de 3 meses, semántica de «Verificado» y semántica de «Quitar».
2. Catálogo v1.2 (conservando v1.1): textos nuevos de `error-004`, aviso «Documento admitido», `error-003` como confianza limitada, `carga-004` según estado alcanzado, BUG-67 y E04 cerrados.
3. Pedir a Diseño las variantes (filas por estado, avisos de rechazo, informativo vs error, parcial, tanda mixta).

### Fase 1 · Back (un PR contra `qa`, con contrato en `docs/api/`)

| # | Cambio | Código del catálogo | Tickets |
| --- | --- | --- | --- |
| B1 | Campo nuevo `errorCode` (`carga-00x` / `error-00x`) en el import, derivado en `classifyFailure`; se mantiene `failureReason`/`failureCause` | todos | BUG-18, BUG-87 |
| B2 | Separar estructura no soportada (`error-006`, no reintentable) de falla recuperable (`error-005`). Nada recuperable cae en `[UNSUPPORTED_BANK]` ni en `[UNKNOWN_ERROR]` | `error-005`, `error-006` | BUG-87, BUG-18 |
| B3 | Ventana de 3 meses calendario en vez de 90 días; dentro de la ventana, período anterior se procesa con aviso informativo; tarjetas por ciclo | `error-004` + aviso | — |
| B4 | Sin fecha de cierre: conservar movimientos con fecha confiable y marcar el import como procesado con «ciclo no verificable» (confianza limitada), no como fallo | `error-003` | — |
| B5 | Sin movimientos ni deudas: resultado informativo, no fallo de error | `error-002` | — |
| B6 | Dedup según estado: analizado OK → `carga-004` con referencia al import existente; transitorio → reprocesa; no procesable → huella (ya existe) | `carga-004` | BUG-96 |
| B7 | Rechazo explícito de imágenes en la admisión con código `carga-001` | `carga-001` | BUG-98 |

Riesgos: B4 y B5 cambian el estado final de un import (de `failed` a procesado con aviso); revisar quién lee `status = failed` en M01/M04/M05/M06 antes de tocarlo. B3 toca la suficiencia de M01: el documento fuera de ventana no suma.

### Fase 2 · Front (PR contra `qa`, después del back)

| # | Cambio | Código |
| --- | --- | --- |
| F1 | Tabla única `documentErrorCatalog` (código → título, explicación, tipo visual, acción) que reemplaza `failedDocumentRow`; lee `errorCode` y cae al prefijo si no viene | todos |
| F2 | Rechazos al elegir (`carga-001` a `003`, `007`): aviso inmediato, el archivo no entra a la lista y el contador cuenta solo admitidos | `carga-001/002/003/007` |
| F3 | Acciones en la fila: «Reintentar carga» (`carga-005`), «Reintentar análisis» (`error-005`, vía `/retry`), contraseña inline (`carga-006`, tratamiento M01) | `carga-005/006`, `error-005` |
| F4 | Tipos visuales: informativo (`carga-004`, `error-002`, «Documento admitido») sin rojo; parcial con señal propia | `carga-004`, `error-002`, `error-003` |
| F5 | Etiqueta «Verificado» según la semántica aprobada (admitido vs analizado) | — |
| F6 | `carga-004`: «Ver resultado» del análisis existente en vez de reanalizar | `carga-004` |
| F7 | M04 · BUG-67: sin usables, solo «Cargar otro» y «Agregar deuda manual»; tanda mixta conserva los válidos; sin «Comenzar diagnóstico» | — |
| F8 | M06 · E04: después del análisis, navegar a «Tus compromisos» (coordinar con Leonardo; toca lo que vio QA en BUG-125) | — |

### Fase 3 · QA

- Un fixture por código (los 13) más: archivo dañado, lectura parcial, contraseña incorrecta, documento quitado y vuelto a subir (analizado / sin analizar / fallido), tanda mixta, cartola de tarjeta con cuotas antiguas, documento de 2 y de 4 meses.
- Evidencia en Android e iOS con resultado posterior y recuperación; adjuntar los fixtures, como pidió Producto.

## Orden y tickets

1. Fase 0 (hoy) → desbloquea el resto.
2. B1 + B2 + B7 (cierran BUG-18, BUG-87, BUG-98) → F1 + F2 + F3.
3. B3 + B4 + B5 + B6 (vigencia, fecha, informativos, dedup; BUG-96) → F4 + F5 + F6.
4. F7 (BUG-67) y F8 (E04) en paralelo, por módulo.
5. Fase 3 por cada entrega.

Pendiente de Diseño para pulir lo visual: no bloquea F1–F3, que pueden usar los componentes actuales.
