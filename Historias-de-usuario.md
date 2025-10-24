# 📖 Historias de Usuario

Definición funcional del módulo de **Simulación y Gestión de Préstamos**, orientada a la **generación de valor medible** en atracción, conversión y retención de usuarios.  
Cada historia sigue el formato *Como [actor], quiero [acción], para [objetivo]*, con criterios de aceptación verificables y valor comercial explícito.

---

## 💡 Simulación de Préstamos

### **HU1: Simulación Básica (Usuario Anónimo)**
Como **visitante no registrado**  
Quiero **simular un préstamo básico**  
Para **conocer las condiciones antes de registrarme**

**Criterios de Aceptación**
- [ ] Permite simular sin registro previo  
- [ ] Inputs: monto ($100.000 - $50.000.000) y plazo (12, 24, 36, 48, 60 meses)  
- [ ] Cálculo automático de cuota mensual  
- [ ] Muestra total a pagar e intereses  
- [ ] Tasa fija del 8% anual  
- [ ] Resultados en formato CLP  

**💼 Valor para el negocio:** Aumenta la captación de leads mediante una experiencia sin fricción inicial.

---

### **HU2: Simulación Avanzada Interna (sin verificación crediticia)**
Como **usuario logueado**  
Quiero **realizar simulaciones avanzadas usando mis propios datos**  
Para **obtener resultados más precisos sin validaciones externas**

**Criterios de Aceptación**
- [ ] Incluye todas las funciones de la simulación básica (HU1)  
- [ ] Tipos de préstamo: personal, automotriz, hipotecario, empresarial  
- [ ] Tasas diferenciadas por tipo de préstamo (definidas internamente)  
- [ ] Tabla de amortización (primeros 12 meses)  
- [ ] Guardado automático de simulaciones  
- [ ] Resultados con formato detallado en CLP  

**💼 Valor para el negocio:** Facilita la segmentación y genera data útil sin fricción ni dependencias externas.

---

### **HU3: Simulación Avanzada con Validación Crediticia (con DICOM o scoring)**
Como **usuario registrado**  
Quiero **realizar una simulación que considere mi información crediticia real**  
Para **recibir resultados personalizados y una preaprobación técnica**

**Criterios de Aceptación**
- [ ] Solicita consentimiento para consultar información crediticia  
- [ ] Integración con DICOM u otra fuente de scoring  
- [ ] Ajuste de tasa y condiciones según perfil crediticio  
- [ ] Resultado indica “preaprobado” o “sujeto a revisión”  
- [ ] Enlace directo a la solicitud formal (HU5)  

**💼 Valor para el negocio:** Aumenta la tasa de conversión mediante simulaciones realistas y confianza en el proceso.

---

### **HU4: Historial de Simulaciones**
Como **usuario logueado**  
Quiero **visualizar mis simulaciones previas**  
Para **comparar opciones y optimizar mi decisión de crédito**

**Criterios de Aceptación**
- [ ] Listado ordenado por fecha  
- [ ] Filtros por monto, tipo de préstamo y fecha  
- [ ] Acceso a detalles de cada simulación  

**💼 Valor para el negocio:** Potencia la retención y fomenta la conversión desde simulaciones hacia solicitudes reales.

---

## 🚀 Conversión y Seguimiento

### **HU5: Solicitud de Préstamo**
Como **usuario que realizó una simulación**  
Quiero **enviar una solicitud formal de préstamo**  
Para **recibir el dinero en mi cuenta**

**Criterios de Aceptación**
- [ ] Formulario con datos personales y del préstamo  
- [ ] Validación de campos obligatorios  
- [ ] Confirmación visual del envío exitoso  
- [ ] Registro de la solicitud en el sistema  

**💼 Valor para el negocio:** Genera ingresos directos mediante la conversión de leads en clientes activos.

---

### **HU6: Preaprobación Automática**
Como **usuario que simuló un préstamo**  
Quiero **recibir una preaprobación inmediata**  
Para **saber si califico sin completar todo el proceso manual**

**Criterios de Aceptación**
- [ ] Evaluación automática basada en ingresos y monto solicitado  
- [ ] Mensaje de resultado: “preaprobado” o “en revisión”  
- [ ] Enlace directo para completar la solicitud formal (HU5)  

**💼 Valor para el negocio:** Aumenta la tasa de conversión al reducir la incertidumbre y acelerar el proceso.

---

### **HU7: Notificaciones y Seguimiento de Solicitudes**
Como **usuario que aplicó a un préstamo**  
Quiero **recibir notificaciones sobre el estado de mi solicitud**  
Para **mantenerme informado en cada etapa del proceso**

**Criterios de Aceptación**
- [ ] Estados: Recibida, En evaluación, Aprobada, Rechazada  
- [ ] Notificaciones vía correo electrónico y panel del usuario  

**💼 Valor para el negocio:** Fideliza clientes y disminuye la carga de soporte al ofrecer información proactiva.

---

### **HU8: Recomendaciones Personalizadas**
Como **usuario registrado**  
Quiero **recibir sugerencias de préstamos o mejoras según mi historial**  
Para **elegir la opción más conveniente para mí**

**Criterios de Aceptación**
- [ ] Recomendaciones basadas en historial de simulaciones  
- [ ] Muestra tasas o plazos sugeridos  
- [ ] Botón “Simular nuevamente” para acción inmediata  

**💼 Valor para el negocio:** Aumenta la retención y el ticket promedio al incentivar nuevas simulaciones o upgrades.

---

### **HU9: Campañas de Retención**
Como **usuario inactivo**  
Quiero **recibir recordatorios o promociones personalizadas**  
Para **volver a usar la plataforma o completar una solicitud pendiente**

**Criterios de Aceptación**
- [ ] Envío automático de correos a usuarios inactivos por 30 días  
- [ ] Mensajes con beneficios o tasas promocionales  

**💼 Valor para el negocio:** Reactiva usuarios dormidos y mejora la tasa de retorno al sistema.

---

## 🧭 Priorización de Historias

| Prioridad | Historia |                              Justificación                                |
|-----------|----------|---------------------------------------------------------------------------|
| **Alta**  | **HU1**  | Genera interés inicial y atrae nuevos leads                               |
| **Alta**  | **HU2**  | Permite segmentación y registro de datos clave sin fricción               |
| **Alta**  | **HU4**  | Incrementa retención y engagement al ofrecer trazabilidad de simulaciones |
| **Alta**  | **HU5**  | Impacto directo en ingresos al convertir simulaciones en solicitudes      |
| **Media** | **HU3**  | Aumenta la conversión con validación crediticia real                      |
| **Media** | **HU6**  | Mejora la conversión con respuesta inmediata                              |
| **Media** | **HU7**  | Fideliza usuarios y reduce carga de soporte con transparencia del proceso |
| **Media** | **HU8**  | Fortalece la retención mediante personalización de recomendaciones        |
| **Baja**  | **HU9**  | Favorece la reactivación de usuarios a largo plazo                        |

---

## 🎯 Criterios de Éxito del Proyecto

1. **Flujo completo de préstamo operativo**  
   - El usuario puede simular, registrarse y solicitar un préstamo exitosamente.  

2. **Simulaciones precisas y persistentes**  
   - Los cálculos son coherentes y se almacenan correctamente en el sistema.  

3. **Solicitud formal validada y registrada (HU5)**  
   - El envío es exitoso y se notifica al usuario.  

4. **Seguimiento automatizado (HU7)**  
   - Estados actualizados con notificaciones activas.  

5. **Recomendaciones y retención efectivas**  
   - Los usuarios reciben sugerencias relevantes que impulsan nuevas simulaciones.  

6. **Cumplimiento de métricas del MVP**  
   - Historias HU1, HU2, HU4, HU8 y HU9 plenamente funcionales en entorno de prueba.
