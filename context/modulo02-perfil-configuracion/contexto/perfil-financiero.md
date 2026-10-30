# Pantalla: Perfil Financiero

**Ruta:** `/(auth)/financial-profile`
**Pantalla:** `front-walvy/expo/features/profile/ui/FinancialProfileScreen.tsx`
**Hook:** `front-walvy/expo/features/profile/hooks/useFinancialProfile.ts`

Verificado contra `fix/bug57-retomar-onboarding-feedback` (front-walvy#383, base `qa`) el 2026-10-30.

---

## 1. Qué es

«Tu perfil financiero» (M02) resume el mes del usuario. **M02 no calcula nada propio salvo el Disponible**: cada bloque lo produce su dueño y la pantalla lo proyecta (Doc. Funcional M02 v1.3, BDD-M02-15: «consumir output canónico; no reconstruir recurrencia, vencimiento, pago ni Margen»).

Un bloque sin dato **no desaparece ni se vuelve $0**: conserva su lugar con barras neutras (CT-M02-02). El diseño de ese estado está pendiente de un rediseño del diseñador (2026-10-28).

---

## 2. Los cuatro casos

`deriveCase(profile, diagnosis, onboardingIncomplete)`:

| Caso | Condición | Modal de entrada | CTA principal |
|---|---|---|---|
| **A** | Sin perfil y sin diagnóstico (404 de `/profile/diagnosis`) | «Aún no podemos mostrar tu perfil» | Preparar mi perfil |
| **B** | Sin perfil, con diagnóstico, onboarding **no** iniciado | «Tu perfil ya tiene una base inicial» | Mejorar precisión |
| **C** | Onboarding iniciado sin terminar, **o** perfil con suficiencia `partial`/`insufficient`/`blocked` | «Tu perfil ya muestra señales útiles» | Continuar mi perfil |
| **D** | Perfil con suficiencia `sufficient` | «¡Felicidades! Tu perfil financiero está al día.» | CTA dominante del backend |

- **Salir en G3** (análisis en curso) da **Caso A**: todavía no hay diagnóstico. El Caso C de M02-09 aparece al salir en G4 («Revisa tus documentos»).
- **A, B y C retoman el onboarding** con `resumeOnboarding()`: consulta `getOnboardingStatus()` y abre la pantalla del `currentGate` (`ONBOARDING_GATE_ROUTE`, G1→foco, G2→carga, G3→análisis, G4→revisión, G5→primera lectura). Mientras consulta, el botón (`RetomarCtaButton`) muestra spinner, queda deshabilitado y una ref descarta toques repetidos (BUG-57).
- **D** muestra el CTA de `diagnosis.dominantCtaType`. El catálogo de CTAs del Perfil está pendiente (BUG-127).

---

## 3. Fuentes de cada bloque

`load()` pide todo con `Promise.allSettled`: un fallo parcial no tumba el resto.

| Bloque | Dueño | Fuente | Sin dato |
|---|---|---|---|
| Ingreso principal | M01/M05 + manual | `selectIngresoPrincipal(profile, summary)`: sueldo detectado (`summary.detectedMonthlyIncome > 0`) → «Calculado»; si no, `profile.monthlyIncomeEstimate` → «Sueldo»; si no, sin dato | Barra (`SinDatoValor`) |
| Disponible | **M02** | `profile.disponible` de `GET /profile/financial`, leído con `resolveDisponible`; editable con el lápiz (`DisponibleSheet`, `PUT`/`DELETE` del Disponible) | Barra; el lápiz sigue visible |
| Salud de deuda | M04 | `profile.debtHealth` | «Sin datos suficientes» |
| Ruta despeje | M04 | `GET /debts/route/current` → `eligibility` | Texto de su estado |
| Compromisos | **M06 (pendiente)** | **Ninguna.** Siempre sin dato hasta el contrato M06 → Perfil (BUG-127) | Barras |
| Top recurrentes | M05 | `GET /budget/recurrentes?month=<mes del diagnóstico>` | Barras |
| Instrumentos detectados | M05 | `GET /profile/financial/instruments` (agrupado por institución) | Barras |
| Regla financiera activa (D) | M02 | `profile.activeFinancialRule.nameEs`; sin elección, el backend manda `50/30/20` (`system_default`) | — |
| Precisión (D) | Backend | `resolvePrecision(diagnosis.sufficiencyStatus)`: sufficient→Alta, partial→Media, insufficient/blocked→Baja | — |
| Sin categorizar (D) | M05 | `diagnosis.uncategorizedMovementsCount` | Se oculta |

### Ingreso: todos los documentos, sin sumar
`loadSummary()` lee el `summary` de **todos** los imports `parsed` y se queda con el de mayor `detectedMonthlyIncome` (`summaryConMasIngreso`). No se suma: dos cartolas de la misma cuenta traerían el mismo sueldo dos veces. Las líneas de los imports **no se descargan**.

Sin sueldo detectado ni ingreso declarado, el ingreso queda **sin dato**. El total de abonos (rentabilidad, transferencias recibidas) no es ingreso principal (WBUG-70).

### Top recurrentes: el mes de la lectura
`/profile/diagnosis` sin `month` devuelve el último mes con lectura, que no tiene por qué ser el mes en curso (una cartola de septiembre leída en octubre). El Top se pide para `diagnosis.month`; sin diagnóstico, sin `month` (el backend usa el mes en curso).

La definición de «recurrente» (umbral de 1 mes en el backend, sin contrato M05) está pendiente en BUG-127.

### Compromisos: por qué no se arma desde la cartola
Antes se calculaba en el front con las líneas `flowType === "fixed"` del último import (`calcMetrics`, eliminado en front-walvy#383). Desde back-walvy#437 (BUG-129) esos gastos fijos llegan a M06 como **candidatos sin confirmar**, y la detección de un movimiento no confirma un compromiso. Mostrarlos en el Perfil contradecía a M06 y a BDD-M02-15.

Contradicción abierta (BUG-127): M02 v1.3 (X02-06, IF-M02-006) pide un resumen de M06; M06 v1.0 (CT-M06-15) dice que el Perfil solo recibe una señal de calidad, sin montos. Opciones planteadas: contador desde `GET /payments/summary`, subtotal con cobertura, o lista con montos con excepción de Producto. Dirección acordada con Miguel: los compromisos del Perfil son los de M06.

---

## 4. Componentes

```
FinancialProfileScreen
├── IngresoRow                 — Ingreso principal + Disponible (lápiz)
├── SinDatoValor               — barra de cifra sin dato, a11y «Sin dato»
├── AlertsRow                  — Salud de deuda + Ruta despeje
├── SaludDeudaExplicacion      — explicación de Salud de deuda, si existe
├── CompromisosPlaceholderCard — Compromisos sin dato (siempre, hasta BUG-127)
├── TopRecurrentesCard / TopRecurrentesPlaceholderCard
├── InstrumentosCard / InstrumentosPlaceholderCard
├── ReglaActivaRow · PrecisionRow · SinCategorizarCard   — solo D
├── DominantCtaBanner          — CTA del backend (D)
├── MejorarPrecisionCta (B) · CompletarPerfilCta (C) · PrepararPerfilCta (A)
│     └── RetomarCtaButton     — spinner + guard de doble toque
├── LecturaNoConfirmadaNotice  — C cuando el diagnóstico falló por red
├── BlurredProfileView         — Caso A: todas las tarjetas con barras
├── NoDataModal                — modal de entrada por caso (ENTRY_MODAL_COPY)
└── DisponibleSheet            — edición del Disponible (archivo aparte)
```

- **Caso A usa barras, no blur.** El `BlurView` sobre montos de ejemplo dejaba las cifras legibles en Android (M02-07); el usuario no debe ver datos que parezcan suyos.
- **`DisponibleSheet`** se cierra arrastrando el tirador o el título (mismo `PanResponder` que `CaptureManualSheet`).
- Tipografía: Manrope (`fontFamily.*`). Figma sigue en Aptos y eso no es divergencia.

---

## 5. Pendientes

| Tema | Dónde |
|---|---|
| Contrato M06 → Perfil para Compromisos | BUG-127 · front-walvy#339 |
| Definición de Top recurrentes (umbral, M05/M06, subcategoría vs comercio) | BUG-127 · front-walvy#339 |
| Catálogo de CTAs del Caso D | BUG-127 |
| Rediseño del estado sin dato | Diseñador (2026-10-28) |
| Medición de tiempos de carga por tramo | BUG-61 |

---

## 6. Archivos

| Archivo | Qué |
|---|---|
| `features/profile/ui/FinancialProfileScreen.tsx` | Pantalla y sub-componentes |
| `features/profile/hooks/useFinancialProfile.ts` | `load`, `deriveCase`, `selectIngresoPrincipal`, `loadSummary` |
| `features/profile/ui/DisponibleSheet.tsx` | Editor del Disponible |
| `features/profile/disponible.ts` · `precision.ts` · `saludDeuda.ts` | Reglas puras de cada bloque |
| `features/auth/utils/onboardingGates.ts` | Gate pendiente → pantalla |
| `api/financialProfileService.ts` | Perfil, Disponible, instrumentos |
| `api/budgetService.ts` | `listTopRecurrentes(month)` |

Contratos del backend: `back-walvy/docs/api/profile/` (`financial.md`, `diagnosis.md`, `disponible.md`, `instruments.md`) y `back-walvy/docs/api/budget/top-recurrentes.md`.
