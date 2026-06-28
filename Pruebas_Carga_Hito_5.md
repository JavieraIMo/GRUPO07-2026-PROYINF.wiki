# Pruebas de Carga con Apache JMeter

## Descripción
En esta sección se documenta el plan de pruebas de performance diseñado con Apache JMeter, 
incluyendo el detalle de cada caso de prueba, la ejecución de una de ellas y el análisis 
de resultados.

---

## Plan de Pruebas

Se diseñaron 3 pruebas de carga orientadas a evaluar el comportamiento del sistema bajo 
distintos niveles de concurrencia.

### Prueba 1 — Carga base Scoring

| Campo | Detalle |
|---|---|
| Endpoint / HU asociada | HU-13 Evaluación de riesgo |
| Nº de usuarios concurrentes | 40 |
| Duración de la prueba | 60 segundos |
| Resultado esperado (avg. response time) | < 1000 ms |
| ¿Se ejecutó? | ✅ Sí |

**Descripción:**  
Evalúa el comportamiento de la lógica de scoring bajo carga base, representando una condición 
de uso normal con concurrencia moderada.

---

### Prueba 2 — Carga alta Captura de Datos

| Campo | Detalle |
|---|---|
| Endpoint / HU asociada | HU-12 Captura automática de datos |
| Nº de usuarios concurrentes | 80 |
| Duración de la prueba | 45 segundos |
| Resultado esperado (avg. response time) | < 1200 ms |
| ¿Se ejecutó? | ❌ No |

**Descripción:**  
Busca medir degradación de rendimiento en una HU con mayor costo de procesamiento, 
especialmente en operaciones de extracción y validación de datos.

---

### Prueba 3 — Estrés Flujo de Postulación

| Campo | Detalle |
|---|---|
| Endpoint / HU asociada | HU-16 Flujo de venta y evaluación |
| Nº de usuarios concurrentes | 120 |
| Duración de la prueba | 30 segundos |
| Resultado esperado (avg. response time) | < 1500 ms |
| ¿Se ejecutó? | ❌ No |

**Descripción:**  
Prueba de estrés para identificar el punto de quiebre en un flujo transaccional crítico con 
alta concurrencia en poco tiempo.

---

## Ejecución — Prueba 1 (Carga base Scoring)

Se ejecutó la Prueba 1 correspondiente a HU-13. Los resultados se encuentran versionados 
en la carpeta `loadtests/`.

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

[Explicar si se alcanzó o no el resultado esperado y justificar técnicamente: latencia de 
base de datos, límites de infraestructura, lógica de negocio intensiva, I/O, etc.]

> Si la prueba provocó fallos bajo carga, se considera un hallazgo válido y útil, ya que 
> evidencia defectos bajo condiciones exigentes.

---

## Navegación

** Volver a:** [[Hito_5]]  
** Home:** [[Home]]