# Hito 2

## Resumen de Artefactos Modificados

> Esta sección debe completarse indicando explícitamente qué artefactos fueron modificados como consecuencia de los nuevos requisitos del cliente, junto con una justificación breve del cambio.

| Artefacto | Tipo de cambio | Justificación |
|---|---|---|
| Tablero de alcance | Actualización | ... |
| Diagrama de contexto | Actualización | ... |
| Modelo de dominio | Actualización | ... |
| Historias de usuario | Nuevas / Modificadas | ... |

---

## 1. Tablero de Alcance del Sistema de Información

Para ver el tablero completo haga click en el siguiente enlace. 

[Tablero Digital](https://tablero-digital.dcc.uchile.cl/board/155) (Es necesario crear una cuenta para ver el tablero)

### 1.1 Objetivo del Proyecto (actualizado)

* Transformación Digital de un Sistema Financiero
* Automatización en captura de los datos
* Prestamos personalizados

### 1.2 Actores Relevantes (actualizados)

| Actor | Descripción | ID posit|
|---|---|---|
|Cliente| Persona natural que solicita el préstamo| P-04 |
|Administrador| Usuario interno que define reglas de negocio y gestiona el sistema. | P-05 |
|Trabajador de Scoring| Es el encargado de la salud financiera de la institución y de la prevención de fraudes. | P-06 |
|Encargado de Campañas| Encargado de realizar el sistema de campañas de prestamos |P-07|

### 1.3 Alcance Actual del Producto (As-Is)


## 1.3 Alcance Actual del Producto (As-Is)

| Post-it / Funcionalidad | Estado        | Historia de Usuario |
|------------------------|--------------|--------------------|
| P-04 Cliente | En desarrollo | HU-5 |
| P-05 Trabajador de Scoring | En desarrollo | HU-13 |
| P-55 Formulario de Consentimiento Cliente | En desarrollo | HU-3 |
| P-10 Configuración del Sistema de Scoring | En desarrollo | - |
| P-09 Formulario de Datos Personales | En desarrollo | HU-12 |
| P-30 Gestión de Clientes y Prospectos | Completado | - |
| P-54 Historial de Simulaciones | Completado | HU-4 |
| P-21 Resultados de Simulación Proactiva | En desarrollo | HU-6, HU-15 |
| P-37 Lógica de Simulación y Filtro | Completado | HU-13 |
| P-36 Gestión de Cobranza Automática | En desarrollo | HU-10 |

---

## 1.4 Alcance Nuevo del Producto (To-Be)

| Post-it / Funcionalidad nueva | Estado     | Historia de Usuario |
|-----------------------------|-----------|--------------------|
| P-06 Administrador | Por Hacer | - |
| P-56 Actualizar Perfil del cliente | Por Hacer | - |
| P-08 Formulario ingresos/gastos | Por Hacer | HU-11 |
| P-31 Flujo de venta y evaluación | Por Hacer | HU-16, HU-14, HU-7 |
| P-17 Reporte de simulación y Oferta | Por Hacer | HU-2-A, HU-11 |
| P-47 Canales de acceso | Por Hacer | - |
| P-45 Experiencia de usuario (UX) proactiva | Por Hacer | HU-8, HU-9 |

---

## 2. Historias de Usuario (Nuevas)

Las historias de usuario incorporadas en este hito buscan responder a los nuevos requerimientos del proyecto, permitiendo evolucionar el sistema desde una herramienta de simulación hacia una solución más completa y alineada con un proceso real de préstamos digitales.
Cada historia de usuario ha sido definida junto a sus criterios de aceptación y se encuentra documentada en detalle en los issues del repositorio, donde además se puede observar su relación con funcionalidades existentes.

👉[Haz clic aquí para ver las nuevas HU.](Nuevas-Historias-Usuario-hito2)

---

## 3. Estimación de Esfuerzo (Planning Poker)

### Escala de Story Points utilizada

Para calcular los Story Points usamos la escala de Fibonacci 1 – 2 – 3 – 5 – 8

### Resultado de la estimación


| Usuario | Alvaro | Emile | Javiera | Fernanda | Antonia | **Total** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **HU11** | 5 | 3 | 3 | 5 | 3 | **19** |
| **HU12** | 5 | 3 | 8 | 3 | 5 | **24** |
| **HU13** | 5 | 5 | 8 | 8 | 8 | **34** |
| **HU14** | 3 | 5 | 3 | 5 | 5 | **21** |
| **HU15** | 2 | 1 | 3 | 1 | 1 | **8** |
| **HU16** | 3 | 5 | 5 | 3 | 3 | **19** |


### HU de Mayor Prioridad: HU-13

**Justificación de prioridad:** Esta historia de usuario es una de las funcionalidades centrales del sistema, ya que permite evaluar el riesgo del cliente mediante un modelo de scoring. A partir de este análisis, el sistema puede determinar si una solicitud es aprobada, rechazada o queda en revisión, incorporando lógica de decisión propia del negocio. Siendo una funcionalidad clave para el proyecto y del cual nos apoyaremos mucho su funcionamiento para los futuros avances de las HU's a desarrollar. 



### Descomposición en Tareas

Para más detalle presione la historia de usuario al cual desee revisar con más detalle

 Tarea | Tiempo estimado | Tiempo real |
|---|---|---|
| [HU13](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/19) | 2 Semanas | 3 Semanas |  
| [HU12](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/18) | 2 Semanas | 3 Semanas | 
| [HU14](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/20) | 2 Semanas | 3 Semanas | 



---

## 4. Actualización de Artefactos

### 4.1 Diagrama de Contexto (actualizado)

> Insertar imagen o enlace al diagrama de contexto actualizado. Justificar los cambios realizados respecto a la versión anterior.

**Cambios realizados:**
- ...

![Diagrama de Contexto](ruta/imagen)

### 4.2 Modelo de Dominio (actualizado)

> Insertar imagen o enlace al modelo de dominio actualizado. Justificar los cambios realizados respecto a la versión anterior.

**Cambios realizados:**
- ...

![Modelo de Dominio](ruta/imagen)

### 4.3 Proceso Descrito por el Cliente

> Descripción del proceso tal como lo relató el cliente, incluyendo imágenes, diagramas de flujo, animaciones u otro material de apoyo.

![Proceso del cliente](ruta/imagen)

---

## 5. Material Adicional

> Incluir aquí cualquier material complementario que el equipo considere relevante para el contexto del Hito 2 (entrevistas, bocetos, notas de reunión, etc.).


## Navegación

**⬅️ Volver a:** [[Home]]   
**⬅️ Hito anterior:** [[Hito_1]]   
**➡️ Siguiente hito:** [[Hito_3]]