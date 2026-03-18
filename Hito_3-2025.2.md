# Implementación HU-1: Simulación Básica (Usuario Anónimo)

## Índice
- [Resumen Ejecutivo](#resumen-ejecutivo)
- [Documentación Detallada](#documentación-detallada)
  - [💻 Frontend](#-frontend)
     - 🎥 Evidencia Visual
  - [🔌 Backend](#-backend)
     - 🧱 Base de Datos
  - [🧪 Pruebas y Validaciones](#-pruebas-y-validaciones)
- [Navegación](#navegación)

---


## Resumen Ejecutivo

Este hito corresponde a la **implementación de la primera Historia de Usuario (HU-1)**, centrada en la funcionalidad de **Simulación Básica de Préstamos**.

El objetivo principal fue permitir que **usuarios anónimos (no registrados)** puedan realizar una **simulación de préstamo básica**, ingresando parámetros como **monto solicitado** y **plazo en meses**.  
El sistema calcula la **cuota estimada** utilizando una tasa de interés predefinida y muestra los resultados en pantalla, sin requerir autenticación.

Además, se implementó un flujo general que valida el correcto funcionamiento de la plataforma: frontend, backend y base de datos conectados mediante **Docker Compose**.

**🧾 Entregables principales**
- Funcionalidad completa de simulación sin necesidad de registro  
- Script SQL con la estructura base del sistema (`hu1_schema.sql`)  
- Integración entre servicios (backend ↔ base de datos) con Docker Compose  
- Páginas en React para ingreso de datos y visualización de resultados  
- Pruebas funcionales e integradas entre frontend, backend y base de datos  

---


## Documentación Detallada

### 💻 [[Frontend]]

El **frontend** fue desarrollado con **React**, creando una interfaz simple, moderna y accesible.  
Permite que el usuario ingrese los valores del préstamo (**monto** y **plazo**) y obtenga una estimación inmediata del resultado.

#### ✨ Características principales
- Formulario con validaciones básicas (rango permitido de monto y plazo)  
- Visualización dinámica de la cuota mensual estimada  
- Diseño adaptable (responsive) y navegación fluida  

#### 🎥 Evidencia Visual
Se desarrollaron pantallas principales para:
- **Página de simulación básica:** campos de entrada + botón de cálculo  
- **Componente de resultados:** muestra el monto, plazo y cuota mensual  

---
### 🔌[[Backend]]

El script SQL se encuentra en `backend/sql/hu1_schema.sql` y define la estructura inicial del sistema.  
Este archivo define las tablas y relaciones del sistema, permitiendo una estructura relacional consistente.  
Además, se elaboró un Modelo Entidad-Relación (E-R) que representa las conexiones entre las tablas principales.
### 🧱 Base de Datos

El esquema SQL define la estructura inicial del sistema:

| Tabla | Descripción |
|:------|:-------------|
| `tasas_interes` | Registro de tasas activas por tipo de préstamo |
| `simulaciones` | Almacenamiento opcional de simulaciones anónimas (fecha, monto, plazo, cuota) |

El modelo E-R garantiza la coherencia relacional y permite escalar el sistema en hitos posteriores.

---

### 🧪 [[Pruebas y Validaciones]]
Se realizaron diversas pruebas funcionales e integradas para garantizar el correcto funcionamiento de la historia de usuario 1:  
* ✅ Pruebas funcionales:
- Validación de campos de entrada (montos y plazos dentro del rango permitido)  
- Cálculo correcto de la cuota mensual según tasa definida  
- Manejo de errores ante valores vacíos o inválidos  

#### 🔗 Pruebas de integración
- Conexión correcta entre backend y base de datos mediante Docker Compose  
- Flujo completo validado:  
  `frontend → backend → cálculo → visualización del resultado`  

#### 🔒 Validaciones adicionales
- Test manual de usabilidad en navegador (fluidez de interfaz)  
- Verificación del despliegue de contenedores y conexión estable con PostgreSQL  

---
## Navegación 

**⬅️ Volver a:** [[Home]]  
**⬅️ Volver a:** [[Hito_2]]  
**➡️ Siguiente hito:** [[Hito 4]] *(próximo entregable)*

---