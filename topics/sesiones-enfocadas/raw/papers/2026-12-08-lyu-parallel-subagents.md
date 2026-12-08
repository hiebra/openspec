---
title: "When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction (Lyu et al., 2026)"
source: "https://arxiv.org/abs/2611.33893"
type: papers
ingested: 2026-12-08
tags: [coding-agents, session-persistence, context-rot, context-compaction, handoff, session-size]
summary: "Compara en Codex un agente único con uno que delega en subagentes al construir programas completos (NL2Repo y ProgramBench), con GPT-5.6 Sol y GPT-6.1 Sol. En ejecuciones largas, una cadena de sesiones nuevas (contexto vaciado cada 3 h) avanza más rápido en la primera hora que la sesión reanudada en los seis casos, pero solo acaba claramente por encima en uno (delta con GPT-6.1 Sol: 91,7 y 89,3 frente a 82,5)."
---

# When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction

> Zhiheng Lyu, Chengyu Yin, Lingming Zhang. 25 de noviembre de 2026 (v1). Preprint de arXiv sin sede indicada; revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/html/2611.33893.

## Qué se midió

- Codex CLI con GPT-5.6 Sol, GPT-6 Sol y GPT-6.1 Sol; réplica menor con Opus 5.5 en Claude Code 2.1.283.
- Tarea: construir un programa completo desde su especificación (NL2Repo y ProgramBench). Métrica: porcentaje de pruebas ocultas superadas.
- Experimento relevante (§5.1, Codex 0.154): en tres tareas difíciles (delta, lightningcss, solar), desde el código del agente único tras 8-12 h parten dos continuaciones: la sesión reanudada, con compactación automática, y una cadena de sesiones nuevas cuyo contexto se vacía cada 3 h. Con GPT-5.6 Sol y GPT-6.1 Sol: seis paneles, de una a tres ejecuciones por configuración.
- Objetivos: uno por ejecución; la cadena sigue con el mismo objetivo. Sin tokens.

## Resultados

- La cadena va por delante en la primera hora en los seis paneles: de 0,3 a 0,7 puntos con GPT-5.6 Sol y 3,5 con GPT-6.1 Sol en delta.
- Final claramente mayor solo en delta con GPT-6.1 Sol: las dos cadenas acaban en 91,7 y 89,3 y la sesión que conservó su contexto en 82,5 (partían de 81,8). En los otros cinco, finales parecidos.
- Allí, en la primera hora, la sesión reanudada dedicó 52 de sus 55 comparaciones al único asunto pendiente de sus notas; las nuevas releyeron notas y manual y compararon 37 y 22 funcionalidades.
- En otro caso descartan la pérdida de contexto: la sesión compactó 15 veces y cada resumen conservaba el puntero exacto.
- Cita literal: «A fresh session starts faster than a resumed one, and the two usually end close.» (5.1).

## Qué dice sobre la thesis

- **Mecanismo:** longitud, entendida como sesión larga acumulada («context rot» para los autores). No mide interferencia.
- **Dirección:** apoya, débilmente: vaciar el contexto y seguir desde el código y las notas en disco aceleró el arranque sin penalización, pero el final solo mejoró en uno de seis casos.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: tareas elegidas, no muestreadas; el caso de delta tiene una sola ejecución reanudada; la causa queda abierta.
- Míos: un solo objetivo, así que mide el desgaste de una sesión larga y no la acumulación de objetivos; la sesión reanudada ya estaba compactada, luego no compara estrictamente contexto largo con corto; las sesiones nuevas dependen de las notas de la anterior.

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares confirmada. Firman tres autores de University of Illinois Urbana-Champaign; anuncian publicar trayectorias y datos.
