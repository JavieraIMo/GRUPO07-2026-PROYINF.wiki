## Introducción

A partir de los concerns que se identificaron en la evaluación arquitectónica,
 se analizaron las decisiones de diseño adoptadas para el sistema y la forma en que estas ayudan a completar los atributos de calidad priorizados.

### Objetivos de la arquitectura propuesta

- Favorecer la mantenibilidad del sistema.
- Facilitar futuras extensiones e integraciones.
- Reducir el acoplamiento entre componentes.
- Mejorar la organización de la lógica de negocio.
- Permitir una evolución controlada del sistema.

---

## Arquitectura principal: MVC

### Descripción

La arquitectura actual del sistema se basa en el patrón MVC (Modelo-Vista-Controlador), que separa entre la lógica de negocio, la presentación y la coordinación de las operaciones del sistema.

### Componentes

#### Modelo

> Responsable de gestionar las entidades, reglas de negocio y acceso a los datos del sistema.

#### Vista

> Responsable de presentar la información al usuario y gestionar la interacción con la plataforma.

#### Controlador

> Responsable de coordinar la comunicación entre las vistas y los modelos, gestionando el flujo de las operaciones.

### Justificación

El enfoque MVC permite:

* Separar responsabilidades entre los componentes.
* Reducir el acoplamiento entre interfaz y lógica de negocio.
* Facilitar la mantenibilidad del sistema.
* Simplificar las pruebas de cada componente.
* Favorecer futuras modificaciones y extensiones.

Esta arquitectura es ideal para el contexto actual del proyecto, porque 
permite mantener una estructura clara y organizada a medida que el sistema agrega nuevas funcionalidades.

---

## Complemento Arquitectónico: Event-Driven

### Descripción

Como complemento a la arquitectura principal, se propone incorporar un enfoque orientado a eventos para aquellos procesos que pueden ejecutarse de forma asíncrona.

### Procesos considerados

* Notificaciones al cliente.
* Preaprobaciones.
* Evaluación de riesgo.
* Firma digital.
* Desembolso.

### Justificación

Este enfoque va a permitir desacoplar componentes y mejorar el
 sistema frente a fallas parciales o temporales de servicios externos.

Entre sus beneficios destacan:

* Mayor tolerancia a fallos.
* Mejor desacoplamiento entre procesos.
* Escalabilidad para operaciones independientes.
* Posibilidad de reintentos automáticos.

## Flujo de ejemplo

1. Se crea una solicitud de crédito.
2. El sistema publica el evento `SolicitudCreada`.
3. Un componente de evaluación consume el evento y calcula el riesgo asociado.
4. El componente de notificaciones informa el resultado al cliente.

Si uno de los consumidores presenta falla, el resto del sistema puede continuar operando de manera normal mientras se reintenta el procesamiento del evento.

---

**⬅️ Volver a:** [[Hito_2]]
