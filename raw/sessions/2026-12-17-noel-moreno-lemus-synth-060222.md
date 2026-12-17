---
tipo: session-digest
dev: Noel Moreno Lemus
repo: synth
branch: -
fecha: 2026-12-17T060222Z
sesion: 0e9601be-d7b9-425e-9c3c-81176d292b0f
motivo_cierre: other
---

## Decisiones
- En el EDA de Olist (Company EDA Kit 0.8.16, Python 3.12.8), una entrega cuenta como "tarde" solo si llega en un día calendario posterior a la fecha prometida: 6.534 tardías (6,7731%). Comparar timestamps da 7.826, porque marca como tardías 1.292 entregas hechas el mismo día prometido.
- La métrica de retraso usa solo órdenes entregadas que tienen fecha real y fecha prometida (96.470 de 96.478).
- Items, payments y reviews se agregan por orden antes del join. El join directo infla 99.441 órdenes a 119.143 filas.
- El plugin se instaló verificando `SHA256SUMS`, con `--require-hashes` para `requirements.txt` y `--no-deps` para el wheel, para proteger la cadena de suministro.
- El pipeline se detuvo tras los diagnósticos para pedir aprobación humana explícita antes de la fase de investigación.

## Aprendizajes
- El flag `CRITICAL temporal_data_leakage` del motor es probablemente un falso positivo aquí: la fecha de entrega es naturalmente posterior a la de compra. Queda abierto si la regla genérica debe excluir este caso.
- El P90 del desfase frente a la promesa es -2 días sobre todas las entregas elegibles y 22 días solo sobre las tardías. Indicar siempre la población al citarlo.
- Anomalías sin explicar: 166 órdenes con entrega al carrier antes de la compra y 23 con entrega al cliente antes de la entrega al carrier.
- El run está en `eda_runs/20261215_eda`. El transcript disponible se corta durante la reconciliación monetaria, así que no constan hipótesis controladas por confusores ni recomendaciones.
