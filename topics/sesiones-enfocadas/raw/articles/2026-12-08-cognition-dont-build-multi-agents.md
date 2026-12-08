---
title: "Don’t Build Multi-Agents (Yan, 2025)"
source: "https://cognition.ai/blog/dont-build-multi-agents"
type: articles
ingested: 2026-12-08
tags: [vendor-guidance, coding-agents, handoff, context-compaction, failure-analysis]
summary: "Artículo de opinión de Cognition, sin mediciones. Sostiene que repartir una misma tarea entre subagentes pierde contexto y decisiones implícitas, y propone por defecto un agente lineal de un solo hilo con contexto continuo, comprimido por otro modelo cuando la ventana se desborda."
---

# Don’t Build Multi-Agents

> Walden Yan (Cognition). 2025-06-12; modificado el 2026-03-15 según sus metadatos. Blog del fabricante de Devin, sin revisión por pares. Leído el 2026-12-08 en https://cognition.ai/blog/dont-build-multi-agents, que ese día redirige a https://cognition.com/blog/dont-build-multi-agents.

## Qué se midió

- No se midió nada. Argumenta con un ejemplo hipotético (clonar Flappy Bird repartiendo fondo y pájaro entre dos subagentes) y con dos casos descritos de palabra: los subagentes de Claude Code a junio de 2025 y los modelos que aplicaban ediciones en 2024.
- No nombra ningún modelo con su versión, ni da tamaños de contexto en tokens ni tasas de fallo.

## Resultados

No hay resultados medidos. Las tesis del autor, todas afirmadas sin datos:

- Primer principio. Cita literal: «Share context, and share full agent traces, not just individual messages» (sección «Principle 1»).
- Segundo principio: cada acción lleva decisiones implícitas, y las decisiones que chocan dan malos resultados.
- Arquitectura por defecto: un agente lineal de un solo hilo, con contexto continuo. Si la ventana se desborda, propone un modelo dedicado a comprimir el historial, y admite que es difícil hacerlo bien.
- Sobre los subagentes de Claude Code, que normalmente solo responden una pregunta y no escriben código. Cita literal: «The benefit of having a subagent in this case is that all the subagent’s investigative work does not need to remain in the history of the main agent, allowing for longer traces before running out of context.» (sección «Claude Code Subagents»).
- Sobre varios agentes que colaboran. Cita literal: «The decision-making ends up being too dispersed and context isn’t able to be shared thoroughly enough between the agents.» (sección «Multi-Agents»).

## Qué dice sobre la thesis

- **Mecanismo:** ninguno. No habla de degradación por longitud ni de interferencia entre objetivos, sino de la información que se pierde al repartir una tarea.
- **Dirección:** matiza. Se opone a aislar contextos dentro de un mismo objetivo y defiende el contexto continuo; no dice nada de acumular varios objetivos en una sesión. Sirve para el coste del traspaso: lo que no se pasa se pierde.
- **Relevancia:** directa (agentes de programación).

## Límites

- Del autor: reconoce que el ejemplo puede parecer forzado y que sus teorías probablemente no son perfectas y cambiarán.
- Míos: ningún dato; trata de subagentes en paralelo dentro de una tarea, no de sesiones sucesivas con un traspaso escrito; el autor lo revisó en abril de 2026 en otro artículo.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares. Lo firma Walden Yan, de Cognition, que vende el agente Devin. Es fuente autorizada de cómo piensa ese fabricante, no prueba de que el contexto compartido rinda más.
