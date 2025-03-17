# Experimentos

Para dar inicio a la presentación de los diferentes experimentos realizados, lo primero sera la presentación de la aplicación realizada en lenguaje de programación Python, la cual tiene dos operaciones o APIS muy sencillas:

| Operación   | Salud                                           |
|-------------|-------------------------------------------------|
| Método      | GET                                             |
| Endpoint    | /                                               |
| Descripción | Permite validar el estado de salud del servicio |
| Parametros  | N/A                                             |

| Operación   | Simulador                                       |
|-------------|-------------------------------------------------|
| Método      | GET                                             |
| Endpoint    | /operation                                      |
| Descripción | Permite realizar una operación semejante a la que observamos en la vida real, se desarrollo con el fin de agregar un retraso dinamico de entre 0 a 5s, permitiendo simular trafico real en momentos de alta concurrencia o procesamiento. |
| Parametros  | N/A                                             |


# Experimento de Disponibilidad

Como inicio se realiza un experimento base para tomar una referencia.


| FUENTE              | Usuarios                                                                                                                                               |
|---------------------|--------------------------------------------------------------------------------------------------------------------|
| ESTIMULO            | Aumento repentino en la concurrencia debido a una hora de alta transaccionalidad                                                                                  |
| ARTEFACTO           | chaos-app-python                                                                                                                                       |
| AMBIENTE            | Sistema en operación normal                                                                                                                            |
| Respuesta           | El sistema es capaz de soportar con la infraestructura actual un aumento en la demanda de peticiones, garantizando un rendimiento optimo en un momento de alta actividad  |
| Medida de respuesta | Debe suceder en menos de 3 segundos |


Se tienen dos tareas disponibles y activas
![image](https://github.com/user-attachments/assets/1e7e4776-bb84-4213-abcd-c0b99956f41f)

Se desactiva el 50% 
![image](https://github.com/user-attachments/assets/10887fa8-bcd2-4c99-8836-0de6c1f82f81)

# Experimento de Escalabilidad
El sistema ajusta dinamicamente sus recursos computacionales segun la demanda actual, garantizando un rendimiento optimo en momento de alta actividad
