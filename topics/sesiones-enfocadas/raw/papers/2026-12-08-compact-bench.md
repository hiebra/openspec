---
title: "CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks (Chen et al., 2026)"
source: "https://arxiv.org/abs/2611.25673"
type: papers
ingested: 2026-12-08
tags: [context-compaction, coding-agents, swe-bench, handoff, failure-analysis]
summary: "Parte de 200 tareas que el ejecutor resolvía tres veces de tres, compacta el historial al 10 % en un punto intermedio y mide si el mismo ejecutor termina la tarea. La exactitud media tras compactar es del 56,7 % (68,5 % con el mejor compactador). En programación va del 66,7 % al 81,2 %, y el estado del repositorio sin historial ya sostiene entre el 58,1 % y el 71,9 %."
---

# CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks

> Jiayi Chen, Lizhe Chen, Yujia Chen et al. (Fudan University; Hunyuan Team, Tencent; SIGS, Tsinghua University). 19 de noviembre de 2026 (v1). Preprint en arXiv (cs.AI), sin campo «Comments»: revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/abs/2611.25673.

## Qué se midió

- 200 tareas que el ejecutor resolvió en tres de tres ejecuciones: 79 de BrowseComp (búsqueda), 96 de SWE-bench Verified (programación) y 25 de CompanyBench (interno).
- Ejecutor: Claude Opus 4.8 en BrowseComp y SWE-bench; GPT-5.5 Codex en CompanyBench.
- Se corta la trayectoria de referencia al 25, 50 o 75 %; uno de 12 modelos compacta el historial al 10 % de sus caracteres y el ejecutor continúa con ese resumen desde el estado del entorno, con las acciones que quedaban. Tres continuaciones.
- Compactadores: Claude Opus 5, GPT-5.6-Sol, Gemini 3.8 Flash, Gemini 3.1 Pro Preview, Kimi K3, DeepSeek V4 Pro, HY3, GLM 5.3 Flash, GLM 5.2, Qwen 3.8 Flash, Qwen 3.7 Plus y Doubao Seed 2.1 Pro.
- Tamaños: trayectorias de 8,8K tokens de media en SWE-bench; el historial que se compacta en programación va de 2,3K a 5,5K tokens.

## Resultados

- Exactitud tras compactar (Tabla 2): global del 46,0 al 68,5 %, media 56,7 %; programación del 66,7 % (Qwen 3.7 Plus) al 81,2 % (Claude Opus 5).
- Por corte (25 / 50 / 75 %), media de los 12: programación 64,0 / 72,7 / 86,1 %; búsqueda 52,9 / 42,6 / 34,6 %.
- Programación sin historial ni resumen, solo con el repositorio en el corte: 66,7 / 58,1 / 71,9 %. Desde el repositorio inicial: 48,5 / 35,5 / 15,6 %.
- Cita literal: «Even Claude Opus 5, the strongest model, achieves only 68.5% overall post-compaction accuracy, compared with 56.7% on average, confirming that working-context compaction remains substantially lossy.» (§1).

## Qué dice sobre la thesis

- **Mecanismo:** ninguno: mide la pérdida al sustituir el historial por un resumen. Los autores concluyen que la cantidad de historial no basta para explicar la dificultad.
- **Dirección:** matiza. Compactar a mitad de un objetivo pierde información; pero en programación gran parte del estado vive en el repositorio, y una continuación sin historial lo aprovecha.
- **Relevancia:** directa en las 96 tareas de programación.
- Dónde estaba la información útil: en programación, sobre todo en el repositorio, que cualquier sesión nueva lee; en búsqueda, solo en el historial. El resumen no añade nada al 25 % (64,0 frente a 66,7 %) y sí después.

## Límites

- De los autores: no hay sección de límites.
- Míos: historiales de programación muy cortos; retención del 10 % agresiva; el tope de acciones impide recuperarse explorando; línea base del 100 % por selección, sin control que continúe con el historial íntegro bajo el mismo tope.

## Credibilidad

- **Nivel:** media.
- Preprint. Firman Fudan, Tencent y Tsinghua; HY3, modelo de Tencent, está entre los evaluados y no encabeza la tabla.
