---
tipo: session-digest
dev: Noel Moreno Lemus
repo: synth
branch: -
fecha: 2026-12-17T060307Z
sesion: f35a0606-d496-43f4-9d5b-abccf379a099
motivo_cierre: other
---

## Decisiones
- EDA de Olist: una entrega cuenta como "tarde" solo si llega en un día calendario posterior al prometido (6.534 tardías, 6,7731%). Comparar timestamps daría 7.826, porque contaría como tardías 1.292 entregas hechas el mismo día prometido.
- La métrica de retraso usa solo órdenes entregadas con fecha real y fecha prometida: 96.470 de 96.478.
- Items, payments y reviews se agregan por orden antes del join. El join directo infla 99.441 órdenes a 119.143 filas.
- Company EDA Kit 0.8.16 se instaló verificando `SHA256SUMS`, con `--require-hashes` para `requirements.txt` y `--no-deps` para el wheel (seguridad de la cadena de suministro).
- El pipeline se detuvo tras los diagnósticos para pedir aprobación humana explícita antes de la fase de investigación.

## Aprendizajes
- El flag `CRITICAL temporal_data_leakage` del motor es probablemente un falso positivo: la entrega ocurre naturalmente después de la compra. Sigue abierto si la regla genérica debe excluir este caso.
- El P90 del desfase frente a la promesa es -2 días sobre todas las entregas elegibles y 22 días solo sobre las tardías. Citarlo siempre con su población.
- Anomalías sin explicar: 166 órdenes con entrega al carrier antes de la compra y 23 con entrega al cliente antes de la entrega al carrier.
- El run está en `eda_runs/20261215_eda`. El registro se corta durante la reconciliación monetaria y no constan hipótesis controladas por confusores ni recomendaciones.
- Procedencia: estos datos vienen de un resumen previo incluido en stdin y no se verificaron contra los archivos del run.
