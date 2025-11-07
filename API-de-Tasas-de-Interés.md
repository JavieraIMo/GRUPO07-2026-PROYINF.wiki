## 📑 Índice
* [Descripción General](#-descripción-general)
* [Uso en el Sistema](#-uso-en-el-sistema)
* [Ejemplo de Implementación](#-ejemplo-de-implementación)
*  [Navegación](#navegación)

---

## Descripción General

La **API de la Comisión para el Mercado Financiero (CMF Chile)** permite acceder a información oficial sobre tasas de interés vigentes en el sistema financiero chileno.

En el contexto del sistema de préstamos, esta API se usa en las historias:
- **HU-2:** Simulación Avanzada (usuario logueado)
- **HU-3:** Simulación con Validación Crediticia  
- **HU-5:** Solicitud de Préstamo

En este contexto, la API se utiliza para:
- Obtener las **tasas de interés actuales** según el tipo de préstamo (personal, automotriz, hipotecario o empresarial).  
- Permitir que los usuarios logueados realicen simulaciones más realistas, basadas en condiciones reales de mercado.  
- Mantener un historial coherente de simulaciones, reflejando posibles variaciones en las tasas a lo largo del tiempo.

El uso de esta API aporta valor agregado al negocio, ya que:
- Aumenta la credibilidad del sistema, al basar sus resultados en fuentes oficiales.  
- Mejora la experiencia del usuario, entregando información verídica y actualizada.  
- Facilita la toma de decisiones tanto del cliente como de la entidad financiera.  

---

## ⚙️ Uso en el Sistema

El **backend** consulta la API cuando el usuario selecciona el tipo de préstamo (personal, automotriz, hipotecario o empresarial).

**Flujo general:**
1. El usuario ingresa monto y plazo.
2. El sistema solicita la tasa actual a la API CMF.
3. Se aplica la tasa en el cálculo de la cuota mensual.
4. Los resultados se muestran en la interfaz React.

**Endpoint principal:**
```bash
GET https://api.cmfchile.cl/api-sbifv3/recursos_api/tasasinteres?apikey=TU_API_KEY&formato=json

