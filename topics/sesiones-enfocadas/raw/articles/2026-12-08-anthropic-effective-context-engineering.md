---
title: "Effective context engineering for AI agents (Rajasekaran et al., 2025)"
source: "https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents"
type: articles
ingested: 2026-12-08
tags: [vendor-guidance, context-rot, context-length, context-compaction, memory, coding-agents]
summary: "Artículo de ingeniería de Anthropic, sin mediciones propias. Afirma que el rendimiento baja de forma gradual al crecer el contexto y recomienda el conjunto mínimo de tokens de alta señal, compactación, notas fuera del contexto y subagentes con contexto limpio que devuelven resúmenes de 1.000 a 2.000 tokens."
---

# Effective context engineering for AI agents

> Prithvi Rajasekaran, Ethan Dixon, Carly Ryan et al. (equipo Applied AI de Anthropic). 2025-09-29; modificado el 2026-10-18 según sus metadatos. Blog del fabricante, sin revisión por pares. Leído el 2026-12-08 en https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, que ese día redirige a https://www.anthropic.com/research/effective-context-engineering-for-ai-agents.

## Qué se midió

- No se midió nada: no hay experimentos ni datos propios.
- Se apoya en estudios ajenos (enlaza la página de Chroma sobre context rot) y en otro artículo de Anthropic, sin reproducir cifras.
- Único modelo con versión: Claude Sonnet 4.5. Sin umbrales en tokens.

## Resultados

No hay resultados medidos. Lo que afirma:

- Al crecer el contexto baja la capacidad de recuperar información, en todos los modelos; lo atribuye a estudios externos, sin cifras.
- La degradación es gradual. Cita literal: «These factors create a performance gradient rather than a hard cliff: models remain highly capable at longer contexts but may show reduced precision for information retrieval and long-range reasoning compared to their performance on shorter contexts.» (sección «Why context engineering is important to building capable agents»). Afirmado sin datos; lo explica con un presupuesto de atención (n² relaciones entre n tokens).

Lo que recomienda:

- Contexto mínimo. Cita literal: «good context engineering means finding the smallest possible set of high-signal tokens that maximize the likelihood of some desired outcome» (sección «The anatomy of effective context»).
- Para tareas largas: compactación, notas persistentes fuera del contexto y subagentes. Cita literal: «Rather than one agent attempting to maintain state across an entire project, specialized sub-agents can handle focused tasks with clean context windows.» (sección «Sub-agent architectures»). Cada subagente devuelve un resumen, a menudo de 1.000 a 2.000 tokens.
- Dice que ese patrón dio una mejora sustancial frente a un solo agente en investigación, sin dar la cifra.

## Qué dice sobre la thesis

- **Mecanismo:** ambos, solo afirmados; sobre todo la longitud. La interferencia aparece como contaminación del contexto.
- **Dirección:** apoya, solo como recomendación: pide el contexto más pequeño posible y tareas enfocadas con contexto limpio, aunque habla de gradiente, no de precipicio.
- **Relevancia:** directa en parte: habla de agentes en general, con Claude Code como ejemplo.

## Límites

- De los autores: mínimo no significa corto; una compactación agresiva pierde contexto que luego importa; los modelos más capaces necesitan menos ingeniería.
- Míos: ningún dato propio; el argumento de n² no es una medición; no compara una sesión con varios objetivos con sesiones separadas.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares. Lo firma el equipo Applied AI de Anthropic, que comercializa los modelos y la plataforma que menciona: es fuente autorizada de lo que aconseja, no prueba de que funcione.
