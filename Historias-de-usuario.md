# 📖 Historias de Usuario 

## Simulación de Préstamos

- **HU1: Simulación Básica (Usuario Anónimo)**  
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

**💼 Valor para el negocio:** Atrae nuevos usuarios sin fricción inicial y genera leads para el registro.

---

- **HU2: Simulación Avanzada (Usuario Registrado)**  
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

**💼 Valor para el negocio:** Permite segmentar usuarios y generar data para ofertas personalizadas.

---

- **HU3: Historial de Simulaciones**  
Como **usuario logueado**  
Quiero **ver mis simulaciones anteriores**  
Para **comparar opciones y tomar mejores decisiones**

**Criterios de Aceptación**  
- [ ] Lista de simulaciones ordenadas por fecha  
- [ ] Filtros por monto, fecha, tipo de préstamo  
- [ ] Ver detalles de simulación específica  

**💼 Valor para el negocio:** Aumenta la retención y fomenta la conversión de simulaciones a solicitudes reales.

---

## Conversión y Seguimiento

- **HU4: Solicitud de Préstamo**  
Como **usuario que simuló un préstamo**  
Quiero **aplicar formalmente al préstamo**  
Para **obtener el dinero en mi cuenta**

**Criterios de Aceptación**  
- [ ] Formulario con datos personales + préstamo  
- [ ] Validación de campos obligatorios  
- [ ] Confirmación de envío exitoso  
- [ ] Registro de la solicitud en el sistema  

**💼 Valor para el negocio:** Genera ingresos directos al convertir simulaciones en solicitudes reales.

---

- **HU5: Preaprobación Automática**  
Como **usuario que simuló un préstamo**  
Quiero **recibir una preaprobación instantánea basada en mis datos**  
Para **saber si califico sin pasar por todo el proceso manual**

**Criterios de Aceptación**  
- [ ] Cálculo de puntaje basado en ingresos y monto solicitado  
- [ ] Mensaje de “preaprobado” o “en revisión”  
- [ ] Opción para avanzar a la solicitud formal (HU4)  

**💼 Valor para el negocio:** Mejora la conversión al ofrecer respuestas inmediatas y reducir la incertidumbre del cliente.

---

- **HU6: Notificaciones y Seguimiento de Solicitudes**  
Como **usuario que aplicó a un préstamo**  
Quiero **recibir notificaciones del estado de mi solicitud**  
Para **saber en qué etapa se encuentra mi préstamo**

**Criterios de Aceptación**  
- [ ] Estados: Recibida, En evaluación, Aprobada, Rechazada  
- [ ] Notificaciones vía email o panel del usuario  

**💼 Valor para el negocio:** Fideliza usuarios y reduce la carga del soporte al mantenerlos informados.

---

- **HU7: Recomendaciones Personalizadas**  
Como **usuario registrado**  
Quiero **recibir sugerencias de préstamos o mejoras basadas en mi historial**  
Para **elegir la opción más conveniente para mí**

**Criterios de Aceptación**  
- [ ] Recomendaciones según historial de simulaciones  
- [ ] Mostrar tasas o plazos sugeridos  
- [ ] Botón “Simular nuevamente”  

**💼 Valor para el negocio:** Aumenta la retención y el ticket promedio al promover nuevas simulaciones.

---

- **HU8: Campañas de Retención**  
Como **usuario inactivo**  
Quiero **recibir recordatorios o promociones personalizadas**  
Para **motivarme a volver y completar una solicitud**

**Criterios de Aceptación**  
- [ ] Envío automático de correos a usuarios inactivos por 30 días  
- [ ] Mensajes con tasas promocionales  

**💼 Valor para el negocio:** Incrementa la tasa de retorno y convierte usuarios dormidos en clientes activos.

---

## 🧭 Priorización de Historias

| Prioridad | Historia | Justificación |
|------------|-----------|----------------|
| Alta | HU1 | Genera interés inicial y atrae leads |
| Alta | HU2 | Segmenta usuarios y guarda información útil |
| Alta | HU4 | Genera ingresos directos |
| Media | HU5 | Mejora la conversión con preaprobaciones rápidas |
| Media | HU6 | Fideliza y reduce carga de soporte |
| Media | HU7 | Retención mediante personalización |
| Baja | HU8 | Mejora retención a largo plazo |

---

## 🎯 Criterios de Éxito del Proyecto

1. **Flujo completo de préstamo funcional**  
   - Un usuario puede simular, registrarse, y solicitar un préstamo exitosamente.

2. **Simulaciones precisas y almacenadas correctamente**  
   - Los cálculos de intereses y cuotas son coherentes; las simulaciones quedan registradas.

3. **Solicitud de préstamo enviada exitosamente (HU4)**  
   - Validación completa y confirmación visual o por correo.

4. **Seguimiento automatizado de solicitudes (HU6)**  
   - Estados actualizados y notificaciones activas.

5. **Recomendaciones personalizadas y retención efectiva**  
   - Usuarios reciben sugerencias o promociones relevantes que aumentan el retorno.

6. **Métricas del MVP cumplidas**  
   - HU1, HU2, HU4 y HU5 operativas en entorno de prueba.
