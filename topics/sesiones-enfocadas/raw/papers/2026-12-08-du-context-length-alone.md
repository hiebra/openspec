---
title: "Context Length Alone Hurts LLM Performance Despite Perfect Retrieval (Du et al., 2025)"
source: "https://arxiv.org/abs/2510.05381"
type: papers
ingested: 2026-12-08
tags: [context-length, context-rot, distractors, position-bias]
summary: "Problemas de matemáticas, preguntas tipo test y generación de código a los que se añaden hasta 30K tokens de relleno (ensayos, espacios en blanco o tokens enmascarados) entre los datos y la pregunta. Llama-3.1-8B y Mistral-7B fallan aunque recitan bien los datos, y con 30K espacios en blanco aún pierden entre 7 y 48 puntos; GPT-4o pierde como mucho 8,5."
---

# Context Length Alone Hurts LLM Performance Despite Perfect Retrieval

> Yufeng Du, Minyang Tian, Srikanth Ronanki et al. 6 de octubre de 2025. Findings of EMNLP 2025, con revisión por pares: comprobado en ACL Anthology (2025.findings-emnlp.1264). Leído el 2026-12-08 en https://arxiv.org/abs/2510.05381.

## Qué se midió

- Tarea: problemas cortos alargados con la forma [datos] [relleno] [pregunta]: VarSum (sumar variables), GSM8K, MMLU y HumanEval (escribir una función).
- Relleno de hasta 30K tokens: ensayos, espacios en blanco o tokens enmascarados en la atención.
- Modelos: Llama-3.1-8B-Instruct y Mistral-7B-Instruct-v0.3; GPT-4o, Claude-3.7-Sonnet y Gemini-2.0 solo con espacios, sin versión más precisa.
- Métrica: exactitud y recitado exacto de los datos. Una sola ejecución; solo da el tamaño de muestra de MMLU (1000 problemas).

## Resultados

- Con ensayos, los modelos abiertos recitan bien los datos y aun así fallan. Cita literal: «A large portion of the drop in problem solving happens within 7k tokens, well below the limit of either model where retrieval performance starts to degrade.» (§3.2).
- Con 30K espacios, Llama pierde entre 7,0 puntos (GSM8K) y 48,0 (VarSum), y 31,7 en HumanEval; Mistral, entre 11,0 y 30,0.
- Con el relleno enmascarado, a 30K Llama pierde 50,0 puntos en HumanEval y Mistral 7,9.
- Con los datos justo antes de la pregunta, la caída con 30K espacios llega a 20 puntos en Llama y 17 en Mistral.
- Modelos cerrados (tabla 2): GPT-4o pierde como mucho 8,5 puntos (GSM8K, 15K) y 3,1 en HumanEval a 30K; Gemini mejora 6,2 en GSM8K a 30K; Claude pierde 67,6 en MMLU a 30K, sin comentario en el texto. Cita literal: «The closed-source models generally exhibit more robustness than the open-source ones in terms of the negative impact of context lengths.» (§4.1).
- Mitigación: recitar los datos y resolver en un prompt nuevo y corto sube a Mistral en GSM8K de 35,5 a 66,7 con 26K de relleno.

## Qué dice sobre la thesis

- **Mecanismo:** longitud. Descarta como causa única la distracción, el fallo de recuperación y la posición de los datos.
- **Dirección:** matiza. La longitud sola daña mucho a modelos de 7-8B, pero a GPT-4o y Gemini les cuesta pocos puntos hasta 30K.
- **Relevancia:** indirecta (incluye escribir una función, sin agente).

## Límites

- De los autores: solo dos modelos abiertos, tres cerrados y cuatro tareas; no midieron el recitado en los cerrados.
- Míos: no pasa de 30K tokens; la tabla 2 rotula «Claude-3.5» donde el texto dice Claude-3.7-Sonnet y repite la misma fila de Claude en VarSum y HumanEval.

## Credibilidad

- **Nivel:** alta.
- Revisión por pares (Findings of EMNLP 2025). Firman investigadores de la Universidad de Illinois, Amazon y Argonne. Sin interés comercial aparente.
