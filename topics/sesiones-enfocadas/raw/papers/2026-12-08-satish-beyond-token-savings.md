---
title: "Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents (Satish et al., 2026)"
source: "https://arxiv.org/abs/2609.32961"
type: papers
ingested: 2026-12-08
tags: [context-compaction, coding-agents, swe-bench, context-length]
summary: "Casi 35.000 ejecuciones de mini-swe-agent con tres modelos abiertos en SWE-bench Verified y Terminal-Bench 1.0, comparando el historial completo con políticas de compresión. En SWE-bench las políticas quedan entre 11,0 puntos por debajo y 0,7 por encima del contexto completo; en Terminal-Bench, 11 de 12 pierden entre 5 y 13 puntos. Retrasar la compresión de 10K a 20K tokens sube la resolución de 50,7% a 62,7% (resumen libre, Qwen)."
---

# Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents

> Ritul Satish, Prasoon Sinha, Akiho Kawada et al. 26 de septiembre de 2026 (v1). Preprint de arXiv sin sede indicada; revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/html/2609.32961.

## Qué se midió

- Agente mini-swe-agent 2.2.6 con modelos abiertos: Qwen3.5-35B-A3B (máximo de 102.400 tokens), Devstral-Small-2-24B y GLM-4.7-Flash (65.536).
- Tareas: 100 incidencias de SWE-bench Verified y 40 de Terminal-Bench 1.0 (25 y 15 en los barridos); tres ejecuciones por tarea, política y modelo.
- Condiciones: historial completo sin comprimir (FC) frente a políticas de truncado, borrado de salidas de herramientas y resumen. Umbrales de disparo: de 10K a 24K tokens en SWE-bench y de 2K a 7K en Terminal-Bench. La instrucción de la tarea nunca se comprime.
- Objetivos: uno por sesión (una incidencia o una tarea de terminal).
- Métrica: tasa de resolución.

## Resultados

- SWE-bench, Qwen: las políticas usan de 0,4 a 0,7 veces los tokens de FC y quedan entre 11,0 puntos por debajo y 0,7 por encima. Borrar salidas de herramientas (TRC, 53,7%) casi iguala a FC; el resumen libre (SU) pierde 11,0 puntos.
- Terminal-Bench, Qwen: 11 de 12 políticas pierden de 5 a 13 puntos.
- Por tareas (Qwen, SWE-bench): la compresión resuelve de 2 a 7 de las 47 que FC falla y pierde de 6 a 14 de las 53 que FC resuelve.
- Subir el umbral de 10K a 20K baja las compresiones de 4,85 a 1,15 por intento y, con SU, sube la resolución de 50,7% a 62,7% (25 tareas, Qwen). Con SS-p, Qwen pasa de 50,7% a 73,3%; Devstral sigue en 72-73%.
- Cita literal: «Retaining more history before compression can therefore reduce repeated interventions while improving success and efficiency.» (4 Results, Observation #3).
- Cita literal: «SWE-bench agents can recover working context from code and patches» (4 Results, Observation #1).

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** contradice: el historial acumulado completo rindió igual o mejor que casi todas sus versiones recortadas, y recortar más tarde fue mejor que recortar pronto.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: las diferencias entre modelos no aíslan causas; los umbrales se calibran por modelo; el coste es estimado.
- Míos: modelos abiertos pequeños; ventanas de 65K a 102K tokens y umbrales de 2K a 24K, lejos de una sesión larga de trabajo; un objetivo por sesión, así que no mide interferencia; no hay brazo de sesión nueva.

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares confirmada. Firman cuatro autores de The University of Texas at Austin; no se aprecia interés comercial.
