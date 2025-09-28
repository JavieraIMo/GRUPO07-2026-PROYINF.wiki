# Diagramas de Secuencia

## Índice
- [Contexto](#contexto)
- [📊 Diagrama 1: Simulación de Préstamo](#-diagrama-1-simulación-de-préstamo)
- [📊 Diagrama 2: Registro de Usuario](#-diagrama-2-registro-de-usuario)
- [📊 Diagrama 3: Solicitud de Préstamo](#-diagrama-3-pago-de-cuota)
- [Navegación](#navegación)

---

## Contexto

Los diagramas de secuencia representan las interacciones entre los actores y el sistema para distintos escenarios funcionales. Cada diagrama refleja el flujo de mensajes y responsabilidades en función de las historias de usuario asociadas.

A continuación, se presentan los tres diagramas de secuencia desarrollados para este hito, cada uno acompañado de su descripción contextual.

---

## 📊 Diagrama 1: Registro de Usuario

**Descripción:**  
Representa el proceso mediante el cual un nuevo cliente crea una cuenta para acceder al sistema. Se controla el flujo del proceso con Alt, en caso de que el usuario ya se encuentre en la Base de Datos de Registro.

**Historia de Usuario Asociada:**
 
HU-1: "Registro de Usuario"

**Elementos principales:**
- Cliente / Usuario
- Sistema de Registro
- Base de Datos


**Imagen del diagrama:**    
<div align="center">
  <img width="850" alt="Diagrama de Secuencia 1" src="https://github.com/user-attachments/assets/0222e691-87f2-46a3-a112-41865b7444df" />
</div>

---
## 📊 Diagrama 2: Simulación de Préstamo

**Descripción:**  
Representa el flujo en el que un cliente solicita simular un préstamo.
Se incluyen las alternativas entre simulación básica y avanzada, así como el cálculo de cuotas y entrega de resultados.

**Historias de Usuarios Asociadas:**
 
HU-4 / HU-5: "Simulación Básica / Avanzada de Préstamos"

**Elementos principales:**
- Cliente / Usuario
- Sistema de Préstamos  
- Entidad Financiera para Servicios relacionados a tasas de interés
- Base de Datos

**Imagen del diagrama:**  
<div align="center">
  <img width="850" alt="Diagrama de Secuencia 2" src="https://github.com/user-attachments/assets/11bf4e0e-010d-4361-baad-c784a45f21a2" />
</div>

---

## 📊 Diagrama 3: Solicitud de Préstamo

**Descripción:**  
Modela la interacción en la que el cliente solicita un préstamo a la entidad prestadora.

**Elementos principales:**
- Cliente / Usuario
- Sistema de Préstamos   
- Medio de Verificación / Sistema de Validación de Identidad
- DICOM / Equifax para validación de antecedentes
- Entidad Bancaria para modelar la solicitud de monto y posterior transferencia

**Historia de Usuario Asociada:**
 
HU-10: "Solicitud de Préstamo"

**Imagen del diagrama:**  
<div align="center">
  <img width="850" alt="Diagrama de Secuencia 3" src="https://github.com/user-attachments/assets/81413ff2-2ddd-4b32-b90f-044cc20349f1" />
</div>


---

## Navegación

**⬅️ Volver a:** [[Hito_2]]  
**🏠 Ir a:** [[Home]]  
