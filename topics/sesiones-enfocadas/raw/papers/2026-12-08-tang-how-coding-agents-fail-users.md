---
title: "How Coding Agents Fail Their Users: A Large-Scale Analysis of Developer-Agent Misalignment in 20,574 Real-World Sessions (Tang et al., 2026)"
source: "https://arxiv.org/abs/2605.29442"
type: papers
ingested: 2026-12-08
tags: [failure-analysis, coding-agents, instruction-following, multi-turn]
summary: "Estudio observacional de 20.574 sesiones reales de agentes de programación (1.639 repositorios), con 16.118 episodios de desalineación etiquetados por GPT-5.4. La causa más frecuente es no seguir una instrucción recibida con claridad (36,49%); la pérdida de contexto entre turnos explica el 4,30%. No analiza la desalineación según la longitud de la sesión."
---

# How Coding Agents Fail Their Users: A Large-Scale Analysis of Developer-Agent Misalignment in 20,574 Real-World Sessions

> Ningzhi Tang, Chaoran Chen, Gelei Xu et al. 28 de mayo de 2026 (v2, 31 de agosto de 2026). Actas de EMNLP 2026, congreso principal (DOI 10.18653/2026.emnlp-main.1011), con revisión por pares; comprobado en ACL Anthology. Leído el 2026-12-08 en https://arxiv.org/html/2605.29442.

## Qué se midió

- 20.574 sesiones públicas: 14.789 de SpecStory y 5.785 de SWE-chat, de septiembre de 2024 a abril de 2026, con Cursor, Claude Code, Codex, OpenCode y otros.
- Modelos de los agentes: no se analizan; en SWE-chat el 94,9% de las respuestas son de la familia Claude.
- Desalineación: ruptura visible porque el desarrollador corrige o protesta. Extracción y anotación con GPT-5.4: 16.118 episodios válidos.
- Tamaño: mediana de 1 a 8 turnos de usuario según el agente; sin tokens. Objetivos por sesión: no se cuentan.
- Validación humana: precisión 0,93; exactitud del juez 0,82 de media y 0,72 en causas.

## Resultados

- Causas: no seguir una instrucción clara 36,49%; no determinable 26,85%; instrucción poco especificada 15,36%; pérdida de contexto 4,30%, sexta de siete.
- Síntoma más común: violar una restricción explícita, 38,33%.
- Las sesiones de CLI tienen más turnos (mediana 5 frente a 3) y menos desalineación por turno (0,051 frente a 0,132).
- Si una sesión tiene desalineación, la siguiente del mismo repositorio la tiene con probabilidad 0,519, frente a 0,336.
- Cita literal: «Context Loss (C4, 4.30%) is less frequent but marks a distinct pattern: the agent fails to carry forward earlier constraints or decisions» (4.1 RQ1, Additional cause distribution).

## Qué dice sobre la thesis

- **Mecanismo:** longitud, de forma indirecta: «Context Loss» es no arrastrar restricciones o decisiones anteriores. No mide interferencia.
- **Dirección:** matiza: la pérdida de contexto existe en sesiones reales pero es causa menor; el fallo dominante, no seguir instrucciones explícitas, no se cruza con la longitud ni con el número de objetivos.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: sesgo de selección; solo se ve la desalineación que provoca una corrección; IDE y CLI difieren en agente y tareas; clasificación con LLM.
- Míos: no cruza la desalineación con la posición del turno ni con la longitud de la sesión; el eje de causas es el menos fiable; los turnos largos del agente se truncan más en las sesiones largas (hasta 500 caracteres), lo que puede ocultar pérdidas de contexto.

## Credibilidad

- **Nivel:** alta. Subo el nivel asignado (media): he confirmado la publicación en EMNLP 2026, con revisión por pares.
- Firman autores de University of Notre Dame, Vanderbilt University y Google; financiación parcial de Google, Adobe y la NSF.
