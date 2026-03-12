# Avances Finales del Semestre
## 📑 Índice
- [Resumen Ejecutivo](#-resumen-ejecutivo-hito5)
- [Historias de Usuario Implementadas](#historias-de-usuario-implementadas)
  - [HU-3: Simulación Avanzada con Validación Crediticia](#hu-3-simulación-avanzada-con-validación-crediticia)
  - [HU-5: Solicitud Formal de Préstamo](#hu-5-solicitud-formal-de-préstamo)
  - [HU-7: Notificaciones y Seguimiento](#hu-7-notificaciones-y-seguimiento)
- [Video Demostrativo](#-video-demostrativo)
- [Resultados](#-resultados)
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

➡️ **Documentación completa:** [[HU-3_Simulacion_Avanzada]]

---

### HU-5: Solicitud Formal de Préstamo
Permite iniciar el proceso formal de solicitud de un préstamo luego de realizar una simulación.

➡️ **Documentación completa:** [[HU-5_Solicitud_Prestamo]]

---

### HU-7: Notificaciones y Seguimiento
Introduce un sistema inicial que permite informar al usuario sobre el estado de su solicitud dentro del sistema.

➡️ **Documentación completa:** [[HU-7_Notificaciones]]

---

## 🚀 Avances por Historia de Usuario
### HU-3: Simulación Avanzada con Validación Crediticia
> **Como usuario registrado**, quiero simular un préstamo considerando mi información crediticia real.
#### ✅ Avances logrados
- Implementada la **simulación avanzada** con opción de usar o no scoring
- Implementado el **cálculo inicial de scoring crediticio** en el frontend
- Cada simulación se guarda en el **historial del usuario**
- Estructura preparada para integrar **DICOM** u otras fuentes reales mediante API externa
---
### HU-5: Solicitud Formal de Préstamo
> **Como usuario que simuló un préstamo**, quiero aplicar formalmente al préstamo.
#### ✅ Avances logrados
- Implementación inicial del formulario para posterior implementación completa junto con API de DICOM.
---
### HU-7: Notificaciones y Seguimiento
> **Como usuario que aplicó**, quiero recibir notificaciones del estado de mi solicitud.
#### ✅ Avances logrados
- **Sistema de estados de solicitud** creado:
  - Recibida
- Base del sistema de notificaciones preparada para **email o panel del usuario**
---
## 🎥 Video Demostrativo
A continuación se presenta el video que demuestra el funcionamiento de las historias de usuario implementadas en este hito:

**[[Enlace al video](https://www.youtube.com/watch?v=TPPrNLUADS8)]**
⚠️El video no posee audio, pues quien se encargó de grabarlo no tiene micrófono⚠️

El video incluye:
- Demostración del flujo de simulación avanzada (HU-3)
- Cálculo de scoring crediticio en tiempo real
- Proceso de inicio de solicitud formal (HU-5)
- Sistema de notificaciones inicial (HU-7)

---
## 📊 Resultados Finales

### Estado de Implementación del Sistema

| Historia de Usuario | Estado | Completitud | Observaciones |
|---------------------|--------|-------------|---------------|
| HU-3: Simulación Avanzada | ✅ Iniciada | 70% | Funcional con scoring básico, pendiente API externa |
| HU-5: Solicitud Formal | ✅ Iniciada | 40% | Formulario inicial, pendiente integración con DICOM |
| HU-7: Notificaciones | ✅ Iniciada | 20% | Bandeja de notificaciones implementada por agregar notificación de bienvenida |

### Funcionalidades Operativas
✅ **Completamente funcional:**
- Registro y autenticación de usuarios
- Simulador de préstamos básico
- Simulador avanzado con scoring
- Historial de simulaciones
- Notificación de bienvenida

⚙️ **Parcialmente implementado:**
- Formulario inicial de solicitud formal
- Sistema de estados base (Recibida)

🔄 **Pendiente para próximo semestre:**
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