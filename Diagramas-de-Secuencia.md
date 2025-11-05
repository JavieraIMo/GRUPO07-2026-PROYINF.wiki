# Diagramas de Secuencia

## Índice
- [Contexto](#contexto)
- [📊 Diagrama 1: Simulación Básica de Préstamo](#-diagrama-1-simulación-básica-de-préstamo)
- [📊 Diagrama 2: Registro de Usuario](#-diagrama-2-registro-de-usuario)
- [📊 Diagrama 3: Solicitud de Préstamo](#-diagrama-3-pago-de-cuota)
- [Navegación](#navegación)

---

## Contexto

Los diagramas de secuencia representan las interacciones entre los actores y el sistema para distintos escenarios funcionales. Cada diagrama refleja el flujo de mensajes y responsabilidades en función de las historias de usuario asociadas.

A continuación, se presentan los tres diagramas de secuencia desarrollados para este hito, cada uno acompañado de su descripción contextual.

---

## 📊 Diagrama 1: Simulación Básica (Usuario Anónimo)

**Descripción:**
Representa el proceso mediante el cual un visitante no registrado puede realizar una simulación de préstamo básica.
El sistema calcula automáticamente la cuota mensual, el total a pagar e intereses, con una tasa fija del 8% anual, mostrando los resultados en formato CLP.
No requiere autenticación ni registro previo.

**Historia de Usuario Asociada:**
 
HU-1: Simulación Básica (Usuario Anónimo)

**Elementos principales:**
- Visitante / Usuario Anónimo
- Sistema de Simulación
- Motor de Cálculo de Préstamos

**Flujo principal:**
- El usuario ingresa monto y plazo.
- El sistema valida que los valores estén en rango permitido.
- Se calcula la cuota mensual y el total a pagar.
- Se muestran los resultados al usuario.


**Imagen del diagrama:**    
<div align="center">
  <img width="850" alt="Diagrama de Secuencia 1" src="https://github.com/user-attachments/assets/1af7cf97-530a-4d67-9635-54b08bcc1788" />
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
  <img width="850" alt="Diagrama de Secuencia 2" src="https://github.com/user-attachments/assets/7ef543c0-80cf-49b0-b214-f6aa140b64e0" />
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
 
HU-8: "Solicitud de Préstamo"

**Imagen del diagrama:**  
<div align="center">
  <img width="850" alt="Diagrama de Secuencia 3" src="https://github.com/user-attachments/assets/6556864b-b867-4f92-aff4-edaf4e77264a" />
</div>


---

## Navegación

**⬅️ Volver a:** [[Hito_2]]  
**🏠 Ir a:** [[Home]]  
