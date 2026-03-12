# HU-5: Solicitud Formal de Préstamo

## Descripción

Como usuario que simuló un préstamo, quiero aplicar formalmente al préstamo para obtener el dinero en mi cuenta.
---

## Funcionalidades Implementadas

- Formulario inicial de solicitud de préstamo
- Registro de solicitudes en base de datos
- Asociación de solicitudes con simulaciones previas

---

## Frontend

Se desarrolló un formulario que permite al usuario ingresar la información necesaria para iniciar la solicitud.

### Componentes

- Formulario de solicitud
- Validación básica de campos
- Conexión con backend para registro de solicitudes

---

## Backend

Se implementaron endpoints para:

- Crear solicitudes de préstamo
- Asociar solicitudes al usuario
- Registrar el estado inicial de la solicitud

---

## Base de Datos

Se agregó la tabla:

| Tabla | Descripción |
|------|-------------|
| solicitudes_prestamo | Almacena solicitudes realizadas por usuarios |

Cada solicitud se registra con el estado inicial **Recibida**.