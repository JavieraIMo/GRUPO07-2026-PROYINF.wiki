# HU-3: Simulación Avanzada con Validación Crediticia

## Descripción

Como usuario registrado, quiero realizar una simulación que considere mi información crediticia real para recibir resultados personalizados y una preaprobación técnica.
---

## Funcionalidades Implementadas

- Simulación avanzada de préstamos
- Cálculo preliminar de **scoring crediticio**
- Registro automático de simulaciones en el historial del usuario
- Preparación del sistema para futura integración con **DICOM**

---

## Frontend

El frontend fue desarrollado en **React**, extendiendo el simulador avanzado del hito anterior.

### Características

- Formulario de simulación con cálculo dinámico
- Opción de activar cálculo de scoring
- Visualización del resultado de la simulación
- Registro automático en el historial del usuario

---

## Backend

El backend fue desarrollado utilizando **Node.js con Express**.

Se implementaron endpoints para:

- Registrar simulaciones
- Calcular scoring preliminar
- Asociar simulaciones al usuario autenticado

---

## Base de Datos

Se utilizó **PostgreSQL** para almacenar las simulaciones.

| Tabla | Descripción |
|------|-------------|
| usuarios | Información del usuario |
| simulaciones | Registro de cada simulación realizada |

---

## Pruebas y Evidencia Visual 

Se realizaron pruebas para verificar:
> 🖼️ Cálculo correcto del scoring
g
> 🖼️ Registro de simulaciones en base de datos
..
> 🖼️ Visualización correcta del historial
vb
---
**⬅️ Volver a:** [[Hito_5]] 