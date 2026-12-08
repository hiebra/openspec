---
title: "LLMs Get Lost In Multi-Turn Conversation (Laban et al., 2025)"
source: "https://arxiv.org/abs/2505.06120"
type: papers
ingested: 2026-12-08
tags: [multi-turn, interference, instruction-following, failure-analysis]
summary: "Compara la misma instrucción dada entera en un turno o repartida en varios, en seis tareas (entre ellas código Python y SQL), con 15 modelos y más de 200.000 conversaciones simuladas. Repartida, el rendimiento cae un 39 % de media; con los mismos fragmentos juntos en un turno se conserva el 95,1 %. Hay un único objetivo por conversación y la longitud del contexto no se controló."
---

# LLMs Get Lost In Multi-Turn Conversation

> Philippe Laban, Hiroaki Hayashi, Yingbo Zhou et al. 9 de mayo de 2025 (arXiv v1, la versión leída). ICLR 2026, «Oral», con revisión por pares (comprobado en OpenReview). Leído el 2026-12-08 en https://arxiv.org/abs/2505.06120.

## Qué se midió

- La misma instrucción en tres formatos: entera en un turno (FULL), troceada en un turno (CONCAT) y un fragmento por turno (SHARDED). Un solo objetivo por conversación.
- Seis tareas: código Python, SQL, llamadas a API, matemáticas, descripción de tablas y resumen. 600 instrucciones y más de 200.000 conversaciones con usuario simulado; puntuación de 0 a 100.
- 15 modelos, entre ellos gpt-4.1-2025-04-14, o3-2025-04-16, gpt-4o-2024-11-20, claude-3-7-sonnet-20250219, gemini-2.5-pro-preview-03-25 y Deepseek-R1.
- **Longitud del contexto: no controlada ni medida en tokens.** Solo el resumen usa contexto largo (decenas de miles de tokens).

## Resultados

- De FULL a SHARDED el rendimiento cae un 39 % de media, en todos los modelos y tareas, también en los de razonamiento. CONCAT conserva el 95,1 % de FULL: no falla la información.
- La aptitud (percentil 90) baja un 16 %; la falta de fiabilidad (distancia entre los percentiles 90 y 10) sube un 112 %.
- Código (FULL/CONCAT/SHARDED): GPT-4.1 96,6/88,7/72,6; Gemini 2.5 Pro 97,4/95,7/68,1; Claude 3.7 Sonnet 78,0/76,2/65,6.
- Basta con dos fragmentos (probado con GPT-4o y GPT-4o-mini).
- Repetir todo en un turno final recupera solo parte: GPT-4o, 93,0 FULL, 59,1 SHARDED, 76,6 con recapitulación.
- Causa propuesta, correlacional: el modelo responde pronto y se aferra a su respuesta. Cita literal: «the LLM does not successfully invalidate its prior assumptions and overly relies on its previous attempts» (apéndice F.2).
- Contraejemplo: en traducción por tandas, con subtareas separables por turno, no hay caída (GPT-4o: BLEU 35,9 FULL, 40,9 SHARDED).
- Cita literal: «starting a new conversation that repeats the same information might yield significantly better outcomes than continuing an ongoing conversation» (sección 7.4).

## Qué dice sobre la thesis

- **Mecanismo:** interferencia, pero de los intentos anteriores del modelo sobre un mismo objetivo, no entre objetivos. La longitud queda sin separar.
- **Dirección:** matiza. Apoya empezar una conversación nueva con la especificación consolidada; no dice nada de varios objetivos, y la traducción indica que las subtareas separables en serie no degradan.
- **Relevancia:** indirecta (código en chat simulado, sin agente ni herramientas).

## Límites

- De los autores: usuario simulado; fragmentos mínimos, poco realistas; solo tareas analíticas, en inglés. Creen que subestiman el efecto real.
- Míos: SHARDED es más largo que FULL y no hay condición de igual longitud; causas correlacionales; modelos de mediados de 2025.

## Credibilidad

- **Nivel:** alta.
- Revisado por pares. Firman Microsoft Research y Salesforce Research; código y datos publicados. El resultado no favorece a ningún modelo, tampoco a Phi-4, de Microsoft.
