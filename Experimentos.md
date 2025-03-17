Para dar inicio a la presentación de los diferentes experimentos realizados, lo primero sera la presentación del servicio realizado en lenguaje de programación Python, utilizando Flask, la cual tiene dos operaciones o APIS muy sencillas:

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
| Descripción | Permite realizar una operación semejante a las que observamos en la vida real, se desarrollo con el fin de agregar un retraso dinamico de entre 0 a 5s, permitiendo simular trafico real en momentos de alta concurrencia o procesamiento. |
| Parametros  | N/A                                             |

La insfraestructura implementada se compone de un servicio, el cual tiene una tarea con replicación, es decir son dos tareas, con la siguiente configuración:

| Atributo   | Capacidad                                       |
|-------------|-------------------------------------------------|
| CPU      | 0.25 vCPU                                             |
| Memory    | 1 GB                                      |


***

# Experimento de Disponibilidad

Se realiza este primer experimento para tomar como referencia o base:


| FUENTE              | Usuarios                                                                                                                                               |
|---------------------|--------------------------------------------------------------------------------------------------------------------|
| Estimulo            | Aumento repentino en la concurrencia debido a una hora de alta transaccionalidad                                                                                  |
| Artefacto           | chaos-app-python                                                                                                                                       |
| Ambiente            | Sistema en operación normal                                                                                                                            |
| Respuesta |  El servicio debería responder de forma satisfactoria y asegurar un rendimiento optimo cuando ya se supere los 30 usuarios concurrentes | 

Para este escenario se definio el siguiente experimento:

**AGREGAR LINK DEL EXPERIMENTO EN CONDICIONES NORMALES **

| Atributo    |                                        |
|-------------|----------------------------------------|
| Tareas utilizadas en la prueba | 2                   |
| Servicio de ECS degradado    | No                    |
| Tareas detenidas    | 0                    |
| Número minimo VU    | 20 VU                          |
| Número máximo VU    | 50 VU                          |
| Tiempo de la prueba | 25 s                           |

Analisis del resultado:
* El resultado del experimento es lo esperado, sin embargo validando los logs de respuesta se encuentra que la latencia esta elevada y puede perjudicar al sistema en situaciones con un pico más elevado, incluso cuando ocurran inconvenientes o errores con la insfraestructura.


***


# Experimento de Escalabilidad

| FUENTE              | Usuarios                                                                                                                                               |
|---------------------|--------------------------------------------------------------------------------------------------------------------|
| Estimulo            | Caida repentino en una hora con alta concurrencia debido a una hora de alta transaccionalidad                                                                                  |
| Artefacto           | chaos-app-python                                                                                                                                       |
| Ambiente            | Sistema con fallos en medio de sus operaciones cotidianas                                                                                                                            |
| Respuesta | El sistema ajusta dinamicamente sus recursos computacionales tras la perdida de una tarea en el cluster definido para atender las operaciones |

Para este escenario se definio el siguiente experimento:

**AGREGAR LINK DEL EXPERIMENTO EN CONDICIONES ECS CON EL 50% Y ESCALAMIENTO **

| Atributo    |                                        |
|-------------|----------------------------------------|
| Tareas utilizadas en la prueba | 2                   |
| Servicio de ECS degradado    | Si                    |
| Tareas detenidas    | 1                    |
| Número minimo VU    | 20 VU                          |
| Número máximo VU    | 50 VU                          |
| Tiempo de la prueba | 10 s                           |

Se tienen dos tareas disponibles y activas
![image](https://github.com/user-attachments/assets/1e7e4776-bb84-4213-abcd-c0b99956f41f)

Con el siguiente JSON de chaos toolkitaws, realiza el apagado de una tarea aleatoriamente:

![image](https://github.com/user-attachments/assets/c3674369-475a-4436-ab32-0054a4e5973c)

Se desactiva el 50%: 
![image](https://github.com/user-attachments/assets/10887fa8-bcd2-4c99-8836-0de6c1f82f81)

Inicio de una nueva tarea:
![image](https://github.com/user-attachments/assets/07b69f83-eb2b-49cb-9803-cc84698adf4e)

**MOSTRAR RESULTADOS DEL EXPERIMENTO DE ESCALABILIDAD**

Analisis del resultado:
* Con gran rapidez se realiza la recuperación de las tareas asignadas, sin embargo, la latencia sigue mostrando número más elevados.