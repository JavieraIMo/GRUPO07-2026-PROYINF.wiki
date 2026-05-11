# Pruebas Unitarias y Desarrollo de HU

## Descripción
Este hito tiene como objetivo diseñar, implementar y ejecutar pruebas unitarias sobre endpoints del sistema, además de desarrollar una nueva historia de usuario previamente identificada. Para este avance, se implementaron pruebas automáticas sobre distintos endpoints del backend y del servicio OCR, asegurando tanto el funcionamiento correcto como el manejo de errores.

---

## Navegación
- [Desarrollo de Historia de Usuario](#desarrollo-de-historia-de-usuario)
- [Pruebas Unitarias](#pruebas-unitarias)
- [Resultados](#resultados)

---

## Desarrollo de Historia de Usuario

### HU Seleccionada
> HU-1: Simulación Básica (Usuario Anónimo)  
> Como visitante no registrado quiero simular un préstamo básico para conocer las condiciones antes de registrarme.

### Justificación
> Esta HU tiene mayor prioridad porque permite a cualquier usuario, incluso sin registro, conocer las condiciones de un préstamo, lo que incentiva el uso de la plataforma y mejora la experiencia de usuario.

### Descomposición en Tareas

| # | Tarea | Descripción |
|---|-------|-------------|
| 1 | Implementar endpoint de simulación | Crear el endpoint `/api/simulate` en el backend. |
| 2 | Validar datos de entrada | Asegurar que los datos enviados sean correctos y completos. |
| 3 | Crear pruebas unitarias | Verificar funcionamiento correcto y manejo de errores del endpoint. |
| 4 | Integrar OCR | Implementar pruebas sobre el servicio de procesamiento OCR. |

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