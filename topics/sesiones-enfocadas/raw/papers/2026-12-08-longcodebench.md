---
title: "LongCodeBench: Evaluating Coding LLMs at 1M Context Windows (Rando et al., 2025)"
source: "https://arxiv.org/abs/2505.07897"
type: papers
ingested: 2026-12-08
tags: [context-length, long-context-benchmark, swe-bench, distractors]
summary: "Reparación de errores y preguntas tipo test sobre repositorios reales de GitHub, en una sola llamada y con contextos de 32K a 1M tokens. En reparación, Claude 3.5 Sonnet resuelve el 29 % con 32K y el 3 % con 256K; en comprensión no hay caída regular (GPT-4.1 pasa de 72,6 % con 32K a 80,0 % con 1M)."
---

# LongCodeBench: Evaluating Coding LLMs at 1M Context Windows

> Stefano Rando, Luca Romani, Alessio Sampieri et al. 12 de mayo de 2025 (v3: 22 de octubre de 2025). COLM 2025, con revisión por pares, según la cabecera del PDF v3 y OpenReview. Leído el 2026-12-08 en https://arxiv.org/abs/2505.07897.

## Qué se midió

- LongSWE-Bench: escribir en una sola llamada el parche de una incidencia real de GitHub. El prompt lleva siempre los ficheros de la corrección real, más otros del repositorio al azar. Métrica: incidencias cuyas pruebas pasan, sobre 100 por tramo.
- LongCodeQA: pregunta de cuatro opciones sobre un repositorio entero; de 113 preguntas (32K) a 50 (1M).
- Tramos: 32K, 64K, 128K, 256K, 512K y 1M tokens.
- Modelos, sin identificador de versión: GPT-4o, GPT-4.1, Claude 3.5 Sonnet, Gemini 1.5 Pro, 2 Flash y 2.5 Pro, y cuatro modelos abiertos. Sin agente ni herramientas.

## Resultados

- Reparación, Claude 3.5 Sonnet: 29, 19, 15 y 3 de 32K a 256K. Cita literal: «The accuracy of Claude 3.5 Sonnet on LongSWE-Bench drops from 29% to 3% when increasing context length from 32K to 256K.» (§1).
- Gemini 2.5 Pro: 23, 25, 22 y 24 hasta 256K; 12 con 512K y 7 con 1M.
- Otros: GPT-4o 11, 6 y 5 hasta 128K; GPT-4.1, 1 o 2; los abiertos, de 0 a 3.
- Con recuperación (RAG), Claude 3.5 Sonnet se mantiene en reparación: 23, 23, 22, 21, 16 y 22.
- Comprensión: GPT-4.1 72,6 con 32K y 80,0 con 1M; Qwen2.5 70,2 con 512K y 40,0 con 1M. Cita literal: «Overall, LongCodeQA shows that model performance at increasing context lengths is neither monotonic nor uniform, with several models peaking early or degrading drastically.» (§4.2).

## Qué dice sobre la thesis

- **Mecanismo:** longitud, mezclada con distracción: el relleno son ficheros de código ajenos al error.
- **Dirección:** matiza. La reparación empeora al crecer el contexto, pero Gemini 2.5 Pro aguanta hasta 256K y la comprensión no se degrada de forma regular.
- **Relevancia:** directa con reservas: es código real, pero en una sola llamada, sin agente.

## Límites

- De los autores: no hay sección de limitaciones.
- Míos: cada tramo usa repositorios distintos (los de cada tramo suman los 61 del total), así que la tarea no se mantiene fija; tasas muy bajas sobre 100 casos, sin intervalos de confianza; el texto contradice a la tabla 3 (dice que GPT-4.1 no resuelve ninguna incidencia); modelos de 2024 y principios de 2025.

## Credibilidad

- **Nivel:** media. La mantengo pese a la revisión por pares: el diseño no aísla la longitud.
- Firman investigadores de Panasonic AI Research, Sapienza (Roma), ItalAI y Stanford. No venden los modelos evaluados.
