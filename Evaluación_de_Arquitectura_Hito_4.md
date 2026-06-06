## Introducción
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

---

## Concern 2: Seguridad de la Información Financiera

### Descripción

La plataforma procesa información personal y financiera sensible, 
por lo que debe garantizar la confidencialidad, integridad y trazabilidad de los datos almacenados y transmitidos.

### Impacto arquitectónico

La arquitectura requiere:

* Autenticación robusta.
* Autorización basada en roles.
* Protección de información sensible.
* Registro de auditoría para acciones críticas.

## Atributos de calidad involucrados

* Seguridad
* Integridad de datos

## Escenario de atributo de calidad (QAS)

| Elemento | Definición |
|---|---|
| Fuente del estímulo | Usuario legítimo o atacante |
| Estímulo | Intento de acceso a información privada |
| Entorno | Operación normal |
| Artefacto | Módulo de usuarios e historial |
| Respuesta esperada | Bloqueo de accesos no autorizados |
| Medida de respuesta | 100% de accesos protegidos por autenticación |

## Evaluación del diseño actual

La arquitectura cuenta con mecanismos de autenticación y control de acceso para proteger la información de los usuarios. Sin embargo, la incorporación de auditorías y controles adicionales 
fortalecería aún más la trazabilidad de operaciones críticas.

---
# Concern 3: Modificabilidad del Sistema

## Descripción

El negocio puede requerir nuevos productos de crédito, cambios en las reglas de evaluación o integración con servicios externos como OCR, firma digital o validación de identidad.

## Impacto arquitectónico

La solución debe facilitar:

* Incorporación de nuevas funcionalidades.
* Cambio ágil de reglas de negocio.
* Integración de servicios externos.
* Evolución del sistema sin afectar componentes existentes.

## Atributos de calidad involucrados

* Modificabilidad
* Desplegabilidad
* Interoperabilidad

## Escenario de atributo de calidad (QAS)

| Elemento | Definición |
|---|---|
| Fuente del estímulo | Área de negocio |
| Estímulo | Incorporar un nuevo tipo de préstamo |
| Entorno | Operación normal |
| Artefacto | Módulo de simulación |
| Respuesta esperada | Implementar sin afectar módulos existentes |
| Medida de respuesta | Entrega en menos de un sprint modificando menos del 20% del código existente |

## Evaluación del diseño actual

La separación de las responsabilidades va ayudar con
 la evolución del sistema y permitirá incorporar cambios de forma controlada. Esto facilita integraciones futuras y la adaptación de reglas de negocio sin alterar significativamente el funcionamiento general de la plataforma.

---

**⬅️ Volver a:** [[Hito_4]]

