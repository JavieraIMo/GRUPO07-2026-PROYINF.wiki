# Pruebas Unitarias y Desarrollo de HU

## Descripción
Este hito tiene como objetivo diseñar, implementar y ejecutar pruebas unitarias sobre endpoints del sistema, además de desarrollar una nueva historia de usuario previamente identificada.

---

## Navegación
- [Desarrollo de Historia de Usuario](#desarrollo-de-historia-de-usuario)
- [Pruebas Unitarias](#pruebas-unitarias)
- [Resultados](#resultados)

---

## Desarrollo de Historia de Usuario

### HU Seleccionada
> *Indica cuál HU escogiste de las 4 pendientes del Hito 2*

### Justificación
> *Explica por qué esta HU tiene mayor prioridad (impacto en el usuario, dependencias, valor de negocio, etc.)*

### Descomposición en Tareas

| # | Tarea | Descripción |
|---|-------|-------------|
| 1 | | |
| 2 | | |
| 3 | | |

---

## Pruebas Unitarias

### Endpoints Seleccionados

| Endpoint | Método | HU asociada | Descripción |
|----------|--------|-------------|-------------|
| `/api/...` | GET/POST | HU-X | |
| `/api/...` | GET/POST | HU-Y | |

### Diseño de Casos de Prueba

#### Endpoint 1: `[nombre/ruta]`

##### HU asociada
> *Indica la HU que implementa este endpoint*

##### Caso de Prueba 1 — [nombre descriptivo]

| Campo | Detalle |
|-------|---------|
| **Input** | |
| **Salida esperada** | |
| **Contexto de ejecución** | |
| **Técnica** | Clase de equivalencia / Valor frontera |

##### Caso de Prueba 2 — [nombre descriptivo]

| Campo | Detalle |
|-------|---------|
| **Input** | |
| **Salida esperada** | |
| **Contexto de ejecución** | |
| **Técnica** | Clase de equivalencia / Valor frontera |

---

#### Endpoint 2: `[nombre/ruta]`

##### HU asociada
> *Indica la HU que implementa este endpoint*

##### Caso de Prueba 3 — [nombre descriptivo]

| Campo | Detalle |
|-------|---------|
| **Input** | |
| **Salida esperada** | |
| **Contexto de ejecución** | |
| **Técnica** | Clase de equivalencia / Valor frontera |

##### Caso de Prueba 4 — [nombre descriptivo]

| Campo | Detalle |
|-------|---------|
| **Input** | |
| **Salida esperada** | |
| **Contexto de ejecución** | |
| **Técnica** | Clase de equivalencia / Valor frontera |

---

## Resultados

### Implementación en unittest

El código de las pruebas se encuentra en la carpeta [`tests/`](../tests/).

**Estructura:**

tests/  
├── test_endpoint1.py  
├── test_endpoint2.py  
└── screenshots/  
├── resultado_endpoint1.png  
└── resultado_endpoint2.png  

**Estructura general de cada clase de prueba:**
```python
import unittest
import requests

class TestEndpoint1(unittest.TestCase):

    @classmethod
    def setUpClass(cls):
        # Preparar datos de prueba
        pass

    def test_caso_1(self):
        # Caso de prueba 1
        pass

    def test_caso_2(self):
        # Caso de prueba 2
        pass

    @classmethod
    def tearDownClass(cls):
        # Limpiar datos de prueba
        pass

if __name__ == '__main__':
    unittest.main()
```

### Ejecución de Pruebas

#### Endpoint 1
> *Screenshot aquí*

#### Endpoint 2
> *Screenshot aquí*

#### Resumen de resultados

| Caso de prueba | Endpoint | Resultado |
|----------------|----------|-----------|
| Caso 1 | Endpoint 1 | Pasa / Falla |
| Caso 2 | Endpoint 1 | Pasa / Falla |
| Caso 3 | Endpoint 2 | Pasa / Falla |
| Caso 4 | Endpoint 2 | Pasa / Falla |

---

## Registro de Trabajo

| Tarea | Responsable | Tiempo empleado |
|-------|-------------|-----------------|
| Implementación HU | | |
| Diseño casos de prueba | | |
| Implementación pruebas | | |
| Ejecución y captura | | |

---

## Navegación
- Volver a: [[Home]]
- Hito anterior: [[Hito_2]]
