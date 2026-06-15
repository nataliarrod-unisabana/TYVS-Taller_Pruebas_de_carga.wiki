# 1. Dominio del sistema

El sistema bajo prueba (SUT) es una **API de registro de personas** construida con Spring Boot 2.7 y arquitectura hexagonal. Expone un único endpoint que valida y registra personas.

## Endpoint

**`POST /register`**

Recibe un JSON con los datos de una persona y devuelve un resultado de validación en **texto plano** (no JSON).

**Cuerpo de la solicitud:**
```json
{
  "name": "Ana",
  "id": 100,
  "age": 30,
  "gender": "FEMALE",
  "alive": true
}
```

**Respuestas posibles** (HTTP 200, texto plano):

| Respuesta | Condición |
|---|---|
| `VALID` | La persona pasa todas las validaciones y se registra |
| `UNDERAGE` | Edad menor a 18 años |
| `DEAD` | Persona no viva (`alive: false`) |
| `DUPLICATED` | El `id` ya fue registrado previamente |
| `INVALID` | Datos inválidos (ej. `id` ≤ 0) |

## Reglas de negocio relevantes para la prueba

La persistencia usa una base de datos **H2 en memoria**. El registro válido implica una **lectura** (verificar duplicado) y una **escritura** (insertar). El camino `VALID` es el de mayor costo y el objetivo principal de la medición, ya que ejercita la escritura en base de datos.

Los caminos `DEAD` y `UNDERAGE` cortan antes de tocar la base de datos, por lo que el dataset de prueba se diseñó para que todas las solicitudes recorran el camino `VALID` (personas vivas y mayores de edad), midiendo así el peor caso de costo.

---

Siguiente: [[Tipos de prueba y modelos de carga|02-Tipos-de-prueba]]