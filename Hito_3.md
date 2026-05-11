# Pruebas Unitarias y Desarrollo de HU

## Descripción
Este hito tiene como objetivo diseñar, implementar y ejecutar pruebas unitarias sobre endpoints del sistema, además de desarrollar una nueva historia de usuario previamente identificada. Para este avance, se implementaron pruebas automáticas sobre distintos endpoints del backend y del servicio OCR, asegurando tanto el funcionamiento correcto como el manejo de errores.

---

## Navegación
- [Distribución de Tareas](#distribución-de-tareas)
- [Desarrollo de Historia de Usuario](#desarrollo-de-historia-de-usuario)
- [Pruebas Unitarias](#pruebas-unitarias)
- [Resultados](#resultados)

---
## Distribución de Tareas

| # | Tarea | Encargados  | Tiempo empleado en la tarea |
|---|-------|-------------|-------------|
| 0 | Reunión para investigar y evaluar progreso de hito | Todos | 3 Horas|
| 1 | Corregir correcciones entregas anterior | Emile, Fernanda, Antonia | 2 Horas |
| 2 | Implementación de las Pruebas Unitarias         | Emile, Fernanda, Antonia, Alvaro | 8 Horas |
| 3 | Creación de las Pruebas Unitarias         | Emile, Fernanda, Antonia | 12 Horas |
| 4 | Desarrollo de la Nueva Historia de Usuario   | Javiera, Alvaro  | 40 Horas |
| 5 | Testeo de la Funcionalidad de la Historia de Usuario     | Emile, Fernanda, Antonia| 8 Horas|
| 6 | Documentar la Wiki     | Fernanda, Antonia| 8 Horas |

## Desarrollo de Historia de Usuario

### HU Seleccionada

HU-12: Captura automática de datos
Descripción: Como cliente, quiero que el sistema complete mis datos automáticamente desde documentos para evitar ingresar información manualmente.

### Justificación
En la fase de estimación previa, la HU-12 fue identificada como la segunda de mayor prioridad, con un valor de 24 Story Points. Su importancia reside en la necesidad de implementar un microservicio de OCR que actúe como una función clave para la automatización del sistema, permitiendo la extracción precisa de datos desde archivos PDF e imágenes.

### Implementación Técnica
Para cumplir con este hito, se integró un nuevo contenedor Docker basado en Python, configurado con las siguientes librerías especializadas:

* Pytesseract: Utilizada para el procesamiento de imágenes (ej. Cédula de Identidad).
* Pdfplumber: Empleada para el análisis y extracción de texto en documentos PDF.

### Estado del Desarrollo
Funcionalidad Actual: Se ha implementado en la interfaz el botón "Carga automática de datos". Actualmente, el sistema es capaz de procesar la parte frontal del carnet de identidad, autocompletando los campos del cuestionario adyacente. El backend emite logs en tiempo real dentro del contenedor Docker para verificar el éxito del procesamiento y la captura de campos específicos.

En Progreso: La captura de archivos PDF se encuentra en fase de desarrollo. Estamos a la espera de documentos tipo por parte del cliente para estandarizar la extracción; de lo contrario, se procederá a una fase de investigación para generar un modelo genérico de captura.

### Descomposición en Tareas

| # | Tarea | Encargados  |
|---|-------|-------------|
| 1 | Investigar implementacion OCR | Javiera, Alvaro |
| 2 | Crear Microservicio OCR          | Javiera , Alvaro |
| 3 | Conexion backend y frontend      | Javiera, Alvaro  |
| 3 | Pruebas y Simulaciones           | Emile, Fernanda, Antonia|

---

## Pruebas Unitarias

### Endpoints Seleccionados

| Endpoint                | Método | HU asociada | Descripción |
|-------------------------|--------|-------------|-------------|
| `/api/auth/register`    | POST   | Registro de usuario | Registro de nuevos usuarios |
| `/api/health`           | GET    | Infraestructura | Verificación de estado del backend |
| `/api/simulate`         | POST   | HU-1 | Simulación básica de préstamos |
| `/process`              | POST   | Captura automática de datos | Procesamiento OCR de documentos |

---

## Diseño de Casos de Prueba

### Endpoint 1: `/api/auth/register`

#### Caso de Prueba 1 — Registro exitoso

| Campo | Detalle |
|---|---|
| **Input** | email, password y nombre válidos |
| **Salida esperada** | Código 200, 201 o 400 si el usuario ya existe |
| **Contexto de ejecución** | Backend operativo y conexión válida |
| **Técnica** | Clase de equivalencia |

---

### Endpoint 2: `/api/health`

#### Caso de Prueba 2 — Health check exitoso

| Campo | Detalle |
|---|---|
| **Input** | Ninguno |
| **Salida esperada** | Código 200 |
| **Contexto de ejecución** | Backend operativo |
| **Técnica** | Clase de equivalencia |

---

### Endpoint 3: `/api/simulate`

#### Caso de Prueba 3 — Simulación válida

| Campo | Detalle |
|---|---|
| **Input** | amount, term e interestRate válidos |
| **Salida esperada** | Código 200 y respuesta con datos |
| **Contexto de ejecución** | Backend operativo |
| **Técnica** | Clase de equivalencia |

#### Caso de Prueba 4 — Simulación inválida

| Campo | Detalle |
|---|---|
| **Input** | amount sin term ni interestRate |
| **Salida esperada** | Código 400 |
| **Contexto de ejecución** | Datos incompletos |
| **Técnica** | Valor frontera |

---

### Endpoint 4: `/process` (OCR)

#### Caso de Prueba 5 — Archivo inexistente

| Campo | Detalle |
|---|---|
| **Input** | filePath inválido |
| **Salida esperada** | Código 404, `success: false` |
| **Contexto de ejecución** | OCR operativo |
| **Técnica** | Clase inválida |

#### Caso de Prueba 6 — Request sin filePath

| Campo | Detalle |
|---|---|
| **Input** | `{}` |
| **Salida esperada** | Código 404, `success: false` |
| **Contexto de ejecución** | OCR operativo |
| **Técnica** | Valor frontera |

---

## Resultados

### Implementación en unittest

Las pruebas fueron implementadas utilizando Python, `unittest` y `requests`.

**Ubicación:**

```txt
tests/test.py

```
**Imagenes de los resultados**
```txt
tests/Screenshots/

```
![Resultado de Test](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/blob/main/tests/Screenshots/D451D3DC-0704-49AC-960B-A12AFE216784.png)
![Resultado de Test](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/blob/main/tests/Screenshots/1773A66D-9EC5-46CD-9BB3-0722FA336084.png)

