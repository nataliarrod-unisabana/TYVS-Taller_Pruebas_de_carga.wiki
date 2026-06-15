# 5. Ejecución

## Prerrequisitos

- Java 17, Maven y k6 instalados.
- La aplicación corriendo en `http://localhost:8080`.

## Levantar la API

```bash
cd registraduria
mvn -DskipTests spring-boot:run
```

Verificar que responde correctamente:

```bash
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Ana","id":1,"age":30,"gender":"FEMALE","alive":true}'
# Respuesta esperada: VALID
```

## Ejecutar los escenarios

> **Importante:** reiniciar la aplicación antes de cada escenario para garantizar una base de datos limpia.

Desde la raíz del proyecto:

```bash
# Baseline (5 min)
k6 run -e DATA_FILE=../data/voter.csv -e SCENARIO=baseline perf/scripts/register_voter_k6.js

# Carga (~14 min)
k6 run -e DATA_FILE=../data/voter.csv -e SCENARIO=load perf/scripts/register_voter_k6.js

# Estrés (~10 min)
k6 run -e DATA_FILE=../data/voter.csv -e SCENARIO=stress perf/scripts/register_voter_k6.js
```

Cada corrida genera su `<escenario>.json` y `<escenario>-report.html` en `perf/results/`.

## Validación rápida (smoke)

Para confirmar que todo funciona antes de las corridas largas:

```bash
k6 run -e DATA_FILE=../data/voter.csv -e SCENARIO=smoke perf/scripts/register_voter_k6.js
```

## Ejecución en CI

El pipeline de GitHub Actions ejecuta el escenario baseline automáticamente como gate de calidad. Ver [[Integración continua (CI/CD)|09-CI-CD]].

---

Anterior: [[Diseño del script k6|04-Diseno-del-script]] · Siguiente: [[Resultados y análisis|06-Resultados-y-analisis]]