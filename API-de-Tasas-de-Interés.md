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
El propósito al hacer uso de esta API es obtener tasas reales y actualizadas, mejorando la precisión de los cálculos y la transparencia de las simulaciones.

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

