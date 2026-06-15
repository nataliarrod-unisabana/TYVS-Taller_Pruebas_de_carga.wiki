# Pruebas de Carga y Rendimiento — API de Registro

Wiki del taller de **Pruebas de Carga y Rendimiento** del curso *Testing y Validación de Software* (Maestría en Ingeniería de Software, Universidad de La Sabana).

Este proyecto diseña, ejecuta y analiza pruebas de rendimiento sobre el endpoint `POST /register` de una API Spring Boot, usando **k6**, con definición de SLA/SLO, tres escenarios (baseline, carga, estrés), análisis de resultados, gestión de defectos e integración continua con gates de calidad.

---

## Navegación

1. [[Dominio del sistema|01-Dominio-del-sistema]]
2. [[Tipos de prueba y modelos de carga|02-Tipos-de-prueba]]
3. [[Plan de pruebas (SLA/SLO y escenarios)|03-Plan-de-pruebas]]
4. [[Diseño del script k6|04-Diseno-del-script]]
5. [[Ejecución|05-Ejecucion]]
6. [[Resultados y análisis|06-Resultados-y-analisis]]
7. [[Matriz de rendimiento|07-Matriz-de-rendimiento]]
8. [[Gestión de defectos|08-Gestion-de-defectos]]
9. [[Integración continua (CI/CD)|09-CI-CD]]
10. [[Conclusiones y reflexión técnica|10-Conclusiones-y-reflexion]]

---

## Resumen ejecutivo

Se evaluó la capacidad de una API de registro (Spring Boot 2.7 + H2 en memoria) bajo tres niveles de carga. El sistema **cumple los SLO de latencia** en todos los escenarios, pero presenta **pérdida de disponibilidad** (error rate del 15.86%) bajo estrés de 600 usuarios concurrentes. El punto de capacidad sostenible se ubica en **~200 usuarios concurrentes**, y el cuello de botella principal es el **agotamiento de conexiones** a alta concurrencia.

| Escenario | VUs | Throughput | p95 | Error rate | Resultado |
|---|---|---|---|---|---|
| Baseline | 20 | 18.615 req/s | 1.94 ms | 0% | ✅ PASA |
| Carga | 200 | 13.497 req/s | 26.78 ms | 0% | ✅ PASA |
| Estrés | 600 | 8.817 req/s | 89.83 ms | 15.86% | ❌ FALLA |

---

**Entorno:** Apple M1 (8 núcleos, 8 GB RAM), macOS 26.5.1, OpenJDK 17, k6 v2.0.0.