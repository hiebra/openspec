---
title: "Benchmarks Are Surprisingly Compaction-Friendly (Salle et al., 2026)"
source: "https://arxiv.org/abs/2610.31778"
type: papers
ingested: 2026-12-08
tags: [context-compaction, coding-agents, context-length, instruction-following]
summary: "Agentes en OpenCode con cuatro modelos de frontera en tres benchmarks de horizonte largo, forzando la compactación entre 160K y 380K tokens. En los dos modelos con ventana de 1M el umbral no cambia la puntuación; GPT-5.3-Codex baja a 0,38 con 160K frente a cerca de 0,60 desde 260K en PaperBench. La compactación sí borra restricciones: 0,92 de 3 reglas en el primer resumen."
---

# Benchmarks Are Surprisingly Compaction-Friendly

> Jeanne Salle, Hardik Bhatnagar, Matthias Bethge et al. 22 de octubre de 2026 (v2, 20 de noviembre de 2026). Preprint de arXiv sin sede indicada; revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/html/2610.31778.

## Qué se midió

- Andamiaje fijo OpenCode. Modelos: Claude Opus 4.6 (ventana de 1M), GPT-5.4 (`gpt-5.4-2026-03-05`, 1.050K), GPT-5.3-Codex (400K) y Gemini 3.1 Pro Preview (1M).
- Tareas: PaperBench (3 artículos), ProgramBench (2 programas) y PostTrainBench; dos ejecuciones por configuración.
- Variable: tokens antes de compactar, de 160K a 380K, y cinco estrategias de compactación.
- Objetivos: uno por sesión, fijo, sin usuario. Aparte, 44 sesiones reales de SWE-chat con 269 restricciones de usuario; no se dice cuántos objetivos tenían.
- Métrica: puntuación del benchmark y reglas omitidas en cada resumen (juez LLM).

## Resultados

- Opus 4.6 y GPT-5.4 puntúan parecido en todos los umbrales, aunque con 160K los modelos GPT compactan de 15 a 28 veces por ejecución.
- GPT-5.3-Codex en PaperBench: 0,38 con 160K y cerca de 0,60 desde 260K.
- Ninguna estrategia supera al autorresumen.
- ProgramBench: de 3 reglas, el resumen omite 0,92 en la primera compactación y 1,93 en la décima. Por compactación: GPT-5.3-Codex 2,73, GPT-5.4 1,76, Opus 4.6 0,51.
- SWE-chat: se pierde el 19% de las restricciones; instrucciones de proceso 35,9%, exclusiones de alcance 36,8%, requisitos funcionales 6,2%.
- Las reglas omitidas se incumplieron después más a menudo (0,6% frente a 0,3% en ProgramBench; 29% frente a 19% en SWE-chat), sin significación (p=0,33 y p=0,28).
- Cita literal: «For the two 1M context models, the compaction threshold does not measurably affect the task performance» (Abstract).
- Cita literal: «the objective is fixed and given once, while the agent’s progress can persist on disk» (5 Discussion and conclusion).

## Qué dice sobre la thesis

- **Mecanismo:** longitud. La pérdida de restricciones al compactar no es ninguno de los dos.
- **Dirección:** contradice, en la parte de longitud: dejar crecer el contexto hasta 380K no rindió peor que cortarlo a 160K, y a GPT-5.3-Codex le fue mejor.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: pocas tareas, un solo andamiaje, Gemini apenas compacta, y SWE-chat procede de Claude Code con otros modelos.
- Míos: compara contexto largo con contexto compactado en la misma sesión, no con una sesión nueva; con un objetivo por sesión no dice nada de la interferencia; solo cubre el 16-38% de la ventana de 1M.

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares confirmada. Firman investigadores del ELLIS Institute Tübingen, el Max Planck Institute for Intelligent Systems y el Tübingen AI Center, con apoyo del UK AI Security Institute; sin interés comercial aparente.
