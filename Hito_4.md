# Propuesta de Arquitectura y Calidad

## Descripción
Durante este hito se realizó una evaluación de la arquitectura del sistema con el objetivo de analizar si las decisiones de diseño adoptadas permiten responder adecuadamente a las necesidades del negocio y a los atributos de calidad esperados por los usuarios.

A través del análisis de concerns, estilos de arquitectura, trade-offs y la revisión de HU, se busca identificar oportunidades de mejora que permitan mantener un sistema seguro, escalable y listo para futuras evoluciones.

## Navegación

- 📌[Distribución de tareas](#distribución-de-tareas)
- [Evaluación de la Arquitectura](#evaluación-de-la-arquitectura)
- [Estilo arquitectónico propuesto](#estilo-arquitectónico-propuesto)
- [Trade-offs identificados](#trade-offs-identificados)
- 📝 [Iteración de Historias de Usuario](#iteración-de-historias-de-usuario)

### 🔗 Páginas Relacionadas
- [Evaluación de Arquitectura](Evaluación_de_Arquitectura_Hito_4)
- [Arquitectura Propuesta](Arquitectura_Propuesta_Hito_4)
- [Trade-offs Identificados](Trade-offs_Identificados_Hito_4)
- [Iteración de Historias de Usuario](Iteracion_Historias_Usuario_Hito_4)

## Distribución de tareas

| # | Tarea | Encargados | Tiempo empleado en la tarea |
|---|---|---|---|
| 0 | Reunión grupal | Todo el equipo | 3 Hrs |
| 1 | Levantamiento de concerns y atributos de calidad | Fernanda, Antonia, Javiera | 4 Hrs |
| 2 | Definición de escenarios QAS | Fernanda, Antonia, Javiera | 4 Hrs |
| 3 | Evaluación de estilo arquitectónico y riesgos | Fernanda, Antonia, Javiera | 4 Hrs |
| 4 | Identificación de trade-offs | Fernanda, Antonia, Javiera | 4 Hrs |
| 5 | Iteración de HU priorizada y rationale | Todos | 4 Hrs |
| 6 | Desarrollo de la HU | Alvaro, Emile | 24 Hrs |
| 7 | Documentar la Wiki | Todos | 4 Hrs |

## Evaluación de la Arquitectura
Para esta entrega se realizó una evaluación de la arquitectura del sistema utilizando como referencia ATAM (Architecture Tradeoff Analysis Method), apoyado en el paper _Toward Agile Architecture: Insights from 15 Years of ATAM Data_ (Bellomo et al., IEEE Software, 2015).
El análisis permitió identificar los principales concerns del cliente, evaluar cómo la arquitectura actual responde a ellos y determinar los riesgos y trade-offs asociados a las decisiones de diseño adoptadas.

La evaluación considera atributos de calidad como disponibilidad, escalabilidad, seguridad, modificabilidad e interoperabilidad, además de escenarios de atributo de calidad (QAS) para cada concern identificado.

### Contenido
- Identificación de concerns relevantes.
- Impacto de los concerns en las decisiones arquitectónicas.
- Análisis del diseño actual.
- Escenarios de atributos de calidad (QAS).
- Riesgos y oportunidades de mejora.

 Para ver más [hacer click aquí](Evaluación_de_Arquitectura_Hito_4)

---

## Estilo arquitectónico propuesto

A partir de los concerns identificados durante la evaluación arquitectónica, se analizó la arquitectura actual del sistema y las decisiones de diseño que permiten responder a los atributos de calidad
que son prioridad.

La arquitectura propuesta busca mantener una buena separación de las
 responsabilidades, facilitar la evolución del sistema y responder de manera eficiente a los requerimientos funcionales y no funcionales identificados durante el desarrollo.

Para ver:

- Arquitectura principal del sistema.
- Justificación de las decisiones arquitectónicas.
- Complementos arquitectónicos utilizados.
- Beneficios esperados para el sistema.
- Ejemplos de interacción entre componentes.

[hacer click aqui](Arquitectura_Propuesta_Hito_4)

---

## Trade-offs Identificados

Durante la evaluación arquitectónica se identificaron varios trade-offs asociados a las decisiones de diseño adoptadas para el sistema. 
Estos representan los compromisos entre los atributos de calidad que deben ser equilibrados para satisfacer las necesidades funcionales y no funcionales del proyecto.

En esta parte del hito, se darán a conocer los Trade-offs identificados durante el análisis, los beneficios de cada decisión de arquitectura, sus riesgos asociados y el impacto que tienen sobre los atributo de calidad.

Para ver más [hacer click aquí](Trade-offs_Identificados_Hito_4)

---

## Iteración de Historias de Usuario

A partir de los resultados que se obtuvieron durante las pruebas realizadas en el Hito 3 y de los descubrimientos
identificados en la evaluación arquitectónica, se revisaron las Historias de Usuario desarrolladas previamente para ver si cada una debía mantenerse, modificarse o ser reformulada.

Dentro de este apartado se hará una revisión de las HU, la decisión (ajuste de la HU-12 de Captura automática de datos) que se ha adoptado justificando sus cambios, la trazabilidad entre versiones, entre otros. 

Para ver más [hacer click aquí](Iteracion_Historias_Usuario_Hito_4)

---

## Navegación

**⬅️ Volver a:** [[Home]]   
**⬅️ Hito anterior:** [[Hito_3]]   
**➡️ Siguiente hito:** [[Hito_5]]