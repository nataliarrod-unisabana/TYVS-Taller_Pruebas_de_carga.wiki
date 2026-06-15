# 10. Conclusiones y reflexión técnica

## Conclusiones

El sistema cumple los SLO de latencia en todos los escenarios probados. Su limitación de capacidad se manifiesta como **pérdida de disponibilidad** (error rate) a partir de un nivel de concurrencia entre 200 y 600 VUs, no como degradación del tiempo de respuesta. La capacidad nominal recomendada es de **~200 VUs concurrentes** en este entorno.

## Reflexión técnica

### ¿Qué métrica fue más sensible y por qué?

El **error rate** fue la métrica decisiva. Mientras las latencias (p95/p99) se mantuvieron dentro del SLO en todos los escenarios, el error rate pasó de 0% a 15.86% al cruzar el umbral de capacidad. Esto se debe a que el modo de fallo del sistema es el rechazo de conexiones, no la lentitud: las solicitudes que entran se atienden rápido, pero al saturarse las conexiones disponibles, un porcentaje creciente ni siquiera logra establecerse.

El **throughput** fue la segunda métrica más reveladora, al decrecer de forma consistente (−27% en carga, −53% en estrés) y delatar la saturación antes incluso de que aparecieran errores. Es un indicador temprano de que el sistema superó su punto óptimo.

### ¿Cuál fue el principal cuello de botella?

El **agotamiento de conexiones** bajo alta concurrencia, evidenciado por los tiempos de `http_req_connecting` y `http_req_blocked` que se dispararon bajo estrés (de ~0 ms en baseline a max de ~2.5 s). Un factor agravante es la **topología de prueba**: k6 y la API comparten los 8 núcleos del mismo host, por lo que parte de la contención observada proviene de esa competencia local por recursos, no exclusivamente de la API.

### ¿Qué cambiarías del diseño para mejorar el rendimiento?

1. **Separar el generador de carga del SUT** en hosts distintos, para medir la capacidad real de la API sin contención local y obtener números más representativos.
2. **Ajustar la configuración de conexiones** del servidor (pool de Tomcat: `max-connections`, `max-threads`) y los límites de file descriptors del sistema operativo, candidatos directos al cuello de botella de conexiones.
3. **Investigar el comportamiento del GC** habilitando logs de la JVM, para confirmar y mitigar los outliers de latencia bajo carga.
4. **Incorporar monitoreo de recursos** (CPU, memoria, GC, conexiones) durante las corridas, para correlacionar la degradación con el recurso saturado de forma directa.

---

Anterior: [[Integración continua (CI/CD)|09-CI-CD]] · Volver al [[inicio|Home]]