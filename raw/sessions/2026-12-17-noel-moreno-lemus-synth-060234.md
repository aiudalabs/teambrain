---
tipo: session-digest
dev: Noel Moreno Lemus
repo: synth
branch: -
fecha: 2026-12-17T060234Z
sesion: 0bcedac6-ad78-46a9-b7cc-108b85e27e56
motivo_cierre: other
---

## Decisiones
- Universal EDA Skills v0.3.0 se migró a SciSeal (repo privado `nmlemus/sciseal`, rama `chore/sciseal-foundation`).
- Los identificadores serializados quedan congelados y los bundles firmados no se tocan. El replay de bundles viejos con código cambiado falla por diseño, porque `code_inventory()` hashea los fuentes del paquete.
- v0.2.0 se importó como commit huérfano con tag: 15 de los 25 bundles históricos se produjeron con esa versión y sus hashes de código coinciden con ese tag.
- Los golden tests están fijados a un entorno de referencia (Python 3.12, pandas 3.1.2, numpy 2.5.5, scipy 1.18.1). `SCISEAL_REFERENCE_ENV=1` convierte un skip en fallo.
- Python 3.10 sigue en CI, con el pin vulnerable de pillow 12.3.0 excluido del audit. Falta que el usuario decida si quita 3.10 o acepta el riesgo.
- Con la Scientific Definition of Done de 12 puntos, ningún método se clasifica como `supported` (19 `implemented_tested`, 11 `experimental`, 13 `planned`).
- El usuario pausó M1 y repriorizó: primero EDA Agent Skills portables, deterministas y bottom-up, sin claves ni servicios remotos en el flujo por defecto. Firma, replay, MCP, registries y orquestación propia quedan diferidos.

## Bugs resueltos
- Ninguno confirmado en la parte visible de la sesión. Siguen pendientes 4 hallazgos de severidad alta de la revisión de Codex, entre ellos una correlación de Pearson igual a 1 calculada como ~0.632 y aun así marcada `validated`.

## Aprendizajes
- La comparación de v0.3.0 contra la versión migrada (851 archivos) no mostró diferencias inesperadas, pero eso no valida la corrección científica.
- `fg-data-profiling` requiere `pandas<3.0` (choca con el lockfile en pandas 3) y envía telemetría por defecto salvo que se defina `YDATA_PROFILING_NO_ANALYTICS`.
- Los skills aún no son independientes: varios hacia el mismo output sobrescriben `eda.json`, `hypothesis-generation` y `eda-review` no producen nada por sí solos, y los skills relacionales y el orquestador exigen clave de firma.
- CI estaba verde en `c6e4bfe`. No consta el resultado de CI del commit posterior de docs `510a6f7`.
