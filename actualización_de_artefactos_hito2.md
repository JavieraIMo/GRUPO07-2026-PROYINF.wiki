## Descripción

En este apartado se presentan las actualizaciones realizadas a los artefactos del sistema, en función de los nuevos requerimientos del cliente.

Estos cambios permiten reflejar la evolución del sistema, incorporando nuevos actores, procesos y reglas de negocio, asegurando la coherencia entre el análisis, diseño e implementación.

---
## 1. Diagrama de Contexto (actualizado)

> Insertar imagen o enlace al diagrama de contexto actualizado. Justificar los cambios realizados respecto a la versión anterior.

**Cambios realizados:**
- ...

![Diagrama de Contexto](ruta/imagen)

### Modelo de Dominio (actualizado)

> Insertar imagen o enlace al modelo de dominio actualizado. Justificar los cambios realizados respecto a la versión anterior.

**Cambios realizados:**
- ...

![Modelo de Dominio](ruta/imagen)
### 4.3 Proceso Descrito por el Cliente
> Proceso descrito por el cliente durante la reunión del 24 de marzo de 2026. Esta reunión está disponible [aquí](https://aula.usm.cl/pluginfile.php/8396563/mod_resource/content/1/Presentaci%C3%B3n%20Inicial%20del%20Cliente.mp4).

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
