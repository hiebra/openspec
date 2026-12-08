---
title: "LLM Task Interference: An Initial Study on the Impact of Task-Switch in Conversational History (Gupta et al., 2024)"
source: "https://arxiv.org/abs/2402.18216"
type: papers
ingested: 2026-12-08
tags: [interference, multi-task, multi-turn, distractors]
summary: "Mide cómo cambia el acierto en una tarea cuando la conversación previa (hasta 6 turnos) era de otra tarea, en GPT-3.5, GPT-4, Llama2-7b-chat y Mistral-7b-chat. En álgebra, un historial de resúmenes resta entre un 7,55 % (GPT-4) y un 22,56 % (Mistral-7B) relativo; en sentimiento, casi nada. La longitud se controla solo en parte y el control con historial aleatorio no es concluyente."
---

# LLM Task Interference: An Initial Study on the Impact of Task-Switch in Conversational History

> Akash Gupta, Ivaxi Sheth, Vyas Raina et al. arXiv v2, 11 de octubre de 2024 (v1: 28 de febrero de 2024). EMNLP 2024, conferencia principal, con revisión por pares (comprobado en ACL Anthology). Leído el 2026-12-08 en https://arxiv.org/abs/2402.18216.

## Qué se midió

- Un historial de L turnos de una tarea, con las respuestas correctas puestas, y después una petición de otra tarea. Métrica: cambio porcentual relativo del acierto frente a la misma petición sin historial.
- Cinco conjuntos, entre ellos resumen (Gigaword), álgebra abstracta (MMLU, 99 preguntas) y sentimiento (Rotten Tomatoes). L hasta 6.
- Modelos: GPT-3.5, GPT-4, Llama2-7b-chat y Mistral-7b-chat, sin versión exacta.
- **Longitud del contexto: controlada solo en parte.** Los historiales tienen los mismos turnos, no los mismos tokens, y son cortos (respuestas de 75 a 143 tokens de media). El control con historial aleatorio solo cubre los dos modelos de 7B.

## Resultados

- Objetivo álgebra, L = 6, historial de la misma tarea (tabla 2): GPT-3.5 +16,19±5,51; GPT-4 +0,26±3,12; Llama-7B −1,41±14,93; Mistral-7B +32,91±12,08.
- Con historial de resúmenes: GPT-3.5 −10,37±11,34; GPT-4 −7,55±4,54; Llama-7B −19,33±1,17; Mistral-7B −22,56±7,32. Con historial de sentimiento, Mistral-7B sube (+12,24±5,58).
- Objetivo sentimiento (tabla 3): todos los cambios entre −5,33 y +3,17.
- Sin correlación con la longitud de las respuestas del historial. Cita literal: «the performance degradation cannot be simply explained by the specific task-switch but is also a function of the specific model» (sección 4.3).
- Con historial aleatorio, los autores concluyen que la caída «is primarily due to the change in task and not due to the presence of random/unrelated noise in the conversation history» (apéndice I). Pero en su figura 13, con ese historial, Llama-7B pierde entre un 20 % y un 30 % en álgebra (lectura aproximada), tanto como con un cambio de tarea; Mistral-7B no pierde.

## Qué dice sobre la thesis

- **Mecanismo:** interferencia, con contextos cortos.
- **Dirección:** matiza. Un historial de otra tarea puede bajar el acierto en la siguiente, pero según el modelo y la tarea; a veces lo sube, y en Llama-7B un historial sin relación lo baja igual.
- **Relevancia:** indirecta (clasificación y preguntas, sin código ni agentes).

## Límites

- De los autores: el límite de tokens les impidió estudiar conversaciones muy largas.
- Míos: con 99 preguntas, el −7,55 % de GPT-4 son unas cuatro (cálculo mío); en varios casos el ± supera al cambio; la tabla 2 y el apéndice G dan valores distintos para el mismo cambio (GPT-4, resúmenes → álgebra: −7,55 y 0,00).

## Credibilidad

- **Nivel:** media (la asignación decía alta). La rebajo: el control aleatorio no sostiene la conclusión en uno de sus dos modelos, la muestra es pequeña y los modelos son de 2023.
- Revisado por pares. Autores de Cambridge y CISPA.
