## 📑 Índice
- [Descripción General](#-descripción-general)
- [Uso en el Sistema](#-uso-en-el-sistema)
- [Ejemplo de Implementación](#-ejemplo-de-implementación)
- [Navegación](#navegación)

---

## 📘 Descripción General

La **API de Tasas de Interés de la Comisión para el Mercado Financiero (CMF Chile)** es un servicio oficial que entrega información actualizada sobre las tasas aplicadas por bancos y entidades financieras en Chile.

En el contexto del proyecto, esta API se incorporó durante el **Hito 4** para mejorar la precisión del módulo de simulación de préstamos.  
Permite que el sistema utilice tasas reales del mercado al momento de calcular cuotas y montos totales, en lugar de depender de valores fijos o supuestos internos.

### 💡 Rol dentro del sistema
El servicio se utiliza principalmente en las siguientes historias de usuario:
- **HU-2:** Simulación Avanzada (usuario logueado)  
- **HU-3:** Simulación con Validación Crediticia  
- **HU-5:** Solicitud de Préstamo  

En estos escenarios, la API entrega la tasa de interés vigente correspondiente al tipo de préstamo seleccionado (personal, automotriz, hipotecario o empresarial).  
Dicha tasa es empleada por el backend para calcular automáticamente la cuota mensual, el total a pagar y los intereses, logrando simulaciones más realistas y confiables.

### 🎯 Beneficios para el proyecto
El uso de esta API aporta un valor funcional y estratégico:
- **Mayor realismo:** las simulaciones reflejan las condiciones financieras reales del mercado chileno.  
- **Transparencia:** los resultados se sustentan en datos oficiales de la CMF.  
- **Escalabilidad:** permite incorporar nuevas fuentes o tipos de tasas en futuras versiones del sistema.  
- **Valor de negocio:** mejora la confianza del usuario y potencia la conversión hacia solicitudes reales de préstamo.

---

## ⚙️ Uso en el Sistema

El backend del sistema de préstamos utiliza la API de la **Comisión para el Mercado Financiero (CMF)** para obtener en tiempo real las tasas de interés vigentes.  
Esto permite que cada simulación de préstamo se base en información actualizada del mercado financiero chileno.

### 🔄 Flujo General de Uso

1. El usuario ingresa el monto del préstamo y el plazo (en meses o años).  
2. Selecciona el tipo de préstamo (por ejemplo: personal, automotriz, hipotecario o empresarial).  
3. El backend realiza una solicitud HTTP al endpoint de la API CMF.  
4. La API responde con los datos de tasas vigentes publicadas por las instituciones financieras.  
5. El sistema selecciona la tasa promedio o la más representativa según el tipo de préstamo.  
6. Se aplica esta tasa al modelo de cálculo interno, generando la cuota mensual y el costo total.  
7. Los resultados se envían al frontend en React, que los muestra al usuario en la interfaz de simulación.

### 💬 Interpretación en el Frontend

El frontend en React recibe la respuesta del backend con la cuota y la tasa aplicada, y la muestra al usuario dentro del módulo de simulación.
Además, guarda la información de la simulación en el historial del usuario logueado, para futuras comparaciones o solicitudes de préstamo.

---

## Ejemplo de implementación

### Ejemplo simplificado de conexión a la API CMF

```
$apikey = "TU_API_KEY";
$url = "https://api.cmfchile.cl/api-sbifv3/recursos_api/tasasinteres?apikey=$apikey&formato=json";

$response = file_get_contents($url);
$data = json_decode($response, true);

$tasaPersonal = $data['TasasInteres'][0]['TasaPromedio']; // Ejemplo de tasa para préstamos de consumo

// Cálculo de la cuota mensual (método francés)
$monto = $_POST['monto'];
$plazo = $_POST['plazo']; // en meses
$tasaMensual = ($tasaPersonal / 100) / 12;
$cuota = $monto * ($tasaMensual / (1 - pow(1 + $tasaMensual, -$plazo)));

echo json_encode([
  'tasa' => $tasaPersonal,
  'cuota' => round($cuota, 2)
]);
```

### 📦 Ejemplo de Respuesta (formato JSON)

```{
  "TasasInteres": [
    {
      "Tipo": "Préstamos de Consumo",
      "Moneda": "Pesos",
      "Plazo": "90 a 365 días",
      "TasaPromedio": 17.6,
      "Fecha": "2025-10-31"
    },
    {
      "Tipo": "Créditos Hipotecarios",
      "Moneda": "UF",
      "Plazo": "8 a 20 años",
      "TasaPromedio": 4.2,
      "Fecha": "2025-10-31"
    }
  ]
}
```

### 🌐 Endpoint Principal

```bash
GET https://api.cmfchile.cl/api-sbifv3/recursos_api/tasasinteres?apikey=TU_API_KEY&formato=json

