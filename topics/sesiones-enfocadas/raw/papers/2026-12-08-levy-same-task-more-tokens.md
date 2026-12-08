---
title: "Same Task, More Tokens: the Impact of Input Length on the Reasoning Performance of Large Language Models (Levy et al., 2024)"
source: "https://arxiv.org/abs/2402.14848"
type: papers
ingested: 2026-12-08
tags: [context-length, context-rot, instruction-following, distractors, position-bias]
summary: "Razonamiento verdadero/falso sobre dos hechos, con la misma muestra alargada de 250 a 3000 tokens con relleno. La exactitud media de cinco modelos de 2023 baja de 0,92 a 0,68, y también baja cuando el relleno solo repite los párrafos relevantes."
---

# Same Task, More Tokens: the Impact of Input Length on the Reasoning Performance of Large Language Models

> Mosh Levy, Alon Jacoby y Yoav Goldberg. 19 de febrero de 2024 (v2: 10 de julio de 2024). ACL 2024, con revisión por pares: comprobado en ACL Anthology (2024.acl-long.818). Leído el 2026-12-08 en https://arxiv.org/abs/2402.14848.

## Qué se midió

- Tarea: FLenQA, preguntas de verdadero/falso que exigen combinar dos hechos. Tres subtareas con 100 casos base cada una.
- Variable: la misma muestra alargada a unos 250, 500, 1000, 2000 y 3000 tokens con tres rellenos: los párrafos clave repetidos, párrafos de otros casos de la tarea o texto de libros. También varía la posición de los párrafos clave.
- Modelos: GPT-4 (gpt-4-1106-preview), GPT-3.5 (gpt-3.5-turbo-1106), Gemini Pro, Mistral Medium y Mixtral 8x7B, con y sin cadena de razonamiento (CoT).
- Métrica: exactitud; no responder verdadero o falso cuenta como error. Cada punto de las figuras resume 300 o 600 muestras.

## Resultados

- Cita literal: «LLMs quickly degrade in their reasoning capabilities, even on input length of 3000 tokens, which is much shorter than their technical maximum» (§1). La media de los cinco modelos baja de 0,92 a 0,68.
- Con relleno repetido, sin texto irrelevante, también baja. Cita literal: «even in this setup length does play a factor, and accuracy decreases with length for all models» (§4.1). El pie de la figura 3 añade que GPT-3.5 y GPT-4 se ven menos afectados.
- Con los párrafos clave juntos, la exactitud cae al pasar de 500 tokens, estén donde estén; suele ser más alta cuando van al final.
- El relleno de libros perjudica más que el parecido a la tarea en la mayoría de los modelos.
- CoT suele subir la exactitud pero no cierra la caída; solo en GPT-4 su ventaja crece con la longitud.
- Con entradas más largas los modelos incumplen más las instrucciones: no responden verdadero o falso, responden antes de razonar, se inclinan por «false» y citan menos los hechos relevantes.

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** apoya. Con la tarea idéntica, la caída aparece entre 500 y 3000 tokens.
- **Relevancia:** indirecta (razonamiento sintético).

## Límites

- De los autores: la caída queda sin explicar; las tareas son las más simples que todos los modelos resuelven; los párrafos clave se alargaron con GPT-4.
- Míos: modelos de 2023; el máximo son 3000 tokens, así que no dice cómo sigue la curva con decenas de miles; tres modelos van sin identificador de versión.

## Credibilidad

- **Nivel:** alta.
- Revisión por pares (ACL 2024). Firman investigadores de la Universidad Bar-Ilan y el Allen Institute for AI. Sin interés comercial aparente.
