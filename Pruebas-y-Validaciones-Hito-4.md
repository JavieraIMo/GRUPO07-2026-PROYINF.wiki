## 🧪 Pruebas y Validaciones

En esta sección se documentan las pruebas funcionales y validaciones del sistema realizadas sobre las historias de usuario **HU-2: Simulación Avanzada** y **HU-4: Historial de Simulaciones**.  
Las pruebas se ejecutaron en entorno local mediante **Docker Compose**, con los servicios de **frontend (React)**, **backend (Node.js / PHP)** y **base de datos PostgreSQL** corriendo de forma integrada.

---

### ✅ 1. Validación de Simulación Avanzada
> Verificación del cálculo correcto y validaciones de entrada.

Se probaron los siguientes casos:
- Ingreso de montos inferiores y superiores a los rangos permitidos.  
- Plazos fuera del límite (menores a 12 o mayores a 60 meses).  
- Selección de diferentes tipos de préstamo.  

**Resultado esperado:** el sistema bloquea entradas inválidas y muestra mensajes de validación visual.  
**Resultado obtenido:** validaciones correctas en todos los campos y cálculo exitoso con tasa obtenida desde la API.

![image]()

---

### ✅ 2. Cálculo Financiero y Tabla de Amortización
> Prueba del correcto funcionamiento de la fórmula de cálculo y visualización.

Se verificó que la fórmula aplicada en el backend coincidiera con el resultado esperado del modelo de amortización francés (cuota fija).  
Las cuotas mostradas en la tabla se compararon manualmente con un cálculo externo en Excel, obteniendo una coincidencia total en los valores de capital e interés.

![image]()

---

### ✅ 3. Prueba de Persistencia en el Historial
> Validación del guardado y recuperación de simulaciones.

Tras realizar una simulación avanzada, se comprobó que:
- La información se almacena correctamente en la base de datos.  
- El historial se actualiza en tiempo real sin necesidad de recargar la página.  
- El usuario puede consultar simulaciones anteriores ordenadas por fecha.  

**Resultado esperado:** datos guardados y visibles en la vista de historial.  
**Resultado obtenido:** correcto funcionamiento en todos los escenarios probados.

![image]()

---

### 📊 4. Conclusión de Validaciones

Todas las pruebas realizadas confirman el correcto funcionamiento del flujo general desde la simulación avanzada hasta el guardado en el historial.  
El sistema cumple con los criterios de aceptación definidos en las HU-2 y HU-4, asegurando coherencia, validación de datos y persistencia fiable en base de datos.

---

**⬅️ Volver a:** [[Hito_4]] 
