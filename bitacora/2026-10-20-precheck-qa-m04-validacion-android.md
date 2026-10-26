# Precheck QA · M04 Ruta Despeje · Resultados de validación Android

Numeración del cliente: **M04 = Ruta Despeje**. Paso a paso para repetir, antes que QA Walvy, cada punto del informe «Resultados de validación Android · M04 Fase 1 · Candidato v0.12» (04-10-2026, [Google Doc](https://docs.google.com/document/d/114jZ4QgdhyJojqklnoYaYQbvuTZYg-p0/edit)).

Estado del código al 20-10-2026. Leyenda: ✅ corregido, probar · 🔒 bloqueado (espera Producto/Diseño), sólo registrar · 📋 ajuste de contrato/UX, verificar que no cambió · 🔎 seguimiento, observar y anotar.

## Antes de empezar

| Qué | Valor |
|---|---|
| App | `front-walvy` rama `qa` en Expo Go, simulador iPhone 16e. Para M04-05/06 mientras front-walvy#325 no esté mergeado: rama `fix/bug-72-duplicado-resuelto` |
| Backend | `EXPO_PUBLIC_BACKEND_BASE_URL=https://api-qa.sonark.tech` |
| Cuenta | **Una cuenta limpia por bloque** (registro nuevo). Walvy contaminó TR-M04-067 reutilizando la cuenta de TR-M04-058 (M04-02); no repetir eso |
| Documentos | En «En mi iPhone» del simulador (comando abajo) |

Copiar un archivo al simulador (el `ls`, en otra línea):

```bash
cp "/ruta/al/archivo" "$(xcrun simctl get_app_container booted com.apple.DocumentsApp groups | awk '/LocalStorage/{print $2}')/File Provider Storage/"
```

| Archivo | Para | Dónde |
|---|---|---|
| `QA_CMF_duplicado_BUG72.csv` | M04-06 (duplicado: Banco Prueba QA, $100.000 y $101.500) | `bitacora/fixtures-precheck-m04/` |
| `MAstercard_CMR .pdf`, `Estado de Cuenta TCR BCI- Agosto.pdf` | M04-03/04 (procesamiento con deuda) | `Kread-Kartolas/cartolas/K-Read/` |
| Fixtures de Walvy (`FIX-M04-PDF-NO-DEBT-DATA-01.pdf`, `FIX-M04-CMF-CSV-SYNTH-DUPLICATE-01.csv`) | M04-01/02 tal como los corrió QA | No están en el repo: pedirlos a JM si se quiere el recorrido exacto |

Duplicados: la detección exige el mismo **acreedor** (`creditorLabel`), que sólo trae un documento. Dos deudas manuales nunca se detectan como duplicado.

Reiniciar Metro con `--clear` si la app muestra la pantalla por defecto de Expo.

## Resumen

| # | Hallazgo | Jira | Estado | Código |
|---|---|---|---|---|
| M04-01 | «Comenzar diagnóstico» en la rama de documento no procesable | BUG-67 | 🔒 | — |
| M04-02 | Nueva ingesta recupera un documento anterior | BUG-68 | 🔒 | — |
| M04-03 | Modal de M04 sobre otra superficie | BUG-69 | ✅ | front-walvy#306 |
| M04-04 | «Avisarme cuando esté listo» devuelve a M04 | BUG-70 | ✅ (aviso de fin pendiente de Diseño) | front-walvy#306 |
| M04-05 | «Dejar pendiente» sin señal | BUG-71 | ✅ | front-walvy#325 |
| M04-06 | «Es la misma deuda» deja dos deudas (NO CUMPLE TR-M04-067) | BUG-72 | ✅ | back-walvy#399, #400 · front-walvy#325 |
| M04-07 | Guardar confirma la deuda documental (TR-M04-059) | — | 📋 | — |
| M04-08 | «Monto total de deudas» en resultado parcial (TR-M04-069) | — | 📋 | — |
| M04-09 | Deuda informal: compromiso + frecuencia (TR-M04-052) | — | 📋 | — |
| M04-10 | Snackbar de guardado poco visible | — | 🔎 | — |
| M04-11 | Señales de datos faltantes | — | 🔎 | — |
| M04-12 | Tipografía y wrapping vs Figma | — | 🔎 | — |
| HO-002/003/008/009 | Seguimientos | — | 🔎 | — |

---

## M04-03 · Modal de M04 sobre otra superficie · BUG-69 · ✅

Qué valida Walvy: el procesamiento sigue en segundo plano sin invadir Home ni Mi perfil.

| # | Hacer | Esperado |
|---|---|---|
| 1 | Cuenta limpia → Ruta Despeje → Cargar documentos → `MAstercard_CMR .pdf` → Siguiente | Pantalla «Analizando» |
| 2 | Mientras analiza, ir a **Inicio** y después a **Mi perfil** | Se navega normal |
| 3 | Quedarse en Mi perfil ≥ 1 minuto | **No** aparece «Parece que el análisis está tardando más de lo esperado» ni cambia la pantalla |
| 4 | Volver a Ruta Despeje | Lleva al paso que corresponde (revisión con el documento) |

Si el análisis termina antes del paso 2, repetir con el otro estado de cuenta.

Resultado: ☐ ✅ ☐ ❌ · Notas:

## M04-04 · «Avisarme cuando esté listo» · BUG-70 · ✅

| # | Hacer | Esperado |
|---|---|---|
| 1 | Cargar un estado de cuenta y **quedarse en «Analizando»** hasta el modal de demora (≈45 s) | Modal con «Avisarme cuando esté listo» |
| 2 | Tocar «Avisarme cuando esté listo» | Va a Inicio |
| 3 | Esperar a que termine el análisis | **Sigue en Inicio**: no vuelve solo a M04 |
| 4 | Volver a Ruta Despeje | Muestra el resultado de la carga |

Pendiente conocido: el criterio de cierre también pide **comunicar** que el análisis terminó. Hoy no hay aviso; queda para Diseño. Anotar si QA lo reporta.

Resultado: ☐ ✅ ☐ ❌ · Notas:

## M04-05 · «Dejar pendiente» · BUG-71 · ✅

| #   | Hacer                                                                           | Esperado                                                                                           |
| --- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 1   | En «Revisa tus deudas», tocar una deuda con chip «Faltan datos» para expandirla | Muestra «Completar datos» y «Dejar pendiente»                                                      |
| 2   | Tocar **«Dejar pendiente»**                                                     | La tarjeta se colapsa **y** aparece abajo *«» queda pendiente. Puedes completarla cuando quieras.* |
| 3   | Revisar la deuda                                                                | Sigue con «Faltan datos», no confirmada; el contador no cambia                                     |
| 4   | Expandir y colapsar otra con el **chevron**                                     | **No** aparece el aviso (así se distingue la decisión)                                             |

Ojo con M04-10: el aviso sale abajo, igual que el de «Deuda confirmada».

Resultado: ☐ ✅ ☐ ❌ · Notas:

## M04-06 · «Es la misma deuda» · BUG-72 · ✅ (NO CUMPLE en v0.12)

| # | Hacer | Esperado |
|---|---|---|
| 1 | Cuenta limpia → Cargar documentos → `QA_CMF_duplicado_BUG72.csv` → Siguiente | Dos deudas «Banco Prueba QA», ambas con «Posible duplicado»; aviso «Tienes posibles duplicados»; «Ver resultado» bloqueado |
| 2 | Expandir una → «Resolver duplicado» → **«Es la misma deuda»** | Queda **una sola** deuda; desaparece el aviso de duplicados |
| 3 | Completar datos y Guardar (confirma, ver M04-07) → «Ver resultado» | «Monto total de deudas» = **$100.000** (no $201.500) |
| 4 | Regresión: descartar la deuda que queda | Ruta Despeje muestra su estado vacío, **no** una «Revisa tus deudas» vacía (back-walvy#400) |
| 5 | Otra cuenta limpia, mismo CSV → «**Son distintas**» | Quedan las dos; el total suma ambas |
| 6 | Otra cuenta limpia → «**Es la original**» | Queda una, la elegida |

Resultado: ☐ ✅ ☐ ❌ · Notas:

## M04-01 · CTA en la rama no procesable · BUG-67 · 🔒

Bloqueado: falta definir qué CTA corresponde en «Revisa tus documentos» (ver comentario en BUG-67). Sólo registrar el comportamiento actual.

| # | Hacer | Hoy se ve |
|---|---|---|
| 1 | Cuenta limpia → Cargar documentos → un PDF **financiero pero sin deuda** (el fixture de Walvy) → Siguiente | Documento «No procesable», «Cargar más documentos», «Agregar deuda manual» **y** «Comenzar diagnóstico» |

Desde BUG-17, un PDF **no financiero** (un manual) ya no llega a esta pantalla: se rechaza al seleccionarlo con «No se puede usar». Para reproducir M04-01 hace falta un PDF financiero sin deuda.

Resultado: ☐ sigue igual ☐ cambió · Notas:

## M04-02 · Nueva ingesta con estado previo · BUG-68 · 🔒

Bloqueado: falta definir si «Revisa tus documentos» aísla la carga actual o retoma la anterior (ver BUG-68). HO-009 es su regresión.

| # | Hacer | Hoy se ve |
|---|---|---|
| 1 | Después de M04-01, en la **misma cuenta**, cargar otro documento | Reaparece el PDF «No procesable» anterior junto al nuevo |

Resultado: ☐ sigue igual ☐ cambió · Notas:

## M04-07 · Guardar confirma la deuda documental · TR-M04-059 · 📋

Posición Walvy: **mantener** el comportamiento actual; ellos actualizan contrato y Figma. Verificar que no cambió.

| # | Hacer | Esperado |
|---|---|---|
| 1 | Deuda documental pendiente → «Completar datos» → Guardar | Pasa a «Deudas confirmadas» |
| 2 | Expandir, salir o «Dejar pendiente» | **No** confirman |
| 3 | Confirmar | **No** activa Ruta Despeje por sí solo |

Resultado: ☐ ✅ ☐ ❌ · Notas:

## M04-08 · «Monto total de deudas» en resultado parcial · TR-M04-069 · 📋

Walvy va a precisar el contrato del KPI. Anotar qué muestra hoy.

| # | Hacer | Anotar |
|---|---|---|
| 1 | Cuenta con 2 confirmadas y varias pendientes → «Ver resultado» | Presión y Salud en «Pendiente», «Completar pendientes» visible |
| 2 | Leer «Monto total de deudas» | ¿Incluye pendientes? Desde BUG-72 ya **no** incluye las vinculadas ni las descartadas por duplicado |

Hoy la pantalla de resultado suma **todas** las deudas listadas (confirmadas y pendientes); la de Ruta Despeje suma sólo las confirmadas. Es justo la ambigüedad que Walvy pide cerrar.

Notas:

## M04-09 · Deuda informal: compromiso + frecuencia · TR-M04-052 · 📋

| # | Hacer | Esperado |
|---|---|---|
| 1 | «Agregar deuda manual» → tipo de deuda informal (préstamo de un familiar o similar) | Pide «Compromiso de pago» y «¿Cada cuánto lo pagas?» |
| 2 | Guardar sin vencimiento formal | Se guarda: el vencimiento **no** es obligatorio en esta variante |

Pendiente de Walvy: el frame de Figma para esta variante.

Resultado: ☐ ✅ ☐ ❌ · Notas:

## M04-10 · Snackbar de guardado · 🔎

Al confirmar o guardar en una lista larga, ¿se ve el aviso «Deuda confirmada con éxito»? Anotar si queda tapado o fuera de la vista. Aplica también al aviso nuevo de M04-05.

Notas:

## M04-11 · Señales de datos faltantes · 🔎

Al **crear** una deuda manual, ¿se distingue qué es mínimo para registrarla y qué falta para evaluarla? Comparar con lo que se ve al **reabrirla** después de guardar con «Faltan datos».

Notas:

## M04-12 · Tipografía y wrapping · 🔎

Comparar pantallas de M04 con el Figma vigente: líneas por texto, altura, saltos de línea. Sin clipping ni palabras cortadas.

Notas:

## Seguimientos (HO)

| Punto | Qué mirar | Notas |
|---|---|---|
| HO-002 · Interés / CAE / costos | «Completar datos» no los pide. ¿Se extraen de algún documento? | |
| HO-003 · Cronograma | Qué método de proyección usa hoy y cuándo pide completar datos | |
| HO-008 · Tarjeta M04 → M05 | Un estado de cuenta de tarjeta cargado en M04: ¿aparecen sus movimientos en Presupuesto Vivo? | |
| HO-009 · Revisión abierta + nueva ingesta | Regresión de M04-02 (bloqueado) | |
