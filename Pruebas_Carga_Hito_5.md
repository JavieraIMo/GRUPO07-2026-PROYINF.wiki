# Pruebas de Carga con Apache JMeter

Se diseñó un plan de pruebas de performance con un mínimo de 3 casos de prueba, ejecutando al menos uno de ellos. El objetivo fue evaluar el comportamiento del sistema bajo carga, identificar posibles cuellos de botella y verificar que los tiempos de respuesta se mantengan dentro de valores aceptables para las funcionalidades críticas del sistema.

## Contenido

- Plan de pruebas diseñado (3 escenarios de carga).
- Ejecución de una prueba y gráfico de *response time*.
- Análisis de resultados y razonamiento técnico del comportamiento observado.

---

# Plan de Pruebas

## Prueba 1 — Carga base de Simulaciones Básica (Usuarios sin registrar)

| Campo | Detalle |
|------|---------|
| **Endpoint / HU asociada** | HU-1: Simulación Básica (Usuario Anónimo) (`POST /api/simulate`) |
| **N° de usuarios concurrentes** | 30 |
| **Duración de la prueba** | 60 segundos |
| **Resultado esperado (avg. response time)** | < 1000 ms |
| **¿Se ejecutó?** | Sí |

**Descripción**

Evalúa el comportamiento del endpoint de registro bajo una condición de uso normal, simulando múltiples usuarios haciendo simulaciones básicas de manera concurrente. El objetivo es verificar que la validación de datos y el almacenamiento en la base de datos mantengan tiempos de respuesta estables.

---

## Prueba 2 — Carga de de Evaluaciones de riesgo

| Campo | Detalle |
|------|---------|
| **Endpoint / HU asociada** | HU-13: Evaluación de riesgo (`POST /api/simulate`) |
| **N° de usuarios concurrentes** | 30 |
| **Duración de la prueba** | 60 segundos |
| **Resultado esperado (avg. response time)** | < 1000 ms |
| **¿Se ejecutó?** | Sí |

**Descripción**

Evalúa el comportamiento del endpoint de registro bajo una condición de uso normal, simulando múltiples usuarios registrados haciendo sus evaluaciones de riesgo para obtener su puntaje de scoring de manera concurrente. El objetivo es verificar que la validación de datos y el almacenamiento en la base de datos mantengan tiempos de respuesta estables.

---


## Prueba 3 — Carga alta Consulta de Clientes

| Campo | Detalle |
|------|---------|
| **Endpoint / HU asociada** | HU-08 Consulta de Cliente (`GET /api/clientes/by-rut/{rut}`) |
| **N° de usuarios concurrentes** | 80 |
| **Duración de la prueba** | 45 segundos |
| **Resultado esperado (avg. response time)** | < 500 ms |
| **¿Se ejecutó?** | No |

**Descripción**

Esta prueba busca evaluar el rendimiento del endpoint encargado de consultar la información de un cliente mediante su RUT. Al tratarse de una operación de lectura sobre la base de datos, se espera que el sistema mantenga tiempos de respuesta bajos incluso bajo una carga elevada de usuarios concurrentes. El objetivo es detectar posibles problemas de rendimiento asociados a consultas, índices o acceso concurrente a la base de datos.

---

## Prueba 4 — Estrés Simulación de Crédito

| Campo | Detalle |
|------|---------|
| **Endpoint / HU asociada** | HU-16 Simulación de Crédito (`POST /api/simulate`) |
| **N° de usuarios concurrentes** | 120 |
| **Duración de la prueba** | 30 segundos |
| **Resultado esperado (avg. response time)** | < 700 ms |
| **¿Se ejecutó?** | No |

**Descripción**

Prueba de estrés orientada a evaluar el comportamiento del servicio de simulación de crédito bajo una alta concurrencia. La simulación involucra cálculos de negocio y validaciones, por lo que representa una funcionalidad crítica para medir la capacidad del backend frente a múltiples solicitudes simultáneas. El objetivo es identificar el punto en que el tiempo de respuesta comienza a degradarse o aparecen errores por sobrecarga.

---

# Métricas consideradas

En las pruebas de Apache JMeter se considerarán las siguientes métricas:

- Average Response Time.
- Minimum Response Time.
- Maximum Response Time.
- Percentil 95.
- Throughput (requests/segundo).
- Error Rate.

---

# Criterios de aceptación

Se considera que una prueba cumple con el comportamiento esperado cuando:

- El tiempo promedio de respuesta es menor al objetivo definido para la prueba.
- La tasa de errores es inferior al 1%.
- El throughput permanece estable durante toda la ejecución.
- El sistema continúa respondiendo correctamente sin interrupciones.

---

# Ejecución de la prueba

> En esta sección se incorporará la ejecución de la prueba seleccionada junto con el gráfico de **Response Time** generado por Apache JMeter y el análisis de los resultados obtenidos.

*(Esta sección será completada con la evidencia de la prueba ejecutada.)*