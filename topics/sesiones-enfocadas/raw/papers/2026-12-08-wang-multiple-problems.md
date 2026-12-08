---
title: "Evaluating LLMs with Multiple Problems at once (Wang et al., 2025)"
source: "https://arxiv.org/abs/2406.10786"
type: papers
ingested: 2026-12-08
tags: [multi-task, interference, position-bias]
summary: "Evalúa prompts con 2 a 100 problemas independientes a la vez (ZeMPE, 53.100 prompts). Con problemas de una misma fuente la exactitud por problema apenas cae: 72,3 % en lote frente a 75,5 % de uno en uno. Con problemas de razonamiento de fuentes distintas el resultado queda por debajo del esperado en el 81,7 % de los casos, ya con 2 o 4 problemas."
---

# Evaluating LLMs with Multiple Problems at once

> Zhengxiang Wang, Jordan Kodner, Owen Rambow. 16 de junio de 2024 (arXiv v1; v3, la leída, 21 de junio de 2025). Taller GEM² 2025 (ACL Anthology 2025.gem-1.14, pp. 178-199), con revisión de taller. Leído el 2026-12-08 en https://arxiv.org/abs/2406.10786.

## Qué se midió

- ZeMPE: 53.100 prompts sin ejemplos, a partir de 6 bancos de clasificación (3 a 100 problemas por prompt) y 12 de razonamiento (2, 5 o 10 de una fuente, o 2 a 10 de fuentes distintas, uno por banco).
- Modelos: Vicuna 13B v1.5, Mistral 7B Instruct-v0.2, Mixtral 8x7B Instruct-v0.1, Llama-3 8B y 70B Instruct, GPT-3.5 (turbo-0125) y GPT-4 (turbo-2024-04-09); en razonamiento, solo GPT-3.5 y Llama-3 70B.
- Métrica: exactitud media por problema; con fuentes mezcladas se compara con la esperada (media de las exactitudes de uno en uno).
- Relación entre las tareas: no relacionadas. Problemas independientes, del mismo tipo si vienen de una fuente y de tipos distintos (todos de razonamiento) si se mezclan.
- Longitud: no se controla; crece con el número de problemas (único dato: 3.645 tokens de entrada de media para 50 problemas de MRPC). Una fuente y fuentes mezcladas se prueban con 2 a 10 problemas, sin igualar tokens.

## Resultados

- Clasificación. Cita literal: «Overall, the SingleClf accuracy for the 7 LLMs on the 6 benchmarks is 75.5% and the BatchClf accuracy is 72.3%, a minor 3.2% absolute drop from the former.» (§4.3). Suele bajar al crecer el lote; sin sesgo claro por posición.
- Razonamiento, una fuente: los dos modelos igualan o superan su resultado de uno en uno, aunque suele bajar con más problemas.
- Razonamiento, fuentes mezcladas: de 540 pares de modelo y banco, el 81,7 % queda por debajo de lo esperado (margen medio 13,5 %) y el 18,3 % por encima (2,9 %). Ocurre ya con 2 o 4 problemas.
- Cita literal: «In other words, LLMs typically perform worse in each benchmark when handling multiple reasoning problems from mixed sources.» (§4.4).

## Qué dice sobre la thesis

- **Mecanismo:** interferencia.
- **Dirección:** matiza: varios problemas homogéneos conviven casi sin coste, pero mezclar problemas heterogéneos perjudica aunque sean pocos y el prompt corto.
- **Relevancia:** indirecta (sin código ni agentes).

## Límites

- De los autores: selección limitada por coste, tiempo y espacio; heredan los errores de los bancos.
- Míos: modelos de 2023 y 2024; razonamiento con dos modelos; la referencia de fuentes mezcladas es un valor esperado, no una condición de igual longitud; problemas cortos de respuesta única.

## Credibilidad

- **Nivel:** media.
- Revisión de taller (tres revisores anónimos). Firma Stony Brook University, con financiación de DARPA; sin interés comercial evidente.
