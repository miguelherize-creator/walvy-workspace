# Release 006 → main

Rama `release-006` en KabeliDev/back-walvy y KabeliDev/front-walvy, cortada de `origin/main` el 2026-10-21 (back `6cc6339`, front `4e7ea2d`). Reemplaza a `async-release-006`, que se cortó del mismo commit pero le metió qa entero con un merge.

## Qué entra

1. **M1.2: lo declarado a mano en el onboarding** (Leo): ingreso, movimientos y compromisos declarados cuentan para la suficiencia, `sourceType` en movimientos, calendario de fechas, checkbox de cuota desconocida y persistencia del Ingreso principal.
2. **Bugs del Jira**: los 26 que están en QA Kabeli (iOS) y en Listo para re-revisión (Walvy).

## Cómo subir cambios

- Una rama por bug o por grupo chico, que sale de `release-006` y vuelve a `release-006` con un PR. Nada directo a la rama.
- **No mergear qa.** Se trae solo lo del bug, con `git cherry-pick` de los commits o `git checkout origin/qa -- <archivos>`. Antes de abrir el PR, `git diff origin/main --stat` tiene que mostrar solo archivos del bug.
- Commits en español, conventional, con el ID del cliente (`M1-V59`, `TR-M04-067`) y el `BUG-NN`.
- Los comentarios se limpian en el mismo PR del bug (solo el porqué), no en un commit masivo al final.
- Si un fix de back cambia un contrato, `docs/api/` va en el mismo PR. Si el front depende de un endpoint nuevo, se marca en la tabla.
- Al mergear el PR, se marca el bug en esta lista y en el PR de release.

## Bugs

Tablero BUG (board 523) al 2026-10-21: los 5 en **QA Kabeli (IOS)** y los 21 en **Listo para re-revisión (Walvy)**, 26 en total. «Commits en qa» sale de buscar el ID en los mensajes de `origin/main..origin/qa`. Un «—» no quiere decir que no esté hecho: puede estar en un commit que no cita el ID. Los «?» los asigna el equipo. BUG-14 está marcado como duplicado de BUG-13 en el Jira.

| Bug | Estado Jira | Título | Commits en qa (back · front) | Responsable | PR | Estado |
|---|---|---|---|---|---|---|
| BUG-10 | Listo re-revisión | M01-JIRA-001 Guardar y continuar se habilita con datos incompletos en primer ingreso | — · — | ? | | pendiente |
| BUG-11 | QA Kabeli iOS | M01-JIRA-002 Pérdida de documentos al retomar análisis después de fallo recuperable | ✔ Miguel · ✔ Miguel | Miguel | | pendiente |
| BUG-12 | Listo re-revisión | M01-JIRA-003 Correo OTP comunica 15 minutos frente a baseline de 10 minutos | — · — | ? | | pendiente |
| BUG-14 | Listo re-revisión | [ELIMINAR - DUPLICADO - BUG 13] M01-JIRA-004 Recorte de descendentes en textos de registro y primer ingreso | — · — | ? | | pendiente |
| BUG-16 | QA Kabeli iOS | M01-JIRA-006 Revisar estructura y saludo del correo de verificación | ✔ Miguel · — | Miguel | | pendiente |
| BUG-17 | Listo re-revisión | M01-TECH-001 Confirmar prevalidación de elegibilidad documental antes de invocar Kread | ✔ Miguel · ✔ Miguel | Miguel | | pendiente |
| BUG-19 | Listo re-revisión | H-M01-RUT-INPUT-001 Ingreso manual de RUT válido falla mientras el pegado del mismo valor sí funciona | — · — | ? | | pendiente |
| BUG-35 | Listo re-revisión | [PD-CTRL-37] Antes de cambiar términos o privacidad, hay que asegurar qué versión se presentó y aceptó cada usuario | — · — | ? | | pendiente |
| BUG-41 | Listo re-revisión | SEC-AND-003 - Logging de errores crudos en flujos autenticados | — · — | ? | | pendiente |
| BUG-44 | Listo re-revisión | SEC-AND-006 - Artefactos mock/dev presentes con modo mock inactivo | ✔ Miguel · — | Miguel | | pendiente |
| BUG-47 | Listo re-revisión | SEC-AND-012 - Copia de documentos a caché sin cleanup app-level demostrado | — · — | ? | | pendiente |
| BUG-48 | Listo re-revisión | SEC-AND-014 - Logout local continúa cuando falla el logout remoto | — · ✔ Miguel | Miguel | | pendiente |
| BUG-52 | QA Kabeli iOS | M02-04 Varias ilustraciones e iconos se ven borrosos o pixelados | — · — | ? | | pendiente |
| BUG-59 | Listo re-revisión | M02-11 El importe del ingreso se parte dentro del número | — · — | ? | | pendiente |
| BUG-70 | Listo re-revisión | M04-04 “Avisarme cuando esté listo” devuelve automáticamente al usuario a M04 | — · ✔ Leo | Leo | | pendiente |
| BUG-78 | Listo re-revisión | M04-12 Tipografía/wrapping ocupa más líneas/altura que la referencia observada | — · — | ? | | pendiente |
| BUG-79 | QA Kabeli iOS | [OBS-M01-OTP-PASTE-001] Pegado OTP incompleto | — · — | ? | | pendiente |
| BUG-82 | Listo re-revisión | [ARCH-002] Imports sigue dependiendo de Health y Health registra persistencia de Imports | ✔ Miguel · — | Miguel | | pendiente |
| BUG-83 | Listo re-revisión | [TECH-DB-EVID-001] Harness y fixtures de evidencia desalineados con el esquema vigente de BBDD | ✔ Miguel · — | Miguel | | pendiente |
| BUG-90 | Listo re-revisión | OBS-M05-05 · Los recursos gráficos del procesamiento requieren mayor nitidez | — · ✔ Sergio | Sergio | | pendiente |
| BUG-92 | Listo re-revisión | M05-02 · La ayuda y el error de carga informan formatos de archivo diferentes | — · ✔ Sergio | Sergio | | pendiente |
| BUG-93 | Listo re-revisión | M05-03 · Al finalizar la lectura aparece momentáneamente «Aún falta información» antes del resumen con datos | ✔ Sergio · ✔ Sergio | Sergio | | pendiente |
| BUG-101 | QA Kabeli iOS | OBS-M05-09 · «Mantener categoría sugerida» agrega una segunda acción de confirmación frente al SVG | — · — | ? | | pendiente |
| BUG-103 | Listo re-revisión | M06-01 · La lectura de la cartola usa el pago mínimo como obligación del ciclo y no acredita el ruteo contractual de sus componentes | ✔ Leo · — | Leo | | pendiente |
| BUG-104 | Listo re-revisión | M06-02 · La card Android de «Revisar pago detectado» no corresponde a la aprobada y deja fuera la Fuente | ✔ Leo · ✔ Leo | Leo | | pendiente |
| BUG-105 | Listo re-revisión | OBS-M06-01 · Android agrega una segunda pantalla de corrección y un guardado intermedio no presentes en la referencia aprobada | — · ✔ Leo | Leo | | pendiente |

---

## Descripción del PR (`release-006` → `main`)

```markdown
## Release 006

Integra a `main` el M1.2 (lo declarado a mano en el onboarding) y los bugs del Jira que pasaron QA.

Rama cortada de `main` en `6cc6339` (back) / `4e7ea2d` (front). Los cambios entran por PRs contra `release-006`, uno por bug; no se mergea qa.

### M1.2
- [ ] Suficiencia del onboarding con ingreso, movimientos y compromisos declarados
- [ ] `sourceType` en movimientos, calendario de fechas, cuota desconocida, Ingreso principal persistido

### Bugs (26)
- [ ] BUG-10 · M01-JIRA-001
- [ ] BUG-11 · M01-JIRA-002
- [ ] BUG-12 · M01-JIRA-003
- [ ] BUG-14 · M01-JIRA-004 (duplicado de BUG-13)
- [ ] BUG-16 · M01-JIRA-006
- [ ] BUG-17 · M01-TECH-001
- [ ] BUG-19 · H-M01-RUT-INPUT-001
- [ ] BUG-35 · [PD-CTRL-37]
- [ ] BUG-41 · SEC-AND-003
- [ ] BUG-44 · SEC-AND-006
- [ ] BUG-47 · SEC-AND-012
- [ ] BUG-48 · SEC-AND-014
- [ ] BUG-52 · M02-04
- [ ] BUG-59 · M02-11
- [ ] BUG-70 · M04-04
- [ ] BUG-78 · M04-12
- [ ] BUG-79 · [OBS-M01-OTP-PASTE-001]
- [ ] BUG-82 · [ARCH-002]
- [ ] BUG-83 · [TECH-DB-EVID-001]
- [ ] BUG-90 · OBS-M05-05
- [ ] BUG-92 · M05-02
- [ ] BUG-93 · M05-03
- [ ] BUG-101 · OBS-M05-09
- [ ] BUG-103 · M06-01
- [ ] BUG-104 · M06-02
- [ ] BUG-105 · OBS-M06-01

### Cómo probar
- `pnpm exec jest` (back) / `bun run test` (front)
- Migraciones: correr la cadena contra una base vacía con el esquema de `main`

### Responsables
@leonardosalas-kabeli · @Zergox · @miguelherize-creator

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```
