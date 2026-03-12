# Avances Finales del Semestre
## 📑 Índice
- [Resumen Ejecutivo](#resumen-ejecutivo)
- [Historias de Usuario Implementadas](#historias-de-usuario-implementadas)
  - [HU-3: Simulación Avanzada con Validación Crediticia](#hu-3-simulación-avanzada-con-validación-crediticia)
  - [HU-5: Solicitud Formal de Préstamo](#hu-5-solicitud-formal-de-préstamo)
  - [HU-7: Notificaciones y Seguimiento](#hu-7-notificaciones-y-seguimiento)
- [Video Demostrativo](#-video-demostrativo)
- [Resultados](#-resultados)
- [Reflexión del Equipo](#reflexión-del-equipo)
- [Conclusiones](#-conclusiones)
- [Navegación](#navegación)

---
## 📌 Resumen Ejecutivo
Este **Hito 5** corresponde al último avance del semestre del **Sistema de Préstamos Digitales**, y se ha logrado iniciar la implementación de las Historias de Usuario **HU-3**, **HU-5** y **HU-7**.

Las funcionalidades trabajadas en este hito incluyen:
- **Simulación avanzada con validación crediticia**
- **Inicio del proceso de solicitud formal de préstamo**
- **Sistema inicial de notificaciones y seguimiento de solicitudes**


El objetivo principal fue establecer las bases técnicas necesarias para completar el flujo crediticio el próximo semestre, incluyendo futuras integraciones con servicios externos como **DICOM** y sistemas de autenticación.

---
## Historias de Usuario Implementadas

En este hito se inició el desarrollo de las siguientes **Historias de Usuario**:
### HU-3: Simulación Avanzada con Validación Crediticia
Permite que los usuarios registrados puedan simular préstamos considerando un **scoring crediticio preliminar**, entregando estimaciones más realistas de su capacidad de endeudamiento.

➡️ **Documentación:** [[HU-3_Simulacion_Avanzada]]

---

### HU-5: Solicitud Formal de Préstamo
Permite iniciar el proceso formal de solicitud de un préstamo luego de realizar una simulación.

➡️ **Documentación:** [[HU-5_Solicitud_Prestamo]]

---

### HU-7: Notificaciones y Seguimiento
Introduce un sistema inicial que permite informar al usuario sobre el estado de su solicitud dentro del sistema.

➡️ **Documentación:** [[HU-7_Notificaciones]]

---
## 🎥 Video Demostrativo
A continuación se presenta el video que demuestra el funcionamiento de las historias de usuario implementadas en este hito.

**[[Ver video demostrativo](https://www.youtube.com/watch?v=TPPrNLUADS8)]** 

⚠️El video no incluye audio, ya que el equipo no disponía de micrófono al momento de grabar.

---
## 📊 Resultados

Durante este hito se logró avanzar en la implementación inicial de tres nuevas historias de usuario del sistema.  
El desarrollo permitió extender el simulador de préstamos hacia un flujo más cercano a un **proceso crediticio real**, incorporando simulación con scoring, el inicio del proceso de solicitud formal y un sistema base de notificaciones.

En términos generales, el sistema cuenta actualmente con una **simulación avanzada funcional**, un **formulario inicial de solicitud de préstamo** y una **estructura básica para el seguimiento de solicitudes**.

El detalle completo del estado del sistema y las funcionalidades implementadas se encuentra en: ➡️ [[Resultados_Hito_5]]

---

## 💭 Reflexión del Equipo

El desarrollo de este hito implicó desafíos tanto técnicos como organizacionales para el equipo. A pesar de las limitaciones de tiempo y la complejidad de algunas integraciones, se logró avanzar en la construcción de una **arquitectura sólida y escalable** para el sistema.

Este proceso permitió al equipo fortalecer habilidades de coordinación, planificación y desarrollo de software, además de adquirir experiencia en la preparación de sistemas para futuras integraciones externas.

El análisis completo del proceso, incluyendo desafíos enfrentados y aprendizajes obtenidos, se encuentra en: ➡️ [[Reflexion_Equipo_Hito_5]]

---
## 🏁 Conclusiones

En este hito se inició la **implementación técnica de tres componentes clave del sistema**:

- Simulación avanzada con cálculo preliminar de **scoring crediticio**
- Inicio del proceso de **solicitud formal de préstamo**
- Sistema base de **notificaciones y seguimiento**

Estos avances permiten que el sistema evolucione desde una herramienta de simulación hacia una **plataforma más completa de gestión de préstamos digitales**.

Las bases técnicas desarrolladas permitirán continuar el desarrollo del proyecto en el próximo semestre, integrando validaciones externas y completando el flujo de evaluación crediticia.

---

### Estado de Implementación del Sistema

| Historia de Usuario | Estado | Completitud | Observaciones |
|---------------------|--------|-------------|---------------|
| HU-3: Simulación Avanzada | ✅ Iniciada | 70% | Funcional con scoring básico, pendiente API externa |
| HU-5: Solicitud Formal | ✅ Iniciada | 40% | Formulario inicial, pendiente integración con DICOM |
| HU-7: Notificaciones | ✅ Iniciada | 20% | Bandeja de notificaciones implementada por agregar notificación de bienvenida |

### Funcionalidades Operativas
✅ **Completamente funcional:**
- Registro y autenticación de usuarios
- Simulador básico
- Simulación avanzada con scoring
- Historial de simulaciones

⚙️ **Parcialmente implementado:**
- Formulario de solicitud de préstamo
- Sistema de estados base (Recibida)

🔄 **Pendiente**
- Integración con API DICOM para validación crediticia externa
- Completar formulario de solicitud formal
- Validación por Clave Única
- Sistema completo de notificaciones por email
- Estados adicionales de solicitud (En evaluación, Aprobada, Rechazada)
- Panel de seguimiento detallado para usuarios
- Evaluación automática de solicitudes

### Métricas del Proyecto

#### Desarrollo
- **Componentes principales implementados:** 3 HU iniciadas
- **Flujos de usuario activos:** Simulación completa + Solicitud inicial
- **Integraciones preparadas:** Estructura para DICOM y Clave Única

#### Arquitectura
- **Frontend:** Sistema de simulación y formularios
- **Backend:** Gestión de simulaciones y usuarios
- **Base de datos:** Historial de simulaciones y notificaciones
- **Próximas integraciones:** APIs externas (DICOM, Clave Única)

### Logros Destacados
🎯 **Principales hitos alcanzados:**
1. Sistema de simulación crediticia avanzada completamente operativo (sin API externa)
2. Cálculo de scoring crediticio inicial implementado
3. Base sólida para el flujo crediticio digital
4. Arquitectura escalable preparada para integraciones externas (DICOM)
5. Sistema de notificaciones base establecido

### Desafíos Superados
💪 **Retos técnicos resueltos:**
- Implementación de algoritmo de scoring crediticio en frontend
- Diseño de arquitectura para futuras integraciones con APIs externas
- Gestión de historial de simulaciones por usuario
- Estructura inicial del sistema de notificaciones

### Trabajo Pendiente Identificado
📋 **Tareas priorizadas para el próximo semestre:**
1. Integración completa con API de DICOM
2. Implementación de validación por Clave Única
3. Completar todos los estados del sistema de solicitudes
4. Desarrollar sistema completo de notificaciones por email
5. Crear panel de seguimiento detallado para usuarios
---

## 💭 Reflexión del Equipo

Como equipo, este semestre representó un desafío significativo en términos de coordinación y ejecución técnica. Aunque no logramos completar parte de las funcionalidades planificadas, considero que los avances alcanzados son **sustanciales y de alta calidad**.

### Aspectos Positivos
Lo que más rescato de este proceso es:
- **La cohesión del equipo**: A pesar de los tiempos ajustados, mantuvimos una comunicación constante y efectiva.
- **El enfoque pragmático**: Priorizamos implementar bien las bases del sistema antes que apresurarnos con funcionalidades incompletas.
- **El aprendizaje técnico**: La implementación del scoring crediticio y la arquitectura preparada para APIs externas nos obligó a investigar y crecer profesionalmente.

### Desafíos Enfrentados
Los principales obstáculos fueron:
- **Tiempo limitado**: El semestre fue más corto de lo esperado, lo que nos obligó a replantear alcances.
- **Complejidad de las integraciones**: Subestimamos la dificultad de preparar la arquitectura para APIs externas como DICOM.
- **Coordinación de horarios**: Sincronizar los tiempos de todos los miembros fue un reto constante.

### Aprendizajes Clave
Este proyecto nos enseñó que:
1. **La planificación realista es fundamental**: Es mejor prometer menos y entregar calidad, que sobreprometer.
2. **La arquitectura bien diseñada paga dividendos**: El tiempo invertido en estructurar bien el sistema facilitará el trabajo del próximo semestre.
3. **La comunicación es crítica**: Los mejores resultados llegaron cuando el equipo se sincronizaba adecuadamente.

### Visión para el Próximo Semestre
Estamos **motivados y preparados** para completar el sistema. Las bases están sólidas y tenemos claridad sobre los próximos pasos. Con la experiencia ganada este semestre, confiamos en que podremos integrar DICOM, completar las notificaciones y entregar un producto robusto y funcional.

El trabajo realizado no es perfecto, pero es **honesto, técnicamente sólido y con mucho potencial**. Estoy orgulloso de lo que logramos como equipo.

---
## 🏁 Conclusiones
En este hito se inició la **implementación técnica** de las tres HU fundamentales del sistema:
**Simulación avanzada:** ya operativa, con cálculo de scoring y registro en historial (pendiente aplicación de API externa).  
**Solicitud formal:** ya se puede acceder al formulario inicial.  
**Notificaciones:** primer paso implementado.  
Este avance deja al sistema con **bases sólidas** para completar el flujo crediticio digital completo en el próximo semestre.

---

## Navegación

⬅️ **Volver a:** [[Hito_4]]  
🏠 **Ir a:** [[Home]] 