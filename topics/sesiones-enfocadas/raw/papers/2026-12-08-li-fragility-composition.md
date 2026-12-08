---
title: "On the Fragility of Tasks under Composition: Implicit Budgeting in Language Models (Li et al., 2026)"
source: "https://arxiv.org/abs/2610.27190"
type: papers
ingested: 2026-12-08
tags: [interference, multi-task, context-length]
summary: "Mide el acierto por tarea cuando k problemas independientes (3, 6, 10 o 20) comparten un prompt, en siete modelos abiertos de razonamiento y Claude Opus 5. Con k = 6 el acierto en GPQA-Diamond baja 10,5 puntos de media (0,9 en Claude Opus 5) y el razonamiento dedicado a cada tarea se encoge. No hay condición de control de longitud: los autores solo descartan el desbordamiento de la ventana."
---

# On the Fragility of Tasks under Composition: Implicit Budgeting in Language Models

> Chenpan Li, Thies Brockmoeller, Stefanie Jegelka et al. 19 de octubre de 2026 (arXiv v1). Preprint, sin revisión por pares conocida: «Comments» vacío en arXiv; no encontré ficha en OpenReview. Leído el 2026-12-08 en https://arxiv.org/abs/2610.27190.

## Qué se midió

- k tareas independientes del mismo conjunto, concatenadas en un prompt (k = 3, 6, 10, 20), frente a cada tarea sola. Acierto por tarea, con 5 ensayos.
- Ocho conjuntos de preguntas y matemáticas, entre ellos GPQA-Diamond, MATH-500, MMLU-Redux y GSM8K. Sin código.
- Modelos: Qwen3 4B Thinking, Qwen3 8B, Qwen3 14B, Qwen3.8 27B, tres destilados de DeepSeek-R1 (Qwen 7B, Llama 8B, Qwen3 8B) y Claude Opus 5 con esfuerzo de razonamiento medio.
- **Longitud del contexto: no controlada con una condición de igual longitud.** Los autores solo descartan el desbordamiento: con ventanas de 131.072 a 262.144 tokens, la mayoría de las respuestas usa menos del 25 % y en casi todos los conjuntos menos del 1 % llega al límite. La secuencia total crece con k.

## Resultados

- Tareas resueltas tres de tres veces en solitario fallan al componerlas: Claude Opus 5 pierde unos 7 puntos con k = 10 en GPQA-Diamond.
- Lotes aleatorios de k = 6 frente a k = 1 (tabla 1). GPQA-Diamond: −10,5 puntos de media; de −4,0 (Qwen3.8 27B) a −25,5 (R1 Qwen 7B) en los abiertos; Claude Opus 5, 89,5 % → 88,7 %. MATH-500: −5,7. MMLU-Redux: −7,5.
- Sin caída en OneWordQA y StrategyQA, de poco razonamiento. Agrupar las tareas por fragilidad ahorra un 43 % de tokens de media sin perder acierto.
- Los tokens de razonamiento por tarea se reducen como una potencia de k (pendiente mediana −0,54). Fallan sobre todo las tareas que en solitario necesitan razonamientos largos.
- Cita literal: «this degradation cannot be explained by context-length issues, since nearly all responses stay within the context limit» (sección 3).
- Cita literal: «Our results point to a degradation that sets in long before the context fills up.» (sección 7).

## Qué dice sobre la thesis

- **Mecanismo:** interferencia: las tareas compiten por un presupuesto implícito de razonamiento. La longitud no queda separada por diseño.
- **Dirección:** apoya, con matices. Compartir prompt perjudica a las tareas que exigen razonar mucho; en el modelo puntero, con seis tareas, menos de un punto, y nada en tareas ligeras.
- **Relevancia:** indirecta. Los autores extrapolan a agentes y recomiendan subagentes con contexto nuevo para los pasos que exigen razonar, sin medirlo.

## Límites

- De los autores: no saben qué causa la reducción; solo componen tareas independientes del mismo conjunto.
- Míos: modelos abiertos pequeños salvo uno; descartar el desbordamiento no descarta un efecto gradual de la longitud; un solo turno.

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares. Autores académicos (TU Munich, MIT CSAIL), con financiación pública.
