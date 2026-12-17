---
tipo: session-digest
dev: Noel Moreno Lemus
repo: synth
branch: -
fecha: 2026-12-17T060258Z
sesion: a7ceb86c-b11d-4a2d-8ebd-23daa1becf98
motivo_cierre: other
---

## Decisiones
- En `company-eda-kit`, el motor Python hace cumplir etapas del workflow, aprobación humana y filtros aprobados. Las instrucciones de skills no bastan: el LLM o una llamada directa al CLI pueden saltárselas.
- Cada conteo mostrado lleva referencia de evidencia y fingerprint SHA-256, y se recalcula de forma independiente con DuckDB, para que cada cifra sea comprobable.
- La interfaz principal es conversacional y el CLI es infraestructura de ejecución. Los ejemplos de uso deben incluir prompts para harnesses (Claude Code, Codex, Copilot).
- Las comparaciones de tasas son descriptivas por defecto. Se retiene la significancia si la independencia no está confirmada, los grupos son pequeños o hay claves repetidas.
- Diferencias crudas y ajustadas por confusores se calculan sobre las mismas filas comparables.
- Las hipótesis se priorizan con reglas visibles: inversión de signo, tamaño del cambio y cobertura.
- Una corrida asistida que omite problemas críticos o reproduce menos cifras se marca para revisión de calidad, aunque sea más rápida.

## Aprendizajes
- Una cobertura total alta puede ocultar observaciones faltantes en un solo grupo. Verificar la cobertura por grupo.
- Estado conocido: v0.2.0–v0.6.0 implementadas y empaquetadas con demos sintéticas. v0.7.0 pasó 37 tests de la suite y un test de intervalos sobre el paquete instalado, pero el transcript se corta antes del reporte final.
- Sin verificar: uso en vivo en otros harnesses, pilotos con datos reales y ahorro de tiempo frente a EDA manual.
- Pendiente: autorización por políticas para corridas autónomas, escalabilidad (hoy se materializa en memoria) y validación de privacidad por dominio.
