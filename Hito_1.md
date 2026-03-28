# Estado actual y continuidad del proyecto

## Navegación
- [Descripción del Hito](#-1-descripción-del-hito)
- [Equipo](#-2-actualización-del-equipo)
- [Análisis del Proyecto](#-3-análisis-del-proyecto-base)
- [SEMAT](#-4-evaluación-con-semat)
- [Alphas](#-5-análisis-de-alphas)
- [Requisitos](#-7-revisión-de-requisitos)
  -  Tabla de Revisión de Historias de Usuario
  -  Resumen de Estado
- [Conclusiones](#-8-conclusiones)

---

## 1. Descripción del Hito
El objetivo de este, es realizar una retrospectiva del proyecto base del semestre anterior (2025-2), evaluando su estado actual y definiendo una base para el desarrollo del presente semestre.


****Entregables principales****
- Actualización de integrantes.
- Identificación del proyecto base.
- Evaluación del estado de proyecto.

> Se toma como proyecto base el que fue realizado por el grupo 17 en INF-236 del semestre 2025-2 puesto que todos los miembros del grupo del semestre ya mencionado son participes del presente grupo
---

## 2. 👥 Equipo
Para este semestre (2026-1) el grupo se encuentra conformado por:

| Nombre | Rol | Ingreso|
|------|-------------|--------------|
| Álvaro Aceituno| 202273520-1 |2026-1|
| Emile Allué | 202273564-3 |2026-1|
| Javiera Ibaca  | 202273624-0|2025-2|
| Fernanda López| 202373638-4 |2025-2|
| Antonia Salinas | 202330512-K |2025-2|
---

## 3. Análisis del Proyecto Base
Grupo Alara es una aplicación web de simulación de préstamos crediticios desarrollada por el Grupo 7 durante el semestre 2025-2. El sistema permite a usuarios calcular préstamos, simular escenarios financieros y gestionar solicitudes a través de una interfaz profesional de estilo bancario.

Al cierre del semestre 2025-2, el proyecto cuenta con 4 hitos completados y las siguientes funcionalidades implementadas:

- Sistema de autenticación completo (registro, login, validación RUT chileno)
- Simulador básico de préstamos con cálculo de cuotas e intereses
- Base de datos PostgreSQL configurada con modelos definidos
- Frontend responsive organizado por roles de usuario
- Contenedorización completa con Docker Compose

Las funcionalidades aún pendientes incluyen el simulador avanzado, el sistema de evaluación crediticia, el dashboard administrativo y la integración con medios de pago.

Para ver más, haga click [aquí](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF?tab=readme-ov-file#proyecto-base)

---

## 4. Evaluación con SEMAT

### 4.1 Método utilizado

Para evaluar el estado de nuestro proyecto, utilizamos el marco de trabajo SEMAT. Este método nos permite analizar el estado actual a través de sus Alphas (dimensiones clave), comparando nuestros avances reales con los puntos de control o checklists que propone la metodología. De esta forma, podemos identificar lo que hemos logrado, además de evaluar lo qué nos falta para avanzar.

### 4.2 Resultados
Tras realizar el diagnóstico SEMAT se logró determinar que el proyecto se encuentra en una etapa de consolidación técnica. Contamos con una base sólida en cuanto a la definición de la solución (Oportunidad) y la organización del equipo (Team/Way of Working).

Actualmente, el foco está puesto en cerrar la brecha entre tener componentes que funcionan por separado para lograr un sistema integrado y validado. El mayor desafío en estos momentos, es fortalecer la relación con los Stakeholders para recibir feedback y evolucionar el Software System de un estado demostrable a uno completamente usable.

---

## 5. [[Análisis de Alphas]]

| Alpha | Estado actual | Justificación |
|------|------|------|
| **Oportunidad** | Viable | La solución del sistema ya fue definida y los riesgos del proyecto son manejables. El simulador de préstamos y el sistema de evaluación de riesgo demuestran que el proyecto es técnicamente realizable dentro de las limitaciones establecidas. |
| **Stakeholders** | Represented | El stakeholder cumple sus responsabilidades y colabora con el equipo de desarrollo. Sin embargo, aún falta obtener feedback directo del cliente respecto al avance del proyecto. |
| **Requirements** | Coherent | Las funcionalidades principales del sistema están definidas y funcionando individualmente. Aún es necesario validar que todas las funcionalidades operen correctamente en conjunto sin conflictos. |
| **Software System** | Demonstrable | La arquitectura del sistema y las tecnologías utilizadas están definidas. Existen funcionalidades implementadas, aunque todavía faltan integraciones y mejoras para que el sistema sea completamente usable. |
| **Team** | Collaborating | El equipo posee roles definidos, herramientas de trabajo establecidas y mantiene colaboración constante, aunque aún puede mejorar la cohesión del flujo de trabajo. |
| **Work** | Prepared | Se han logrado avances en el desarrollo y se conocen los riesgos del proyecto. Sin embargo, aún falta definir una planificación más clara para los próximos hitos. |
| **Way of Working** | In use | El equipo utiliza herramientas y una metodología de trabajo acordada. No obstante, algunos integrantes aún deben profundizar en el uso de la estructura del proyecto y la relación con SEMAT. |

El análisis completo de cada alpha junto con su evidencia se encuentra en la siguiente sección:

➡ [Ver análisis detallado de Alphas](./Análisis-de-Alphas)

---

## 6. Priorización y Plan de Mejora

### Alphas Prioritarias

A continuación se presentan las tres alphas prioritarias del proyecto, junto con su estado objetivo y las medidas definidas para avanzar hacia él.

#### 6.1 Stakeholders → Estado objetivo: **Involved**

Es fundamental recibir feedback del cliente para evaluar si todo lo que hemos desarrollado hasta ahora es coherente con lo que él espera.  
Necesitamos saber si vamos por buen camino, si debemos priorizar alguna funcionalidad específica o si el cliente quiere implementar algo nuevo en el proyecto.

| Aspecto | Descripción |
|--------|-------------|
| **Objetivo** | Obtener retroalimentación directa del cliente sobre el estado actual del sistema. |
| **Importancia** | Permite validar si el desarrollo está alineado con las expectativas del cliente. |
| **Riesgo actual** | Podríamos estar desarrollando funcionalidades que no son prioritarias o que necesitan cambios. |

##### Medidas
- Coordinar una **reunión con el cliente** para presentar los avances actuales.
- Recoger **feedback sobre funcionalidades existentes**.
- Definir el **rumbo del proyecto para este semestre**.
- Acordar **prioridades de desarrollo** según las necesidades del cliente.

---

#### 6.2 Requirements → Estado objetivo: **Acceptable**

Aunque las funcionalidades del proyecto operan de forma independiente, todavía no logramos una **navegación fluida entre ellas**.  
Esto nos impide observar el impacto real de los requisitos ya implementados.

Además, debemos estar preparados por si el cliente solicita **nuevos requerimientos** después de revisar el sistema.

| Aspecto | Descripción |
|--------|-------------|
| **Objetivo** | Validar que los requisitos implementados cumplen con lo solicitado por el cliente. |
| **Problema actual** | Las funcionalidades no están completamente integradas. |
| **Impacto** | Dificulta evaluar si las historias de usuario realmente cumplen su propósito. |

##### Medidas
- Revisar las **Historias de Usuario (HU)** implementadas.
- Verificar cuáles cumplen sus **criterios de aceptación**.
- Identificar **funcionalidades incompletas o pendientes**.
- Finalizar las implementaciones necesarias para asegurar que el sistema **cumpla exactamente con lo solicitado por el cliente**.

---

#### 6.3 Software System → Estado objetivo: **Usable**

Actualmente el software **no cuenta con las integraciones de APIs necesarias** para manejar funciones clave como:

- Pago de cuotas  
- Consulta de datos  
- Otros servicios críticos del sistema  

Esto limita las **pruebas de funcionamiento real**.

Además, la **navegación de la página necesita mejoras** para que el sistema no solo sea funcional, sino también usable.

| Aspecto | Descripción |
|--------|-------------|
| **Objetivo** | Convertir el sistema en una herramienta funcional y usable. |
| **Problema actual** | Falta integración con APIs y navegación poco fluida. |
| **Impacto** | El sistema funciona más como demostración que como producto real. |

##### Medidas
- Implementar integraciones con **APIs mediante versiones *Mock*** (interfaces simuladas) para probar estabilidad.
- Realizar **pruebas de funcionamiento del sistema completo** antes de integrar servicios reales.
- **Rediseñar el flujo de navegación** de la aplicación.
- Asegurar que los usuarios puedan **moverse entre los módulos sin errores**.

##  7. Revisión de Requisitos

Revisión y análisis de los requisitos definidos originalmente para el proyecto base, con el objetivo de identificar su estado de implementación actual.

El análisis considera cuáles requisitos se encuentran implementados, parcialmente implementados o no implementados, junto con su evidencia y observaciones relevantes para la continuidad del proyecto.

[Haz clic aquí  para ver más.](Revisión-y-Análisis-de-Requisitos-Hito-1)

---

##  8. Conclusiones

El análisis realizado muestra que, en términos generales, el proyecto presenta un nivel de avance inicial sólido, especialmente en las funcionalidades asociadas a la simulación de préstamos, tanto para usuarios no registrados como para usuarios logueados. Sin embargo, también se evidencia que todavía existen funcionalidades importantes en estado parcial o no implementado, especialmente en aspectos relacionados con la evaluación crediticia, la preaprobación automática, la formalización de solicitudes, las recomendaciones personalizadas y la gestión de pagos.

Entre los principales riesgos identificados se encuentra la posibilidad de que el proyecto concentre su valor en la etapa de simulación sin lograr completar el flujo de un préstamo digital.
A esto se le suma la existencia de futuras integraciones con mayor nivel complejidad, como la consulta a información crediticia y las funcionalidades transaccionales asociadas a la gestión de pagos, las cuales podrían aumentar la dificultad técnica del sistema.
También se reconoce que existe el riesgo de que algunos requisitos relevantes queden demasiado tiempo en estado parcial, afectando la continuidad del proceso para el usuario y limitando la creación de una experiencia más completa.

Frente a estos riesgos, resulta importante priorizar los requisitos que permitan fortalecer el flujo del sistema, comenzando por la formalización de solicitudes, la validación de datos y la incorporación de mecanismos relacionados con la preaprobación. Junto con ello, será importante mantener actualizada la evaluación de los requisitos y enfocar el desarrollo en funcionalidades que acerquen el sistema a una experiencia realmente utilizable.

En este contexto, se puede considerar que el hito 1 no solo permitió revisar en qué estado se encuentra actualmente el proyecto, sino también reconocer con mayor claridad cuáles son sus principales fortalezas, debilidades y desafíos pendientes. Esto nos permite tener una base más clara para definir prioridades, organizar mejor el trabajo y orientar de forma más consciente la evolución del sistema durante el semestre.

## Navegación

**⬅️ Volver a:** [[Home]]  
**➡️ Siguiente hito:** [[Hito_2]]
 
---