---
title: "Intent Mismatch Causes LLMs to Get Lost in Multi-Turn Conversation (Liu et al., 2026)"
source: "https://arxiv.org/abs/2602.07338"
type: papers
ingested: 2026-12-08
tags: [multi-turn, interference, context-compaction, failure-analysis]
summary: "Repite el experimento de Laban et al. con tres modelos más recientes y los fragmentos en orden lógico: GPT-5.2 cae de 92,7 a 48,5 al recibir la instrucción repartida en turnos. Un «Mediator» que reescribe la conversación como una sola instrucción completa recupera unos 20 puntos, sin llegar al nivel del turno único. Un objetivo por conversación; la longitud del contexto no se controló."
---

# Intent Mismatch Causes LLMs to Get Lost in Multi-Turn Conversation

> Geng Liu, Fei Zhu, Rong Feng et al. 7 de febrero de 2026 (arXiv v1). Preprint, sin revisión por pares conocida: «Comments» vacío en arXiv; en OpenReview solo consta un envío anónimo a ACL ARR (mayo de 2026), sin decisión. Leído el 2026-12-08 en https://arxiv.org/abs/2602.07338.

## Qué se midió

- El benchmark de Laban et al. (2025): una instrucción entera en un turno (Full) o repartida en turnos (Sharded). Un objetivo por conversación.
- Solo las cuatro tareas de acierto binario: código, SQL, llamadas a API y matemáticas. Los fragmentos se reordenan en secuencia lógica.
- Modelos: GPT-4o-mini, GPT-5.2 y DeepSeek-V3.2-Thinking, sin identificador exacto de versión. Cinco ejecuciones por instancia.
- Método propio: un «Mediator» reescribe la conversación como una sola instrucción explícita y el asistente responde a partir de ella (ecuaciones 6 y 7). Lo guían reglas destiladas de cinco instancias por tarea.
- **Longitud del contexto: no controlada ni medida.** No hay tamaños en tokens.

## Resultados

- Full → Sharded, media de las cuatro tareas: GPT-5.2 92,7 → 48,5; GPT-4o-mini 86,9 → 53,6; DeepSeek-V3.2-Thinking 94,7 → 60,8.
- Código: GPT-5.2 83,2 → 39,4; DeepSeek-V3.2-Thinking 98,3 → 78,4.
- Con el Mediator: 72,6 (GPT-5.2), 73,9 (GPT-4o-mini) y 81,9 (DeepSeek), es decir, +24,1, +20,3 y +21,1 puntos. Ninguno recupera el nivel Full.
- En GPT-4o-mini, resumir la conversación (54,7) o usar la memoria Mem0 (56,5) apenas mejora el 53,6 de partida. Cita literal: «retrieving context is not equivalent to resolving intent» (sección 5.2).
- Tesis de los autores. Cita literal: «we argue that the root cause lies in an intent alignment gap rather than intrinsic capability deficits» (resumen).

## Qué dice sobre la thesis

- **Mecanismo:** interferencia dentro de un mismo objetivo: el modelo lee los turnos nuevos a la luz de sus respuestas anteriores. La longitud queda sin separar.
- **Dirección:** matiza. La caída multi-turno no desaparece con un modelo más reciente (GPT-5.2) ni con razonamiento, y pasar la conversación a una instrucción limpia recupera parte; pero sigue habiendo un solo objetivo.
- **Relevancia:** indirecta (código en chat simulado, sin agente).

## Límites

- De los autores: las reglas salen de pocos ejemplos y captan patrones gruesos; el usuario del benchmark tiene una lógica homogénea.
- Míos: las reglas se destilan del mismo benchmark, con la instrucción completa como respuesta correcta; tres modelos, sin pruebas de significación; dice que Laban et al. barajan los fragmentos al azar, cuando allí los elige un simulador; que escalar el modelo no lo resuelva es un argumento, no una medición.

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares. Autores académicos (City University of Hong Kong, HKISI-CAS, Jilin University) que proponen y evalúan su propio método.
