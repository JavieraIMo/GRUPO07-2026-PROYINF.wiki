# 📖 Historias de Usuario

## 👥 Gestión de Usuarios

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

## 💰 Simulación de Préstamos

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

## 🎨 Interfaz y Experiencia de Usuario

- **HU-7: Navegación Principal**  
Como **usuario (registrado o no)**  
Quiero **navegar fácilmente por la plataforma**  
Para **encontrar rápidamente la información que busco**  

**Criterios de Aceptación**  
- [ ] Header con logo y menú de navegación  
- [ ] Enlaces: Simulador, Productos, Nosotros, Contacto  
- [ ] Botón de login prominente  
- [ ] Menú responsive  
- [ ] Footer con información legal y contacto  

---

- **HU-8: Página de Inicio Atractiva**  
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

- **HU-9: Diseño Responsive**  
Como **usuario en cualquier dispositivo**  
Quiero **usar la plataforma desde móvil, tablet o desktop**  
Para **simular préstamos desde cualquier lugar**  

**Criterios de Aceptación**  
- [ ] Diseño adaptable a móviles (320px+)  
- [ ] Navegación optimizada para touch  
- [ ] Formularios usables en móviles  
- [ ] Textos legibles en todas resoluciones  
- [ ] Botones adecuados para touch  

---

## 🚀 Futuro: Aplicación Formal de Préstamos

- **HU-10: Solicitud de Préstamo**  
Como **usuario que simuló un préstamo**  
Quiero **aplicar formalmente al préstamo**  
Para **obtener el dinero en mi cuenta**  

**Criterios de Aceptación**  
- [ ] Formulario con datos personales + préstamo  
- [ ] Validación de campos obligatorios  
- [ ] Confirmación de envío exitoso  
- [ ] Registro de la solicitud en el sistema  

---

# 📊 Priorización de Historias

### 🔥 MVP (Mínimo Producto Viable)  
- HU-1, HU-2, HU-3 → Gestión de Usuarios  
- HU-4, HU-5 → Simulaciones básica y avanzada  
- HU-7, HU-8, HU-9 → Interfaz responsive  

