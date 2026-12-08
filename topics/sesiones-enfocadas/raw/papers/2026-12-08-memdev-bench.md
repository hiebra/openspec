---
title: "MemDev-Bench: Does Memory Help Code Agents? Benchmarking Memory Systems over Real Repository Histories (Chen et al., 2026)"
source: "https://arxiv.org/abs/2610.27524"
type: papers
ingested: 2026-12-08
tags: [coding-agents, swe-bench, memory, session-persistence, distractors, context-length]
summary: "Mide si el historial de tareas anteriores del mismo repositorio ayuda a un agente de programación, dado como trayectorias en bruto dentro de la ventana o mediante cinco sistemas de memoria. En 133 tareas que solían fallar sin memoria, la resolución sube del 35,3 % al 37,3-39,6 % con trayectorias y hasta el 42,6 % con memoria; el historial no relacionado aumenta las regresiones."
---

# MemDev-Bench: Does Memory Help Code Agents? Benchmarking Memory Systems over Real Repository Histories

> Guorui Chen, Tao Liu, Zhenzhen Huang et al. 20 de octubre de 2026 (v1). Preprint en arXiv (cs.AI), sin campo «Comments»: revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/abs/2610.27524.

## Qué se midió

- Tareas de SWE-bench Verified precedidas de tareas históricas del mismo repositorio, anteriores en el tiempo y anotadas por relevancia: 133 tareas «Improvement» (fallan sin memoria en al menos dos de tres ejecuciones) y 50 «Preservation» (se resuelven sin memoria). Tres ejecuciones.
- Agente: Claude Code 2.1.170 con DeepSeek-V4-Flash, compactación automática y memoria persistente desactivadas.
- Historiales: «Relevant» (3-10 tareas relacionadas), «Noisy» (7-21, con no relacionadas) y «Repo» (13-35).
- Condiciones: NoMem; FullTraj (trayectorias históricas en bruto dentro del contexto del agente); cinco sistemas de memoria (A-Mem, Mem0, MemOS, Supermemory, Claude-Mem), que entregan notas o resúmenes.
- Tamaño de ventana: no se indica. Tokens de entrada acumulados por tarea: 6,45 M (NoMem); 16,31 / 24,11 / 32,86 M (FullTraj).
- Métricas: % resuelto, Rescue, Harm, pasos.

## Resultados

Orden: Relevant / Noisy / Repo.

- Improvement: NoMem 35,3 % (±2,7); FullTraj 39,1 / 37,3 / 39,6 %; Claude-Mem 41,6 / 40,1 / 42,6 %, con una entrada similar a la de NoMem.
- Preservation: NoMem 94,0 %; FullTraj 97,3 / 92,7 / 90,0 %, con Harm de 0,7 / 4,2 / 6,7 %; media de los cinco sistemas 94,9 / 93,5 / 93,3 %.
- Pasos en Improvement: FullTraj 141,7 / 114,5 / 113,1 frente a 185,1 de NoMem.
- Cita literal: «FullTraj uses about 34% fewer steps and 28% fewer output tokens than NoMem» (§4.4).
- Cita literal: «Thus, history noise tends to introduce regressions rather than reducing the benefit of useful history.» (§4.1).

## Qué dice sobre la thesis

- **Mecanismo:** ambos; longitud y relación entre tareas varían a la vez.
- **Dirección:** matiza. El historial relacionado dentro de la ventana ayuda, contra la tesis; pero las notas externas dan igual o más acierto, y el trabajo no relacionado en la ventana trae regresiones, a favor.
- **Relevancia:** directa (agentes de programación).
- Dónde estaba la información útil: en FullTraj, dentro de la misma ventana que la tarea nueva (trayectorias inyectadas, no generadas en vivo); en los sistemas de memoria, en un almacén externo que una sesión nueva consulta. La ventaja propia de la ventana es de pasos, no de acierto.

## Límites

- De los autores (§6): solo Verified y una única configuración de agente y modelo.
- Míos: las ganancias (de 0 a 7,3 puntos) son del orden de las desviaciones entre ejecuciones (0,8 a 5,3); el historial se inyecta, no viene de una sesión viva con varios objetivos; no da el tamaño del contexto por llamada.

## Credibilidad

- **Nivel:** media.
- Preprint. Firman Southeast University, Southern University of Science and Technology y la empresa MemoraX AI, cuyo interés no he verificado. Diseño cuidadoso: línea base repetida aparte e intervalos bootstrap.
