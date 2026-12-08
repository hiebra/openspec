---
title: "The Working Set of a Coding Agent: Coherence Debt in Repository-Scale Tasks (Mohammadi et al., 2026)"
source: "https://arxiv.org/abs/2608.16630"
type: papers
ingested: 2026-12-08
tags: [coding-agents, multi-task, distractors, context-length, instruction-following]
summary: "Experimentos controlados sobre qué datos necesita tener disponibles un agente de programación al editar. Tras enunciar 16 invariantes una sola vez, el agente las cumple en hasta 96 tareas no relacionadas de una misma sesión (unos 140.000 tokens), sin degradación, en una prueba que está en el techo. El código irrelevante solo perjudica cuando está dentro de los ficheros que hay que leer, en celdas de 3 a 6 ensayos."
---

# The Working Set of a Coding Agent: Coherence Debt in Repository-Scale Tasks

> Bardia Mohammadi, Lars Klein, Aman Chadha et al. 17 de agosto de 2026 (arXiv v1). Preprint; sede y revisión por pares: «no verificado» (arXiv no indica ninguna y no lo encontré en OpenReview). Leído el 2026-12-08 en https://arxiv.org/abs/2608.16630.

## Qué se midió

- Si una edición acierta cuando los datos de los que depende están disponibles al escribir.
- Modelos por familia, sin versión: Sonnet, Haiku, Opus, Fable, GPT-5, Z.ai y Gemini, más DeepSeek-Coder-V2-Lite y Qwen3-Coder-30B-A3B-Instruct. Herramientas: Claude Code, Codex CLI, Aider, OpenHands y opencode.
- Retención de invariantes: un documento enuncia 16 invariantes una vez; después llegan 24, 48 o 96 tareas de implementación no relacionadas, una a una, en la misma sesión. 7 ensayos; no dice con qué modelo.
- Distancia: el dato necesario se separa de la instrucción con hasta 128.000 caracteres de relleno (agente con Sonnet) o 200.000 (sin herramientas, DeepSeek y Qwen).
- Relleno y reparto: migración de Pydantic con 79 pruebas, con documentación suelta o con código irrelevante dentro de los ficheros a editar, y con o sin subagentes. Celdas de 3 a 6 ensayos.

## Resultados

- Invariantes: cumplimiento en todas las posiciones. Cita literal: «Across seven trials the agent honors every invariant at every position, never rereads the statement, and accumulates roughly 140,000 tokens.» (sección 4.2).
- Los autores lo presentan como cota: «We report this as a bound rather than as support: it says we could not induce a working-set miss on this workload, not that none exists.» (apéndice H).
- Distancia: 24/24, 80/80 y 192/192 a cualquier separación; 0/24, 0/80 y 2/192 sin el dato.
- Relleno (Claude Code con Sonnet / Codex): repositorio limpio 2/3 y 2/3; documentación suelta 2/3 y 3/3; código irrelevante dentro de los ficheros 1/6 y 2/6.
- Reparto en subagentes: en la migración acoplada, Codex 2/6 frente a 3/3 con un solo agente; en arreglos independientes, 3/3 siempre.

## Qué dice sobre la thesis

- **Mecanismo:** ambos.
- **Dirección:** matiza, con peso en contra: 96 tareas no relacionadas en una sesión de 140.000 tokens no borraron las instrucciones iniciales, y la distancia no importó. A favor: el material irrelevante mezclado con lo necesario baja el acierto.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: las celdas de 3 a 12 ensayos son exploratorias; las pruebas de distancia e invariantes están en el techo y solo descartan efectos grandes.
- Míos: la prueba de invariantes mide reglas sintácticas, no la calidad de cada tarea; las filas de relleno en ficheros y de reparto acoplado son los mismos ensayos.

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares confirmada. Afiliaciones: Max Planck Institute for Software Systems, EPFL, Aarhus University y Apple (trabajo hecho fuera de ese puesto). Publican código y datos.
