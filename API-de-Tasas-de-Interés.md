## 📑 Índice
- [Descripción General](#-descripción-general)
- [Uso en el Sistema](#-uso-en-el-sistema)
- [Ejemplo de Implementación](#-ejemplo-de-implementación)
- [Navegación](#navegación)

---

## 📘 Descripción General

La **API de Tasas de Interés de la Comisión para el Mercado Financiero (CMF Chile)** es un servicio oficial que entrega información actualizada sobre las tasas aplicadas por bancos y entidades financieras en Chile.

En el contexto del proyecto, esta API se incorporó durante el **Hito 4** para mejorar la precisión del módulo de **simulación de préstamos**.  
Permite que el sistema utilice **tasas reales del mercado** al momento de calcular cuotas y montos totales, en lugar de depender de valores fijos o supuestos internos.

### 💡 Rol dentro del sistema
El servicio se utiliza principalmente en las siguientes historias de usuario:
- **HU-2:** Simulación Avanzada (usuario logueado)  
- **HU-3:** Simulación con Validación Crediticia  
- **HU-5:** Solicitud de Préstamo  

En estos escenarios, la API entrega la tasa de interés vigente correspondiente al tipo de préstamo seleccionado (personal, automotriz, hipotecario o empresarial).  
Dicha tasa es empleada por el backend para **calcular automáticamente la cuota mensual, el total a pagar y los intereses**, logrando simulaciones más realistas y confiables.

### 🎯 Beneficios para el proyecto
El uso de esta API aporta un valor funcional y estratégico:
- **Mayor realismo:** las simulaciones reflejan las condiciones financieras reales del mercado chileno.  
- **Transparencia:** los resultados se sustentan en datos oficiales de la CMF.  
- **Escalabilidad:** permite incorporar nuevas fuentes o tipos de tasas en futuras versiones del sistema.  
- **Valor de negocio:** mejora la confianza del usuario y potencia la conversión hacia solicitudes reales de préstamo.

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

