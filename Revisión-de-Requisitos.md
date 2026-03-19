## Índice
- 🧩 [Introducción](#-introducción)
- 📊 [Tabla de Revisión de Historias de Usuario](#-tabla-de-revisión-de-historias-de-usuario)
- 📌 [Resumen de Estado](#-resumen-de-estado)

## 🧩 Introducción

En esta sección se revisan las historias de usuario definidas originalmente para el proyecto base, identificando su estado actual de implementación, la evidencia disponible en el sistema y observaciones relevantes para su continuidad.

Esta revisión permite distinguir los requisitos implementados, parcialmente implementados y no implementados, facilitando el diagnóstico del avance real del proyecto.

---

## 📊 Tabla de Revisión de Historias de Usuario

Para facilitar el análisis, cada historia de usuario fue contrastada con el estado actual del sistema, considerando tanto la funcionalidad visible como los componentes implementados y los elementos aún pendientes. De esta forma, la revisión permite no solo medir avance, sino también identificar brechas concretas entre lo planificado originalmente y lo que fue desarrollado.

| ID  | Requisito (HU) | Estado actual | Evidencia | Comentario |
|-----|---------------|--------------|-----------|------------|
| [HU-1](https://github.com/JavieraIMo/GRUPO17-2025-PROYINF/issues/4) | Simulación Básica (Usuario Anónimo) | ✅ Implementado | Simulación disponible sin registro, ingreso de monto y plazo, cálculo automático de cuota, total a pagar, intereses, tasa fija y formato CLP visibles en el sistema | La funcionalidad se encuentra completamente operativa y cumple con los criterios definidos para la simulación básica |
| [HU-2](https://github.com/JavieraIMo/GRUPO17-2025-PROYINF/issues/5) | Simulación Avanzada (Usuario Registrado) | ✅ Implementado | Simulación avanzada disponible para usuarios autenticados, con tipos de préstamo, tasas diferenciadas, tabla de amortización, guardado automático y resultados detallados en CLP | La historia se encuentra implementada y amplía de manera correcta la simulación básica con funcionalidades personalizadas |
| [HU-3](https://github.com/JavieraIMo/GRUPO17-2025-PROYINF/issues/15) | Simulación Avanzada con Validación Crediticia (con DICOM o scoring) | ⚙️ Parcialmente Implementado | Se encuentra implementada la solicitud de consentimiento para consultar información crediticia y el enlace hacia la solicitud formal | Aún faltan la integración con una fuente de scoring, el ajuste de tasa según perfil crediticio y la entrega de un resultado de preaprobación o revisión |
| [HU-4](https://github.com/JavieraIMo/GRUPO17-2025-PROYINF/issues/6) | Historial de Simulaciones | ⚙️ Parcialmente Implementado | Lista de simulaciones hechas anteriormente ordenadas por fecha, paginación, filtros y visualización de detalles específicos disponibles en el sistema | La historia está prácticamente completa; solo queda pendiente la funcionalidad futura de exportar la simulación |
| [HU-5](https://github.com/JavieraIMo/GRUPO17-2025-PROYINF/issues/10) | Solicitud de Préstamo | ⚙️ Parcialmente Implementado | Existe el formulario con datos personales del cliente y del préstamo | Falta implementar la validación de campos obligatorios, la confirmación de envío exitoso y el registro completo de la solicitud en el sistema |
| [HU-6](https://github.com/JavieraIMo/GRUPO17-2025-PROYINF/issues/11) | Preaprobación automática (mejora de conversión) | ⏳ No implementado | No existen funcionalidades implementadas asociadas al cálculo de puntaje, mensaje de preaprobación ni avance a solicitud formal | Esta historia completamente pendiente |
| [HU-7](https://github.com/JavieraIMo/GRUPO17-2025-PROYINF/issues/12) | Notificaciones y Seguimiento de Solicitudes | ⚙️ Parcialmente Implementado | Ya está implementado el mecanismo de notificación vía usuario | Falta implementar de manera completa la gestión de estados de la solicitud y su notificación integral al usuario |
| [HU-8](https://github.com/JavieraIMo/GRUPO17-2025-PROYINF/issues/13) | Recomendaciones Personalizadas | ⏳ No implementado | No se ha implementado y tampoco existe evidencia de recomendaciones automáticas, sugerencias de tasas/plazos ni opción asociada a esta funcionalidad | La historia no ha sido desarrollada y queda pendiente para futuros hitos |
| [HU-9](https://github.com/JavieraIMo/GRUPO17-2025-PROYINF/issues/14) | Campañas de Retención | ⏳ No implementado | No se ha implementado ninguna funcionalidad, por lo que no se observa envío automático de correos ni generación de promociones personalizadas para usuarios inactivos | La historia permanece pendiente en su totalidad, y podría ser considerada como mejora futura orientada a retención |
| [HU-10](https://github.com/JavieraIMo/GRUPO17-2025-PROYINF/issues/16) | Pago de Cuotas | ⏳ No implementado | No ha sido implementada, por lo que no existe evidencia de módulo de pago, procesamiento de tarjeta, comprobante ni historial de pagos | Esta historia corresponde a una funcionalidad muy relevante, pero aún no ha sido abordada en el sistema actual |

---

## 📌 Resumen de Estado

De un total de 10 historias de usuario revisadas, 2 se encuentran completamente implementadas, 4 presentan un grado de implementación parcial y 4 permanecen no implementadas. 

A partir de la revisión realizada, se observa que el sistema cuenta con una base funcional sólida en el ámbito de simulaciones de préstamo, incluyendo funcionalidades básicas y avanzadas ya implementadas. Sin embargo, persisten requerimientos relevantes aún en estado parcial o no implementado, especialmente en lo relacionado con preaprobación automática, notificaciones, recomendaciones personalizadas, reactivación de usuarios y gestión de pagos. En términos generales, el sistema responde parcialmente a los objetivos planteados inicialmente, aunque requiere nuevas iteraciones para consolidar el flujo completo de préstamo digital.

---
