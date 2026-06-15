# 9. Integración continua (CI/CD)

El pipeline (`.github/workflows/github-actions.yml`) automatiza una prueba de rendimiento como gate de calidad en cada Pull Request y bajo ejecución manual.

## Flujo del pipeline

1. Configura Java 17 y levanta la aplicación con `spring-boot:run`.
2. Espera a que la API responda antes de continuar (health check con reintentos).
3. Instala k6.
4. Ejecuta el escenario **baseline** contra la API.
5. **Gate de calidad:** los thresholds del script hacen que k6 retorne un código de salida distinto de cero si se viola algún SLO, lo que falla el pipeline automáticamente.
6. Publica los artefactos de resultados (JSON y HTML).

## Gate de calidad

El gate no requiere lógica adicional: los `thresholds` definidos en el script de k6 (`http_req_failed < 1%`, `p95 < 300ms`, `p99 < 800ms`) provocan que k6 termine con error si se incumplen. GitHub Actions interpreta ese código de salida como fallo del job, bloqueando la integración.

## Decisión de diseño: escenario en CI

El pipeline ejecuta el escenario **baseline** como gate de integración. Los escenarios de **carga** y **estrés** se ejecutan on-demand de forma local y no se incluyen en el gate de PR por dos razones:

- **Duración:** carga (~14 min) y estrés (~10 min) prolongarían excesivamente cada validación de PR, afectando el ciclo de feedback.
- **Aislamiento:** los runners de GitHub Actions tienen recursos limitados y compartidos; ejecutar cargas altas allí produciría mediciones no representativas y posibles falsos negativos por saturación del propio runner, no del sistema bajo prueba.

Esta separación sigue la práctica estándar de la industria: validaciones rápidas en el gate de PR, y pruebas de carga intensivas ejecutadas bajo demanda en entornos controlados.

<img width="1877" height="862" alt="image" src="https://github.com/user-attachments/assets/2f569ad2-9b03-4f06-9f81-7670fa341da3" />
*Pipeline `github-actions.yml` ejecutado correctamente: estado Success, escenario baseline aprobado y artefactos publicados.*

---

Anterior: [[Gestión de defectos|08-Gestion-de-defectos]] · Siguiente: [[Conclusiones y reflexión técnica|10-Conclusiones-y-reflexion]]