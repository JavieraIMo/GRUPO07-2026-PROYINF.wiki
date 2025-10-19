El objetivo de esta sección es demostrar el correcto funcionamiento de la historia de usuario HU-1 (Registro en la plataforma), validando la interacción entre el frontend, el backend y la base de datos PostgreSQL.

Se realizaron pruebas de registro, inicio de sesión y verificación de persistencia de datos, tanto a nivel de interfaz como de base de datos.

### 🖼️ 1. Tabla cliente antes del registro
> Vista inicial de la tabla cliente en PostgreSQL.
![image (4)](https://github.com/user-attachments/assets/e8c71b06-8847-463b-8d0f-c0e08cf78865)  
En este punto no existen registros de usuarios en el sistema.

### 🖼️ 2. Formulario de Registro — Frontend
> Formulario del frontend utilizado para registrar nuevos usuarios.
![image (6)](https://github.com/user-attachments/assets/ed4a0f57-85b0-4edc-b237-12f9d4a2b7d6)  
Se completan los campos de nombre, correo y contraseña. 

### 🖼️ 3. Confirmación de registro exitoso
> El sistema muestra un mensaje de confirmación indicando que el registro fue realizado con éxito.
![image (7)](https://github.com/user-attachments/assets/0217b7b6-548d-463c-aae9-71f6862875bb)  
Esta respuesta proviene del backend tras validar y guardar los datos en la base de datos.

### 🖼️ 4. Verificación en la Base de Datos
> Consulta realizada en pgAdmin para verificar la inserción del nuevo usuario en la tabla cliente.
![image (9)](https://github.com/user-attachments/assets/e13167c3-b9d4-4106-ac97-f30784866c58)  
Se observa que el usuario fue agregado correctamente, confirmando la persistencia de datos.

### 🖼️ 5. Consulta adicional — Conteo de usuarios
> Se ejecutó una consulta SQL para verificar la cantidad total de registros en la tabla cliente.
![image (8)](https://github.com/user-attachments/assets/79cd7aa5-29d9-4c56-a356-4470daa22268)
El resultado muestra un usuario actualmente registrado (count=1).

### 🖼️ 6. Inicio de Sesión
> Prueba de inicio de sesión utilizando las credenciales registradas previamente.
![image (10)](https://github.com/user-attachments/assets/090c14d1-b6cb-4c8f-a17b-406550ca42cb)
El sistema valida los datos contra la base de datos y permite el acceso al usuario autenticado.

### 🖼️ 7. Perfil de Usuario Logeado
> Vista del perfil o dashboard principal luego del inicio de sesión exitoso.
![image (11)](https://github.com/user-attachments/assets/23b780ce-5838-4460-9fe3-b28dccaa476f)
Esta pantalla confirma el flujo completo desde el registro hasta la autenticación del usuario.

### 🧩 Conclusión de las pruebas
Las pruebas confirman que el sistema cumple con los criterios de aceptación definidos en la historia de usuario HU-1.  

En conclusión, la HU-1 se ha validado correctamente cumpliendo los criterios de aceptación definidos.
El formulario incluye todos los campos requeridos (nombre, apellido, email, contraseña, teléfono y RUT) y aplica las validaciones necesarias, como correo único, formato de RUT y seguridad de contraseña.

Se verificó que los datos se almacenan correctamente en la base de datos PostgreSQL, con la contraseña encriptada, y que el sistema muestra un mensaje de registro exitoso.
Además, se confirmó el inicio de sesión y la redirección al perfil del usuario, completando así el flujo funcional esperado.

**⬅️ Volver a:** [[Hito_3]]  