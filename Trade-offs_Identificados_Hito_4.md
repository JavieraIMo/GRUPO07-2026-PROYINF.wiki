# Trade-offs Identificados Hito 4

## Introducción

Durante la evaluación arquitectónica se identificaron distintos trade-offs asociados a las decisiones de diseño adoptadas para el sistema. Cada decisión aporta beneficios importantes para determinados atributos de calidad, pero también implica ciertos costos o riesgos que deben ser considerados durante la evolución del proyecto.

## Objetivos del análisis

- Identificar compromisos entre atributos de calidad.
- Analizar beneficios y riesgos de las decisiones arquitectónicas.
- Evaluar el impacto de dichas decisiones sobre el sistema.
- Identificar posibles limitaciones futuras.

---

# Trade-off 1: Seguridad vs Usabilidad

## Decisión

Aplicar autenticación obligatoria en:

- Historial.
- Solicitudes.
- Pagos.

## Beneficio

- Mayor protección de datos sensibles.
- Menor riesgo de acceso indebido.
- Mejor control sobre operaciones críticas.

## Riesgo / costo

- Mayor fricción para el usuario.
- Incremento en los pasos necesarios para acceder a determinadas funcionalidades.

## Impacto sobre atributos de calidad

- Seguridad ↑
- Usabilidad ↓

---

# Trade-off 2: MVC monolítico vs Escalabilidad fina

## Decisión

Mantener una arquitectura MVC centralizada para simplificar el desarrollo y la gestión del sistema.

## Beneficio

- Menor complejidad de desarrollo.
- Estructura clara por capas.
- Mayor facilidad de mantenimiento durante las primeras etapas del proyecto.

## Riesgo / costo

- Menor granularidad para escalar módulos de forma independiente.
- Riesgo de crecimiento excesivo de una única aplicación.
- Mayor impacto durante despliegues de componentes críticos.

## Impacto sobre atributos de calidad

- Mantenibilidad ↑
- Escalabilidad ↓

---

# Trade-off 3: Disponibilidad vs Costos

## Decisión

Incorporar mecanismos de replicación y balanceo de carga para mejorar la continuidad operativa.

## Beneficio

- Mayor disponibilidad del sistema.
- Menor probabilidad de interrupciones del servicio.
- Mejor tolerancia a fallos.

## Riesgo / costo

- Incremento en costos de infraestructura.
- Mayor complejidad de monitoreo y operación.
- Necesidad de recursos adicionales para mantenimiento.

## Impacto sobre atributos de calidad

- Disponibilidad ↑
- Costos operacionales ↑