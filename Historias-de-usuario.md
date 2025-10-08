# 📖 Historias de Usuario

## Gestión de Usuarios

- **HU-1: Registro de Usuario**  
Como **usuario interesado en préstamos**  
Quiero **poder registrarme en la plataforma**  
Para **acceder a simulaciones personalizadas y guardar mi historial**

**Criterios de Aceptación**  
- [ ] Formulario con campos: nombre, apellido, email, contraseña, teléfono, RUT  
- [ ] Validación de email único  
- [ ] Contraseña con al menos 6 caracteres (mayúscula, minúscula, número)  
- [ ] Validación de formato RUT chileno  
- [ ] Encriptación segura de contraseña  
- [ ] Confirmación de registro exitoso  

---

- **HU-2: Inicio de Sesión**  
Como **usuario registrado**  
Quiero **iniciar sesión en la plataforma**  
Para **acceder a mis simulaciones y datos guardados**

**Criterios de Aceptación**  
- [ ] Login con email y contraseña  
- [ ] Validación de credenciales  
- [ ] Modal de login accesible y usable  
- [ ] Redirección automática tras login exitoso  
- [ ] Manejo de errores claros en autenticación  
- [ ] Token JWT para sesión segura  

---

- **HU-3: Gestión de Perfil**  
Como **usuario logueado**  
Quiero **ver y actualizar mi información personal**  
Para **mantener mis datos actualizados y mejorar las ofertas de préstamos**

**Criterios de Aceptación**  
- [ ] Ver información personal actual  
- [ ] Editar: nombre, apellido, teléfono, fecha de nacimiento  
- [ ] Agregar ingresos mensuales (opcional)  
- [ ] Ver historial de simulaciones  
- [ ] Cerrar sesión de forma segura  

---

## Simulación de Préstamos

- **HU-4: Simulación Básica (Usuario Anónimo)**  
Como **visitante no registrado**  
Quiero **simular un préstamo básico**  
Para **conocer las condiciones antes de registrarme**  

**Criterios de Aceptación**  
- [ ] Simulación sin necesidad de registro  
- [ ] Inputs: monto ($100.000 - $50.000.000), plazo (12,24,36,48,60 meses)  
- [ ] Cálculo automático de cuota mensual  
- [ ] Mostrar total a pagar e intereses  
- [ ] Tasa fija del 8% anual  
- [ ] Formato CLP  

---

- **HU-5: Simulación Avanzada (Usuario Registrado)**  
Como **usuario logueado**  
Quiero **realizar simulaciones detalladas**  
Para **obtener información más precisa y guardar mis consultas**  

**Criterios de Aceptación**  
- [ ] Todas las funciones de simulación básica  
- [ ] Tipos de préstamo: personal, auto, hipotecario, empresarial  
- [ ] Tasas diferenciadas por tipo de préstamo  
- [ ] Tabla de amortización (primeros 12 meses)  
- [ ] Guardar simulación automáticamente  
- [ ] Resultados formateados y detallados  

---

- **HU-6: Historial de Simulaciones**  
Como **usuario logueado**  
Quiero **ver mis simulaciones anteriores**  
Para **comparar opciones y tomar mejores decisiones**  

**Criterios de Aceptación**  
- [ ] Lista de simulaciones ordenadas por fecha  
- [ ] Paginación (10 por página)  
- [ ] Filtros por monto, fecha, tipo de préstamo  
- [ ] Ver detalles de simulación específica  
- [ ] (Futuro) Exportar simulación  

---

## Interfaz y Experiencia de Usuario

- **HU-7: Página de Inicio Atractiva**  
Como **visitante nuevo**  
Quiero **entender rápidamente qué ofrece la plataforma**  
Para **decidir si me interesa usar el servicio**  

**Criterios de Aceptación**  
- [ ] Hero section con mensaje claro  
- [ ] Call-to-action para comenzar simulación  
- [ ] Características destacadas del servicio  
- [ ] Diseño estilo bancario profesional  
- [ ] (Futuro) Testimonios o beneficios  

---

## Futuro: Aplicación Formal de Préstamos

- **HU-8: Solicitud de Préstamo**  
Como **usuario que simuló un préstamo**  
Quiero **aplicar formalmente al préstamo**  
Para **obtener el dinero en mi cuenta**  

**Criterios de Aceptación**  
- [ ] Formulario con datos personales + préstamo  
- [ ] Validación de campos obligatorios  
- [ ] Confirmación de envío exitoso  
- [ ] Registro de la solicitud en el sistema  

---

# Priorización de Historias

### 🔥 MVP (Mínimo Producto Viable)  
- HU-1, HU-2, HU-3 → Gestión de Usuarios  
- HU-4, HU-5 → Simulaciones básica y avanzada  
- HU-7 → Interfaz responsive  

---

# Criterios de Éxito del Proyecto

1. **Flujo completo de préstamo funcional**  
   - Un usuario puede simular un préstamo, registrarse, iniciar sesión y enviar una solicitud formal sin errores.  

2. **Gestión de usuarios estable y segura**  
   - Los registros, inicios de sesión y ediciones de perfil funcionan correctamente.  
   - Las contraseñas están encriptadas y los tokens JWT se manejan de forma segura.  

3. **Simulaciones precisas y almacenadas correctamente**  
   - Los cálculos de intereses, cuotas y montos totales se muestran de forma coherente tanto en simulaciones básicas como avanzadas.  
   - Los usuarios logueados pueden acceder a su historial de simulaciones previas.  

4. **Solicitud de préstamo enviada exitosamente (HU-8)**  
   - El formulario de solicitud valida correctamente los campos obligatorios.  
   - Los datos se registran correctamente en la base de datos.  
   - El usuario recibe una confirmación visual y/o correo electrónico tras enviar la solicitud.  

5. **Interfaz clara, profesional y atractiva**  
   - La página de inicio comunica claramente la propuesta de valor del sistema.  
   - La navegación es intuitiva para usuarios nuevos y registrados.  
   - El diseño es responsive y mantiene coherencia visual en todo el flujo.  

6. **Métricas de validación del MVP**  
   - ✅ 100% de las historias del MVP completadas (**HU-1 a HU-5 + HU-7**).  
   - ✅ Al menos una **solicitud de préstamo completada exitosamente (HU-8)**.  
