Esto garantiza identificadores **únicos** que:
- No colisionan dentro de una corrida (cada VU reserva un bloque de 10 millones).
- Se mantienen bajo el límite de `int` de Java para hasta ~200 VUs.

La correlación es esencial: sin `id` únicos, las solicitudes repetidas rebotarían en `DUPLICATED` y no ejercitarían el camino de escritura en base de datos, invalidando la prueba.

## Asserts (checks y thresholds)

**Checks** (validación funcional por solicitud):
- Código HTTP: `status === 200`.
- Cuerpo de respuesta: contiene `VALID`.

**Thresholds** (gates de calidad, evaluados sobre el agregado):
- `http_req_duration`: p95 < 300 ms y p99 < 800 ms.
- `http_req_failed`: rate < 1%.
- `register_failed`: rate < 1%.

Cuando un threshold se viola, k6 retorna un código de salida distinto de cero, lo que permite usarlo como gate automático en CI.

## Variables de entorno soportadas

| Variable | Descripción | Por defecto |
|---|---|---|
| `BASE_URL` | URL base de la API | `http://localhost:8080` |
| `DATA_FILE` | Ruta del CSV de datos | (rutas por defecto) |
| `SCENARIO` | Escenario a ejecutar | `baseline` |
| `TIMEOUT_MS` | Timeout del cliente HTTP | `2000` |
| `SLEEP_MS` | Pausa opcional entre iteraciones | `0` |

## Reportes

Mediante la función `handleSummary`, cada corrida genera tres salidas:
- Un JSON (`<escenario>.json`) con todas las métricas.
- Un reporte HTML (`<escenario>-report.html`) navegable.
- El resumen estándar en consola.

---

Anterior: [[Plan de pruebas (SLA/SLO y escenarios)|03-Plan-de-pruebas]] · Siguiente: [[Ejecución|05-Ejecucion]]