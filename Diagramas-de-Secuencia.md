# Diagramas de Secuencia

## Índice
- [Contexto](#contexto)
- [📊 Diagrama 1: Simulación Básica de Préstamo](#-diagrama-1-simulación-básica-de-préstamo)
- [📊 Diagrama 2: Simulación Avanzada de Préstamo](#-diagrama-2-simulación-avanzada-de-préstamo)
- [📊 Diagrama 3: Solicitud de Préstamo](#-diagrama-3-solicitud-de-préstamo)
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
1.  El usuario ingresa monto y plazo.
2.  El sistema valida que los valores estén en rango permitido.
3.  Se calcula la cuota mensual y el total a pagar.
4.  Se muestran los resultados al usuario.


**Imagen del diagrama:**    
<div align="center">
  <img width="850" alt="Diagrama de Secuencia 1" src="https://github.com/user-attachments/assets/1af7cf97-530a-4d67-9635-54b08bcc1788" />
</div>

---
## 📊 Diagrama 2: Simulación Avanzada (Interna y con Validación Crediticia)

**Descripción:**  
Representa el flujo en el que un usuario registrado realiza una **simulación avanzada de préstamo**, abarcando tanto el escenario **interno (HU2)** como el que incluye **validación crediticia (HU3)**.  
El sistema coordina los módulos de tasas y, en caso de consentimiento, consulta fuentes externas (DICOM o Equifax) para ajustar las condiciones del préstamo según el perfil crediticio.

**Historias de Usuario Asociadas:**

- **HU-2:** Simulación Avanzada Interna (sin verificación crediticia)  
- **HU-3:** Simulación Avanzada con Validación Crediticia (con DICOM o scoring)

**Elementos principales:**
- Usuario / Cliente  
- Sistema de Simulación  
- Módulo de Tasas Internas  
- DICOM / Equifax (validación crediticia externa)  
- Base de Datos  

**Flujo principal (Simulación Avanzada Interna):**
1. El usuario solicita una simulación avanzada indicando tipo de préstamo, monto y plazo.  
2. El sistema obtiene la tasa correspondiente desde el módulo de tasas internas.  
3. Se calculan las cuotas, intereses y se genera la tabla de amortización.  
4. El sistema guarda la simulación en la base de datos.  
5. Finalmente, se muestran los resultados detallados en CLP (tasa, cuotas, amortización).

**Flujo alternativo (Simulación con Validación Crediticia):**
1. El sistema solicita consentimiento al usuario para consultar su información crediticia.  
2. Tras el consentimiento, el sistema consulta DICOM / Equifax.  
3. Se recibe el estado crediticio y se ajusta la tasa según el perfil.  
4. Se generan los cálculos actualizados y se guardan los resultados.  
5. El sistema muestra la simulación ajustada, indicando si el usuario está **preaprobado** o **sujeto a revisión**, además de ofrecer un enlace hacia la solicitud formal de préstamo.



**Imagen del diagrama:**  
<div align="center">
  <img width="850" alt="Diagrama de Secuencia 2" src="https://github.com/user-attachments/assets/caa9875d-627d-4399-ba75-ac7817529a3b" />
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
 
HU-5: "Solicitud de Préstamo"

**Imagen del diagrama:**  
<div align="center">
  <img width="850" alt="Diagrama de Secuencia 3" src="https://github.com/user-attachments/assets/6556864b-b867-4f92-aff4-edaf4e77264a" />
</div>


---

## Navegación

**⬅️ Volver a:** [[Hito_2]]  
**🏠 Ir a:** [[Home]]  
