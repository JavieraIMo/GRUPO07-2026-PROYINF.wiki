# Avances Finales del Semestre
## 📑 Índice
- [Resumen del Hito 5](#-resumen-del-hito-5)
- [Avances por Historia de Usuario](#-avances-por-historia-de-usuario)
  - [HU-3: Simulación Avanzada con Validación Crediticia](#hu-3-simulación-avanzada-con-validación-crediticia)
  - [HU-5: Solicitud Formal de Préstamo](#hu-5-solicitud-formal-de-préstamo)
  - [HU-7: Notificaciones y Seguimiento](#hu-7-notificaciones-y-seguimiento)
- [Video Demostrativo](#-video-demostrativo)
- [Conclusiones](#-conclusiones)
---
## 📌 Resumen del Hito 5
En este **Hito 5**, correspondiente al último avance del semestre, se logró iniciar la implementación de las Historias de Usuario **HU-3**, **HU-5** y **HU-7**.
Aunque las funcionalidades completas quedan para el siguiente periodo, en este hito se desarrollaron **elementos clave** que habilitan el flujo crediticio completo.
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
- Desde cualquier simulación se puede ingresar al **formulario de solicitud formal**
- El formulario inicia con **datos básicos del usuario ya cargados**
- Conexión inicial con el backend para **asociar la solicitud a la simulación**
- Preparado para incorporar **validación por Clave Única** y completar los datos automáticamente
---
### HU-7: Notificaciones y Seguimiento
> **Como usuario que aplicó**, quiero recibir notificaciones del estado de mi solicitud.
#### ✅ Avances logrados
- Se implementó la **notificación de bienvenida** para nuevos usuarios
- **Sistema de estados de solicitud** creado:
  - Recibida
  - En evaluación
  - Aprobada
  - Rechazada
- Base del sistema de notificaciones preparada para **email o panel del usuario**
---
## 🎥 Video Demostrativo
A continuación se presenta el video que demuestra el funcionamiento de las historias de usuario implementadas en este hito:

**[Enlace al video]**

El video incluye:
- Demostración del flujo completo de simulación avanzada (HU-3)
- Cálculo de scoring crediticio en tiempo real
- Proceso de solicitud formal desde una simulación existente (HU-5)
- Sistema de notificaciones y estados de solicitud (HU-7)

---
## 🏁 Conclusiones
En este hito se inició la **implementación técnica real** de las tres HU fundamentales del sistema:
**Simulación avanzada:** ya operativa, con cálculo de scoring y registro en historial.
**Solicitud formal:** ya se puede iniciar desde las simulaciones.
**Notificaciones:** primer paso implementado con la bienvenida y estructura de estados.
Este avance deja al sistema con **bases sólidas** para completar el flujo crediticio digital completo en el próximo semestre.