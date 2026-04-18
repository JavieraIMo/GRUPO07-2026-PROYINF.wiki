## Descripción

En este apartado se presentan las actualizaciones realizadas a los artefactos del sistema, en función de los nuevos requerimientos del cliente.

Estos cambios permiten reflejar la evolución del sistema, incorporando nuevos actores, procesos y reglas de negocio, asegurando la coherencia entre el análisis, diseño e implementación.

---
## 1. Diagrama de Contexto (actualizado)

> Insertar imagen o enlace al diagrama de contexto actualizado. Justificar los cambios realizados respecto a la versión anterior.
<img width="1800" height="1350" alt="diagrama_contexto_2_page-0001" src="https://github.com/user-attachments/assets/e1e75cd7-34c0-4d0d-aa55-8a408b2143e4" />


**Cambios realizados:**
Comparando la versión nueva con la anterior (disponibe [aquí](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/wiki/Actores-y-Diagrama-de-Contexto#actores-principales-personasorganizaciones))

- **Se incorpora un sistema externo de riesgo** El  modelo agrega explícitamente un `Sistema de Riesgo (Validación Externa)` como actor técnico.

- **Se unifican flujos de validación** El diagrama actual integra conceptos como `validación integridad`, `validación consistencia` y `campos faltantes` en un solo flujo hacia el sistema de captura.

- **Desaparecen entidades operativas menores**  `Pagaré`, `Certifica contratos`, `Confirma identidad del cliente` y `Entregan antecedentes financieros` no están en el nuevo modelo.

- **Aparecen nuevos actores y flujos**  Se agrega `Sistema de Captura (OCR / Digitalización)` y la `Plataforma de Marketing` como actor explícito con envío de datos para campañas.

- **Se simplifica la relación con el Banco** El nuevo modelo reduce las interacciones con el banco a: `confirma pagos`, `ordena cobro de cuotas` y `ordena desembolso`, eliminando detalles como `confirmación` y `orden de desembolso` por separado.

- **Cambio de enfoque**  La versión antigua tiene un énfasis mayor en la documentación legal, en cambio la actual está centrada en validaciones externas y la captura automatizada de datos.

### Modelo de Dominio (actualizado)

> Insertar imagen o enlace al modelo de dominio actualizado. Justificar los cambios realizados respecto a la versión anterior.
<img width="2400" height="1800" alt="dominio_page-0001" src="https://github.com/user-attachments/assets/cdf1270f-4f53-499b-8112-446b838f3bd3" />

**Cambios realizados:**
La comparación con la versión anterior (disponible [aquí](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/wiki/Modelo-de-Dominio#descripci%C3%B3n-del-modelo)) se pueden observar los siguientes cambios:
- **Se incorporan validaciones explícitas** el nuevo modelo agrega métodos como `validarConsistencia()`, `validarIntegridad()` y `completarDatosFaltantes()`.

- **Se unifican conceptos dispersos** en el modelo antiguo, `Evaluación Riesgo` y `Score Riesgo` estaban como entidades separadas. En el nuevo, se integran en `antecedentesManuales` y `cliente` con validación asociada.

- **Desaparecen entidades de negocio externas**  `Campaña`, `Contrato`, `Pagare`, `Cuota` y `Pago` no están en el nuevo modelo. El foco ahora es captura, solicitud y oferta.

- **Aparecen nuevas entidades técnicas** `capturaAutomática` y `documento` son incorporadas, reflejando digitalización y OCR.

- **Se eliminan atributos comerciales**, por ejemplo: `montoPre-aprobado`, `cuotaCalculada`, `tasaAplicada`, `hashDocumento`, `estadoTransferencia`.

- **Cambio de enfoque**, se pasa de un modelo orientado al negocio y ciclo de vida del préstamo (antiguo) a uno centrado en validación y captura de datos (nuevo).
### 4.3 Proceso Descrito por el Cliente
> Proceso descrito por el cliente durante la reunión del 24 de marzo de 2026. Esta reunión está disponible [aquí](https://aula.usm.cl/pluginfile.php/8396563/mod_resource/content/1/Presentaci%C3%B3n%20Inicial%20del%20Cliente.mp4).

**Cambios realizados:**
-

### Objetivo
Reducir el embudo de venta y la carga operativa del Departamento de Riesgo.

### Etapas

1. Simulación
2. Solicitud

#### 1. Simulación

El simulador debe contar con dos modalidades de trabajo:

* **Modalidad actual** (implementada en el semestre 2025-2): el cliente define un monto y, a partir de este, se le ofrecen opciones de plazo y cuota.

* **Nueva implementación**: se debe ofrecer una recomendación o propuesta personalizada que indique el monto, plazo y cuota más convenientes para el cliente, tomando como base su historial financiero. Para ello, se le solicitarán al cliente un máximo de 5 datos, que deberá ingresar manualmente (sin validación de veracidad por parte del sistema).

Como entidad, se debe cumplir con la siguiente premisa:
> **"El mejor préstamo que te puedo dar es este"**

##### Ejemplo de aplicación

La política interna establece que el cliente no puede destinar más del 25% de su sueldo al pago de créditos.

* **Caso 1:** El cliente A ya destina el 15% de su sueldo a créditos vigentes. Por lo tanto, nuestra entidad solo puede otorgarle un crédito equivalente al 10% adicional de su sueldo.

* **Caso 2:** El cliente B destina el 40% de su sueldo a créditos vigentes. En este caso, se le notifica inmediatamente que no califica para un nuevo crédito.

#### 2. Solicitud

La solicitud debe implementar una **captura digital de antecedentes**, con el objetivo de minimizar el ingreso manual de datos por parte del cliente. Se asume que todos los documentos son PDF.

##### Modalidades de ingreso

* **Ingreso manual de antecedentes y carga de documentos**  
  El cliente sube documentos (cédula, liquidaciones de sueldo, certificados AFP, contrato de trabajo, etc.) y completa los datos requeridos manualmente.

* **Nueva modalidad (captura automática)**  
  El sistema escanea, digitaliza y captura la información contenida en los documentos para completar automáticamente los datos necesarios para la evaluación del préstamo.  
  La captura debe validar la integridad y consistencia de los documentos.  
  En caso de que el sistema no logre capturar todos los datos, el cliente completa manualmente únicamente la información faltante.

![Proceso del cliente](ruta/imagen)

---


**⬅️ Volver a:** [[Hito_2]]
