---
title: "Many-Shot In-Context Learning (Agarwal et al., 2024)"
source: "https://arxiv.org/abs/2404.11018"
type: papers
ingested: 2026-12-08
tags: [context-length, long-context-benchmark, multi-task]
summary: "Estudia qué pasa al llenar el contexto de Gemini 1.5 Pro con cientos o miles de ejemplos resueltos de la misma tarea, hasta 8.192 ejemplos y 1 millón de tokens. El rendimiento mejora en casi todas las tareas con prompts de decenas o cientos de miles de tokens (planificación: del 42 % al 62 %), pero en varias empeora pasado un punto. Repetir los mismos 25 ejemplos no aporta: ayuda la información nueva, no la longitud."
---

# Many-Shot In-Context Learning

> Rishabh Agarwal, Avi Singh, Lei M. Zhang et al. 17 de abril de 2024 (arXiv v1; v3, la leída, 17 de octubre de 2024). NeurIPS 2024, Spotlight, revisado por pares (comprobado en OpenReview). Leído el 2026-12-08 en https://arxiv.org/abs/2404.11018.

## Qué se midió

- Gemini 1.5 Pro (versión original de febrero de 2024, ventana de 1 millón de tokens) recibe un prompt con K ejemplos resueltos de una tarea y, al final, un caso nuevo. Pruebas menores con GPT-4-Turbo, Claude-3-Opus y Gemini 1.5 Flash.
- Tareas, cada una con su métrica y de 100 a 600 casos de prueba: traducción, resumen, planificación, verificación de código, MATH, GPQA, Big-Bench Hard y otras.
- Tamaños: hasta 8.192 ejemplos y 1 millón de tokens; 997 ejemplos de traducción son unos 85.000 tokens y 500 de resumen, 205.000.
- Relación entre las tareas: relacionadas. El contexto son ejemplos de la misma tarea que la consulta, o de una afín (XSum para XLSum, MATH para GSM8K); no se mezclan tareas sin relación.
- Longitud: controlada en un solo experimento (§4.6), que repite 25 ejemplos de traducción hasta 1.000 en vez de añadir ejemplos distintos. En el resto, longitud e información crecen juntas.

## Resultados

- Traducción con 997 ejemplos: mejora del 15,3 % en bemba y del 4,5 % en kurdo respecto a un ejemplo. Planificación: del 42 % al 62 % de éxito.
- No es monótono: XSum mejora hasta 50 ejemplos y luego empeora; MATH tiene el máximo hacia 125; GPQA empeora con 250. Cita literal: «On some tasks (e.g., code verifier, planning), we did observe slight performance deterioration beyond a certain number of shots.» (figura 2, pie).
- Con ejemplos repetidos el rendimiento apenas cambia y queda muy por debajo del de ejemplos distintos. Cita literal: «On this task, the benefit of many-shot ICL mainly stems from adding new information as opposed to increasing context length.» (§4.6).

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** contradice en parte: más contexto mejora el resultado cuando añade información nueva y pertinente, hasta decenas o cientos de miles de tokens, y repetir contenido no lo empeora; no dice nada de objetivos distintos en un mismo contexto.
- **Relevancia:** indirecta (un solo turno, sin agentes).

## Límites

- De los autores: casi todo con un solo modelo; no saben explicar por qué a veces el rendimiento empeora con más ejemplos (§6).
- Míos: modelo de 2024; ejemplos seleccionados y homogéneos, no un historial de trabajo; longitud controlada en una sola tarea.

## Credibilidad

- **Nivel:** alta.
- Revisado por pares (NeurIPS 2024). Firma Google DeepMind, que evalúa su propio modelo y tiene interés en las ventanas largas.
