### Experimento de escalabilidad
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