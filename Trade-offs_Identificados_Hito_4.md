## Introducción

En la evaluación arquitectónica se identificaron distintos trade-offs asociados a las decisiones de diseño que se tomaron para el sistema. 
Cada decisión aporta beneficios importantes para los atributos de calidad, pero también se asocian ciertos costos o riesgos que deben ser considerados durante la evolución del proyecto.

### Objetivos del análisis

- Identificar compromisos entre atributos de calidad.
- Analizar beneficios y riesgos de las decisiones arquitectónicas.
- Evaluar el impacto de dichas decisiones sobre el sistema.
- Identificar posibles limitaciones futuras.

---

## Trade-off 1: Seguridad vs Usabilidad

### Decisión

Aplicar autenticación obligatoria en:

- Historial.
- Solicitudes.
- Pagos.

### Beneficio

- Mayor protección de datos sensibles.
- Menor riesgo de acceso indebido.
- Mejor control sobre operaciones críticas.

### Riesgo / costo

- Mayor fricción para el usuario.

### Impacto sobre atributos de calidad

- Mayor seguridad 
- Menor usabilidad

---

## Trade-off 2: MVC monolítico vs Escalabilidad fina

### Decisión

Mantener una arquitectura MVC centralizada para simplificar el desarrollo y la gestión del sistema.

### Beneficio

- Menor complejidad de desarrollo.
- Estructura clara por capas.
- Mayor facilidad de mantenimiento en las primeras etapas del proyecto.

## Riesgo / costo

- Menor granularidad para escalar módulos por separado.
- Riesgo de crecimiento del código en una sola aplicación si no se controla la modularidad.
- Mayor impacto potencial en despliegue cuando cambian componentes críticos.

### Impacto sobre atributos de calidad

- Más mantenibilidad 
- Menos escalabilidad 

---

## Trade-off 3: Disponibilidad vs Costos

### Decisión

Incorporar mecanismos de replicación y balanceo de carga para mejorar la continuidad operativa.

### Beneficio

- Mayor continuidad operativa mediante replicación y balanceo de carga.
- Mejor tolerancia a fallos.

### Riesgo / costo

- Incremento en costos de infraestructura, observabilidad y operación.
- Mayor complejidad de monitoreo y operación.
- Se necesitan recursos adicionales para mantenimiento.

## Impacto sobre atributos de calidad

- Mayor disponibilidad 
- Más costos operacionales 

---

**⬅️ Volver a:** [[Hito_4]]