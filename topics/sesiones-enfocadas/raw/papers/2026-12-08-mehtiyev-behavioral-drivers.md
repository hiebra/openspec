---
title: "Beyond Resolution Rates: Behavioral Drivers of Coding Agent Success and Failure (Mehtiyev et al., 2026)"
source: "https://arxiv.org/abs/2604.02547"
type: papers
ingested: 2026-12-08
tags: [coding-agents, swe-bench, failure-analysis, session-size, context-length]
summary: "Analiza 9.374 trayectorias de 19 agentes sobre las 500 tareas de SWE-bench Verified. Dentro de cada agente, las ejecuciones fallidas son más largas (del 14,0 % al 111,9 %). Dentro de cada tarea el signo se invierte (44,0 pasos de media las resueltas frente a 39,6 las fallidas), así que la longitud refleja sobre todo la dificultad de la tarea."
---

# Beyond Resolution Rates: Behavioral Drivers of Coding Agent Success and Failure

> Tural Mehtiyev y Wesley Assunção. 2 de abril de 2026 (arXiv v1). Preprint; la cabecera usa una plantilla de congreso de 2026 sin nombre de sede. Revisión por pares: «no verificado». Leído el 2026-12-08 en https://arxiv.org/abs/2604.02547.

## Qué se midió

- Estudio observacional de 9.374 trayectorias de la clasificación pública de SWE-bench Verified: 19 agentes por 500 tareas, una ejecución por agente y tarea, un objetivo por sesión.
- 8 herramientas (SWE-agent, OpenHands, Trae, Skywork, CodeSweep, EPAM-AI, SAGE y Sonar) y 14 modelos; entre ellos: claude-opus-4.5, claude-4-sonnet, claude-3.5-sonnet, claude-3-opus, gpt-5, gpt-4o, gpt-4, kimi-k2 y qwen-32b.
- La longitud se mide en pasos, no en tokens.
- Dos comparaciones. A: fijar el agente y comparar sus ejecuciones resueltas y fallidas entre tareas. B: fijar la tarea y comparar los agentes que la resuelven con los que fallan, en las 416 tareas que unos resuelven y otros no.

## Resultados

- A: en los 19 agentes, las ejecuciones fallidas son más largas, entre +14,0 % (OpenHands con gpt-5) y +111,9 % (SWE-agent con lm-32b), todas con p < 0,001.
- La longitud crece con la dificultad de la tarea en todos los agentes (ρ de Spearman entre −0,13 y −0,57).
- B: el signo se invierte. Las ejecuciones resueltas tienen 44,0 pasos de media frente a 39,6 de las fallidas, y son más largas en 263 de 416 tareas (63 %; p = 1,9 × 10⁻⁹).
- Cita literal: «The widely reported correlation between trajectory length and failure reverses direction once task difficulty is controlled, revealing it as a confound.» (Abstract).
- Lo que sí distingue el éxito es la estructura: los agentes que retrasan su primera edición resuelven más (ρ = +0,68) y los que validan más, también (ρ = +0,50).

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** matiza: quita valor a una prueba habitual del mecanismo de longitud, la de que las trayectorias largas fallan más, porque a igual tarea las que aciertan son algo más largas. No mide tokens ni sesiones con varios objetivos.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: datos observacionales; la comparación dentro de la tarea sigue confundida con la identidad del agente; una sola ejecución por tarea; solo Python y 12 repositorios.
- Míos: los pasos son un indicador indirecto del tamaño del contexto; los agentes más capaces pueden ser los que dan más pasos, así que B tampoco aísla el efecto de la longitud.

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares confirmada. Autores de North Carolina State University, sin interés comercial aparente. Usan datos públicos de la clasificación.
