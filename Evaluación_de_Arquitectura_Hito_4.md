### Introducción
Para esta entrega se realizó una evaluación de la arquitectura del sistema utilizando como referencia ATAM (Architecture Tradeoff Analysis Method), apoyado en el paper Toward Agile Architecture: Insights from 15 Years of ATAM Data (Bellomo et al., IEEE Software, 2015).

El análisis permitió identificar los principales concerns del cliente, evaluar cómo la arquitectura actual responde a ellos y determinar los riesgos asociados a las decisiones de diseño adoptadas.

La evaluación considera atributos de calidad como disponibilidad, escalabilidad, seguridad, modificabilidad e interoperabilidad, además de escenarios de atributo de calidad (QAS) para cada concern identificado.

### Objetivos de la evaluación
* Identificar los concerns relevantes para el sistema
* Analizar el impacto de los 3 concerns sobre la arquitectura
* Evaluar cómo el diseño actual contiene los requisitos derivados de cada uno de los concerns
* Identificar oportunidades para mejorar
* Detectar riesgos asociados a las decisiones de arquitectura que se tomaron

## Concern 1: Disponibilidad y Escalabilidad

### Descripción
Los usuarios esperan realizar simulaciones y consultas en cualquier momento, incluso durante períodos de alta demanda, como campañas comerciales o fechas de pago.
### Impacto arquitectónico
La arquitectura debe:
* Escalar de forma progresiva.
* Evitar puntos únicos de falla.
* Mantener operativas las funcionalidades críticas del negocio.
* Responder adecuadamente frente a aumentos significativos de carga.

### Atributos de calidad involucrados
* Disponibilidad
* Escalabilidad
* Rendimiento

### Escenario de atributo de calidad (QAS)
| Elemento | Definición |
|---|---|
| Fuente del estímulo | Usuarios concurrentes |
| Estímulo | Miles de solicitudes de simulación simultáneas |
| Entorno | Peak de uso durante campañas comerciales |
| Artefacto | Módulo de simulación |
| Respuesta esperada | Procesamiento continuo sin caídas |
| Medida de respuesta | 95% de simulaciones en menos de 3 segundos |

### Evaluación del diseño actual
La arquitectura actual permite separar responsabilidades y mantener
 organizada la lógica de negocio, pero ante un aumento considerable de usuarios concurrentes podrían requerirse mecanismos adicionales de escalamiento y optimización para mantener los tiempos de respuesta esperados.