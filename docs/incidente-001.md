# Incidente SRE 001

Fecha: 2026-12-13
Cluster: sre-lab
Kubernetes: v1.37.0
Aplicacion: hola-python-api

## Escenario
Eliminacion controlada de un pod.

## Resultado
- ReplicaSet recupero el pod eliminado.
- Deployment recuperado: 2/2.
- Endpoints actualizados: 2.
- API operativa despues del incidente.
- Recuperacion automatica.

## Metricas pendientes
- Tiempo exacto de recuperacion.
- Disponibilidad durante el incidente.
- Validacion de fallas de Liveness.

## Conclusion
Autorrecuperacion de pods validada.
