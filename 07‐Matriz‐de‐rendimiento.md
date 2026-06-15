# 7. Matriz de rendimiento

## Matriz de resultados

| Escenario | Modelo | Duración | SLO objetivo | SLO ajustado | Resultado | Artefactos |
|---|---|---|---|---|---|---|
| **Baseline** | 20 VUs constantes | 5 min | p95<300ms | p95<30ms | ✅ Cumple | `baseline.json`, `baseline-report.html` |
| **Carga** | Rampa 0→200 VUs | ~14 min | p95<300ms | p95<30ms | ✅ Cumple (al límite) | `load.json`, `load-report.html` |
| **Estrés** | 200→600 VUs | ~10 min | Error<1% | Error<1% | ❌ No cumple (15.86%) | `stress.json`, `stress-report.html` |

## Detalle por escenario

**Baseline:** comportamiento de referencia. Latencias sub-milisegundo a bajo nivel de concurrencia. Cumple ambos niveles de SLO con amplio margen.

**Carga:** cumple el SLO objetivo cómodamente y el ajustado de forma ajustada (p95 26.78 ≤ 30 ms; p99 65.10 ≤ 80 ms; throughput 13.497 ≥ 10.000). Representa el punto de capacidad sostenible del sistema en este entorno.

**Estrés:** viola el SLO de error rate (15.86% >> 1%) y el throughput ajustado (8.817 < 10.000). Notablemente, las latencias p95/p99 **siguen cumpliendo** el SLO objetivo: el modo de fallo no es lentitud sino rechazo de conexiones.

## Comparación vs baseline

| Métrica | Baseline | Carga | Variación | Estrés | Variación |
|---|---|---|---|---|---|
| Throughput | 18.615 req/s | 13.497 req/s | −27% | 8.817 req/s | −53% |
| p95 | 1.94 ms | 26.78 ms | ×13.8 | 89.83 ms | ×46 |
| p99 | 3.91 ms | 65.10 ms | ×16.6 | 186.64 ms | ×47 |
| Error rate | 0% | 0% | = | 15.86% | +15.86 pp |

---

Anterior: [[Resultados y análisis|06-Resultados-y-analisis]] · Siguiente: [[Gestión de defectos|08-Gestion-de-defectos]]