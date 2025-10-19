# Implementación HU-1: Registro en la plataforma

## Índice
- [Resumen Ejecutivo](#resumen-ejecutivo)
- [Documentación Detallada](#documentación-detallada)
  - [💻 Frontend](#-frontend)
     - 🎥 Evidencia Visual
  - [🔌Backend](#backend)
     - 🧱 Base de Datos
  - [🧪 Pruebas y Validaciones](#-pruebas-y-validaciones)
- [Navegación](#navegación)

---

## Resumen Ejecutivo

Este hito corresponde a la **implementación de la primera Historia de Usuario (HU-1)**, centrada en la funcionalidad de **registro de usuarios en la plataforma**.

El objetivo principal fue desarrollar las primeras pantallas del **frontend** (React), la **base de datos** en **PostgreSQL**, y la **conexión entre servicios** mediante **Docker Compose**.  
Se validó la persistencia de los datos, la autenticación de usuarios y la comunicación entre el backend y la base de datos.

**Entregables principales:**
- Funcionalidad completa de Registro e Inicio de Sesión  
- Script SQL con la creación de tablas (`sistema_prestamos.sql`)  
- Conexión Docker-PostgreSQL configurada en `docker-compose.yml`  
- Páginas React para login y registro  
- Pruebas de integración entre frontend, backend y base de datos  

---

## Documentación Detallada

### 💻 [[Frontend]]
El frontend fue desarrollado con React, creando una interfaz moderna y funcional.
Se implementaron componentes reutilizables para cada vista y se integró la comunicación con el backend.  
Principales características:

* Página principal con navegación hacia las secciones del sistema.

* Formularios para el registro de usuarios

### 🔌[[Backend]]

El script SQL se encuentra en `backend/db/servicio_prestamos.sql` y define la estructura inicial del sistema.  
Este archivo define las tablas y relaciones del sistema, permitiendo una estructura relacional consistente.  
Además, se elaboró un Modelo Entidad-Relación (E-R) que representa las conexiones entre las tablas principales.

### 🧪 [[Pruebas y Validaciones]]
Se realizaron diversas pruebas funcionales e integradas para garantizar el correcto funcionamiento de la historia de usuario 1:  
* ✅ Pruebas funcionales:
   *  Se validó el formulario de registro verificando campos requeridos, formato de correo y longitud mínima de contraseña.
   * Se comprobó que los datos ingresados se guardan correctamente en la base de datos PostgreSQL.
   * Se verificó el correcto manejo de errores en caso de usuario duplicado o datos inválidos.
* 🔗 Pruebas de integración:
   * Se confirmó la conexión entre el backend y la base de datos a través de Docker Compose.
   * Se probó el flujo completo: registro desde el frontend → envío al backend → persistencia en PostgreSQL → redirección a la galería.
* 🔒 Validaciones adicionales:
   * Test manual de usabilidad en navegador (interfaz fluida, redirección correcta).
## Navegación 

**⬅️ Volver a:** [[Home]]  
**⬅️ Volver a:** [[Hito_2]]  
**➡️ Siguiente hito:** [[Hito 4]] *(próximo entregable)*

---