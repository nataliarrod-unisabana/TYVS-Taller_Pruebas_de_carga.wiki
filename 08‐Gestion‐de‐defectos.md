# 8. Gestión de defectos

Se documentaron tres defectos derivados de los resultados reales de las corridas. El detalle completo con evidencia está en el archivo `defectos.md` del repositorio.

## Tabla de seguimiento

| ID | Escenario | Resultado esperado | Resultado obtenido | Estado | Prioridad |
|---|---|---|---|---|---|
| **PERF-01** | Estrés (600 VUs) | Error rate < 1% | 15.86% | Abierto | Crítica |
| **PERF-02** | Baseline→Estrés | Throughput estable o creciente | Caída del 53% | Abierto | Alta |
| **PERF-03** | Todos (acentuado en Estrés) | Max cercano a p99 | Picos hasta 962 ms | Abierto | Media |

## PERF-01 — Error rate elevado bajo Stress

- **Capa afectada:** Servidor de aplicación / capa de conexiones
- **SLO definido:** Error rate < 1%
- **Resultado obtenido:** 15.86% (4.451.600 fallos de 5.290.702 solicitudes)
- **Impacto:** casi 1 de cada 6 solicitudes es rechazada bajo carga de 600 VUs, representando pérdida directa de registros.
- **Causa probable:** agotamiento de conexiones (pool de Tomcat y/o límites de sockets del SO); contención por compartir host.

## PERF-02 — Degradación progresiva del throughput

- **Capa afectada:** Aplicación (capacidad de procesamiento)
- **SLO definido:** Throughput ajustado ≥ 10.000 req/s
- **Resultado obtenido:** caída del 53% (18.615 → 8.817 req/s)
- **Impacto:** el sistema superó su punto óptimo de capacidad; más concurrencia no aporta trabajo útil.
- **Causa probable:** saturación de un recurso compartido (CPU y/o pool de conexiones).

## PERF-03 — Outliers de latencia por garbage collection

- **Capa afectada:** JVM / gestión de memoria
- **SLO definido:** p99 ≤ 800 ms (objetivo)
- **Resultado obtenido:** brecha amplia entre p99 (186 ms) y max (962 ms) bajo estrés
- **Impacto:** picos esporádicos que afectan a un subconjunto reducido de usuarios.
- **Causa probable:** pausas de GC de la JVM bajo presión de memoria (8 GB de RAM).

## Próximas acciones recomendadas

1. **PERF-01:** revisar configuración del pool de conexiones de Tomcat (`max-connections`, `max-threads`) y límites de file descriptors del SO.
2. **PERF-02:** ejecutar las pruebas con el generador de carga en un host separado del SUT para descartar contención local.
3. **PERF-03:** habilitar logs de GC de la JVM (`-Xlog:gc`) y evaluar ajuste de heap.

---

Anterior: [[Matriz de rendimiento|07-Matriz-de-rendimiento]] · Siguiente: [[Integración continua (CI/CD)|09-CI-CD]]