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

### 1.1 Objetivo del Proyecto (actualizado)

> Describir el objetivo del proyecto actualizado en base a los nuevos requisitos del cliente.

### 1.2 Actores Relevantes (actualizados)

> Listar y describir los roles/actores relevantes del sistema, actualizados según los nuevos requisitos.

| Actor | Descripción |
|---|---|
| ... | ... |

### 1.3 Alcance Actual del Producto (As-Is)

> Descripción del estado actual del producto según lo desarrollado en Análisis y Diseño. Refleja las funcionalidades ya implementadas completa o parcialmente, plasmadas en el tablero mediante post-its.

| Post-it / Funcionalidad | Estado |
|---|---|
| ... | En desarrollo / En revisión / En lanzamiento |

### 1.4 Alcance Nuevo del Producto (To-Be)

> Nuevos requisitos identificados a partir del cliente. Todos los post-its nuevos se marcan como **"Por hacer"**.

| Post-it / Funcionalidad nueva | Estado |
|---|---|
| ... | Por hacer |

---

## 2. Historias de Usuario (Nuevas)

## 2. Historias de Usuario (Nuevas)

>Las historias de usuario incorporadas en este hito buscan responder a los nuevos requerimientos del proyecto, permitiendo evolucionar el sistema desde una herramienta de simulación hacia una solución más completa y alineada con un proceso real de préstamos digitales.
Cada historia de usuario ha sido definida junto a sus criterios de aceptación y se encuentra documentada en detalle en los issues del repositorio, donde además se puede observar su relación con funcionalidades existentes.

---

### [HU-11](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/17): Recomendación inteligente

**Descripción:**
Como **usuario registrado**, 
quiero **que el sistema me recomiende un un préstamo basado en mis datos financieros** 
para **conocer una oferta personalizada con alta probabilidad de aprobación**.

**Criterios de aceptación:**
- [ ] El sistema permite elegir entre la simulación avanzada y recomendación inteligente
- [ ] Se solicitan datos de ingresos, antigüedad laboral y nivel de deuda
- [ ] Se calcula el monto recomendado 
- [ ] El sistema calcula plazo sugerido y cuota estimada
- [ ] Se muestra la probabilidad de aprobación
- [ ] La recomendación se presenta como "oferta recomendada"
- [ ] El usuario puede elegir continuar o modificar condiciones asociadas a la oferta
---

### [HU-12](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/18): Captura automática de datos

**Descripción:**
Como **cliente**, 
quiero **que el sistema complete mis datos automáticamente desde documentos** 
para **evitar ingresar información manualmente**.

**Criterios de aceptación**

- [ ] El sistema permite subir documentos
- [ ] Se extraen los datos automáticamente desde los documentos
- [ ] Se valida la integridad del documento y la consistencia de los datos
- [ ] Los campos del formulario se completan de forma automática
- [ ] En caso de que falten datos, el usuario los puede completar manualmente
- [ ] Si se presenta alguna inconsistencia, el sistema muestra error y no se le permite al usuario continuar
---

### [HU-13](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/19): Evaluación de riesgo

**Descripción:**
Como **sistema**, 
quiero **evaluar el riesgo del cliente mediante un puntaje score**
para **decidir si la solicitud se aprueba o se rechaza**.

**Criterios de aceptación**

- [x] Se calcula un score entre 1 y 100
- [x] Considerar datos financieros del cliente usando fuentes externas (ej: DICOM)
- [x] Aplicando reglas de evaluación de riesgo, el sistema determina si está aprobado, rechazado o en revisión
- [x] El resultado se muestra al usuario, guardándose automáticamente en el sistema
- [ ] Solo las solicitudes aprobadas pueden continuar a la parte de firma 
---

### [HU-14](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/20): Firma digital

**Descripción:**
Como **cliente aprobado**, 
quiero **firmar los documentos del préstamo de manera digital** 
para **completar el proceso sin ir presencialmente**.

**Criterios de aceptación**

- [ ] Se le muestran los documentos al cliente (contrato y pagaré)
- [ ] El cliente se autentifica (biometría o clave) y realiza el proceso de firma digital
- [ ] Los documentos quedan almacenados y disponibles para descarga
- [ ] Se envían los documentos al cliente (por correo)
---

### [HU-15](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/21): Preaprobación

**Descripción:**
Como **cliente**, 
quiero **recibir una oferta preaprobada**
para **poder acceder a un préstamo rápidamente**.

**Criterios de aceptación**

- [ ] El sistema evalúa clientes usando el modelo de scoring y genera un monto preaprobado
- [ ] Se le notifica de esta oferta al cliente (web o por correo)
- [ ] El cliente puede aceptar la oferta e iniciar el proceso de solicitud

### [HU-16](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/22): Desembolso
**Descripción:**
Como **cliente ya aprobado**, 
quiero **recibir el dinero en mi cuenta bancaria** 
para **disponer del préstamo que se ha solicitado**.

**Criterios de aceptación**

- [ ] El sistema pide la cuenta bancaria al cliente y valida su formato
- [ ] Se hace la transferencia en línea
- [ ] Se muestra un comprobante de depósito exitoso
- [ ] El desembolso se registra en el sistema 

---

## 3. Estimación de Esfuerzo (Planning Poker)

### Escala de Story Points utilizada

**Escala:**Fibonacci 1 – 2 – 3 – 5 – 8

### Resultado de la estimación


| Usuario | Alvaro | Emile | Javiera | Fernanda | Antonia | **Total** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **HU11** | 5 | 3 | 3 | 5 | 3 | **19** |
| **HU12** | 5 | 3 | 8 | 3 | 5 | **24** |
| **HU13** | 5 | 5 | 8 | 8 | 8 | **34** |
| **HU14** | 3 | 5 | 3 | 5 | 5 | **21** |
| **HU15** | 2 | 1 | 3 | 1 | 1 | **8** |
| **HU16** | 3 | 5 | 5 | 3 | 3 | **19** |


### HU de Mayor Prioridad: HU-XX

**Justificación de prioridad:**
> Explicar por qué esta HU fue seleccionada como la de mayor prioridad (valor para el negocio, dependencias, riesgo, etc.).

### Descomposición en Tareas

| # | Tarea | Tiempo estimado | Tiempo real | Responsable |
|---|---|---|---|---|
| 13 | ... | ... | ... | ... |
| 12| ... | ... | ... | ... |
| 14 | ... | ... | ... | ... |

> El registro detallado de cada tarea (descripción y tiempo empleado) se encuentra documentado como comentarios en el Issue correspondiente en el repositorio: [enlace al issue].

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