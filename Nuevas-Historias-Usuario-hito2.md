
### [HU-11](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/17): Recomendación inteligente

**Descripción:**
Como **usuario registrado**, 
quiero **que el sistema me recomiende un un préstamo basado en mis datos financieros** 
para **conocer una oferta personalizada con alta probabilidad de aprobación**.

**Criterios de aceptación:**
- [ ] El sistema permite elegir entre la simulación avanzada y recomendación inteligente
- [ ] Se solicitan datos de ingresos, antigüedad laboral y nivel de deuda
- [ ] Se calcula el monto recomendado 
- [ ] El sistema calcula plazo sugerido y cuota estimada
- [ ] Se muestra la probabilidad de aprobación
- [ ] La recomendación se presenta como "oferta recomendada"
- [ ] El usuario puede elegir continuar o modificar condiciones asociadas a la oferta
- [ ] Se le notifica de esta oferta al cliente (web o por correo)
> Esta historia de usuario introduce una mejora en el proceso de simulación, permitiendo que el sistema no solo entregue resultados en base a parámetros ingresados, sino que también recomiende condiciones óptimas de préstamo considerando la información financiera del usuario. Esto permite entregar una experiencia más personalizada y cercana a un escenario real.
---

### [HU-12](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/18): Captura automática de datos

**Descripción:**
Como **cliente**, 
quiero **que el sistema complete mis datos automáticamente desde documentos** 
para **evitar ingresar información manualmente**.

**Criterios de aceptación**

- [X] El sistema permite subir documentos
- [X] Se extraen los datos automáticamente desde los documentos
- [X] Se valida la integridad del documento y la consistencia de los datos
- [X] Los campos del formulario se completan de forma automática
- [X] En caso de que falten datos, el usuario los puede completar manualmente
- [ ] Si se presenta alguna inconsistencia, el sistema muestra error y no se le permite al usuario continuar
>Esta historia de usuario busca mejorar la experiencia del usuario mediante la automatización del ingreso de datos, permitiendo que el sistema capture información directamente desde documentos proporcionados. Esto reduce errores de digitación y agiliza el proceso de solicitud.


| # | Tarea | Encargados  |
|---|-------|-------------|
| 1 | Investigar implementacion OCR | Javiera, Alvaro, Emile |
| 2 | Crear Microservicio OCR          | Javiera , Alvaro |
| 3 | Conexion backend y frontend      | Javiera, Alvaro  |
| 3 | Pruebas y Simulaciones           | Emile, Fernanda, Antonia|

---

### [HU-13](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/19): Evaluación de riesgo

**Descripción:**
Como **sistema**, 
quiero **evaluar el riesgo del cliente mediante un puntaje score**
para **decidir si la solicitud se aprueba o se rechaza**.

**Criterios de aceptación**

- [x] Se calcula un score entre 1 y 100
- [x] Considerar datos financieros del cliente usando fuentes externas (ej: DICOM)
- [x] Aplicando reglas de evaluación de riesgo, el sistema determina si está aprobado, rechazado o en revisión
- [x] El resultado se muestra al usuario, guardándose automáticamente en el sistema
- [x] Solo las solicitudes aprobadas pueden continuar a la parte de firma 
>Esta historia de usuario es una de las funcionalidades centrales del sistema, ya que permite evaluar el riesgo del cliente mediante un modelo de scoring. A partir de este análisis, el sistema puede determinar si una solicitud es aprobada, rechazada o queda en revisión, incorporando lógica de decisión propia del negocio.



| # | Tarea | Encargados  |
|---|-------|-------------|
| 1 | Investigar funcionamiento general de sistema scoring | Javiera, Fernanda, Antonia|
| 2 | Implementación del sistema de scoring           | Javiera|
| 3 | Pruebas y Simulaciones           | Emile, Alvaro|



---

### [HU-14](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/20): Firma digital

**Descripción:**
Como **cliente aprobado**, 
quiero **firmar los documentos del préstamo de manera digital** 
para **completar el proceso sin ir presencialmente**.

**Criterios de aceptación**

- [ ] Se le muestran los documentos al cliente (contrato y pagaré)
- [ ] El cliente se autentifica (biometría o clave) y realiza el proceso de firma digital
- [ ] Los documentos quedan almacenados y disponibles para descarga
- [ ] Se envían los documentos al cliente (por correo)
>Esta historia de usuario permite completar el proceso de formalización del préstamo mediante la firma digital de documentos. Su incorporación elimina la necesidad de presencialidad, facilitando una experiencia completamente digital y mucho mas coherente con los objetivos del sistema.
---


### [HU-15](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/22): Desembolso
**Descripción:**
Como **cliente ya aprobado**, 
quiero **recibir el dinero en mi cuenta bancaria** 
para **disponer del préstamo que se ha solicitado**.

**Criterios de aceptación**

- [ ] El sistema pide la cuenta bancaria al cliente y valida su formato
- [ ] Se hace la transferencia en línea
- [ ] Se muestra un comprobante de depósito exitoso
- [ ] El desembolso se registra en el sistema 

---

**⬅️ Volver a:** [[Hito_2]]
