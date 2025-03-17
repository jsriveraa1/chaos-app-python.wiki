# Introducción

Para dar inicio a la presentación de los diferentes experimentos realizados, lo primero sera la presentación del servicio realizado en lenguaje de programación Python, utilizando Flask, la cual tiene dos operaciones o APIS muy sencillas:

## Servicios disponibles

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

## Atributos de la Infraestructura implementada

La insfraestructura implementada se compone de un servicio, el cual tiene una tarea con replicación, es decir son dos tareas, con la siguiente configuración:

| Atributo   | Capacidad                                       |
|-------------|-------------------------------------------------|
| CPU      | 0.25 vCPU                                             |
| Memory    | 1 GB                                      |

***

# Experimento de Disponibilidad

Se realiza este primer experimento para tomar como referencia o base:

## Descripción del experimento

| FUENTE              | Usuarios                                                                                                                                               |
|---------------------|--------------------------------------------------------------------------------------------------------------------|
| Estimulo            | Aumento repentino en la concurrencia debido a una hora de alta transaccionalidad                                                                                  |
| Artefacto           | chaos-app-python                                                                                                                                       |
| Ambiente            | Sistema en operación normal                                                                                                                            |
| Respuesta |  El servicio debería responder de forma satisfactoria y asegurar un rendimiento optimo cuando ya se supere los 30 usuarios concurrentes | 

Para este escenario se definio el siguiente experimento:

[Experimento base](https://github.com/jsriveraa1/chaos-app-python/blob/main/experiments/experiment-normal/experiment-normal.json)

## Escenario de la hipótesis

| Atributo    |                                        |
|-------------|----------------------------------------|
| Tareas utilizadas en la prueba | 2                   |
| Servicio de ECS degradado    | No                    |
| Tareas detenidas    | 0                    |
| Número minimo VU    | 10 VU                          |
| Número máximo VU    | 100 VU                         |
| Tiempo de la prueba | 25 s                           |

## Resultado
[Resultado experimento base](https://github.com/jsriveraa1/chaos-app-python/tree/main/experiments/experiment-normal)

Analisis del resultado:
* El resultado del experimento es lo esperado, sin embargo validando los logs de respuesta se encuentra que la latencia esta elevada y puede perjudicar al sistema en situaciones con un pico más elevado, incluso cuando ocurran inconvenientes o errores con la insfraestructura.

[Se genera reporte en HTML utilizando chaos report](https://github.com/jsriveraa1/chaos-app-python/blob/main/experiments/experiment-normal/report.html)

***


# Experimento de Recuperación de fallos

## Descripción del experimento

| FUENTE              | Usuarios                                                                                                                                               |
|---------------------|--------------------------------------------------------------------------------------------------------------------|
| Estimulo            | Caida repentino en una hora con alta concurrencia debido a una hora de alta transaccionalidad                                                                                  |
| Artefacto           | chaos-app-python                                                                                                                                       |
| Ambiente            | Sistema en medio de fallos                                                                                                                            |
| Respuesta | El sistema ajusta dinámicamente sus recursos computacionales tras la perdida de una tarea en el cluster definido para atender las operaciones |
| Estimación | Se espero que en máximo 15 segundos se genere automaticamente una nueva tarea |

Para este escenario se definió el siguiente experimento:

[Experimento de recuperación de fallos](https://github.com/jsriveraa1/chaos-app-python/blob/main/experiments/experiment-recuperacion/experiment-recuperacion.json)

## Escenario de la hipótesis

| Atributo    |                                        |
|-------------|----------------------------------------|
| Tareas utilizadas en la prueba | 2                   |
| Servicio de ECS degradado    | Si                    |
| Tareas detenidas    | 1                    |
| Número minimo VU    | 100 VU                          |
| Número máximo VU    | 1000 VU                          |
| Tiempo de la prueba | 30 s                           |

Se tienen dos tareas disponibles y activas
![image](https://github.com/user-attachments/assets/1e7e4776-bb84-4213-abcd-c0b99956f41f)

Al validar lo reportado por el experimento podemos ver:
![image](https://github.com/user-attachments/assets/cc6477b2-6687-4fdd-abb0-e5530e8774d1)

Con el siguiente JSON de chaos toolkitaws, realiza el apagado de una tarea aleatoriamente:

![image](https://github.com/user-attachments/assets/c3674369-475a-4436-ab32-0054a4e5973c)

Se desactiva el 50%: 
![image](https://github.com/user-attachments/assets/10887fa8-bcd2-4c99-8836-0de6c1f82f81)

Inicio de una nueva tarea:
![image](https://github.com/user-attachments/assets/07b69f83-eb2b-49cb-9803-cc84698adf4e)

Con el siguiente JSON de chaos-toolkitaws, se realiza la validación de la cantidad de tareas corriendo (running):
![image](https://github.com/user-attachments/assets/5f18a61e-88f4-42fa-8be3-b6f106edad27)

## Resultado
```console
Al validar la hipotesis la herramienta nos genera el siguiente error debido a que no se cumple con los esperado
[2025-03-17 07:30:51 INFO] Probe: validacion de la cantidad de tareas del servicio
[2025-03-17 07:30:51 CRITICAL] Steady state probe 'validacion de la cantidad de tareas del servicio' is not in the given tolerance so failing this experiment
[2025-03-17 07:30:51 INFO] Let's rollback...
```
[Resultados experimento de recuperación de fallos](https://github.com/jsriveraa1/chaos-app-python/tree/main/experiments/experiment-recuperacion)

## Analisis del resultado
* [La hipótesis no se cumple](https://github.com/jsriveraa1/chaos-app-python/wiki/Log-consola-CHAOS) debido a la recuperación de la tarea detenida no es la ideal de acuerdo al tiempo propuesto.
* El tiempo promedio de respuesta de las solicitudes aumento significativamente cuando en el servicio ECS quedo con una sola tarea.

## Mejora sugerida
* Configurar AutoScaling en ECS con la finalidad de escalar dinámicamente según la carga, adicional permite definir políticas de escalado como por ejemplo por uso de CPU, memoria, horas picos, etc ... y por ultimo me permite maneja desiredCount de acuerdo a la demanda.

***
 
# Experimento de carga

## Descripción del experimento

| FUENTE              | Usuarios                                                                                                                                               |
|---------------------|--------------------------------------------------------------------------------------------------------------------|
| Estimulo            | Caida repentina del 50% de las tareas de un servicio ECS en un tiempo de alta transaccionalidad                                                                                  |
| Artefacto           | chaos-app-python                                                                                                                                       |
| Ambiente            | Sistema en medio de fallos                                                                                                                            |
| Respuesta | El debe responder satisfactoriamente en momentos de alta transaccionalidad con el 50% de sus tareas activas |
| Estimación | Se espero que en máximo 6 segundos se de por atendido cada solicitud |

Para este escenario se definió el siguiente experimento:

[Experimento de carga](https://github.com/jsriveraa1/chaos-app-python/blob/main/experiments/experiment-load/v2/experiment-k6.json)

## Escenario de la hipótesis

| Atributo    |                                        |
|-------------|----------------------------------------|
| Tareas utilizadas en la prueba | 1                   |
| Servicio de ECS degradado    | Si                    |
| Tareas detenidas    | 1                              |
| Número minimo VU    | 10 VU                          |
| Número máximo VU    | 100 VU                         |
| Tiempo de la prueba | 30 s                           |

Durante la ejecución de la prueba se valida que chaos-toolkitaws realice satisfactoriamente la actualización del servicio y ahora solo trabaje con una sola tarea, realizando la detención de la tarea sobrante, para esto se utilizo el siguiente JSON:
![image](https://github.com/user-attachments/assets/d435c13b-d842-442a-b044-51a3f87e09b4)

![image](https://github.com/user-attachments/assets/1ab04993-ea35-469b-935e-fa0afa83d767)

Se valida la disminución del 50% de las tareas.
![image](https://github.com/user-attachments/assets/e0c551df-4046-46ec-b36b-3b845fb3663b)

## Resultado

[Resultados del experimento de carga](https://github.com/jsriveraa1/chaos-app-python/tree/main/experiments/experiment-load/v2)

## Analisis de resultado

![image](https://github.com/user-attachments/assets/1769a069-32a6-4cf6-8ae8-095ccf0bc69f)

Resultados tomados de [k6-10vus.log](https://github.com/jsriveraa1/chaos-app-python/blob/main/experiments/experiment-normal/k6-10vus.log), [k6-test-10uv.log](https://github.com/jsriveraa1/chaos-app-python/blob/main/experiments/experiment-load/v2/k6-test-10uv.log), [k6-100vus.log](https://github.com/jsriveraa1/chaos-app-python/blob/main/experiments/experiment-normal/k6-100vus.log) y [k6-test-100uv.log](https://github.com/jsriveraa1/chaos-app-python/blob/main/experiments/experiment-load/v2/k6-test-100uv.log)

Debido a los resultados y de acuerdo a la hipótesis la herramienta echos muestra el error el log,
```console
[2025-03-17 07:50:57 INFO] Steady state hypothesis: Consumo del servicio /operation
[2025-03-17 07:50:57 INFO] Probe: validacion de una duracion de respuesta inferior a 6s para 10uv concurrente
[2025-03-17 07:50:57 CRITICAL] Steady state probe 'validacion de una duracion de respuesta inferior a 6s para 10uv concurrente' is not in the given tolerance so failing this experiment
```
[Reporte en html de la hipótesis y su ejecución](https://github.com/jsriveraa1/chaos-app-python/blob/main/experiments/experiment-load/v2/report.html)

## Mejoras sugeridas
* Configurar AutoScaling en ECS con la finalidad de escalar dinámicamente según la carga, adicional permite definir políticas de escalado como por ejemplo por uso de CPU, memoria, horas picos, etc ... y por ultimo me permite maneja desiredCount de acuerdo a la demanda.
* Complementando la mejora anterior configurar alarmas con CloudWatch seria una buena idea para notificar tiempos de respuesta de las API altos para ajustar si es necesario.
* Usar [Circut breaker](https://medium.com/geekculture/design-patterns-for-microservices-circuit-breaker-pattern-276249ffab33) a nivel de mejorar la arquitectura de Software con el fin de evitar que un servidor que esta fallando le sigan llegando peticiones y reducir la carga al sistema.

## Conclusiones
* El uso de Ingeniera del Caos usando herramientas como chaos genera empatía con escenarios de falla, agregando el caos como un excelente complemento para la visión de un nuevo sistema o proyecto, incluso de los ya existentes, al momento de estimar, medir y realizar diseños de las arquitecturas de insfraestructura como también de software.
* Visualizando entornos retadores donde el caos predomina podemos ser capaces que nuestra insfraestructura sea capaz de reaccionar automáticamente a los fallos, disminuyendo la indisponibilidad, pero para esto la observabilidad es importante para identificar errores de manera rapida. 