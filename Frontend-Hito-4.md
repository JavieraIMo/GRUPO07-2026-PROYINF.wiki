## 🎥 Evidencia Visual
A continuación, se presentan las principales capturas desarrolladas para las HU-2 y HU-4, correspondientes a las funcionalidades de **Simulación Avanzada de Préstamos** y **Visualización del Historial de Simulaciones**.  
Las vistas fueron implementadas con **React**, siguiendo una estructura modular, con componentes reutilizables y estilos consistentes con el diseño general del sistema.

---

### 🖼️ 1. Página de Simulación Avanzada
> Vista principal del módulo de simulación avanzada (usuario logueado).
![image](https://github.com/user-attachments/assets/61c2b4e2-7a53-48ee-b9c9-0975b80d0bc7)
La página permite al usuario seleccionar el tipo de préstamo (personal, automotriz, hipotecario o empresarial), e ingresar monto y plazo.  
El sistema obtiene la tasa actual desde la API de la CMF y realiza el cálculo correspondiente.  
Los resultados incluyen detalles adicionales como tasa aplicada, tipo de préstamo y resumen del total a pagar.

---

### 🖼️ 2. Tabla de Amortización
> Captura del componente que muestra los primeros 12 meses de amortización.
![image (1)](https://github.com/user-attachments/assets/87bc3a0f-ec68-473d-9dc5-29b86ffa17ac)
En esta sección se detalla la tabla de amortización generada a partir de la simulación.  
Cada fila presenta el número de cuota, interés, capital amortizado y saldo restante.  
Esta información permite una visualización clara del comportamiento del préstamo y la proporción entre intereses y amortización mensual.

---

### 🖼️ 3. Historial de Simulaciones
> Vista del módulo que permite revisar las simulaciones anteriores del usuario logueado.

![image (2)](https://github.com/user-attachments/assets/ff80e5f1-5d85-4112-918d-0da83a65ab85)
![image (3)](https://github.com/user-attachments/assets/93f01165-c53b-4f70-853a-afda405400a4)


Este componente implementa la **HU-4: Historial de Simulaciones**, donde el usuario puede revisar todas sus simulaciones previas.  
Se incluyen funciones de:
- Filtrado por tipo de préstamo, fecha o monto,  
- Ordenamiento descendente por fecha,  
- Acceso a **detalles completos** de cada simulación.  

Este módulo mejora la **retención de usuarios** al permitir comparar resultados y tomar decisiones informadas.

---


**⬅️ Volver a:** [[Hito_4]]  