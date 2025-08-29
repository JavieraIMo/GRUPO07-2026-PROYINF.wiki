## Modelo de Dominio – Préstamo de Consumo Digital
Este diagrama representa el modelo de dominio definido para el proyecto, muestra como se relacionan los distintos elementos que intervienen en el proceso, desde que un cliente simula un préstamo hasta que paga las cuotas correspondientes.
### Análisis
El modelo muestra el ciclo que se sigue al pedir un préstamo de consumo digital:
> El cliente realiza simulaciones (0, 1 o múltiples), envía una solicitud, se evalúa el riesgo, se genera el préstamo con los documentos correspondientes (contrato y pagaré), se desembolsa el dinero y al final se gestionan las cuotas y los pagos.
> Además del flujo anterior principal, se han incluido entidades de referencia como la moneda, estado, tasa de interés y el scoring de riesgo, que permiten estandarizar la información dentro de todos el sistema.


![alt](https://github.com/user-attachments/assets/af70bc78-129c-403e-8469-8e40a156ae0a)