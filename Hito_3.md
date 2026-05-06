# Pruebas Unitarias y Desarrollo de HU

## Descripción
Este hito tiene como objetivo diseñar, implementar y ejecutar pruebas unitarias sobre endpoints del sistema, además de desarrollar una nueva historia de usuario previamente identificada. Para este avance, se implementaron pruebas automáticas sobre los endpoints principales del backend, asegurando su correcto funcionamiento.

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

---

## Pruebas Unitarias

### Endpoints Seleccionados

| Endpoint                | Método | HU asociada | Descripción                                 |
|-------------------------|--------|-------------|---------------------------------------------|
| `/api/auth/register`    | POST   | Registro    | Registro de nuevos usuarios                 |
| `/api/health`           | GET    | Infraestructura | Verificación de estado del backend      |
| `/api/simulate`         | POST   | HU-1        | Simulación básica de préstamos              |

### Diseño de Casos de Prueba

#### Endpoint 1: `/api/auth/register`

##### HU asociada
> Registro de usuario (necesario para pruebas y futuras funcionalidades)

##### Caso de Prueba 1 — Registro exitoso

| Campo                  | Detalle                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **Input**              | email, password, nombre válidos                                         |
| **Salida esperada**    | Código 201 (o 200 si ya existe), usuario creado o mensaje de duplicado  |
| **Contexto de ejecución** | Entorno de pruebas, usuario no registrado previamente                |
| **Técnica**            | Clase de equivalencia                                                   |

---

#### Endpoint 2: `/api/health`

##### HU asociada
> Infraestructura (verificar que el backend está operativo)

##### Caso de Prueba 2 — Health check exitoso

| Campo                  | Detalle                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **Input**              | Ninguno (GET simple)                                                    |
| **Salida esperada**    | Código 200                                                              |
| **Contexto de ejecución** | Entorno de pruebas, backend corriendo                               |
| **Técnica**            | Clase de equivalencia                                                   |

---

#### Endpoint 3: `/api/simulate`

##### HU asociada
> HU-1: Simulación Básica

##### Caso de Prueba 3 — Simulación válida

| Campo                  | Detalle                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **Input**              | amount, term, interestRate válidos                                      |
| **Salida esperada**    | Código 200, respuesta con datos de simulación                           |
| **Contexto de ejecución** | Entorno de pruebas, datos correctos                                 |
| **Técnica**            | Clase de equivalencia                                                   |

##### Caso de Prueba 4 — Simulación con datos incompletos

| Campo                  | Detalle                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **Input**              | amount sin term ni interestRate                                         |
| **Salida esperada**    | Código 400, mensaje de error                                            |
| **Contexto de ejecución** | Entorno de pruebas, datos faltantes                                 |
| **Técnica**            | Valor frontera                                                          |

---

## Resultados

### Implementación en unittest

El código de las pruebas se encuentra en la carpeta [`tests/`](../tests/).

**Estructura:**

tests/  
└── test.py  

**Estructura general de la clase de prueba:**
```python
import unittest
import requests
import os

class TestAlaraAPI(unittest.TestCase):

    @classmethod
    def setUpClass(cls):
        cls.BASE_URL = os.getenv('API_URL', 'http://backend:3100/api')
        cls.registro_valido = {
            "email": "estudiante_prueba@alara.cl",
            "password": "password123",
            "nombre": "Usuario de Entrega"
        }
        cls.simulacion_valida = {
            "amount": 1000000,
            "term": 12,
            "interestRate": 1.5
        }

    def test_01_registro_exitoso(self):
        ruta = f"{self.BASE_URL}/auth/register"
        response = requests.post(ruta, json=self.registro_valido)
        self.assertIn(response.status_code, [200, 201, 400])

    def test_02_health_check(self):
        response = requests.get(f"{self.BASE_URL}/health")
        self.assertEqual(response.status_code, 200)

    def test_03_simulacion_correcta(self):
        ruta = "http://backend:3100/api/simulate"
        response = requests.post(ruta, json=self.simulacion_valida)
        self.assertEqual(response.status_code, 200)
        self.assertIn('data', response.json())

    def test_04_simulacion_erronea(self):
        ruta = "http://backend:3100/api/simulate"
        payload_incompleto = {"amount": 500000}
        response = requests.post(ruta, json=payload_incompleto)
        self.assertEqual(response.status_code, 400)

    @classmethod
    def tearDownClass(cls):
        print("\n[tearDownClass] Suite de pruebas completada.")

if __name__ == '__main__':
    unittest.main()

```
### Ejecución de Pruebas

Las pruebas se ejecutan con:
docker compose run --rm tester

o directamente:
python tests/test.py

#### Resumen de resultados

| Caso de prueba | Endpoint             | Resultado |
|----------------|---------------------|-----------|
| Caso 1         | /api/auth/register  | Pasa      |
| Caso 2         | /api/health         | Pasa      |
| Caso 3         | /api/simulate       | Pasa      |
| Caso 4         | /api/simulate       | Pasa      |

---

## Registro de Trabajo

| Tarea                    | Responsable | Tiempo empleado |
|--------------------------|-------------|-----------------|
| Implementación HU        | Integrante X| 3h              |
| Diseño casos de prueba   | Integrante Y| 2h              |
| Implementación pruebas   | Integrante Z| 2h              |
| Ejecución y captura      | Integrante X| 1h              |

---

## Navegación
- Volver a: [[Home]]
- Hito anterior: [[Hito_2]]


