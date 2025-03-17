### Experimento de escalabilidad
```console
[2025-03-17 07:10:27 INFO] Validating the experiment's syntax
[2025-03-17 07:10:27 INFO] Experiment looks valid
[2025-03-17 07:10:27 INFO] Running experiment: Es posible que en menos de 15s sea posible recuperar las tareas que han sido perdidas o eliminadas de nuestro servicio ECS?
[2025-03-17 07:10:27 INFO] Steady-state strategy: default
[2025-03-17 07:10:27 INFO] Rollbacks strategy: default
[2025-03-17 07:10:27 INFO] Steady state hypothesis: Validacion del impacto de disminuir los recursos de un servicio
[2025-03-17 07:10:27 INFO] Probe: respuesta-estado-inicial
[2025-03-17 07:10:30 INFO] Probe: validacion de la cantidad de tareas del servicio
[2025-03-17 07:10:30 INFO] Steady state hypothesis is met!
[2025-03-17 07:10:30 INFO] Playing your experiment's method now...
[2025-03-17 07:10:30 INFO] Action: peticiones-masivas-100vus-durante-5s
[2025-03-17 07:10:30 INFO] Stressing the endpoint "http://chaos-application-lb-1919189739.us-east-1.elb.amazonaws.com/operation" with 100 VUs for 5s.
[2025-03-17 07:11:06 INFO] Stressing completed.
[2025-03-17 07:11:06 INFO] Logged K6 output to k6-100vus-5s.log.
[2025-03-17 07:11:06 INFO] Action: stop-task
[2025-03-17 07:11:07 INFO] Action: peticiones-masivas-100vus-durante-10s
[2025-03-17 07:11:07 INFO] Stressing the endpoint "http://chaos-application-lb-1919189739.us-east-1.elb.amazonaws.com/operation" with 100 VUs for 10s.
[2025-03-17 07:11:47 INFO] Stressing completed.
[2025-03-17 07:11:47 INFO] Logged K6 output to k6-100vus-10s.log.
[2025-03-17 07:11:47 INFO] Steady state hypothesis: Validacion del impacto de disminuir los recursos de un servicio
[2025-03-17 07:11:47 INFO] Probe: respuesta-estado-inicial
[2025-03-17 07:11:53 ERROR]   => failed: activity took too long to complete
[2025-03-17 07:11:53 WARNING] Probe terminated unexpectedly, so its tolerance could not be validated
[2025-03-17 07:11:53 CRITICAL] Steady state probe 'respuesta-estado-inicial' is not in the given tolerance so failing this experiment
[2025-03-17 07:11:53 INFO] Experiment ended with status: deviated
[2025-03-17 07:11:53 INFO] The steady-state has deviated, a weakness may have been discovered
```