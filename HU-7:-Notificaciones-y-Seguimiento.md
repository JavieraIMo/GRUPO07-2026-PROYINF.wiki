# HU-7: Notificaciones y Seguimiento

## Descripción

Como usuario que aplicó a un préstamo, quiero recibir notificaciones del estado de mi solicitud para saber en qué etapa se encuentra mi préstamo.
---

## Funcionalidades Implementadas

- Sistema base de notificaciones
- Registro de notificaciones en base de datos
- Notificación inicial de bienvenida

---

## Estados de Solicitud

Actualmente el sistema implementa el estado inicial:

- Recibida

En futuras versiones se agregarán:

- En evaluación
- Aprobada
- Rechazada

---

## Base de Datos

| Tabla | Descripción |
|------|-------------|
| notificaciones | Almacena notificaciones enviadas al usuario |

---

## Integraciones Futuras

El sistema fue diseñado para permitir:

- Notificaciones por email
- Notificaciones dentro del panel del usuario

## Pruebas y Evidencia Visual 

Se realizaron pruebas para verificar:
> Cálculo correcto del scoring
🖼️
>🖼️
- Registro de simulaciones en base de datos
>🖼️
- Visualización correcta del historial

---
**⬅️ Volver a:** [[Hito_5]] 