## 🧱 Base de Datos

El backend se desarrolló estando conectado a una base de datos PostgreSQL mediante Docker Compose.
El objetivo de esta parte es garantizar la comunicación entre los servicios y la correcta persistencia de los datos de registro enviados desde el frontend.

A continuación, se presentan evidencias visuales del funcionamiento del backend y de la base de datos PostgreSQL.
Las pruebas se realizaron sobre la tabla cliente, la cual almacena la información de los usuarios registrados en el sistema.

### 🖼️ 1. Estado inicial de la tabla cliente
> Captura de la tabla vacía antes del registro de un usuario.
![image (4)](https://github.com/user-attachments/assets/8bd83fb9-b8da-4186-b80c-9c0abd9532a5)
Vista de la tabla cliente en la base de datos antes del registro de un nuevo usuario.
En este punto, la tabla se encuentra vacía o con registros de prueba iniciales.

### 🖼️ 2. Estado posterior al registro
> Captura de la misma tabla después de registrar un usuario desde el frontend.
![image (5)](https://github.com/user-attachments/assets/6e364b86-6cee-485a-91c0-81aca1588e54)
Estado de la tabla cliente luego de completar el proceso de registro desde el frontend.
Se evidencia la inserción del nuevo usuario, confirmando la correcta comunicación entre el frontend, backend y la base de datos PostgreSQL.

**⬅️ Volver a:** [[Hito_3]]  