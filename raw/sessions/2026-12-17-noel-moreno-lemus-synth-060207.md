---
tipo: session-digest
dev: Noel Moreno Lemus
repo: synth
branch: -
fecha: 2026-12-17T060207Z
sesion: 8772ef99-8e4d-45ab-8c51-e2e7e98172d7
motivo_cierre: other
---

## Decisiones
- En el EDA de Olist (Company EDA Kit 0.8.16, Python 3.12.8), una entrega es "tarde" solo si llega en un día calendario posterior a la fecha prometida. Comparar timestamps da 7.826 tardías en vez de 6.534 (6,7731%), porque cuenta 1.292 entregas hechas el mismo día prometido.
- La métrica de retraso usa solo órdenes entregadas con fecha real y fecha prometida (96.470 de 96.478).
- Items, payments y reviews se agregan por orden antes del join. El join directo infla 99.441 órdenes a 119.143 filas.
- El plugin se instaló verificando `SHA256SUMS`, con `--require-hashes` para `requirements.txt` y `--no-deps` para el wheel, por integridad de la cadena de suministro.
- El pipeline se detuvo tras diagnósticos para aprobación humana explícita antes de la fase de investigación.

## Aprendizajes
- El flag `CRITICAL temporal_data_leakage` del motor es probablemente un falso positivo aquí: es natural que la fecha de entrega sea posterior a la de compra. Queda abierto si la regla genérica debe excluir ese caso.
- El P90 del desfase frente a la promesa es -2 días sobre todas las entregas elegibles y 22 días solo sobre las tardías. Hay que indicar siempre la población al citarlo.
- Anomalías sin explicar: 166 órdenes con entrega al carrier antes de la compra y 23 con entrega al cliente antes de la entrega al carrier.
- El run está en `eda_runs/20261215_eda`. El transcript disponible se corta durante la reconciliación monetaria, así que no se vieron las hipótesis controladas por confusores ni las recomendaciones.
