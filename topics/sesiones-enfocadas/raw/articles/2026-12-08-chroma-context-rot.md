---
title: "Context Rot: How Increasing Input Tokens Impacts LLM Performance (Hong et al., 2025)"
source: "https://research.trychroma.com/context-rot"
type: articles
ingested: 2026-12-08
tags: [context-rot, context-length, long-context-benchmark, distractors, position-bias]
summary: "Informe técnico de Chroma con 18 modelos en tres pruebas: recuperar una frase en un texto largo, responder sobre un historial de chat (unos 300 tokens frente a unos 113K) y copiar palabras repetidas. El rendimiento baja al crecer la entrada en las tres, más con distractores, pero las magnitudes solo están en gráficos: el texto no da cifras por longitud."
---

# Context Rot: How Increasing Input Tokens Impacts LLM Performance

> Kelly Hong, Anton Troynikov y Jeff Huber. 14 de julio de 2025. Informe técnico de empresa, sin revisión por pares. Leído el 2026-12-08 en https://research.trychroma.com/context-rot.

## Qué se midió

- Aguja en un pajar: una frase que responde a una pregunta, insertada en ensayos o artículos; 8 longitudes (no dice cuáles) por 11 posiciones. Variantes: parecido entre pregunta y frase, 0, 1 o 4 distractores y texto original o barajado.
- LongMemEval: 306 preguntas sobre un historial de chat, con el historial completo (unos 113K tokens) o solo las partes relevantes (unos 300).
- Palabras repetidas: copiar de 25 a 10.000 palabras iguales con una distinta.
- Modelos: 18, sin identificador de versión, entre ellos Claude Opus 4 y Sonnet 4, o3, GPT-4.1, Gemini 2.5 Pro y Qwen3-235B-A22B.

## Resultados

El texto no da cifras de rendimiento por longitud: están en gráficos, que no he leído.

- Aguja: el rendimiento baja con la longitud en todos los experimentos, más deprisa si pregunta y frase se parecen poco. Cita literal: «By holding the needle-question pair fixed and varying only the amount of irrelevant content, we isolate input size as the primary factor in performance decline.» (Needle-Question Similarity, Results).
- Cita literal: «Even a single distractor reduces performance relative to the baseline (needle only), and adding four distractors compounds this degradation further.» (Impact of Distractors, Results). El efecto crece con la longitud.
- La posición de la frase no produce variación apreciable.
- Los textos coherentes dan peor resultado que los barajados en los 18 modelos.
- LongMemEval: el prompt reducido supera al completo en todas las familias. En Claude la diferencia se debe sobre todo a abstenciones.
- Palabras repetidas: baja con la longitud en todos los modelos; Claude Opus 4 y GPT-4.1 rechazan la tarea el 2,89 % y el 2,55 % de las veces.

## Qué dice sobre la thesis

- **Mecanismo:** longitud de texto irrelevante. Los distractores son frases parecidas a la respuesta, no otros objetivos.
- **Dirección:** apoya, sin magnitudes: muestra la tendencia en modelos de 2025 y que el contenido del relleno importa.
- **Relevancia:** indirecta (recuperación, memoria de chat, copia).

## Límites

- De los autores: no cubre los usos reales; no explican el mecanismo.
- Míos: sin cifras no se sabe desde cuántos tokens empieza la caída ni cuánto mide; no hay control con relleno neutro; en LongMemEval el prompt completo añade un paso de recuperación.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares. Lo firma Chroma, empresa de infraestructura de búsqueda para IA: le conviene que recuperar lo relevante rinda más que meterlo todo en el contexto. Publica el código.
