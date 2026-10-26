# Revisión de código M07 (agente IA) para la entrega a walvy-org/walvy-ai

- **Fecha:** 2026-10-19 (primera pasada y segunda validación el mismo día)
- **Repo revisado:** `agenteIA/walvy-agent` (KabeliDev/walvy-agent), rama `develop`, SHA `2f2b8fb`
- **Comparado con:** back-walvy `qa` `a06745e` y `walvy-platform-infra`
- **Destino:** https://github.com/walvy-org/walvy-ai
  - Repo privado. Su `main` tiene 11 commits de plantilla y no comparte historial con el nuestro.
- **Pedido del cliente:** punto 2, «Arquitectura y revisión del código».
  - Subir el M07 completo: prompts, configuraciones, dependencias, esquemas y README.
  - Desglosar la estimación de migración de modelo (2 semanas × 2 devs).
- **Alcance:** solo lectura, sin editar código.
  - Cada afirmación se verificó contra el código en una segunda pasada.
  - Lo marcado *(verificado)* lo revisé además a mano.

## 0. Estado de calidad medido

Se corrió en un venv con Python 3.14 en el scratchpad, con `.[dev,bedrock,google]`, que son los extras que usa el CI.

| Herramienta | Resultado |
|---|---|
| `ruff check app main.py` con la config del repo (E, F, I, UP, B, SIM) | 0 hallazgos |
| `mypy app main.py` con la config del repo | Sin errores en 93 archivos |
| `pytest -q tests` | 1622 pasan y 4 son xfail, en 27 s |
| ruff extendido (BLE, S, TRY, ANN, PLW, C90) | 139 hallazgos. Detalle en §4. |
| Simulación del checker de walvy-org (flake8 + bandit sobre Python 3.11) | **Falla**. Detalle en §5.6. |

La base está sana: tipado, lint y suite de tests pasan. Los hallazgos de abajo son de diseño, de robustez y de preparación de la entrega, no de código roto.

## 1. Acoplamiento con Gemini y portabilidad

**Conclusión:** la lógica de la aplicación es agnóstica al proveedor. El acoplamiento está en el build, el CI y la infra, no en el código.

- **En el código, fuera de `llm_implementations/google.py`, Gemini aparece solo en:**
  - los defaults de `app/config/settings.py:21-22` (cambian con una variable de entorno);
  - `google_api_key` (`:32`);
  - el `case "google"` de `factory.py:21-23`;
  - strings en los fixtures de los tests.
- **Lo que el código no usa:** `response_schema`, `safety_settings`, `thinking`, Vertex ni `genai`, ni siquiera en `google.py`.
  - Tampoco se controla el *thinking* de Gemini, así que rige el default del modelo.
- **Los prompts** son texto System/Human plano, sin sintaxis propia de ningún proveedor.
- **En el build, el CI y la infra:**
  - `Dockerfile:10`: `ARG LLM_PROVIDERS=bedrock,google`.
  - `deploy.yml:176`: default `bedrock,google`.
  - `pr-check.yml:48,187,217,231`: el smoke usa `LLM_PROVIDER=google`.
  - `.env.example:24-31` y `README.md:86-88`.
  - En infra: `ecs-agent/index.ts:195`, donde solo existe el secreto `GOOGLE_API_KEY`, y `ssm-agent/index.ts:43-61`, con los defaults y precios de Gemini.
- **Capa de proveedores.** `base.py` devuelve un `BaseChatModel` de LangChain.
  - Hay 5 providers simétricos (google, openai, bedrock, groq y nvidia), cada uno con `get_model` y `get_light_model` y su extra en `pyproject.toml:21-25`.
  - openai, groq y nvidia solo se prueban con un SDK falso (`test_llm_provider_wiring.py`); no hay evidencia de que funcionen de punta a punta.
  - Bedrock sí tiene benchmarks reales (`docs/resultados/`), y en ellos Nova Pro falla con salida estructurada (`docs/11-model-benchmark.md:419`).
- **Structured output.** Es genérico: `with_structured_output(schema, include_raw=True)` (`factory.py:91`).
  - **Riesgo medio:** `ExtractionResult.fields_found` es un dict con claves libres (`schemas/extraction.py:7`). Es frágil con cualquier proveedor. Como se extrae un solo campo a la vez (`extractor_service.py:61`), conviene un esquema fijo `{value}`.
  - **Riesgo bajo:** `interruption_intent` es un `str` libre, ya mitigado: si el valor no es válido cae a OUT_OF_DOMAIN (`nodes.py:157-163`).
- **Costos.** Las tarifas se leen de SSM `LLM_PRICES` (`costs.py:23-41`).
  - El modelo por defecto del agente, `gemini-3.5-flash`, no está en el `LLM_PRICES` de infra, así que hoy registra costo 0 con un warning.
- **Throttling.** La regex de `throttling.py:17-21` cubre varios proveedores, pero el único test de retry budget exige el SDK de Google.
- **Embeddings del RAG.** Van por Bedrock Titan, así que cambiar de LLM no toca el índice.
- **Elección de modelo.** Es estática por nodo.
  - El modelo light lo usan el extractor y el saludo.
  - El main lo usan el clasificador de intención, FAQ/RAG y `user_insights`.
  - Si `LLM_LIGHT_MODEL` está vacío, todo va al main.
- **Temperatura.** Es una sola, 0.0, para todos los nodos, incluidos los de texto libre (`settings.py:24`). Hay que revisarla para Gemini 3.x o para el modelo que se elija.
- **Streaming.** No existe, así que la latencia se percibe completa.

## 2. Separación entre negocio y LLM

**Bien resuelto:**
- El LLM extrae un solo campo a la vez.
- Las fechas y los montos exactos ni pasan por el LLM (`forms/exact_values.py`, `number_words.py`).
- Los normalizadores y validadores son deterministas.
- Responder «sí» por chat no persiste nada: solo persiste `/confirm` (`action_service/base.py:171-179`), que además revalida el `form_data` editado (`:405-421`).
- No hay tool-calling libre: no se usa `bind_tools`, `ToolNode` ni `@tool`.

**Grafo** *(verificado)*:
- No es un DAG. Cada nodo `register_*` puede volver a cualquier otro `register_*`, incluido sí mismo, a través de `route_action` (`graph.py:83-86`), cuando el usuario interrumpe un flujo.
- Lo único que acota esos ciclos es el `recursion_limit` por defecto de LangGraph, que no se configura. Severidad baja.

**Clasificación determinista:**
- Cubre:
  - el filtro de inyección (`security_filter.py`);
  - el intent declarado por el cliente (`nodes.py:255-263`);
  - la tarea activa (`:266-276`);
  - el mensaje vacío;
  - saludos, despedidas y «gracias» (`deterministic.py`);
  - el umbral de confianza 0,7.
- **Media.** La brecha frente a M07, que pide priorizar lo determinista, está en FAQ, `user_insights` y `register_*` por texto libre: todo eso lo decide el LLM.

**Reglas de negocio en el agente** *(verificado contra back-walvy)*:
- **Media-alta. `movement_direction()`** (`movement_repository.py:29,37`) decide si un movimiento es entrada o salida según la categoría raíz.
  - Su único código de entrada es `INFLOW_LEAF_CODES={"DEU_09"}`, y el back ya lo desactivó (`1786000075000-DesactivaDeu09FueraDeTaxonomiaV27.ts`).
  - El back exige `movementDirection` y lo valida por subcategoría (`financial-movements.service.ts:283-300`), pero no lo infiere.
  - Resultado: hoy el agente nunca clasifica algo como entrada con un código vigente.
- **Media. Rangos de monto y fecha** (`forms/validators.py:7-9`): **no son una duplicación.**
  - Los DTOs del back solo tienen `@IsPositive` o `@Min(0)`; ningún DTO tiene `@Max` de monto.
  - El agente es la **única** barrera de rango, y diverge del back: 1.000.000.000 en el agente contra 999.999.999.999 en `assisted-text.rule.ts:40`.
  - Solo el límite de 500 caracteres de `rawDescription` está realmente duplicado.

**Media-alta. Cifras en recomendaciones:**
- El prompt prohíbe calcular (`recommendation_prompt.py:14`; el texto vigente es el de la BD).
- Pero `user_info_service.py:146-155` devuelve la respuesta sin post-proceso: nada verifica que las cifras salgan del contexto.
- Hay riesgo de alucinar números en un dominio financiero.

## 3. Contratos, validación y consumo

- **Media. Respuestas del Core sin modelo.** Se devuelven como `response.json()` crudo, sin pydantic, en:
  - `debt_repository.py:110,143`;
  - `movement_repository.py:171`;
  - `category_catalog.py:49`;
  - `account_repository.py:155,197`;
  - `commitment_repository.py:142`;
  - `agent_context_repository.py:153`.

  Hay tolerancia parcial: el `isinstance dict` de `movement:174` y los `.get` de `parse_agent_context`. Pero `debt_repository.py:147` puede lanzar `KeyError` y deja `[]` en caché para siempre.
- **Media. No hay contrato versionado.** Nada apunta a `back-walvy/docs/api/`. Los golden de `tests/golden/` capturan las requests salientes, no las respuestas.
- **Media. Circuit breaker.**
  - Protege solo al Core, no al LLM.
  - Tiene un único estado global para todos los endpoints (`circuit_breaker.py:30-31`).
  - Los 5xx cuentan como éxito (`:73-75`).
- **Media-alta. Los errores de parseo del LLM no se detectan.** Con `include_raw=True`, LangChain no lanza error: `factory.py:155` devuelve `parsed=None` y la traza lo registra como «ok».
  - El clasificador cae a OUT_OF_DOMAIN por un `AttributeError`.
  - El extractor devuelve `{}` sin dejar rastro, y el usuario recibe «no entendí».
  - Los reintentos son solo por throttling (`llm_max_retries=1`), y no hay modelo de fallback.
- **Media. Sin `max_tokens`.** No hay `max_tokens`, `max_output_tokens` ni `num_predict` en ningún lado, ni presupuesto por usuario.
  - Los tokens sí se registran por paso en la traza (`factory.py:139-150`).
- **Rate limit.** Es por usuario (clave = `sub` del JWT, con la IP como respaldo). Hay dos cupos: 20/min para chat y 60/min para catálogo (`middleware/rate_limit.py`, `settings.py:108-116`).
- **Baja. JWT.** Valida RS256, `exp`, `sub` y `kid`, pero no `aud` ni `iss` (`dependencies/auth.py:15-27`).
- **Baja. DynamoDB.** Una sola tabla `sessions` guarda el historial y las tareas, con TTL de 24 h y 20 mensajes.
  - Infra inyecta `TASK_TTL_MINUTES`, `CONVERSATION_TTL_HOURS` y `AUDIO_*`, pero `settings` las ignora (`extra="ignore"`): es configuración muerta.

## 4. Calidad de código Python

El idioma predominante es el inglés y es consistente. No hay TODO, FIXME, `print` ni código comentado (ruff T20/ERA en 0). Los docstrings explican el porqué.

**Alta:**
- **Pérdida silenciosa del historial** *(verificado)*: `conversation_repository.append_turn` (`:67-80`) lee con `get_messages`, que devuelve `[]` si falla DynamoDB (`:49`). El `put_item` siguiente sobrescribe todo el historial con un solo turno.
- **La app no arranca sin el extra `bedrock`** *(verificado)*: `boto3` se importa al inicio de `rag_repository.py:7`, pero solo está declarado en ese extra. Y `boto3` también es obligatorio para DynamoDB y SSM.
- **Bloqueo del event loop:** `costs._get_prices` llama a SSM de forma síncrona dentro de `invoke_structured` e `invoke_text`, y crea un cliente nuevo cada vez que vence la caché.
- **BOM UTF-8** *(verificado)*: solo `app/providers/factory.py` y `app/graph/nodes.py` lo tienen. Ruff no lo detecta.
- **Log de datos del usuario:** `nodes.py:85-88` registra en nivel `info` y sin `redact()` el `reasoning` del clasificador, que es texto libre del LLM y suele parafrasear montos o deudas. En cambio, el `user_message` del clasificador sí se redacta (`llm.py:30`).

**Media:**
- **Pérdida del flujo en curso:** si falla la consulta de tareas en DynamoDB, `task_repository._query_all` (`:157`) y `get_by_id` (`:133`) devuelven vacío y el flujo «desaparece».
- **Tarea colgada:** si falla `complete()` después de registrar en el Core (`action_service/base.py:526`), la tarea queda en `PROCESSING` y nada la recupera.
  - No hay doble registro: la transición condicional ACTIVE→PROCESSING y la `Idempotency-Key` determinista lo impiden, y el back la respeta en deudas y pagos.
  - Falta verificar que el back respete esa key en movimientos y compromisos.
- **Pérdida de stack traces:** hay 23 `logger.error(str(e))` dentro de `except` donde corresponde `logger.exception` (TRY400).
- **`assert` en producción** (S101): `nodes.py:262`, `health.py:60`, `base.py:238/314`, `movement_service.py:177`. Con `python -O` desaparecen.
- **Duplicación:** `factory.py` `invoke_structured` e `invoke_text` son casi iguales (87 y 89 líneas). Hay que extraer un `_invoke` común.
- **Funciones largas o complejas:**
  - `chat.py` `chat` (122 líneas) y `confirm` (78), que son orquestación y trazas, con imports repetidos dentro de la función;
  - `trace_repository.save` (104);
  - C901 en `register_commitment_flow.match_menu_choice` (14), `base._extract_and_continue` (11) y `base.confirm` (11);
  - `action_service/base.py` tiene 568 líneas.
- **Globals mutables:** hay 12 (PLW0603), en `factory`, `circuit_breaker`, `costs`, `prompt_provider` y `debt_repository`.
  - La única carrera real con `to_thread` está en `prompt_provider` y es benigna: puede inicializar dos veces.
  - `postgres_pool` ya usa lock.
- **Fallbacks del RAG** (`rag_repository.py:47/76` devuelve `[]`; `rag_service.py:93` entrega chunks crudos): tienen `logger.exception` y `fallback_used=True`, y la degradación está documentada. Son artículos FAQ curados, no datos del usuario. Severidad media-baja.

**Baja:**
- **`Any`:** hay 13 (ANN401). Son evitables `commitment_repository.py:107` y `task_repository.py:27`; el resto corresponde a payloads externos.
- **Type hints faltantes:** unos 25 (ANN001/ANN201). Entre otros:
  - `throttling.py:36`, `factory.py:268`, `circuit_breaker.py:65`, `graph.py:97`, `main.py:64`;
  - `forms/normalizers.py` y `action_service/__init__.py:23/31/39`;
  - `middleware/logging.py:14` y `health.py:112`.
- **URL interna como default:** `settings.py:71` usa `https://api.sonark.tech`, y `tests/test_commitment_repository.py:145` usa api-qa.
- **Default duplicado:** `rag_repository.py:26` repite el modelo Titan como default de un parámetro. La factory le pasa `settings.rag_embedding_model`, así que no está hardcodeado.
- **Spanglish:**
  - **24 de 125** llamadas de log están en español. Por ejemplo `nodes.py:263` («Intent declarado por el cliente…, skipping classifier») y `prompt_provider.py:127`, que cita unas «migraciones 004/005» inexistentes.
  - Hay que unificar los logs en inglés.
  - `document_nombre` (`rag_repository.py:62/99`, `trace_repository.py:174`) es una columna SQL de `trace_sources`: renombrarla exige una migración.
- **Formato:**
  - 12 tramos de líneas en blanco dobles dentro de bloques, probablemente restos de comentarios borrados;
  - LOG014 en `error_handlers.py:49/88`.

## 5. Documentación y entrega

### 5.1 Prompts *(verificado)*
- `PROMPTS_FROM_DB=True` por defecto (`settings.py:54`), y no hay fallback a código: si falla la BD o no hay fila activa, el agente responde 503.
- El seed `migration_consolidated_2026-09-30.sql:355-371` inserta las 15 versiones con `'-- TODO: paste template text --'`.
- Tres versiones activas sí tienen su texto real en scripts posteriores, idéntico byte a byte a `app/prompts/llm/*.py`:
  - intent 1.0.5 y extractor 1.6.0, en `migrate_agent_prompts_register_movement.sql`;
  - recommendation 1.4.0, en `publish_recommendation_prompt_v1_4_0.sql`.
- **Falta `greeting` 1.1.0.** En un entorno creado desde el repo queda activa con el placeholder, y `DbPromptProvider` la sirve como system prompt sin fallar, porque no valida el template.
  - Las 11 versiones inactivas también son placeholders, así que los rollbacks activarían texto TODO.
- **Dos fuentes de verdad que no coinciden:** en greeting, `_REGISTRY` dice 1.0.0 y la BD tiene activa la 1.1.0.
  - Hay que decidir si `app/prompts/llm` se declara espejo del seed o se elimina.
- **`.gitignore` ignora `scripts/`** (commit 1fd8978). Un seed nuevo quedaría fuera del repo sin aviso, salvo que se agregue con `git add -f`.

### 5.2 README y `.env.example`
- **Variables:** la tabla del README tiene 4; `settings.py` tiene 45.
- **Endpoints:** documenta 2 de los 7. Faltan `/health/ready`, `/chat/confirm`, `/categories`, `/categories/{id}/subcategories` y `DELETE /sessions/{id}`.
- **Secciones que faltan:** despliegue, creación de la BD y orden de los SQL, DynamoDB y `tests_integration/`.
- **Cambio de proveedor:** `README.md:71` dice que se hace tocando `deps.py`/`factory.py`; en realidad basta con `LLM_PROVIDER`. Además, el README omite groq y nvidia.
- **Tests:**
  - Las cifras están desactualizadas: dice «487 tests en 26 archivos» y hoy son 66 archivos con 1120 `def test_` (1622 casos con parametrize) en `tests/`, más 3 archivos y 28 tests en `tests_integration/`.
  - Cita `test_action_service.py`, que no existe (`:72`, `:115`).
- **`.env.example`:**
  - Faltan **29** variables, entre ellas `PROMPTS_FROM_DB`, `RAG_DATABASE_URL`, `LLM_LIGHT_MODEL`, `LLM_TIMEOUT`, `SESSIONS_TABLE_NAME`, `WALVY_*_PATH` y `RATE_LIMIT_*`.
  - Sobra `AWS_BEDROCK_MODEL_ID`, que ningún código lee.
  - `LLM_MAX_RETRIES` es 2 en el ejemplo y 1 en `settings.py`.
- **Alta** *(verificado)*: `ALLOWED_ORIGINS=a,b` en `.env.example:7` hace fallar el arranque. El campo es `list[str]`, pydantic-settings espera JSON y lanza `SettingsError`. Con un `cp .env.example .env`, la app no levanta.

### 5.3 Esquemas
- **Orden real en un entorno limpio:**
  1. el consolidado del 30-09, que ya incluye el DDL de los 9 `migrate_trace_*`;
  2. `migrate_agent_prompts_register_movement.sql`;
  3. `publish_recommendation_prompt_v1_4_0.sql`.

  Los `migrate_trace_*` son solo para entornos viejos. Nada de esto está documentado.
- **`trace_schema.sql` está desactualizado:** le faltan `prompt_id` y las FK `fk_trace_*`.
- **`migrate_trace_partitioning.sql` es destructivo y regresivo:** hace DROP CASCADE de las tablas y vuelve a correr el esquema viejo.
- **DynamoDB no tiene esquema versionado:**
  - El key schema solo aparece en `tests_integration/conftest.py:140-149`.
  - `DATA_PROTECTION_COMPLIANCE.md` cita `scripts/create_sessions_table.py`, que fue borrado.
- **Dependencias:** se aceptan como están, porque `uv.lock` está versionado. El README debe decir `uv sync --frozen`.

### 5.4 Archivos internos y duplicados
- **Retirar o decidir:**
  - `.claude/settings.json` (permisos de PowerShell) y `.atl/`;
  - `openspec/` (11 archivos) y `technical-guidelines/` (7);
  - `docs/security_audit_report.md` y `docs/m07-como-lo-abordamos.md`;
  - `scripts/perfil_financiero_check.sql` (tiene UUIDs reales) y `scripts/esquema-agente-ia-walvy.html`;
  - `docs/flujo_funcional_agente_walvy.html`.
- **`docs/resultados/` y `docs/11-model-benchmark.md`:** son benchmarks contra otros proveedores. Pueden servir como **evidencia de portabilidad** para el cliente, pero los datasets de evaluación quedan sujetos a la política de clasificación del README remoto.
- **Duplicados** (mismo sha1) en `docs/documentos-requerimientos/`: los dos `.docx` de 636 KB y los dos `.xlsx` con sufijo `(1) (1)`. `REQUERIMIENTOS_TECNICOS_WALVY.pdf` es del propio cliente.
- **Numeración:** hay dos documentos con prefijo 10 en `docs/`.
- **Otros:**
  - `.github/dependabot.yml` incluye `npm /frontend`, un directorio que ya no existe.
  - No hay LICENSE, ni en el agente ni en el remoto. Al ser privado es aceptable, pero conviene decidirlo.

### 5.5 Datos sensibles
- **No hay claves:** busqué AIza, sk-, gsk_, nvapi-, AKIA y PEM en los 200 commits (`--all`) y no hay resultados.
- **Censurar:**
  - **Cuenta AWS** `623080845524`, con región, servicio y target group, en `docs/10-architecture-decision-records.md:936`. Es la única aparición.
  - **Emails personales:**
    - `uriel.capdevila@kabeli.cl` en `migrate_agent_prompts_register_movement.sql:50,87`;
    - `laura.soto@kabeli.cl` en `docs/casos-prueba-m07-plaintext.md:168` y `tests/test_user_info_service.py:400,410` (con «Laura Soto»);
    - el handle `laura-sot` en `publish_recommendation_prompt_v1_4_0.sql:97`;
    - «Miguel» en `tests/test_debt_service.py:944`.
  - **UUIDs de usuarios reales** en `scripts/perfil_financiero_check.sql:8,11` y `casos-prueba-m07-plaintext.md:168`.
  - **`sonark.tech`** en `settings.py:71` y en los tests.
- **Historial:**
  - En HEAD hay 183 commits de `laura-sot <laura.soto@kabeli.cl>`, 8 de Uriel y 50 trailers `Co-authored-by: Claude`.
  - Pesa 36,7 MiB e incluye el `frontend/` borrado, con un GIF de 21 MB.
  - Recomendación: **squash** en un único commit.

### 5.6 Lo que exige walvy-org/walvy-ai
- **`MANIFEST.yaml`:** clasificación `internal`, dueño `platform-maintainers`, privado. No define una estructura obligatoria.
- **README remoto:** declara el repo «reservado».
  - No permite configurar credenciales ni API keys de proveedores hasta que haya una arquitectura aprobada.
  - Pide **7 decisiones**:
    1. caso de uso y criterios medibles;
    2. clasificación de cada input, output, prompt, log y dataset de evaluación;
    3. límite del servicio y modelo de autenticación;
    4. proveedor, región, retención, redacción y borrado;
    5. evals, tests de abuso, latencia objetivo y presupuesto;
    6. modos de falla y **fallback sin IA**;
    7. CI propio, escaneo de seguridad y documentación de despliegue.
  - La arquitectura va en la wiki de `walvy-workspace`, la infra cloud en `infrastructure` y el CI/CD compartido en `infra-tools`. Este repo solo aloja los *deployment callers*.
  - **El README del PR debería responder esas 7 decisiones.** Buena parte ya está en `docs/` (00, 06, 09, DATA_PROTECTION_COMPLIANCE).
- **CODEOWNERS:** platform-maintainers revisa `.github/**`, `Dockerfile`, `.dockerignore`, `docker-compose*.yml` (incluye el de `tests_integration/`), MANIFEST y SECURITY. El PR va a requerir su review.
- **`dependabot.yml`:** el remoto solo tiene github-actions y choca en la misma ruta con el nuestro.
- **repository-checker:** llama a `walvy-org/infra-tools/.../reusable-global-checker.yml@main`.
  - Ese repo da 404, así que se reconstruyó desde los logs del run 34977889031 de walvy-workspace.
  - El job python usa **Python 3.11** y corre:
    - `flake8 --max-line-length=160 .`
    - `bandit -r . -x ./.git,./.terraform` (sin excluir los tests).
- **Simulación sobre HEAD: el checker fallaría en el primer PR.**
  - **flake8:** 96 hallazgos (61 E303, 24 E501, 4 E402 en `main.py`, 3 W292, 2 F811 en `chat.py:90,132`).
  - **Python 3.11** *(verificado)*: `factory.py:69` `async def invoke_structured[T](` usa genéricos PEP 695 y da SyntaxError. El proyecto declara `requires-python >=3.12`.
  - **bandit:** 1869 hallazgos. 1843 son B101 (asserts, casi todos en tests). También hay B613 en `test_adversarial_security.py:115` (bidi intencional), B104 en `main.py:147` y B314 en `generate_coverage_report.py:70`.
  - Requiere `.flake8` y `.bandit` (o config en `pyproject`) con exclusiones justificadas, y acordar la versión de Python con la arquitecta.
- **`deploy.yml` se dispara con push a `main`/`develop`** *(verificado)*. El merge en walvy-org lanzaría un deploy, y eso contradice la regla de que el CI/CD va en infra-tools. Hay que neutralizar `deploy.yml` y `rollback.yml` antes de subir.

## 6. Desglose de la estimación (2 sem × 2 devs ≈ 20 días-persona)

Es estimación propia, a partir del código. No incluye el trabajo de infra de la arquitecta.

**(a) Propio del cambio de proveedor: unos 7-9 días-persona.**

| Tarea | Días-persona |
|---|---|
| Provider, settings y precios en SSM (ya existen 5 implementaciones) | 0,5 |
| `ExtractionResult` a un esquema fijo `{value}` y validarlo contra el modelo nuevo | 1 |
| Regresión de prompts y calidad: umbral 0,7, extracción en español chileno, temperatura, golden y casos M07 (es lo que más pesa) | 3-4 |
| Throttling del SDK nuevo, timeouts y latencia del modelo light | 0,5-1 |
| Build-arg y `vars.LLM_PROVIDERS`, smoke del CI, fixtures, secreto ECS e IAM (coordinado con infra) | 1,5-2 |

**(b) Correcciones necesarias aunque se mantenga Gemini: unos 10-14 días-persona.**

| Tarea | Días-persona |
|---|---|
| Grounding de cifras en recomendaciones | 2-3 |
| Pydantic sobre las respuestas del Core y contrato versionado con `back-walvy/docs/api/` | 2-3 |
| `movement_direction` (código DEU_09 obsoleto) y dueño de los rangos de monto/fecha (más la contraparte en back) | 1,5-2 |
| Breaker o fallback del LLM, `max_tokens`, presupuesto por usuario y detección de `parsed=None` | 2-2,5 |
| Robustez de sesión: pérdida de historial, pérdida de la tarea y tareas colgadas en `PROCESSING` | 1-1,5 |
| Ampliar el clasificador determinista | 1-1,5 |
| Packaging de `boto3` y SSM async | 0,5 |

**(c) Preparación de la entrega a walvy-ai (ninguna de las dos anteriores): unos 3-4 días-persona.**
- Seed de prompts, README y `.env.example`.
- Ajustes para el checker (flake8, bandit, Python 3.11).
- Neutralizar el deploy.
- Limpieza y censura.

**Lectura:**
- La migración pura cabe en **unos 7-9 días-persona**, siempre que haya un set de evaluación reproducible. El benchmark de `docs/resultados/` sirve de base.
- Los 20 días-persona se justifican solo si incluyen (b) de forma explícita. Esa es deuda funcional independiente del modelo y no debería venderse como «migración».
- Conviene presentarle al cliente (a) y (b) por separado.

## Checklist bloqueante para el PR

1. [ ] Exportar `greeting` 1.1.0 (y las versiones de rollback) desde la BD de qa/prod a un seed real.
   - Decidir el rol de `app/prompts/llm`.
   - Sacar `scripts/` del `.gitignore`.
2. [ ] Corregir `.env.example`: las 29 que faltan, la que sobra, `LLM_MAX_RETRIES` y `ALLOWED_ORIGINS` en formato JSON.
3. [ ] README:
   - ejecución, las 45 variables, los 7 endpoints;
   - BD y migraciones en orden, DynamoDB;
   - despliegue, pruebas unitarias y de integración (cifras reales), cambio de proveedor;
   - las 7 decisiones del README remoto.
4. [ ] Pasar el repository-checker:
   - configurar flake8 y bandit;
   - resolver PEP 695 frente a Python 3.11 (o acordar 3.12 con la arquitecta);
   - corregir F811 en `chat.py`.
5. [ ] Neutralizar `deploy.yml` y `rollback.yml`, y fusionar `dependabot.yml` con el remoto.
6. [ ] Quitar el BOM en `factory.py` y `nodes.py`, bajar `reasoning` a debug o redactarlo, y quitar `api.sonark.tech` del default.
7. [ ] Censurar la cuenta AWS, los emails, el handle, los nombres y los UUIDs reales.
8. [ ] Limpiar los archivos internos y duplicados.
   - Regenerar o retirar `trace_schema.sql` y `migrate_trace_partitioning.sql`.
9. [ ] Unificar los logs en inglés.
10. [ ] Squash en un único commit y conciliar con el `main` remoto (README, `.github/`).
11. [ ] Adjuntar al PR los resultados de ruff, mypy y pytest (§0).

Los hallazgos de las §2-§4 que no están en la checklist van al PR como deuda técnica documentada, ligada al desglose (b).
