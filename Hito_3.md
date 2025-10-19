# Implementación HU-1: Registro en la plataforma

## Índice
- [Resumen Ejecutivo](#resumen-ejecutivo)
- [Documentación Detallada](#documentación-detallada)
  - [⚙️ Arquitectura General](#️-arquitectura-general)
  - [🧱 Base de Datos](#-base-de-datos)
  - [💻 Frontend](#-frontend)
     - Página Principal del Sitio Web
  - [🔌Backend](#-backend)
     - [📊 Modelo ER](#-modelo-er)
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

### ⚙️ Arquitectura General

El sistema se estructuró en tres capas principales, todas ejecutadas mediante contenedores Docker:

- **Frontend:** React (interfaz de usuario)
- **Backend:** Node.js + Express (API REST)
- **Base de datos:** PostgreSQL
- **Orquestador:** Docker Compose

**Estructura de carpetas:**

