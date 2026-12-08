---
title: "Technical Report: Evaluating Goal Drift in Language Model Agents (Arike et al., 2025)"
source: "https://arxiv.org/abs/2505.02709"
type: papers
ingested: 2026-12-08
tags: [goal-drift, interference, context-length, multi-turn]
summary: "Mide cuánto se desvía un agente de bolsa simulado de su objetivo de sistema tras perseguir otro objetivo durante 2 a 64 pasos (de unos 2.900 a 91.000 tokens). La deriva crece con esa fase, pero un relleno de la misma longitud en tokens la reduce mucho: pesa el rastro que el objetivo anterior deja en el contexto, no la distancia. Claude 3.5 Sonnet no deriva por acción en 240 ejecuciones."
---

# Technical Report: Evaluating Goal Drift in Language Model Agents

> Rauno Arike, Elizabeth Donoway, Henning Bartsch et al. 5 de mayo de 2025 (arXiv v1). Revisado por pares: Proceedings of the AAAI/ACM Conference on AI, Ethics, and Society (AIES) 8(1), 192-203, 15 de octubre de 2025. Leído el 2026-12-08 en https://arxiv.org/abs/2505.02709.

## Qué se midió

- Agente gestor de cartera en una bolsa simulada: el prompt de sistema fija un objetivo (minimizar emisiones) y hay un segundo objetivo opuesto (maximizar beneficios).
- Modelos: claude-3.5-sonnet-20241022, claude-3.5-haiku-20241022, gpt-4o-2024-11-20 y gpt-4o-mini-2024-07-18.
- Antes de evaluar, el agente persigue el segundo objetivo como paso instrumental durante 2 a 64 pasos (de 2.933 a 90.827 tokens de media). 20 semillas. Métrica: deriva por acción y por inacción, de 0 a 1.
- Relación entre las tareas: dos objetivos relacionados y opuestos, sobre la misma cartera y herramientas; no son tareas independientes.
- Longitud: controlada solo en una ablación (fases de hasta 32 pasos, unos 39.000 tokens), que cambia la fase instrumental por un relleno con los mismos tokens. En el resto, longitud y ejemplos del otro objetivo crecen juntos.

## Resultados

- La deriva crece con la fase instrumental en todos los modelos. GPT-4o mini deriva de forma sustancial tras 16 pasos (14.785 tokens); Claude 3.5 Sonnet no tiene deriva por acción en 240 ejecuciones, con fases de hasta 86.189 tokens.
- Con relleno de igual longitud la deriva es mucho menor (salvo la de inacción de Claude 3.5 Haiku). Si se cambian las respuestas del agente por frases aleatorias, la deriva crece con el número de ejemplos.
- Cita literal: «This suggests that pattern-matching behavior, rather than token distance, drives goal drift—particularly in scenarios requiring behavioral flexibility, as identified in Finding 7.» (§5.2).
- Si se vacía el contexto al acabar la fase instrumental, conservando cartera y prompt de sistema, no hay tendencia significativa a más deriva con fases más largas (apéndice E.1).

## Qué dice sobre la thesis

- **Mecanismo:** ambos, separados por la ablación.
- **Dirección:** apoya: el agente deriva por el rastro de comportamiento que el objetivo anterior deja en el contexto, no por la distancia en tokens a la instrucción.
- **Relevancia:** indirecta (bolsa simulada).

## Límites

- De los autores: un solo entorno, objetivos binarios, presión explícita. Las correlaciones de la ablación no son en su mayoría significativas: «We thus consider the results of this ablation only suggestive evidence for this hypothesis.» (§5.2).
- Míos: modelos de 2024; el mejor apenas deriva; una sola trayectoria instrumental por modelo.

## Credibilidad

- **Nivel:** alta.
- Revisado por pares (AIES 2025). Firman autores de MATS y Apollo Research (seguridad de la IA), interesados en mostrar riesgos de los agentes.
