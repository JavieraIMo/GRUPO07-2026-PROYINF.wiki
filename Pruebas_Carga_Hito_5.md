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
| **N° de usuarios concurrentes** | 300 |
| **Duración estimada de la prueba** | 60 segundos |
| **Resultado esperado (avg. response time)** | < 1000 ms |
| **¿Se ejecutó?** | Sí |

**Descripción**

Evalúa el comportamiento del endpoint de registro bajo una condición de uso normal, simulando múltiples usuarios haciendo simulaciones básicas de manera concurrente. El objetivo es verificar que la validación de datos y el almacenamiento en la base de datos mantengan tiempos de respuesta estables.

---

## Prueba 2 — Carga de de Evaluaciones de riesgo

| Campo | Detalle |
|------|---------|
| **Endpoint / HU asociada** | HU-13: Evaluación de riesgo (`POST /api/simulate`) |
| **N° de usuarios concurrentes** | 100 |
| **Duración de la prueba** | 60 segundos |
| **Resultado esperado (avg. response time)** | < 1000 ms |
| **¿Se ejecutó?** | Sí |

**Descripción**

Evalúa el comportamiento del endpoint de registro bajo una condición de uso normal, simulando múltiples usuarios registrados haciendo sus evaluaciones de riesgo para obtener su puntaje de scoring de manera concurrente. El objetivo es verificar que la validación de datos y el almacenamiento en la base de datos mantengan tiempos de respuesta estables.

---


## Prueba 3 — Carga alta Captura Automática de Datos

| Campo | Detalle |
|------|---------|
| **Endpoint / HU asociada** | HU-12: Captura automática de datos |
| **N° de usuarios concurrentes** | 80 |
| **Duración de la prueba** | 45 segundos |
| **Resultado esperado (avg. response time)** | < 1200 ms |
| **¿Se ejecutó?** | No |

**Descripción**

Esta prueba busca evaluar el rendimiento de la funcionalidad de captura automática de datos bajo una carga elevada de usuarios concurrentes. Debido a que la HU realiza operaciones de extracción, validación y almacenamiento de información, se espera un mayor costo de procesamiento respecto de otras funcionalidades del sistema. El objetivo es detectar posibles cuellos de botella durante el procesamiento concurrente.

---

## Prueba 4 — Estrés Simulación Avanzada con Validación Crediticia

| Campo | Detalle |
|------|---------|
| **Endpoint / HU asociada** | HU-3: Simulación Avanzada con Validación Crediticia (con DICOM o scoring) |
| **N° de usuarios concurrentes** | 120 |
| **Duración de la prueba** | 30 segundos |
| **Resultado esperado (avg. response time)** | < 1500 ms |
| **¿Se ejecutó?** | No |

**Descripción**

Prueba de estrés orientada a evaluar el comportamiento de la simulación avanzada con validación crediticia bajo una alta concurrencia. Esta funcionalidad incorpora cálculos adicionales y validaciones relacionadas con el scoring del cliente, por lo que representa uno de los escenarios más exigentes para el backend. El objetivo es identificar el punto en que el tiempo de respuesta comienza a degradarse o aparecen errores debido a la carga del sistema.

---

# Métricas consideradas

En las pruebas de Apache JMeter se considerarán las siguientes métricas:

- Average Response Time.
- Minimum Response Time.
- Maximum Response Time.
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

Durante las ejecuciones iniciales, ambas pruebas fallaron globalmente devolviendo un código de estado HTTP 404 Not Found, como se evidencia en las siguientes curvas de rendimiento de JMeter:

**Prueba 1 - Simulación Básica (Falla Inicial)**:

<img alt="SimulacionBasicaV1" src="https://github.com/user-attachments/assets/e0c10fe4-f649-4f8e-82fa-02e558819cd3" width="85%"/>


**Prueba 2 - Evaluación de Riesgo (Falla Inicial)**:

<img alt="SimulacionesScoringVer1" src="https://github.com/user-attachments/assets/2ea7b9be-4082-4475-b610-de5305e99268" width="80%" />



El problema de esto se debe al archivo `index.js` del backend (`/backend/index.js`), el encargado de capturar el `error 404` estaba declarado al principio del archivo, interceptando las peticiones de JMeter antes de que alcanzaran las rutas de las API. La solución a este problema fue una reestructuración del archivo reubicando el manejador del error 404 al final de la cadena de ejecución, garantizando que el enrutamiento de Express funcione en el orden correcto.

Tras corregir el contenedor Docker, se volvieron a ejecutar los tests obteniendo un éxito en ambas pruebas.

### Prueba 1 - Carga base de Simulaciones Básica (Usuarios sin registrar)

Esta prueba sirvió para medir cómo reacciona el simulador cuando muchos usuarios anónimos hacen cálculos matemáticos al mismo tiempo, sin tocar la base de datos ni registrarse.

Los datos de prueba generados fueron los siguientes:
- Number of Threads(usuarios): 300
- Ramp-up period (seconds): 10
- Loop count: 2
- 600 peticiones en total

Los datos obtenidos fueron
- Average Response Time: 2
- Minimum Response Time: 0
- Maximum Response Time: 7
- Throughput (requests/segundo): 60.8/sec
- Error Rate: 0%
- Tiempo duración final de la prueba: 9 Segundos

El grafico de response time obtenido es el siguiente:

<img alt="SimulacionBasicaV2" src="https://github.com/user-attachments/assets/eff445ba-8e87-4d1a-8a59-2dee7257d3f3" width="80%" />


Como se ve en el gráfico, se ve un punto que se mantiene y esta cerca de los 4.3 ms. Esto pasa porque el endpoint solo hace operaciones matemáticas en la memoria del computador. Al no tener que guardar nada en la base de datos, el sistema procesa las 600 peticiones consistente y demostrando que el sistema es muy confiable bajo presión.

### Prueba 2 - Carga de de Evaluaciones de riesgo

Esta prueba tuvo un poco de dificultad. Aquí simulamos a usuarios reales que entran al sistema, se autentican con un token de seguridad (JWT) y guardan su resultado de riesgo en el historial.

Los datos de prueba generados fueron los siguientes:
- Number of Threads(usuarios): 100
- Ramp-up period (seconds): 30
- Loop count: 1
- 100 peticiones en total

Los datos obtenidos fueron
- Average Response Time: 7
- Minimum Response Time: 5
- Maximum Response Time: 15
- Throughput (requests/segundo): 1.7/sec
- Error Rate: 0%
- Tiempo duración final de la prueba: 58 Segundos

El gráfico response time obtenido es el siguiente:
<img alt="SimulacionesScoringVer2" src="https://github.com/user-attachments/assets/8dfa6c28-3fff-4da3-a215-6982269b1a07" width="80%" />

En el gráfico se ve que se demorá mas tiempo, esto se debe principalmente a todo el proceso que se debe hacer para lograr realizar la prueba y se puede notar que su tiempo de respuesta ronda entre los 8 a 9 ms. Considerando un buen tiempo para un proceso con muchos pasos.

Este escenario requirió más trabajo de configuración. Se tuvo que programar a JMeter para que hiciera un "inicio de sesión" automático con una cuenta de prueba (patata@gmail.com), capturara el token de seguridad y esperara medio segundo (500 ms) antes de mandar la simulación.

También se logro experimentar sobre un error esperado,  este error aparece al momento de simular cuando usuario no esta registrado en la página (simular sin un token), viendo que el sistema nos puede mostrar un error esperado, siendo un aspecto muy positivo.

**Conclusión**

Ambos componentes superaron con éxito los criterios de aceptación, manteniendo los tiempos de respuesta promedios (2 ms y 7 ms) críticamente por debajo del límite máximo establecido de 1000 ms. El sistema demuestra que puede responder ante un alto flujo de usuarios y puede detectar errores que ya teníamos considerados de antes (como se ve en la prueba 2), sin embargo, hay que tomar en cuenta que estos resultados fueron obtenidos después de la recorreción de nuestra primera instancia, que fue un fracaso y no logró responder antes las peticiones. 

