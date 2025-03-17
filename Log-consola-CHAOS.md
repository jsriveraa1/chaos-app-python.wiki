### Experimento de recuperación de fallos
```console
[2025-03-17 07:30:08 INFO] Validating the experiment's syntax
[2025-03-17 07:30:08 INFO] Experiment looks valid
[2025-03-17 07:30:08 INFO] Running experiment: Es posible que en menos de 15s sea posible recuperar las tareas que han sido perdidas o eliminadas de nuestro servicio ECS?
[2025-03-17 07:30:08 INFO] Steady-state strategy: default
[2025-03-17 07:30:08 INFO] Rollbacks strategy: default
[2025-03-17 07:30:08 INFO] Steady state hypothesis: Validacion del impacto de disminuir los recursos de un servicio
[2025-03-17 07:30:08 INFO] Probe: respuesta-estado-inicial
[2025-03-17 07:30:09 INFO] Probe: validacion de la cantidad de tareas del servicio
[2025-03-17 07:30:09 INFO] Steady state hypothesis is met!
[2025-03-17 07:30:09 INFO] Playing your experiment's method now...
[2025-03-17 07:30:09 INFO] Action: peticiones-masivas-100vus-durante-5s
[2025-03-17 07:30:09 INFO] Stressing the endpoint "http://chaos-application-lb-1919189739.us-east-1.elb.amazonaws.com/" with 100 VUs for 5s.
[2025-03-17 07:30:15 INFO] Stressing completed.
[2025-03-17 07:30:15 INFO] Logged K6 output to k6-100vus-5s.log.
[2025-03-17 07:30:15 INFO] Action: stop-task
[2025-03-17 07:30:16 INFO] Action: peticiones-masivas-1000vus-durante-20s
[2025-03-17 07:30:16 INFO] Stressing the endpoint "http://chaos-application-lb-1919189739.us-east-1.elb.amazonaws.com/" with 1000 VUs for 20s.
[2025-03-17 07:30:51 INFO] Stressing completed.
[2025-03-17 07:30:51 INFO] Logged K6 output to k6-1000vus-20s.log.
[2025-03-17 07:30:51 INFO] Steady state hypothesis: Validacion del impacto de disminuir los recursos de un servicio
[2025-03-17 07:30:51 INFO] Probe: respuesta-estado-inicial
[2025-03-17 07:30:51 INFO] Probe: validacion de la cantidad de tareas del servicio
[2025-03-17 07:30:51 CRITICAL] Steady state probe 'validacion de la cantidad de tareas del servicio' is not in the given tolerance so failing this experiment
[2025-03-17 07:30:51 INFO] Let's rollback...
[2025-03-17 07:30:51 INFO] No declared rollbacks, let's move on.
[2025-03-17 07:30:51 INFO] Experiment ended with status: deviated
[2025-03-17 07:30:51 INFO] The steady-state has deviated, a weakness may have been discovered
```

### Experimento de carga

```console
[2025-03-17 07:50:06 INFO] Validating the experiment's syntax
[2025-03-17 07:50:06 INFO] Experiment looks valid
[2025-03-17 07:50:06 INFO] Running experiment: Cual es impacto en la duración de las solicitudes de un servicio ECS al eliminar el 50% de sus tareas y aumentar la demanda de solicitudes ?
[2025-03-17 07:50:06 INFO] Steady-state strategy: default
[2025-03-17 07:50:06 INFO] Rollbacks strategy: default
[2025-03-17 07:50:06 INFO] Steady state hypothesis: Consumo del servicio /operation
[2025-03-17 07:50:06 INFO] Probe: validacion de una duracion de respuesta inferior a 6s para 10uv concurrente
[2025-03-17 07:50:06 INFO] Probe: validacion de una duracion de respuesta inferior a 6s para 100uv concurrente
[2025-03-17 07:50:06 INFO] Steady state hypothesis is met!
[2025-03-17 07:50:06 INFO] Playing your experiment's method now...
[2025-03-17 07:50:06 INFO] Action: update-desired-count
[2025-03-17 07:50:07 INFO] Action: run-script
[2025-03-17 07:50:07 INFO] Running /Users/juanse/Documents/Projects/chaos/chaos-app-python/api-test.js
[2025-03-17 07:50:26 INFO] Action: run-script
[2025-03-17 07:50:26 INFO] Running /Users/juanse/Documents/Projects/chaos/chaos-app-python/api-test.js
[2025-03-17 07:50:57 INFO] Steady state hypothesis: Consumo del servicio /operation
[2025-03-17 07:50:57 INFO] Probe: validacion de una duracion de respuesta inferior a 6s para 10uv concurrente
[2025-03-17 07:50:57 CRITICAL] Steady state probe 'validacion de una duracion de respuesta inferior a 6s para 10uv concurrente' is not in the given tolerance so failing this experiment
[2025-03-17 07:50:57 INFO] Let's rollback...
[2025-03-17 07:50:57 INFO] No declared rollbacks, let's move on.
[2025-03-17 07:50:57 INFO] Experiment ended with status: deviated
[2025-03-17 07:50:57 INFO] The steady-state has deviated, a weakness may have been discovered
```