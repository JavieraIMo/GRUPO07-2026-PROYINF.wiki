## 🎥 Evidencia Visual
A continuación, se presentan capturas de las principales vistas desarrolladas para la **HU-1: Simulación Básica (Usuario Anónimo)**.  
Las pantallas fueron creadas con **React** y estilizadas con componentes reutilizables, siguiendo un diseño simple, limpio y funcional.
### 🖼️ 1. Página Principal
> Capturas de la pantalla inicial (Home).
![image](https://github.com/user-attachments/assets/426f26c6-827f-49c0-8e6f-d5d42bc91a7d)
![image (1)](https://github.com/user-attachments/assets/bdd7e137-e6dc-47fb-bead-7c661cd5c95c)
Página de inicio del sistema de préstamos.  
Desde aquí el usuario puede acceder directamente al **módulo de simulación básica**, sin necesidad de registro previo.  
Se muestra la estructura general de navegación del frontend, con enlaces al simulador y otras secciones informativas.

### 🖼️ 2. Formulario de Simulación Básica
> Captura del formulario vacío, con campos disponibles para ingresar los datos del préstamo.

![image (3)](https://github.com/user-attachments/assets/10a9f10d-921a-4576-8e63-29e54fd1f48e)

Vista principal de la **Simulación Básica de Préstamos**.  
El usuario ingresa el **monto solicitado** y el **plazo en meses**, dentro de los rangos definidos en los criterios de aceptación (100.000 a 50.000.000 CLP y 12 a 60 meses).  
El sistema valida los datos ingresados antes de realizar el cálculo.

### 🖼️ 3. Fórmula de Cálculo de la Simulación
> Captura de la fórmula utilizada para calcular la cuota mensual estimada.

![image (4)](https://github.com/user-attachments/assets/ac882266-fb7b-48a5-be50-65590fccc2ff)

Esta vista muestra la **fórmula financiera aplicada por el sistema** para calcular la **cuota mensual del préstamo**.  
Se emplea el modelo de amortización clásico con **tasa fija del 8% anual**, expresado en términos mensuales, aplicando la siguiente ecuación:

\[
\text{Cuota} = \frac{P \times r \times (1 + r)^n}{(1 + r)^n - 1}
\]

Donde:  
- **P** = monto solicitado  
- **r** = tasa mensual (8% anual / 12)  
- **n** = número de cuotas (plazo en meses)

Esta fórmula se implementa directamente en el backend del simulador, garantizando coherencia entre las simulaciones básicas y futuras funcionalidades avanzadas.

---
**⬅️ Volver a:** [[Hito_3]]  