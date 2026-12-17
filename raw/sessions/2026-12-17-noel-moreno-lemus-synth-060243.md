---
tipo: session-digest
dev: Noel Moreno Lemus
repo: synth
branch: -
fecha: 2026-12-17T060243Z
sesion: 2fdd5332-559b-45b5-a327-1238cee70a12
motivo_cierre: other
---

## Decisiones
- En `company-eda-kit`, etapas del workflow, aprobación humana y filtros aprobados se hacen cumplir en el motor Python. Las instrucciones de skills no bastan: el LLM o llamadas directas al CLI pueden saltárselas.
- Los conteos mostrados llevan referencia de evidencia y fingerprint SHA-256, y se recalculan de forma independiente con DuckDB, para poder probar cada cifra.
- La interfaz principal es conversacional y el CLI es infraestructura de ejecución. Los ejemplos de uso deben incluir prompts para harnesses (Claude Code, Codex, Copilot).
- Comparaciones de tasas son descriptivas por defecto. Se retiene la significancia si la independencia no está confirmada, los grupos son pequeños o hay claves repetidas.
- Diferencias crudas y ajustadas por confusores se calculan sobre las mismas filas comparables.
- Hipótesis se priorizan con reglas visibles (inversión de signo, tamaño del cambio, cobertura).
- Una corrida asistida se marca para revisión de calidad, aunque sea más rápida, si omite problemas críticos o reproduce menos cifras.

## Aprendizajes
- Una cobertura total alta puede ocultar observaciones faltantes en un solo grupo: hay que verificar cobertura por grupo.
- Estado conocido: v0.2.0–v0.6.0 implementadas y empaquetadas con demos sintéticas. v0.7.0 pasó 37 tests de la suite más un test de intervalos sobre el paquete instalado, pero el transcript se corta antes del reporte final.
- Sin verificar: uso en vivo en otros harnesses, pilotos con datos reales y ahorro de tiempo frente a EDA manual.
- Pendiente: autorización por políticas para corridas autónomas, escalabilidad (materialización en memoria) y validación de privacidad por dominio.
