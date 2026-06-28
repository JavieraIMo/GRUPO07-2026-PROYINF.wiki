# Pruebas de Carga con Apache JMeter

## Descripción
En esta sección se documenta el plan de pruebas de performance diseñado con Apache JMeter,
incluyendo el detalle de cada caso de prueba, la ejecución de una de ellas y el análisis
de los resultados obtenidos.

---

## Plan de Pruebas

Se diseñaron un total de X pruebas de carga orientadas a evaluar el comportamiento del sistema
bajo distintos niveles de concurrencia. A continuación se describe cada una:

### Prueba 1 — [Nombre de la prueba]

| Campo | Detalle |
|---|---|
| Endpoint / HU asociada | [Endpoint o HU] |
| Nº de usuarios concurrentes | XX |
| Duración de la prueba | XX segundos |
| Resultado esperado (avg. response time) | < X ms / seg |
| ¿Se ejecutó? | Sí / No |

**Descripción:**  
[Explicar qué se busca evaluar con esta prueba y por qué se eligieron esos parámetros.]

---

### Prueba 2 — [Nombre de la prueba]

| Campo | Detalle |
|---|---|
| Endpoint / HU asociada | [Endpoint o HU] |
| Nº de usuarios concurrentes | XX |
| Duración de la prueba | XX segundos |
| Resultado esperado (avg. response time) | < X ms / seg |
| ¿Se ejecutó? | Sí / No |

**Descripción:**  
[Explicar qué se busca evaluar con esta prueba y por qué se eligieron esos parámetros.]

---

### Prueba 3 — [Nombre de la prueba]

| Campo | Detalle |
|---|---|
| Endpoint / HU asociada | [Endpoint o HU] |
| Nº de usuarios concurrentes | XX |
| Duración de la prueba | XX segundos |
| Resultado esperado (avg. response time) | < X ms / seg |
| ¿Se ejecutó? | Sí / No |

**Descripción:**  
[Explicar qué se busca evaluar con esta prueba y por qué se eligieron esos parámetros.]

---

## Ejecución — [Nombre de la prueba ejecutada]

Se ejecutó la Prueba X correspondiente a [descripción breve]. Los resultados se encuentran
versionados en la carpeta `loadtests/`.

### Gráfico de Response Time

![Gráfico Response Time](ruta/al/grafico_response_time.png)

### Resultados obtenidos

| Métrica | Valor |
|---|---|
| Avg. Response Time | X ms |
| Min. Response Time | X ms |
| Max. Response Time | X ms |
| % de requests que superaron el umbral | X% |
| Errores | X% |

---

## Análisis de Resultados

[Explicar si se alcanzó o no el resultado esperado. Argumentar por qué el sistema se comportó
de esa manera: cuellos de botella, limitaciones de infraestructura, volumen de datos, etc.
Si la prueba provocó un fallo, destacarlo como un hallazgo válido que evidencia un defecto
bajo condiciones de carga.]

---

## Navegación

** Volver a:** [[Hito_5]]  
** Home:** [[Home]]