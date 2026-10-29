# Fixtures del catálogo de errores de carga

Archivos sintéticos para reproducir códigos del catálogo v1.2 en QA. Ninguno contiene datos reales.

| Archivo | Acredita | Resultado esperado | Por qué |
| --- | --- | --- | --- |
| `error-001-cooperativa-ficticia.csv` | `error-001` | «Documento sin datos extraíbles · No pudimos obtener información de este documento. Prueba con otro archivo.» | Cartola de una cooperativa que no existe. Kread rechaza el archivo de entrada (4xx) y el backend lo clasifica como no procesable. |
| `error-001-cooperativa-ficticia.xlsx` | `error-001` | El mismo que el CSV | El mismo contenido en Excel, para cubrir el otro lector de Kread. |

Probados en iOS contra QA el 28-10-2026 con resultado estable.

## Cómo usarlos

- Cargar **un archivo por vez**, en Carga tus documentos (M01) o en la carga de M04, M05 o M06.
- Después del primer análisis, el backend conserva la huella del documento no procesable durante 30 días (M1-DP-004). Volver a subir el mismo archivo devuelve el mismo `error-001` sin pasar de nuevo por Kread. Para repetir el análisis completo, usar otra cuenta de prueba.

## Sin fixture

- **`error-006`** · Estructura documental no reconocida: no se pudo reproducir de forma estable. Ningún archivo sintético ni real probado (CSV, XLSX, `reportCollection.xls`, cartolas en PDF) produjo una respuesta de estructura no soportada: Kread los lee o los rechaza de entrada. Queda pendiente de la respuesta de Kread sobre los bancos y formatos que soporta.
- **`error-002`** y **`error-003`**: requieren una cartola real sin movimientos y una sin fecha de cierre, respectivamente.
