# Propuesta de Arquitectura y Calidad
## Sistema Web de Simulación y Gestión de Créditos

## Descripción
Documento base del Hito 4 para evaluar la arquitectura de la solución, justificar decisiones técnicas y mantener trazabilidad de cambios sobre historias de usuario.

## Navegación
- [Distribución de tareas](#distribucion-de-tareas)
- [Evaluación de la arquitectura](#evaluacion-de-la-arquitectura)
- [Iteración de HUs](#iteracion-de-hus)
- [Servicio en el que se basa el proyecto](#1-servicio-en-el-que-se-basa-el-proyecto)
- [Identificación de 3 concerns arquitectónicos relevantes](#2-identificacion-de-3-concerns-arquitectonicos-relevantes)
- [Estilo arquitectónico propuesto](#3-estilo-arquitectonico-propuesto)
- [Trade-offs identificados](#4-trade-offs-identificados)
- [Iteración de historia de usuario para Hito 4](#5-iteracion-de-historia-de-usuario-para-hito-4)

## Distribución de tareas

| # | Tarea | Encargados | Tiempo empleado en la tarea |
|---|---|---|---|
| 0 | Reunión grupal | - | - |
| 1 | Levantamiento de concerns y atributos de calidad | - | - |
| 2 | Definición de escenarios QAS | - | - |
| 3 | Evaluación de estilo arquitectónico y riesgos | - | - |
| 4 | Identificación de trade-offs | - | - |
| 5 | Iteración de HU priorizada y rationale | - | - |
| 6 | Documentar la Wiki | - | - |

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
 Para ver más (hacer click aquí)[[Evaluación_de_Arquitectura_Hito_4]]

### Requisitos de evaluación del hito
- Identificar 3 concerns importantes del cliente que impacten atributos de calidad y decisiones de arquitectura.
- Explicar los concerns y su impacto en decisiones técnicas.
- Analizar cómo el diseño actual aborda esos requisitos y, si no los cubre, proponer cambios concretos.
- Identificar trade-offs necesarios en la solución y riesgos asociados.

### Evidencia recomendada
Los escenarios usados para validar desempeño permiten definir pruebas de carga, estrés y tolerancia a fallos. Para Hito 4, se deben usar resultados empíricos del Hito 3 para evidenciar si la arquitectura soporta picos de carga y caídas parciales, o si requiere ajustes.

## Iteración de HUs
Para cada HU se debe decidir si corresponde mantenerla, modificarla o reformularla.

### Criterios para modificar o reformular
- Redacción y alcance funcional.
- Criterios de aceptación.
- Tareas asociadas.
- Documentación y código.
- Pruebas.
- Decisiones de diseño/arquitectura.

### Trazabilidad requerida
Las HU modificadas o reformuladas deben registrarse como nuevas versiones, manteniendo trazabilidad respecto de la versión anterior e indicando cambios y justificación (rationale) basada en evidencia: resultados de pruebas, defectos, problemas de calidad u hallazgos arquitectónicos.

## 1. Servicio en el que se basa el proyecto

El proyecto se basa en un **sistema web de simulación y gestión de créditos** orientado a clientes que desean evaluar, solicitar y administrar productos financieros de forma digital.

### Funcionalidades principales
- Simulación de préstamos.
- Almacenamiento del historial de simulaciones.
- Ingreso y gestión de solicitudes de crédito.
- Generación de recomendaciones personalizadas.
- Registro de pagos y seguimiento del estado de solicitudes.

Este enfoque busca equilibrar **rapidez de atención**, **seguridad de datos sensibles** y **capacidad de evolución del negocio**.

---

## 2. Identificación de 3 concerns arquitectónicos relevantes

## Concern 1: Disponibilidad y escalabilidad

### Descripción
Los usuarios esperan realizar simulaciones y consultas en cualquier momento, incluso durante periodos de alta demanda (por ejemplo, campañas comerciales o fechas de pago).

### Impacto arquitectónico
La arquitectura debe:
- Escalar de forma progresiva (optimización de consultas, caché y escalamiento de infraestructura).
- Evitar puntos únicos de falla.
- Mantener operativas las funcionalidades críticas del negocio.

### Atributos de calidad involucrados
- Disponibilidad
- Escalabilidad
- Rendimiento

### Escenario de atributo de calidad (QAS)
| Elemento | Definición |
|---|---|
| Fuente del estímulo | Usuarios concurrentes |
| Estímulo | Miles de solicitudes de simulación simultáneas |
| Entorno | Peak de uso durante campañas comerciales |
| Artefacto | Módulo de simulación |
| Respuesta esperada | Procesamiento continuo sin caídas |
| Medida de respuesta | 95% de simulaciones en menos de 3 segundos |

---

## Concern 2: Seguridad de la información financiera

### Descripción
La plataforma procesa información personal y financiera sensible, por lo que debe proteger confidencialidad, integridad y trazabilidad de los datos.

### Impacto arquitectónico
Se requiere incorporar mecanismos de:
- Autenticación robusta.
- Autorización por roles/permisos.
- Cifrado de datos en tránsito y en reposo.
- Registro de auditoría para acciones críticas.

### Atributos de calidad involucrados
- Seguridad
- Integridad de datos

### Escenario de atributo de calidad (QAS)
| Elemento | Definición |
|---|---|
| Fuente del estímulo | Usuario legítimo o atacante |
| Estímulo | Intento de acceso a información privada |
| Entorno | Operación normal |
| Artefacto | Módulo de usuarios e historial |
| Respuesta esperada | Bloqueo de accesos no autorizados |
| Medida de respuesta | 100% de accesos protegidos por autenticación |

---

## Concern 3: Modificabilidad del sistema

### Descripción
El negocio puede requerir nuevos productos de crédito, cambios en reglas de evaluación o integración con servicios externos (DICOM, firma digital, OCR, entre otros).

### Impacto arquitectónico
La solución debe facilitar:
- Incorporación de nuevas funcionalidades.
- Cambio ágil de reglas de negocio.
- Integración de nuevos servicios externos con bajo impacto.

### Atributos de calidad involucrados
- Modificabilidad
- Desplegabilidad
- Interoperabilidad

### Escenario de atributo de calidad (QAS)
| Elemento | Definición |
|---|---|
| Fuente del estímulo | Área de negocio |
| Estímulo | Incorporar un nuevo tipo de préstamo |
| Entorno | Operación normal |
| Artefacto | Módulo de simulación |
| Respuesta esperada | Implementar sin afectar módulos existentes |
| Medida de respuesta | Entrega en menos de 1 sprint modificando menos del 20% del código existente |

---

## 3. Estilo arquitectónico propuesto

## Arquitectura principal: MVC

La arquitectura actual del sistema se basa en el patrón MVC (Modelo-Vista-Controlador), separando responsabilidades en:
- Modelo: entidades, reglas de negocio y acceso a datos.
- Vista: interfaces para simulación, solicitudes, pagos y seguimiento.
- Controlador: coordinación del flujo entre interfaz, lógica y persistencia.

### Justificación
El enfoque MVC permite:
- Separar responsabilidades y reducir acoplamiento entre interfaz y negocio.
- Facilitar mantenibilidad y pruebas por capas.
- Acelerar cambios funcionales en vistas y controladores sin rehacer todo el sistema.

Es especialmente adecuado para esta etapa del proyecto, donde se busca entregar funcionalidad de forma clara, mantener trazabilidad y controlar complejidad operativa.

## Complemento arquitectónico: Event-Driven

Se recomienda un enfoque orientado a eventos para procesos asíncronos como:
- Notificaciones al cliente.
- Preaprobaciones.
- Evaluación de riesgo.
- Firma digital.
- Desembolso.

### Justificación
Este patrón permite desacoplar procesos asíncronos e incrementar resiliencia frente a fallos externos.

### Flujo de ejemplo
1. Se crea una solicitud de crédito.
2. El sistema publica el evento `SolicitudCreada`.
3. Un componente de evaluación consume el evento y calcula riesgo.
4. El componente de notificaciones informa estado al cliente.

Si un consumidor falla temporalmente, el resto del sistema continúa operando y puede reintentar el procesamiento posteriormente.

---

## 4. [[Trade-offs Identificados]]

## Trade-off 1: Seguridad vs usabilidad

### Decisión
Aplicar autenticación obligatoria en:
- Historial
- Solicitudes
- Pagos

### Beneficio
- Mayor protección de datos sensibles y menor riesgo de acceso indebido.

### Riesgo / costo
- Mayor fricción para el usuario por pasos adicionales de acceso.

---

## Trade-off 2: MVC monolítico vs escalabilidad fina

### Beneficio
- Menor complejidad de desarrollo y despliegue, con estructura clara por capas.

### Riesgo / costo
- Menor granularidad para escalar módulos por separado.
- Riesgo de crecimiento del código en una sola aplicación si no se controla la modularidad.
- Mayor impacto potencial en despliegue cuando cambian componentes críticos.

---

## Trade-off 3: Disponibilidad vs costos

### Beneficio
- Mayor continuidad operativa mediante replicación y balanceo de carga.

### Riesgo / costo
- Incremento en costos de infraestructura, observabilidad y operación.

---

## 5. [[Iteración de Historias de Usuario para Hito 4]]

La historia prioritaria a ajustar es la **HU-12: Captura automática de datos**.

## Versión original
Permitir subir documentos y extraer datos automáticamente.

### Problema detectado
La versión original no especifica:
- Formatos de documentos aceptados.
- Reglas de validación de datos extraídos.
- Manejo de errores de OCR.

Esto impacta directamente la:
- Integridad de datos.
- Usabilidad del flujo de solicitud.

## Nueva versión propuesta (HU-12 v2)

### Historia
**Como** cliente,
**quiero** que el sistema extraiga automáticamente mis datos desde documentos PDF,
**para** evitar el ingreso manual de información.

### Criterios de aceptación
- Permitir carga de documentos PDF.
- Extraer automáticamente: nombre, RUT, ingresos y empleador.
- Mostrar formulario editable para corrección manual.
- Validar consistencia y completitud de datos.
- Registrar errores de lectura para trazabilidad.
- Bloquear avance si faltan datos críticos.

### Rationale
La HU se refina porque el análisis arquitectónico evidenció riesgos al depender completamente del OCR. La nueva versión introduce un esquema híbrido (extracción automática + validación + corrección manual), reduciendo errores y mejorando la experiencia del usuario sin comprometer la integridad de la información.