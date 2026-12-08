---
title: "Multi-Task Inference: Can Large Language Models Follow Multiple Instructions at Once? (Son et al., 2024)"
source: "https://arxiv.org/abs/2402.11597"
type: papers
ingested: 2026-12-08
tags: [multi-task, interference, instruction-following]
summary: "Compara resolver 2 o 3 subtareas relacionadas en una sola llamada con resolverlas en llamadas sucesivas, en 5.000 instancias y 11 modelos de 2023. Los modelos fuertes aciertan más con todo junto: GPT-4 pasa del 30,8 % al 42,9 % de exactitud final media. La ventaja no se da en todos los modelos pequeños ni cuando las subtareas se informan poco entre sí."
---

# Multi-Task Inference: Can Large Language Models Follow Multiple Instructions at Once?

> Guijin Son, Sangwon Baek, Sangdae Nam et al. 18 de febrero de 2024 (arXiv v1; v2, la leída, 6 de junio de 2024). ACL 2024, artículos largos, pp. 5606-5627; revisado por pares. Leído el 2026-12-08 en https://arxiv.org/abs/2402.11597.

## Qué se midió

- MTI Bench: 25 tareas de 200 instancias (5.000), con 2 o 3 subtareas de PLN cada una, encadenadas (Multi-Step) o sin orden (Multi-Part).
- Single-Task (una llamada por subtarea; la segunda recibe la salida de la primera) frente a Multi-Task (todas las subtareas en una llamada).
- 11 modelos: GPT-4 y GPT-3.5 (versión 0613), Tulu (7B a 65B), Vicuna (7B, 13B) y Llama-2-Chat (7B, 13B, 70B). Un ejemplo con cadena de razonamiento; tres ejecuciones (GPT-4, una).
- Métrica: exactitud final (coincidencia exacta en todas las subtareas).
- Relación entre las tareas: relacionadas. Comparten instancia, y el test ji-cuadrado de los autores rechaza la independencia de sus aciertos (p < 0,0001).
- Longitud: no se controla ni se da en tokens; los prompts son cortos (instrucciones de 17 a 22 palabras y contextos de 89 a 116 de media).

## Resultados

- Exactitud final media en %, Single-Task frente a Multi-Task (Tabla 5): GPT-4, 30,8 y 42,9; GPT-3.5, 21,3 y 23,9; Llama-2-Chat-70B, 8,7 y 18,0. Tulu-30B baja de 6,8 a 3,0 y Vicuna-13B de 9,1 a 8,3.
- Cita literal: «Our findings demonstrate that Multi-Task Inference surprisingly works well compared to Single-Task Inference only for stronger models.» (§1).
- Añadir la segunda instrucción o su contexto mejora la primera subtarea en 12 de 16 casos (Tabla 9).
- En generación libre (traducción y resumen, ROUGE-L), los modelos abiertos pequeños rinden mejor con Single-Task (márgenes de 0,02 a 0,15); en GPT-4 la diferencia es 0,01. Cita literal: «This lack of inter-task informational clues may lead to a reduced level of synergy between the tasks, diminishing the benefit of Multi-Task Inference in such scenarios.» (§5.3).

## Qué dice sobre la thesis

- **Mecanismo:** interferencia.
- **Dirección:** contradice, en un caso acotado: con 2 o 3 subtareas relacionadas, contexto corto y modelo fuerte, juntarlas ayuda.
- **Relevancia:** indirecta (PLN, sin código ni agentes).

## Límites

- De los autores: casi solo inglés, fuentes académicas, evaluación automática, un solo ejemplo por prompt.
- Míos: modelos de 2023 y exactitudes bajas; las subtareas no son objetivos independientes. Las mejoras del abstract (7,3 y 12,4 puntos) restan la media Single-Task a la exactitud Multi-Task de Multi-Step; con las medias de la Tabla 5 serían 9,3 y 12,1.

## Credibilidad

- **Nivel:** alta.
- Revisado por pares (ACL 2024). Firman Yonsei University, KAIST AI, Carnegie Mellon University y otros; sin interés comercial evidente.
