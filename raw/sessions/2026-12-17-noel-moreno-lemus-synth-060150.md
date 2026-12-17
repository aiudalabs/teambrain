---
tipo: session-digest
dev: Noel Moreno Lemus
repo: synth
branch: -
fecha: 2026-12-17T060150Z
sesion: 4b3313d4-4c81-4343-80ec-ca530c929a89
motivo_cierre: other
---

## Decisiones
- En Company EDA Kit (plugin para Claude Code y Codex) se mantiene la aprobación humana de `AGENTS.md` para investigaciones con datos reales. Las pruebas autónomas de punta a punta se hacen solo con datos sintéticos.
- El dominio Olist se infiere de la estructura de las tablas, no del nombre de carpeta ni de pistas en el prompt, para que baste "Haz un EDA" (v0.8.17). Tablas desconocidas reciben análisis genérico. Si faltan archivos requeridos de Olist, el motor se detiene y lo explica.
- Toda cifra reportada sale del motor determinista, con referencias verificables.
- Una columna binaria permite proponer una tasa, pero no llamarla KPI de negocio (p. ej. churn) sin contexto de negocio.
- La respuesta verificada del motor incluye los agregados y sus referencias.
- La capacidad del producto se sigue en `docs/eda-capabilities.md`, con IDs de actividad permanentes y baseline v0.7.2.

## Bugs resueltos
- Regresión en la suite completa → el dominio se contaba dos veces cuando se pasaba explícitamente → corregido. No se confirmó que la suite completa terminara después del fix.
- Codex verificaba la corrida pero reportaba cifras como no disponibles → la respuesta verificada no traía los agregados → se incluyeron agregados y referencias en esa respuesta.

## Aprendizajes
- Un prompt de prueba que dicta todo el plan de análisis no valida la autonomía del producto. Probar con una petición mínima.
- v0.8.17 se verificó en Claude con sintéticos en dos mensajes (petición y aprobación). Con Olist real se detuvo en el gate de revisión, como se esperaba.
- Pendientes: el resumen en chat puede omitir hipótesis del reporte (citó 4 de 6), Claude Code y Codex aún requieren reintentos guiados, y la validación en GitHub Copilot está bloqueada por una política de acceso.
- El ahorro de tiempo frente a un analista humano y la gobernanza para autonomía sin aprobación no están demostrados. La madurez de ~60% es autoestimada.
- La limpieza de las carpetas `artifacts*` en la raíz solo se había iniciado.
