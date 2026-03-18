# Implementación HU-2 y HU-4: Simulación Avanzada e Historial de Simulaciones

## Índice
- [Resumen Ejecutivo](#resumen-ejecutivo)
- [Documentación Detallada](#documentación-detallada)
  - [💻 Frontend hito 4](#-frontend-hito-4)
     - 🎥 Evidencia Visual
  - [🔌 Backend](#-backend)
     - 🧱 Base de Datos
  - [🧪 Pruebas y Validaciones Hito 4](#-pruebas-y-validaciones-hito-4)
- [Servicios](#-servicios)
     - [💻 API de Tasas de Interés](#-api-de-tasas-de-interés)
- [Navegación](#navegación)

---

## Resumen Ejecutivo

Este hito corresponde a la implementación de las Historias de Usuario HU-2 y HU-4, centradas en el módulo de **Simulación Avanzada** y **Gestión del Historial de Simulaciones** dentro del sistema de préstamos digitales.

El objetivo principal fue ampliar la funcionalidad básica del simulador (HU-1), permitiendo que ahora, usuarios logueados puedan:
1. Realizar simulaciones avanzadas de distintos tipos de préstamos, con tasas internas diferenciadas.
2. Visualizar un historial completo de sus simulaciones previas, con filtros y detalles individuales.

Estas implementaciones fortalecen la experiencia de usuario y la toma de decisiones financieras, integrando persistencia en base de datos y visualización dinámica en el frontend.

**🧾 Entregables principales**
- Módulo de Simulación Avanzada con cálculo detallado de cuotas y tabla de amortización  
- Historial de simulaciones persistente y filtrable  
- Endpoints REST para simulación y gestión del historial  
- Integración entre servicios (frontend ↔ backend ↔ base de datos) mediante Docker Compose  
- Pruebas funcionales y de integración sobre los nuevos módulos  

---

## Documentación Detallada
### 💻 [[Frontend hito 4]]
#### 🎥 Evidencia Visual

El **frontend** fue desarrollado en **React**, incorporando nuevas vistas y componentes para las simulaciones avanzadas y el historial del usuario.  
Se optimizó la interfaz para usuarios registrados, manteniendo la coherencia con el diseño de la simulación básica (HU-1).

#### ✨ Características principales
- Menú de navegación con acceso a simulación avanzada y al historial personal  
- Formulario avanzado con selección de tipo de préstamo y cálculo detallado  
- Visualización de la tabla de amortización (primeros 12 meses)  
- Página de historial con filtros por monto, tipo de préstamo y fecha  
- Componentes reutilizables y diseño responsive  

Se desarrollaron pantallas principales para:
- **Página de Simulación Avanzada:** formulario con campos adicionales y selector de tipo de préstamo  
- **Tabla de Amortización:** visualización dinámica de las primeras cuotas con intereses y saldo restante  
- **Historial de Simulaciones:** listado ordenado por fecha, con filtros activos y acceso a detalles  

---

### 🔌Backend

El backend fue implementado en **Node.js (Express)** y conectado a **PostgreSQL**.  
Se ampliaron los controladores y rutas para soportar las nuevas operaciones de simulación avanzada y recuperación de historial de simulaciones del usuario autenticado.

---

### 🧱 Base de Datos

El esquema SQL se amplió para incluir nuevas tablas y relaciones con las simulaciones avanzadas:

| Tabla | Descripción |
|:------|:-------------|
| `usuarios` | Almacena la información básica del usuario registrado |
| `tipos_prestamo` | Define los tipos disponibles: personal, automotriz, hipotecario, empresarial |
| `simulaciones` | Guarda cada simulación con su tipo, monto, plazo, tasa aplicada y usuario asociado |
| `cuotas_amortizacion` | Detalla las primeras cuotas generadas en simulaciones avanzadas |

Las claves foráneas permiten relacionar cada simulación con el usuario y el tipo de préstamo correspondiente.  

---

### 🧪 [[Pruebas y Validaciones Hito 4]]

Se realizaron pruebas exhaustivas para garantizar la correcta ejecución de los nuevos módulos de simulación y gestión de historial.

#### ✅ Pruebas funcionales
- Validación de tipos de préstamo y tasas asociadas  
- Generación correcta de la tabla de amortización (primeros 12 meses)  
- Registro automático de simulaciones al ejecutarse una nueva consulta  
- Filtrado y ordenamiento correcto del historial  

#### 🔗 Pruebas de integración
- Validación de la conexión entre frontend, backend y PostgreSQL mediante Docker Compose  
- Pruebas completas de flujo:  
  `inicio de sesión → simulación avanzada → registro en base de datos → visualización en historial`

---
## Servicios
### 💻 [[API de Tasas de Interés]]

Las APIs de tasas de interés permiten acceder de forma automática y actualizada a los valores de interés que las instituciones financieras aplican en distintos tipos de créditos o préstamos.  
A través de estas interfaces, los sistemas pueden consultar las tasas reales directamente desde fuentes oficiales como la Comisión para el Mercado Financiero (CMF), sin necesidad de ingreso manual o cálculos estimados.

En el contexto del proyecto, este tipo de API se utiliza para que las simulaciones de préstamos reflejen condiciones reales del mercado, mejorando así, la precisión de los cálculos y la confianza del usuario.  
De esta forma, cada vez que un cliente simula un préstamo, el sistema consulta la API, obtiene la tasa vigente y calcula automáticamente la cuota mensual y el total a pagar.

---
## Navegación 

**⬅️ Volver a:** [[Hito_3]]  
**🏠 Ir a:** [[Home]]  
**➡️ Siguiente hito:** [[Hito_5]] *(Próximo entregable)*

---
