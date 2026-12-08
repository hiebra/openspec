---
title: "Switch-SWE: Do Coding Agents Hold Focus When Switching Between Unfinished Tasks? (Chang et al., 2026)"
source: "https://arxiv.org/abs/2611.02017"
type: papers
ingested: 2026-12-08
tags: [coding-agents, multi-task, interference, context-compaction, session-size]
summary: "Compara 200 tareas de reparación resueltas en una sesión dedicada con las mismas tareas intercaladas con otras cuatro tareas sin terminar del mismo repositorio, en 7 agentes de programación. Intercalar baja la resolución de la tarea evaluada entre 6,0 y 15,0 puntos (media 11,5). La sesión intercalada procesa varias veces más tokens, así que no separa interferencia de longitud."
---

# Switch-SWE: Do Coding Agents Hold Focus When Switching Between Unfinished Tasks?

> Shuochen Chang, Qianli Ma, Yibo Miao et al. 1 de noviembre de 2026. Preprint de arXiv sin revisión por pares; en OpenReview, envío a ICLR 2027 sin decisión. Leído el 2026-12-08 en https://arxiv.org/abs/2611.02017.

## Qué se midió

- 200 tareas «foco» de 19 repositorios Python; cada una con varias peticiones sucesivas (issue y revisiones) y una de entrega.
- Un objetivo (*uninterrupted*): la sesión recibe solo las peticiones del foco.
- Varios objetivos (*switched*): las mismas peticiones, intercaladas con las de otras cuatro tareas del mismo repositorio, que quedan a medias y se retoman. Mediana: 22 peticiones, 15 cambios de tarea, 3 regresos al foco.
- En ambas: una conversación continua, un checkout por tarea, compactación nativa, una ejecución. Solo se puntúa el parche final del foco.
- Modelos: DeepSeek-V4.1-Flash y GLM-5.3 (OpenCode 1.18.2), Kimi K3 (KimiCode 0.42.0), GPT-5.6 Terra y GPT-5.6 Sol (Codex 0.154.0), Claude Opus 5 (Claude Code 2.1.269) y Gemini 3.7 Flash (Gemini CLI 0.60.0); GPT y Claude, con esfuerzo medio.
- Longitud no controlada; no se informa del contexto por llamada.

## Resultados

- Resolución (%) sin intercalar → intercalada (diferencia): DeepSeek-V4.1-Flash 46,5 → 31,5 (15,0); GLM-5.3 49,0 → 43,0 (6,0); Kimi K3 48,0 → 34,5 (13,5); GPT-5.6 Terra 41,0 → 28,0 (13,0); GPT-5.6 Sol 52,5 → 38,0 (14,5); Claude Opus 5 53,5 → 41,5 (12,0); Gemini 3.7 Flash 29,5 → 23,0 (6,5).
- Cita literal: «Across 7 coding agents, interleaved unfinished work produces an average focus-task resolution gap of 11.5 percentage points, ranging from 6.0 to 15.0 percentage points.» (Abstract).
- Pérdida media: 14,9 puntos si las tareas intercaladas tocan otro directorio; 8,1 si lo comparten (GLM-5.3 solo 1,0 y Gemini 3.7 Flash 2,0).
- Tokens acumulados por sesión: 1,5–8,9 millones sin intercalar; 9,7–102,0 intercalando.
- Un complemento de OpenCode que muestra solo el historial de la tarea activa sube la resolución intercalada de 31,5 a 42,5 (DeepSeek-V4.1-Flash) y de 43,0 a 46,5 (GLM-5.3); con memoria de estado por tarea, a 47,0 y 48,5.

## Qué dice sobre la thesis

- **Mecanismo:** ambos, sin separar: la sesión de cinco objetivos es también mucho más larga.
- **Dirección:** apoya: con peticiones y pruebas idénticas, la sesión de un objetivo resuelve más en los 7 agentes, y aislar el historial por tarea recupera la pérdida.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: la comparación entre directorios es solo una asociación (tareas distintas).
- Míos: falta un control igual de largo con un solo objetivo; intercalar tareas a medias es más duro que hacerlas seguidas; una ejecución, sin pruebas de significación; el texto dice 4,5–11,1 veces más tokens al intercalar; con las medias de la tabla 2 salen de 3,1 (GLM-5.3) a 11,9 (DeepSeek-V4.1-Flash).

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares. Autores universitarios (Shanghai Jiao Tong, Tongji) que proponen su propio banco de pruebas y remedio.
