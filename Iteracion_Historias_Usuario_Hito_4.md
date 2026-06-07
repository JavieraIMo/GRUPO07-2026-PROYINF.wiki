## Introducción

A partir de los resultados obtenidos durante las pruebas realizadas en el Hito 3 y de los hallazgos identificados durante la evaluación arquitectónica, se revisaron las Historias de Usuario desarrolladas previamente con el objetivo de determinar si correspondía mantenerlas, modificarlas o reformularlas.

La revisión consideró aspectos relacionados con funcionalidad, calidad de los datos, experiencia de usuario, criterios de aceptación y decisiones arquitectónicas.

## Resumen de revisión

| Historia de Usuario | Decisión |
|---|---|
| HU-11: Recomendación inteligente | Mantener |
| HU-12: Captura automática de datos | Modificar |
| HU-13: Evaluación de riesgo | Mantener |
| HU-14: Firma digital | Mantener |
| HU-15: Desembolso | Mantener |

---

## HU-11: Recomendación financiera

#### Decisión

Mantener.

#### Justificación

No se encontraron problemas relevantes en las pruebas realizadas ni algún problema relacionado a su arquitectura que requiera modificar.

---

## HU-12: Captura automática de datos

#### Decisión

Modificar.

#### Versión original

Permitir subir documentos y extraer los datos automáticamente.

#### Problema detectado

La versión original no especifica:

* Formatos de documentos aceptados.
* Reglas de validación de datos extraídos.
* Manejo de errores de OCR.

Esto impacta directamente:

* La integridad de los datos.
* La usabilidad del flujo de solicitud.

### Nueva versión propuesta [HU-12 v2](https://github.com/JavieraIMo/GRUPO07-2026-PROYINF/issues/23)

**Como** cliente,

**quiero** que el sistema extraiga automáticamente mis datos desde documentos PDF,

**para** evitar el ingreso manual de información.

#### Criterios de aceptación

- Permitir carga de documentos PDF.
- Extraer automáticamente nombre, RUT, ingresos y empleador.
- Mostrar formulario editable para corrección manual.
- Validar consistencia y completitud de los datos.
- Registrar errores de lectura para trazabilidad.
- Bloquear el avance si faltan datos críticos.

### Rationale

La HU se refina porque el análisis arquitectónico evidenció riesgos al depender completamente del OCR. La nueva versión introduce un esquema híbrido (extracción automática + validación + corrección manual), reduciendo errores y mejorando la experiencia del usuario sin comprometer la integridad de la información.

---

## HU-13: Evaluación de riesgo

#### Decisión

Mantener.

#### Justificación

La funcionalidad sigue respondiendo de forma adecuada a los requerimientos y no se detectaron problemas que justifiquen modificaciones.

---

## HU-14: Firma digital

#### Decisión

Mantener.

#### Justificación

La definición que tiene sigue estando alineada con los objetivos del sistema y con los concerns relacionados con seguridad y trazabilidad.

---

## HU-15: Desembolso

#### Decisión

Mantener.

#### Justificación

No se identificaron cambios necesarios a partir de los resultados que se obtuvieron durante las pruebas ni del análisis arquitectónico.

---

**⬅️ Volver a:** [[Hito_4]]