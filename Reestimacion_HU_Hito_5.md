# Re-estimación de Historias de Usuario

## Descripción
A partir de la experiencia acumulada durante el desarrollo del proyecto, se revisaron las 
Historias de Usuario estimadas en Hito 2. Para HUs no implementadas se realizó nueva 
estimación con Planning Poker y para HUs implementadas se analizó precisión de la estimación 
original versus esfuerzo real.

---

## Escala de Story Points Revisada

Para esta re-estimación se mantuvo la escala de Fibonacci acotada: **1 – 2 – 3 – 5 – 8**

**Justificación respecto al Hito 2:**  
Se mantiene una escala corta porque el equipo observó que aporta mayor consistencia en el 
consenso y evita sobre-diferenciar tareas con incertidumbre similar. Con la experiencia 
acumulada, 8 representa el máximo nivel de complejidad manejado por el equipo en esta etapa.

---

## Método y Sesión de Estimación

| Campo | Detalle |
|---|---|
| Técnica | Planning Poker |
| Participantes | Alvaro, Emile, Javiera, Fernanda, Antonia |
| Fecha de sesión | 23/06/2026 |

---

## Estado de Implementación de las HUs

| HU | Descripción | ¿Implementada? | Hito de implementación |
|---|---|:---:|:---:|
| HU-11 | Recomendación inteligente | No | — |
| HU-12 | Captura automática de datos | Sí | Hito 4 |
| HU-13 | Evaluación de riesgo | Sí | Hito 2 |
| HU-14 | Firma digital | No | — |
| HU-15 | Desembolso | No | — |

---

## Re-estimación de HUs No Implementadas

Las HUs **HU-11, HU-14 y HU-15** se re-estimaron usando Planning Poker con escala 1, 2, 3, 5 y 8.

| Participante | HU-11 | HU-14 | HU-15 |
|--------------|:-----:|:-----:|:-----:|
| Alvaro       | 8     | 8     | 5     |
| Emile        | 8     | 5     | 5     |
| Javiera      | 5     | 5     | 5     |
| Fernanda     | 8     | 8     | 8     |
| Antonia      | 8     | 8     | 5     |
| **Total**    | **37**| **32**| **28** |

### Comparación con estimación del Hito 2

| HU                                                                    | Descripción  | Estimación Hito 2 | Nueva Estimación | ¿Cambia? | Justificación |
|-------------------------------------------------------------------|---|:------------:|:---:|:---:|---|
| [HU-11](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/17) | Recomendación inteligente | 19 pts | 37 pts | Sí | Se simplificó el alcance técnico al descomponer dependencias y definir criterios más acotados. Sigue siendo compleja, pero dentro del máximo de la escala usada. |
| [HU-14](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/20) | Firma digital | 21 pts | 32 pts | Sí | La integración externa mantiene alta incertidumbre, por eso se mantiene en nivel máximo de la escala actual. |
| [HU-15](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/22) | Desembolso | 19 pts | 28 pts | Sí | El flujo quedó mejor comprendido y sus dependencias son más controlables que HU-11/HU-14, por lo que se reubica en complejidad media-alta. |

---

## Análisis de Precisión de HUs Implementadas

Para las HUs que sí fueron implementadas, se contrasta la estimación original del Hito 2  con el esfuerzo real registrado.

| HU | Descripción | Estimación Hito 2 | Tiempo estimado | Tiempo real | ¿Estimación correcta? | Justificación |
|---|---|:---:|:---:|:---:|:---:|---|
| [HU-12](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/18) | Captura automática de datos | 8 pts | 2 semanas | 2.5 semanas | No | Se subestimó el esfuerzo de integración y pruebas de borde en captura y validación de datos. |
| [HU-13](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/19) | Evaluación de riesgo | 8 pts | 2 semanas | 3 semanas | No | Se subestimó complejidad de reglas de negocio y ajustes sobre datos reales durante implementación. |

---
## Relación entre Quality Issues y Desviación de Estimación

Durante el Hito 5 se realizó una inspección de código con SonarCloud sobre el repositorio del proyecto, identificando quality issues de seguridad que requirieron esfuerzo de remediación no contemplado en las estimaciones originales.

Los dos issues abordados y su relación con las HUs implementadas se detallan a continuación:

| Issue Sonar   | Regla          | Severidad | Archivo afectado                              | HU relacionada | Esfuerzo adicional aprox. |
|---------------|----------------|-----------|-----------------------------------------------|----------------|---------------------------|
| Exposición de hash de contraseña en código versionado | `secrets:S8215` | Blocker   | `backend/initdb/create_complete_schema.sql`   | HU-12, HU-13   | ~0.5 días                 |
| Copia recursiva insegura en Dockerfile                | `docker:S6470`  | Critical  | `backend/Dockerfile`                          | HU-12          | ~0.5 días                 |

**HU-12 (Captura automática de datos):** La desviación de 0.5 semanas respecto a la estimación original se explica en parte por la corrección del Dockerfile (`docker:S6470`) y la eliminación del hash hardcodeado en el script SQL (`secrets:S8215`), ambos directamente vinculados al backend de captura y validación de datos.

**HU-13 (Evaluación de riesgo):** La desviación de 1 semana respecto a la estimación original se explica principalmente por la complejidad de reglas de negocio, pero también incluye el impacto indirecto de la remediación del secreto versionado (`secrets:S8215`), que afectó la inicialización de datos sobre los que opera esta HU.

Ninguno de estos issues fue contemplado en el Planning Poker original, dado que la inspección estática de código no formaba parte del proceso de estimación del equipo en hitos anteriores.

### Mejora Identificada para Estimaciones Futuras

Incorporar en el proceso de Planning Poker un ítem de revisión de calidad (buffer para deuda técnica) que contemple el esfuerzo potencial de corrección de issues detectados por herramientas de análisis estático como SonarCloud. Esto permitiría reducir la brecha entre tiempo estimado y tiempo real en HUs que involucren cambios en backend o infraestructura.

> 📄 Detalle completo de la inspección y correcciones aplicadas: [Inspeccion_Codigo_Hito_5](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/wiki/Inspeccion_Codigo_Hito_5)
---

## Conclusiones

La re-estimación muestra una mejora en la calibración del equipo, especialmente al usar una escala acotada y criterios más homogéneos. Las principales desviaciones en HUs implementadas se explican por tres factores: incertidumbre técnica de integraciones, complejidad de reglas de negocio, y esfuerzo de remediación de quality issues de seguridad identificados mediante SonarCloud (issues `secrets:S8215` y `docker:S6470`).

Como mejoras, el equipo define:
- Descomposición temprana de tareas antes de comprometer estimaciones.
- Revisión de dependencias técnicas y validación previa a estimación.
- Incorporación de un buffer de calidad en Planning Poker para cubrir deuda técnica
  detectada por herramientas de análisis estático.
---

## Navegación

** Volver a:** [[Hito_5]]  
** Home:** [[Home]]