## Modelo de Dominio – Préstamo de Consumo Digital
Este diagrama representa el modelo de dominio definido para el proyecto, muestra como se relacionan los distintos elementos que intervienen en el proceso, desde que un cliente simula un préstamo hasta que paga las cuotas correspondientes.
### Descripción del Modelo
El modelo muestra el ciclo que se sigue al pedir un préstamo de consumo digital:
*  El cliente realiza simulaciones (0, 1 o múltiples), envía una solicitud, se evalúa el riesgo, se genera el préstamo con los documentos correspondientes (contrato y pagaré), se desembolsa el dinero y al final se gestionan las cuotas y los pagos.

*  Además del flujo principal, se han incluido entidades de referencia como la moneda, estado, tasa de interés y el scoring de riesgo, que permiten estandarizar la información dentro del sistema.


<img width="1368" height="987" alt="modelo_de_dominio" src="https://github.com/user-attachments/assets/fcf31296-b8d8-4672-82fa-53aa3ce318a3" />
