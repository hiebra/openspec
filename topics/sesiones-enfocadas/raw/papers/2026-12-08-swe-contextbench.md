---
title: "SWE Context Bench: A Benchmark for Context Learning in Coding (Zhu et al., 2026)"
source: "https://arxiv.org/abs/2602.08316"
type: papers
ingested: 2026-12-08
tags: [coding-agents, swe-bench, memory, session-persistence, distractors]
summary: "Mide si un agente de programación resuelve mejor una tarea cuando recibe la experiencia de una tarea relacionada ya resuelta. Con Claude Code (Claude Sonnet 4.5) en 99 tareas, un resumen correcto de 217 tokens sube la resolución del 26,26 % al 34,34 %; la trayectoria completa correcta, de unos 25.600 tokens, solo al 27,27 %."
---

# SWE Context Bench: A Benchmark for Context Learning in Coding

> Jiayuan Zhu, Junde Wu, Minhao Hu et al. 9 de febrero de 2026 (v1); leída la v3, de 6 de mayo de 2026. Preprint en arXiv (cs.SE), sin campo «Comments»: revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/abs/2602.08316.

## Qué se midió

- 376 tareas relacionadas, por referencias reales entre issues y pull requests, con 1.100 tareas «de experiencia» de SWE-Bench (Lite, Multilingual, Verified). Versión Lite: 99 y 300.
- El fondo de experiencia son las trayectorias de Claude Code (Claude Sonnet 4.5) en esas 1.100 tareas, sin filtrar por acierto.
- Cada tarea relacionada corre en un entorno nuevo y recibe la experiencia como artefacto: la trayectoria completa (25.633,7 tokens de media) o su resumen final (217,1 tokens).
- Lite, Claude Sonnet 4.5, cinco condiciones: sin contexto; trayectoria o resumen correctos («oracle»); trayectoria o resumen elegidos por el agente.
- Métrica: % de tareas resueltas según los tests. Una ejecución por condición.

## Resultados

- Resueltas en Lite (Tabla 4): sin contexto 26,26 %; trayectoria correcta 27,27 %; trayectoria elegida 26,26 %; resumen correcto 34,34 %; resumen elegido 22,22 %.
- El agente elige mal: su trayectoria es la correcta en el 18,18 % de los casos (136.907 tokens de media) y su resumen en el 36,36 % (Tabla 5).
- En las 376 tareas, el resumen correcto sube a Claude Sonnet 4.5 del 19,68 % al 23,40 % y a GPT-5.3 Codex del 22,60 % al 23,94 % (Tabla 3).
- Cita literal: «Our experiments show that context learning is beneficial only when the reused context is both compact and correctly selected.» (§5).

## Qué dice sobre la thesis

- **Mecanismo:** ambos. Longitud: la trayectoria de 25,6K tokens rinde menos que su resumen de 217. Interferencia: la experiencia mal elegida empeora el resultado.
- **Dirección:** matiza. El trabajo anterior ayuda al posterior, pero la información útil estaba en un resumen corto que lee una sesión nueva, no en una ventana compartida: ninguna condición prolonga la sesión anterior. Cita literal: «Context learning is enabled only through explicit retrieval from the context pool, with no implicit state carryover between runs.» (§3.1).
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores (A.4, A.5): sin validación humana completa de las tareas; el fondo de experiencia contiene soluciones parciales o erróneas.
- Míos: 99 tareas y una ejecución, sin intervalos: de 26,26 % a 27,27 % hay una sola tarea. No dice si el artefacto va en el prompt o en un fichero. Falta la condición de sesión continua, así que no compara sesión acumulada con sesión nueva.

## Credibilidad

- **Nivel:** media.
- Preprint. Firman autores de seis universidades (Oxford, Edimburgo, TU Múnich, NUS, MBZUAI, Carnegie Mellon) y de la empresa MemoraX AI, cuyo interés no he verificado.
