---
title: "Multi-Agents: What's Actually Working (Yan, 2026)"
source: "https://cognition.ai/blog/multi-agents-working"
type: articles
ingested: 2026-12-08
tags: [vendor-guidance, coding-agents, context-rot, context-length, handoff]
summary: "Artículo de Cognition con una sola cifra de producción y sin comparación controlada: Devin Review encuentra de media 2 errores por PR, en torno al 58 % graves. El autor afirma que la revisión funciona mejor cuando el revisor parte de un contexto limpio y lo atribuye a la degradación por longitud."
---

# Multi-Agents: What's Actually Working

> Walden Yan (Cognition). 2026-04-22. Blog del fabricante de Devin, sin revisión por pares. Leído el 2026-12-08 en https://cognition.ai/blog/multi-agents-working, que ese día redirige a https://cognition.com/blog/multi-agents-working.

## Qué se midió

- No hay medición controlada. El único dato de calidad es de producción, sin método, muestra ni periodo: los errores que Devin Review encuentra en PR escritos por Devin.
- No da cifras que comparen un revisor con contexto compartido y otro con contexto limpio.
- Modelos que nombra: SWE-1.5, Claude Sonnet 4.5, SWE 1.6 y Opus 4.5; Claude y GPT sin versión. Sin tamaños de contexto en tokens.

## Resultados

- Devin Review encuentra de media 2 errores por PR, en torno al 58 % graves.
- Revisor sin contexto previo. Cita literal: «Interestingly, we found this technique to work best when the coding and review agents do not share any context beforehand.» (sección «1) The Code-Review-Loop that’s so stupid it shouldn’t work»). Afirmado sin datos.
- Lo explica por la longitud. Cita literal: «Perhaps more importantly though, having a clean context makes the agent smarter because of the math of attention.» (misma sección). Afirmado sin datos propios: solo enlaza la página de Chroma sobre context rot.
- El agente que escribe filtra con su contexto amplio los errores que devuelve el revisor.
- Para consultar a un modelo más capaz recomienda lo contrario. Cita literal: «We found that for today’s models, a reasonable 80/20 solution is to just share a fork of the full context of the primary model with the smart model.» (sección «2) Large, expensive models are back - introducing “Smart Friend”»). Afirmado sin datos.
- Mantiene la objeción de 2025 a los agentes que escriben en paralelo: las escrituras siguen en un solo hilo.

## Qué dice sobre la thesis

- **Mecanismo:** longitud, afirmada. El resto trata del traspaso de contexto entre agentes, ajeno a los dos mecanismos.
- **Dirección:** matiza. Apoya el contexto limpio para quien verifica, pero para consultar a un modelo más capaz recomienda compartir el contexto entero, y mantiene un único agente que escribe.
- **Relevancia:** directa (agentes de programación).

## Límites

- Del autor: los ciclos de revisión pueden alargarse; quedan abiertos los problemas de comunicación entre agentes.
- Míos: la cifra de 2 errores por PR no tiene línea base ni aísla el efecto del contexto limpio; no explica cómo clasifica la gravedad; la explicación por atención es una hipótesis del autor.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares. Lo firma Walden Yan, de Cognition, que vende Devin y Devin Review, los productos que describe. Es fuente autorizada de lo que ese fabricante hace en producción, no prueba de que funcione.
