---
title: "Evaluating the Sensitivity of LLMs to Prior Context (Hankache et al., 2025)"
source: "https://arxiv.org/abs/2506.00069"
type: papers
ingested: 2026-12-08
tags: [context-length, interference, multi-turn, distractors, instruction-following]
summary: "Mide la exactitud en 198 preguntas de GPQA Diamond precedidas de 4.000 a 64.000 tokens de contexto previo de distintos tipos, en seis modelos de 2024. A igual longitud decide el contenido: el texto de libros apenas afecta, las charlas ajenas restan del 3,5 % al 13 % y los turnos de preguntas de otro dominio hasta el 73 %. Repetir la tarea antes de la pregunta recupera el 85 % o más de la caída en los modelos GPT y Gemini."
---

# Evaluating the Sensitivity of LLMs to Prior Context

> Robert Hankache, Kingsley Nketia Acheampong, Liang Song et al. 29 de mayo de 2025 (arXiv v1). Prepublicación; sin revisión por pares conocida (sin sede en arXiv ni en OpenReview). Leído el 2026-12-08 en https://arxiv.org/abs/2506.00069.

## Qué se midió

- Exactitud en las 198 preguntas de GPQA Diamond (opción múltiple), solas o tras 4k, 16k, 32k o 64k tokens de contexto previo. Tres ejecuciones.
- Contexto previo: charlas ajenas (LMSYS-Chat-1M); turnos de pregunta y respuesta de MMLU de ciencias (mismo dominio) o de humanidades y ciencias sociales (otro); o texto de libros.
- En los turnos de MMLU, la tarea va solo al principio (task-at-top) o repetida antes de la pregunta (task-repeated).
- Modelos: gpt-4o (2024-08-06), gpt-4o mini (2024-07-18), claude-3-sonnet-20240229-v1.0, claude-3-haiku-20240307-v1.0, gemini-1.5-pro-002 y gemini-1.5-flash-002.
- Relación entre las tareas: la pregunta final no depende del contexto previo. Los turnos de MMLU son la misma tarea en un dominio afín o ajeno; charlas y libros no tienen relación.
- Longitud: controlada; cada tipo de contenido se prueba a las mismas cuatro longitudes.

## Resultados

- Libros: casi plano en la mayoría; GPT-4o-mini baja cerca de un 10 %, con desviaciones grandes.
- Charlas ajenas: caída relativa del 3,5 % al 13 % en los dos tramos más largos; desde 4k-16k tokens apenas empeora (§4.1).
- Turnos de MMLU con la tarea al principio: hasta un 73 % de caída relativa (Gemini 1.5 Flash, otro dominio, 64k: de 0,476 a 0,128). GPT-4o a 64k: 16 % (mismo dominio) y 32 % (otro).
- Cita literal: «We also find that multi-turn cross-domain QA context harms models’ performances even more compared to same-domain context.» (§5).
- Con la tarea repetida, la caída máxima es del 15 %; con otro dominio, GPT y Gemini recuperan el 85 % o más de lo perdido.
- El fallo principal con la tarea al principio fue salirse del formato de respuesta pedido (§4.2.1).

## Qué dice sobre la thesis

- **Mecanismo:** ambos, separados: a igual longitud cambia el contenido.
- **Dirección:** matiza: apoya la interferencia (el contenido ajeno perjudica, y más cuanto más ajeno) y no la longitud (64k de texto sin relación casi no afectan); el daño se corrige en gran parte repitiendo la instrucción.
- **Relevancia:** indirecta (opción múltiple, sin código).

## Límites

- De los autores: fuentes de contexto limitadas; los turnos previos llevan respuestas dadas, no las del propio modelo.
- Míos: modelos de 2024, ninguno de razonamiento; el abstract da un factor de mejora de 3,5 y el texto 3,4.

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares. Firman NatWest AI Research (un banco) y University College London; sin interés comercial evidente.
