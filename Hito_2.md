# Evolución de proyecto y nuevos requerimientos

## Descripción

Este hito tiene como objetivo actualizar los artefactos del proyecto en base a nuevos requerimientos del cliente, incorporando nuevas historias de usuario y desarrollando una de ellas.

---

## Navegación
- 📊 [Tablero de Alcance](#tablero-de-alcance-del-sistema-de-información)
   - Objetivos actualizados
   - Actores relevantes
   - Alcance del proyecto
- 🧩 [Historias de Usuario](#nuevas-historias-de-usuario)
- 📌 [Estimación y Planificación](#estimación-y-planificación)
   - Escala ultilizada
   - Resultados de la estimación
- 🔄 [Artefactos Actualizados](#actualización-de-artefactos)

---

## [[Tablero de Alcance del Sistema de Información]]

El tablero de alcance fue actualizado para reflejar los nuevos requerimientos del cliente, redefiniendo el objetivo del sistema, los actores involucrados y el alcance funcional del producto.

Se identificó el estado actual del sistema (As-Is), evidenciando funcionalidades ya implementadas y en desarrollo, junto con la definición del nuevo alcance (To-Be), que incorpora mejoras en la experiencia de usuario, automatización de procesos y nuevas funcionalidades orientadas a la evaluación y otorgamiento de préstamos.

[Acceder al tablero](https://tablero-digital.dcc.uchile.cl/board/155)
 >Es necesario crear una cuenta para visualizarlo.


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

## Nuevas Historias de Usuario

Las historias de usuario incorporadas en este hito buscan responder a los nuevos requerimientos del proyecto, permitiendo evolucionar el sistema desde una herramienta de simulación hacia una solución más completa y alineada con un proceso real de préstamos digitales.
Cada historia de usuario ha sido definida junto a sus criterios de aceptación y se encuentra documentada en detalle en los issues del repositorio, donde además se puede observar su relación con funcionalidades existentes.

👉[Haz clic aquí para ver las nuevas HU.](Nuevas-Historias-Usuario-hito2)

---

## Estimación y Planificación

Se realizó la estimación de esfuerzo de las nuevas historias de usuario mediante la técnica de Planning Poker, utilizando la escala de Fibonacci.

A partir de esta evaluación, se identificó la HU-13 como la de mayor prioridad, debido a su impacto en la lógica central del sistema. Esta fue descompuesta en tareas y desarrollada, registrando tanto el tiempo estimado como el real, permitiendo evaluar la planificación del equipo.

👉[Haz click aquí](estimación_hu_planning_poker) para ver más.

### Escala de Story Points utilizada

Para calcular los Story Points usamos la escala de Fibonacci 1 – 2 – 3 – 5 – 8

### Resultado de la estimación


| Usuario | Alvaro | Emile | Javiera | Fernanda | Antonia | **Total** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **HU11** | 5 | 3 | 3 | 5 | 3 | **19** |
| **HU12** | 5 | 3 | 8 | 3 | 5 | **24** |
| **HU13** | 5 | 5 | 8 | 8 | 8 | **34** |
| **HU14** | 3 | 5 | 3 | 5 | 5 | **21** |
| **HU15** | 3 | 5 | 5 | 3 | 3 | **19** |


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

## [Actualización de Artefactos](actualización_de_artefactos_hito2)

Los artefactos del sistema fueron actualizados en función de los nuevos requerimientos del cliente, considerando su impacto en el diseño y funcionamiento del sistema.

Se realizaron modificaciones al diagrama de contexto, modelo de dominio y al proceso descrito por el cliente, incorporando nuevos actores, flujos y reglas de negocio. Estas actualizaciones permiten representar de manera más precisa la evolución del sistema hacia una solución integral de préstamos digitales.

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
> Proceso descrito por el cliente durante la reunión del 24 de marzo de 2026. Esta reunión está disponible [aquí](https://aula.usm.cl/pluginfile.php/8396563/mod_resource/content/1/Presentaci%C3%B3n%20Inicial%20del%20Cliente.mp4).

### Objetivo
Reducir el embudo de venta y la carga operativa del Departamento de Riesgo.

### Etapas

1. Simulación
2. Solicitud

#### 1. Simulación

El simulador debe contar con dos modalidades de trabajo:

* **Modalidad actual** (implementada en el semestre 2025-2): el cliente define un monto y, a partir de este, se le ofrecen opciones de plazo y cuota.

* **Nueva implementación**: se debe ofrecer una recomendación o propuesta personalizada que indique el monto, plazo y cuota más convenientes para el cliente, tomando como base su historial financiero. Para ello, se le solicitarán al cliente un máximo de 5 datos, que deberá ingresar manualmente (sin validación de veracidad por parte del sistema).

Como entidad, se debe cumplir con la siguiente premisa:
> **"El mejor préstamo que te puedo dar es este"**

##### Ejemplo de aplicación

La política interna establece que el cliente no puede destinar más del 25% de su sueldo al pago de créditos.

* **Caso 1:** El cliente A ya destina el 15% de su sueldo a créditos vigentes. Por lo tanto, nuestra entidad solo puede otorgarle un crédito equivalente al 10% adicional de su sueldo.

* **Caso 2:** El cliente B destina el 40% de su sueldo a créditos vigentes. En este caso, se le notifica inmediatamente que no califica para un nuevo crédito.

#### 2. Solicitud

La solicitud debe implementar una **captura digital de antecedentes**, con el objetivo de minimizar el ingreso manual de datos por parte del cliente. Se asume que todos los documentos son PDF.

##### Modalidades de ingreso

* **Ingreso manual de antecedentes y carga de documentos**  
  El cliente sube documentos (cédula, liquidaciones de sueldo, certificados AFP, contrato de trabajo, etc.) y completa los datos requeridos manualmente.

* **Nueva modalidad (captura automática)**  
  El sistema escanea, digitaliza y captura la información contenida en los documentos para completar automáticamente los datos necesarios para la evaluación del préstamo.  
  La captura debe validar la integridad y consistencia de los documentos.  
  En caso de que el sistema no logre capturar todos los datos, el cliente completa manualmente únicamente la información faltante.

![Proceso del cliente](ruta/imagen)

---

## Navegación

**⬅️ Volver a:** [[Home]]   
**⬅️ Hito anterior:** [[Hito_1]]   
**➡️ Siguiente hito:** [[Hito_3]]