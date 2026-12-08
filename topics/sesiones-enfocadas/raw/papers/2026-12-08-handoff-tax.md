---
title: "The Handoff Tax: Continuing Non-Native Trajectories in LLM Agents (Ganz et al., 2026)"
source: "https://arxiv.org/abs/2608.24358"
type: papers
ingested: 2026-12-08
tags: [coding-agents, swe-bench, handoff, context-compaction, session-persistence]
summary: "Cambia de modelo a mitad de una tarea de SWE-bench Verified y varía lo que hereda el receptor: la trayectoria completa, un resumen o nada, conservando siempre los ficheros editados. Quitar la trayectoria perjudica cuando recibe el modelo débil (recupera el 28 % de la ventaja de calidad frente al 50 % con trayectoria, en Claude) y ayuda cuando recibe el fuerte (64 % frente a 47 %)."
---

# The Handoff Tax: Continuing Non-Native Trajectories in LLM Agents

> Roy Ganz, Mor Shpigel Nacson, Adi Kalyanpur et al. (AWS, Agentic AI). 25 de agosto de 2026 (v1). Preprint en arXiv (cs.AI), sin campo «Comments»: revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/abs/2608.24358.

## Qué se midió

- Las 500 tareas de SWE-bench Verified con mini-swe-agent. Un modelo empieza y, en un paso fijado de antemano, otro continúa.
- Pares: Claude Haiku 4.5 (LC, barato) y Claude Opus 4.7 (HC, capaz); GPT-5.6 Luna (LC) y GPT-5.6 Sol (HC). Dos direcciones: escalada (LC→HC) y descenso (HC→LC).
- Cuatro interfaces, todas con el árbol de trabajo intacto: Raw (trayectoria completa), Compact-pre y Compact-suf (un resumen del modelo saliente o del entrante sustituye a la trayectoria) y Traj-drop (sin trayectoria).
- 58.000 ejecuciones, un episodio por tarea y configuración. No da tamaños de contexto en tokens.
- Métricas: % resuelto, coste, pasos y QRec (parte de la ventaja de HC sobre LC que se recupera).

## Resultados

Tabla 1: % resuelto y, entre paréntesis, QRec.

- Descenso, Claude: LC solo 54,6; HC solo 75,8; Raw 65,6 (50); Compact-pre 66,8 (56); Traj-drop 60,9 (28).
- Descenso, GPT: LC solo 63,6; HC solo 85,8; Raw 81,0 (79); Compact-pre 79,8 (72); Traj-drop 75,4 (53).
- Escalada, Claude: LC solo 60,7; HC solo 79,2; Raw 69,2 (47); Compact-pre 71,8 (60); Traj-drop 72,4 (64). GPT: Raw 67,5 (36); Traj-drop 79,7 (84).
- Sin trayectoria, el receptor débil da 1,6 veces (Claude) y 2,0 veces (GPT) los pasos que da con el resumen.
- Cita literal: «dropping the sender’s trajectory helps an HC receiver but harms an LC receiver.» (§4.2).

## Qué dice sobre la thesis

- **Mecanismo:** ninguno de forma directa: un solo objetivo y longitud sin variar. Roza la interferencia: el historial de un modelo peor estorba al mejor.
- **Dirección:** matiza. El historial heredado solo ayuda si lo produjo el modelo más capaz, y un resumen conserva casi todo su valor; con el historial de un modelo peor, rinde más empezar limpio.
- **Relevancia:** directa (agentes de programación).
- Dónde estaba la información útil: en Raw, en la ventana que hereda el receptor; en Compact, en un resumen que sustituye a la ventana y que una sesión nueva también podría leer. En descenso, el resumen escrito por el modelo saliente no rinde menos que la trayectoria en Claude (QRec 56 frente a 50) y queda cerca en GPT (72 frente a 79).

## Límites

- De los autores: dos pares de modelos y un benchmark; un episodio por tarea, sin variabilidad entre repeticiones.
- Míos: el cambio de modelo se confunde con la pérdida de contexto: falta la condición en que el mismo modelo continúa tras perder o resumir su trayectoria.

## Credibilidad

- **Nivel:** media.
- Preprint. Firma AWS, que puede tener interés comercial en las conclusiones de coste.
