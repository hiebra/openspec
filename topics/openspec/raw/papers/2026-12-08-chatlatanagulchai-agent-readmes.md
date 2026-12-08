---
title: "Agent READMEs: An Empirical Study of Context Files for Agentic Coding (Chatlatanagulchai et al., 2025)"
source: "https://arxiv.org/html/2511.12884v1"
type: papers
ingested: 2026-12-08
tags: [agents-md, claude-md, context-files, documentation-maintenance, empirical-study]
summary: "Analiza 2.303 ficheros de contexto (CLAUDE.md, AGENTS.md, copilot-instructions.md) de 1.925 repositorios. Se mantienen: 59-67 % se modifican en varios commits, con cambios pequeños y frecuentes. Pero contienen sobre todo instrucciones funcionales (comandos 62,3 %, arquitectura 67,7 %) y rara vez no funcionales (seguridad 14,5 %). No mide si los agentes los usan ni si recogen el porqué."
---

# Agent READMEs: An Empirical Study of Context Files for Agentic Coding

> Worawalan Chatlatanagulchai, Hao Li, Yutaro Kashiwa, Brittany Reid, et al. 17 de noviembre de 2025 (arXiv v1, cs.SE). Preprint, sin revisión por pares conocida. Leído el 2026-12-08 en https://arxiv.org/html/2511.12884v1.

## Qué se midió

- 2.303 ficheros de contexto de 1.925 repositorios de código abierto, para Claude Code, OpenAI Codex y GitHub Copilot (RQ1 estructura y legibilidad).
- RQ2: mantenimiento, con el historial de commits de esos ficheros: 5.655 commits (Claude Code), 2.767 (Codex), 2.237 (Copilot).
- RQ3: clasificación manual de contenido en 16 tipos de instrucción. RQ4: clasificación automática.
- No hay modelos ni versiones de agente identificados como variable; los ficheros son de 2025.

## Resultados

- Cita literal (RQ2, «Answer to RQ2»): «Agent context files are are actively maintained and a majority (59% to 67%) are modified in multiple commits, with Claude Code files receiving significantly more commits than others. Maintenance typically occurs in short bursts, with updates often performed about a day apart, and evolution is driven mainly by small incremental additions rather than large-scale deletions or rewrites.» (sic: «are are»). Figura 5(a): 67,4 % de los ficheros de Claude Code, 59,7 % de Copilot y 59,2 % de Codex.
- Cita literal (resumen): «these files are not static documentation but complex, difficult-to-read artifacts that evolve like configuration code».
- Contenido (resumen): comandos de construcción y ejecución 62,3 %, detalles de implementación 69,9 %, arquitectura 67,7 %; «non-functional requirements like security (14.5%) and performance (14.5%) are rarely specified».
- Motivación de RQ2: citan trabajos previos según los cuales la documentación tradicional (README) se mantiene «far less actively than source code».

## Qué dice sobre la thesis

- **B2 (deriva):** refuta en parte, en el caso de las reglas permanentes: los ficheros de contexto en el repositorio sí se mantienen, y con cambios pequeños y seguidos. Pero «mantenerse» se mide por commits, no por que reflejen lo acordado. Los autores no comprueban exactitud ni obsolescencia.
- **D2 (estar en el repositorio no ayuda a mantenerla):** apoya la thesis a favor de D: los ficheros viven en el repositorio y se mantienen como configuración. Matiz: no se compara con ningún otro sitio, así que no distingue «por estar en el repositorio» de «por ser de uso diario».
- **Salvedad (nadie lo consulta):** no se mide si los agentes los leen ni los siguen; los autores solo hablan de uso previsto.
- Brecha: el contenido es sobre todo qué y cómo; no se mide cuánto es porqué o intención del cambio.
- Relevancia: indirecta (reglas permanentes, no planes por cambio).

## Límites

- De los autores: solo repositorios de código abierto públicos con estos ficheros (sesgo de selección: los que los adoptan y los mantienen); clasificación manual de una muestra.
- Míos: preprint v1; el mantenimiento se mide por frecuencia de commits, no por exactitud; no distingue ediciones hechas por el propio agente.

## Credibilidad

Media: muestra grande y método transparente sobre historial real, pero preprint, sin medida de calidad ni de uso, y con sesgo de supervivencia.
