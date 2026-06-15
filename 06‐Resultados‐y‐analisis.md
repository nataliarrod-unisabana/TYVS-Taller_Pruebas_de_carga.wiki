# 6. Resultados y análisis

## Resultados por escenario

| Escenario | Requests | Throughput | p95 | p99 | Max | Error rate | Thresholds |
|---|---|---|---|---|---|---|---|
| Baseline (20 VUs) | 5.584.550 | 18.615 req/s | 1.94 ms | 3.91 ms | 235 ms | 0% | ✅ OK |
| Carga (200 VUs) | 11.336.523 | 13.497 req/s | 26.78 ms | 65.10 ms | 555 ms | 0% | ✅ OK |
| Estrés (600 VUs) | 5.290.702 | 8.817 req/s | 89.83 ms | 186.64 ms | 962 ms | **15.86%** | ❌ 2 FAIL |

## Análisis comparativo

### Evolución del throughput

| Escenario | VUs | Throughput | Variación vs baseline |
|---|---|---|---|
| Baseline | 20 | 18.615 req/s | — |
| Carga | 200 | 13.497 req/s | −27% |
| Estrés | 600 | 8.817 req/s | −53% |

El throughput **decrece monótonamente** al aumentar la concurrencia. Esto indica que el sistema superó su punto óptimo de capacidad: agregar más usuarios virtuales no produce más trabajo útil, solo aumenta la contención. Es el síntoma clásico de saturación de un recurso compartido.

### Evolución de la latencia

| Escenario | p95 | p99 | Max |
|---|---|---|---|
| Baseline | 1.94 ms | 3.91 ms | 235 ms |
| Carga | 26.78 ms | 65.10 ms | 555 ms |
| Estrés | 89.83 ms | 186.64 ms | 962 ms |

La latencia crece con la carga pero **se mantiene siempre dentro del SLO objetivo** (p95<300ms, p99<800ms) en los tres escenarios, incluido el estrés. La amplia diferencia entre el p99 y el max (ej. 186 ms vs 962 ms bajo estrés) corresponde a outliers atribuibles a pausas de garbage collection de la JVM.

### Punto de quiebre

El sistema pasa de **0% de error a 200 VUs** a **15.86% de error a 600 VUs**. El punto de quiebre se ubica entre ambos niveles; la capacidad sostenible recomendada en este entorno es de **~200 usuarios virtuales concurrentes**.

El modo de fallo es **agotamiento de conexiones**, evidenciado por los tiempos elevados de `http_req_connecting` y `http_req_blocked` bajo estrés (p95 ~42 ms, max ~2.5 s), mientras que las solicitudes que logran conectarse responden dentro de SLO. El sistema no se vuelve lento: rechaza el tráfico que no puede atender.

## Reportes HTML

Los reportes HTML interactivos de cada escenario están disponibles en `perf/results/`:
- [baseline-report.html](https://github.com/nataliarrod-unisabana/TYVS-Taller_Pruebas_de_carga/blob/main/perf/results/baseline-report.html)
- [load-report.html](https://github.com/nataliarrod-unisabana/TYVS-Taller_Pruebas_de_carga/blob/main/perf/results/load-report.html)
- [stress-report.html](https://github.com/nataliarrod-unisabana/TYVS-Taller_Pruebas_de_carga/blob/main/perf/results/stress-report.html)

---

Anterior: [[Ejecución|05-Ejecucion]] · Siguiente: [[Matriz de rendimiento|07-Matriz-de-rendimiento]]