# 🔌 Servicios del Sistema — Integración con API Externa

## Índice
- [Contexto General](#contexto-general)
- [📡 API Externa Utilizada](#-api-externa-utilizada)
- [🧭 Escenario de Uso en el Sistema](#-escenario-de-uso-en-el-sistema)
- [📄 Documentación Técnica de la API CMF](#-documentación-técnica-de-la-api-cmf)
  - [🔑 Autenticación](#-autenticación)
  - [🔍 Endpoint Principal](#-endpoint-principal)
  - [📦 Ejemplo de Respuesta JSON](#-ejemplo-de-respuesta-json)
  - [⚙️ Uso en el Backend del Sistema](#️-uso-en-el-backend-del-sistema)
- [💡 Beneficio Funcional y Valor de Negocio](#-beneficio-funcional-y-valor-de-negocio)
- [📚 Referencias Oficiales](#-referencias-oficiales)
- [Navegación](#navegación)

---

## Contexto General

En esta sección se documenta el **servicio externo (API)** utilizado por el sistema de préstamos para obtener información **real y actualizada sobre tasas de interés**.  
El objetivo es mejorar la **precisión y realismo** de las simulaciones avanzadas (HU-2), fortaleciendo la confianza del usuario y el valor técnico del producto.

El módulo de **Simulación Avanzada** integra esta API para calcular cuotas y totales en base a tasas vigentes publicadas por organismos oficiales.

---

## 📡 API Externa Utilizada

**Nombre:** API de Tasas de Interés — Comisión para el Mercado Financiero (CMF)  
**Organismo:** CMF Chile (https://www.cmfchile.cl)  
**Tipo:** Pública y gratuita  
**Formato de respuesta:** JSON / XML  
**Propósito:** Obtener tasas de interés promedio por tipo de operación bancaria.

---

## 🧭 Escenario de Uso en el Sistema

El sistema consulta esta API cuando un usuario logueado realiza una **simulación avanzada**.  
El flujo de interacción es el siguiente:

1. 🧑‍💻 El usuario ingresa tipo de préstamo (personal, automotriz, hipotecario o empresarial).  
2. 💾 El backend consulta la **API de la CMF** para obtener la tasa actualizada correspondiente.  
3. 🧮 El sistema calcula la **cuota mensual estimada** y el **total a pagar**.  
4. 📊 Los resultados se muestran al usuario en formato CLP con desglose detallado.

Este proceso permite entregar **simulaciones precisas y realistas** sin necesidad de ingresar manualmente las tasas.

---

## 📄 Documentación Técnica de la API CMF

### 🔑 Autenticación
La CMF requiere el uso de una **API Key** (gratuita) que se obtiene registrándose en el [Portal de Datos Abiertos de la CMF](https://api.cmfchile.cl/).

**Cabecera de autenticación:**
```http
GET https://api.cmfchile.cl/api-sbifv3/recursos_api/tasasinteres
X-API-Key: TU_API_KEY_AQUI
