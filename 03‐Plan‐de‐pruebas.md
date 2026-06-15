# 3. Plan de pruebas (SLA/SLO y escenarios)

## Entorno de pruebas

| Componente | Especificación |
|---|---|
| Máquina | Apple MacBook (chip Apple M1) |
| CPU | Apple M1, 8 núcleos |
| RAM | 8 GB |
| Sistema operativo | macOS 26.5.1 |
| Runtime JVM | OpenJDK 17.0.19 |
| Generador de carga | k6 v2.0.0 (darwin/arm64) |
| SUT | API Spring Boot 2.7, arquitectura hexagonal |
| Base de datos | H2 en memoria (single-node) |

**Topología:** el generador de carga (k6) y el sistema bajo prueba (API + H2) se ejecutan en el **mismo host**, compartiendo CPU y memoria.

**Reproducibilidad:** la base de datos H2 se reinicia (reiniciando la aplicación) antes de cada corrida oficial, garantizando un estado inicial limpio y evitando respuestas `DUPLICATED` por `id` insertados en corridas previas.

## Objetivos de nivel de servicio (SLO)

Se definen dos niveles. El **objetivo** corresponde al contrato de negocio (referencia del taller). El **ajustado** se deriva empíricamente del baseline medido en este entorno.

| Métrica | SLO objetivo (negocio) | SLO ajustado (local) | Justificación del ajustado |
|---|---|---|---|
| Latencia p95 | ≤ 300 ms | ≤ 30 ms | ~15× el p95 baseline (1.94 ms) |
| Latencia p99 | ≤ 800 ms | ≤ 80 ms | ~20× el p99 baseline (3.91 ms) |
| Error rate | < 1% | < 1% | La disponibilidad no se relaja por entorno |
| Throughput | ≥ 100 req/s | ≥ 10.000 req/s | ~54% del throughput baseline (18.6k req/s) |

## Escenarios

| Escenario | Modelo de carga | Duración | Objetivo |
|---|---|---|---|
| **Baseline** | 20 VUs constantes | 5 min | Línea base de referencia |
| **Carga** | Rampa 0→200 VUs (2m subida, 10m meseta, 2m bajada) | ~14 min | Demanda esperada sostenida |
| **Estrés** | Rampa 200→600 VUs (5m subida, 3m meseta, 2m bajada) | ~10 min | Punto de quiebre |

## Riesgos considerados

- **Contención de recursos** por compartir host entre generador y SUT.
- **Pausas de GC** bajo presión de memoria (8 GB de RAM).
- **Agotamiento de conexiones** a alta concurrencia.

## Amenazas a la validez

- Al compartir host, k6 y la API compiten por los 8 núcleos del M1, especialmente bajo alta concurrencia. Parte de la degradación observada bajo estrés puede atribuirse a esta contención local.
- Los resultados son válidos como referencia comparativa entre escenarios en este entorno; no son directamente extrapolables a un despliegue productivo aislado.

---

Anterior: [[Tipos de prueba y modelos de carga|02-Tipos-de-prueba]] · Siguiente: [[Diseño del script k6|04-Diseno-del-script]]