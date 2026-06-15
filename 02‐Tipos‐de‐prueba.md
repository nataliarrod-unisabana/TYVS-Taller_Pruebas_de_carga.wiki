# 2. Tipos de prueba y modelos de carga

## Tipos de prueba de rendimiento

| Tipo | Propósito | Aplicado en este proyecto |
|---|---|---|
| **Smoke** | Validar que el entorno responde antes de cargas largas | Sí (validación local y gate de CI) |
| **Baseline** | Establecer la línea base de rendimiento para comparar | Sí |
| **Carga (Load)** | Comportamiento bajo la demanda esperada | Sí |
| **Estrés (Stress)** | Empujar más allá de la capacidad para hallar el punto de quiebre | Sí |
| **Spike** | Picos abruptos de tráfico para evaluar elasticidad | Definido en el script, no ejecutado |
| **Soak** | Carga prolongada para detectar fugas de memoria | Definido en el script, no ejecutado |

## Modelos de carga

- **Usuarios virtuales concurrentes (VUs):** cantidad de usuarios simultáneos que envían solicitudes. Es el modelo usado en este proyecto.
- **Rampa (ramp-up / ramp-down):** crecimiento y descenso controlado de la carga, usado en los escenarios de carga y estrés.
- **Modelo cerrado (closed):** el número de VUs es fijo o controlado; cada VU envía una solicitud, espera la respuesta y envía la siguiente. Es el modelo de los escenarios implementados.

En este proyecto se utilizó el **modelo cerrado basado en VUs**, apropiado para medir la capacidad del sistema en función del número de usuarios concurrentes. El throughput resultante (req/s) es una consecuencia de la capacidad del sistema, no una variable de entrada.

---

Anterior: [[Dominio del sistema|01-Dominio-del-sistema]] · Siguiente: [[Plan de pruebas (SLA/SLO y escenarios)|03-Plan-de-pruebas]]