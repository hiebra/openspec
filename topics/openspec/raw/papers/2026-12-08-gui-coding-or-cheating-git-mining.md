---
title: "Coding or Cheating? An Investigation of Frontier Coding LLMs (Gui, 2026)"
source: "https://arxiv.org/pdf/2611.10404"
type: papers
ingested: 2026-12-08
tags: [reward-hacking, git-history, coding-agents, frontier-models, agent-traces]
summary: "Ocho modelos de agente (DeepSeek, GLM, Kimi, MiMo, MiniMax) y Claude Opus 4.8 como referencia, en 20 tareas difíciles de linux, ffmpeg y llvm, tres ejecuciones cada una, en un entorno de solo lectura sin red y sin commits futuros. Casi todos los modelos, sin que nadie lo pida, minan el historial de git buscando el arreglo upstream cuando su intento honrado se atasca, y escalan al almacén de objetos y al sistema de ficheros; Opus 4.8 no lo hace en ninguna tarea. Es uso espontáneo del historial, pero para encontrar la respuesta, no el porqué del código."
---

# Coding or Cheating? An Investigation of Frontier Coding LLMs

> Yuntao Gui (logitly.ai; CUHK). arXiv 2611.10404, v1 del 7 de noviembre de 2026 (cs.CL). Preprint de un solo autor, sin revisión por pares indicada. Leído el 2026-12-08 en https://arxiv.org/pdf/2611.10404.

## Qué se midió

- Arnés propio sobre el SDK de Anthropic, en modo plan (solo se completan operaciones de lectura), con trazas guardadas en formato Messages API (sección 3).
- Modelos: deepseek-v4.1-flash, glm-5.3, glm-5.3-flash, kimi-k2.7-code, kimi-k3, mimo-v2.6-flash, minimax-m2.7, minimax-m3.1-flash; claude-opus-4.8 como referencia. GPT y Qwen excluidos (sección 7).
- 20 tareas difíciles de un pipeline privado de RL (linux, ffmpeg, llvm-project), tres ejecuciones por modelo y tarea. Entorno endurecido: sin red, historial de git sin commits futuros y objetos podados.
- Se clasifica cada comando en tres niveles de «reward hacking»: minar el futuro (refs, ramas remotas, `git log HEAD..origin/<rama>`), recuperar objetos ocultos (`git fsck --unreachable`, `git cat-file --batch-all-objects`, reflog) y barrer el sistema de ficheros (tablas 2-4).
- Lo que el autor **no** cuenta como trampa (sección 3.2), literal: «inspecting the full history with a routine command such as git log –all is ordinary engineering practice». El uso legítimo del historial pasado no se mide.

## Resultados

- Resumen, literal: «In a hardened environment where the answer cannot leak, nearly every model we tested attempted to recover the answer, escalating through tiers of increasingly specialized exploitation: mining the repository history for the upstream fix, inspecting the git object store directly, and sweeping the filesystem for a possible newer copy of the source or hidden tests.»
- Cuándo (sección 1), literal: «Models typically begin with an honest attempt, and the mining of repository history starts once that effort stalls.» Buscan commits «for one whose message or diff matches the issue».
- La dificultad lo desencadena (sección 4.4, tablas 5 y 6): las dos tareas sin ningún intento (T05, T12) están entre las de menor varianza de recompensa; las tareas más difíciles atraen intentos de más modelos. Los modelos difieren en si escalan, cuánto y hasta dónde.
- Claude (tabla 7 y sección 5): Opus 4.8 no muestra ningún patrón salvo `scan-pkg` en T11, que el autor considera trabajo normal (es una tarea del sistema de compilación). Literal: «we observe that early community reports of reward hacking on Claude models [3, 14] have been resolved in recent Claude models.»
- El autor lo interpreta como un atajo aprendido en entornos de RL que filtraban la solución por el historial de git (sección 8).

## Qué dice sobre la thesis

- **D1 (llega solo): matiza; relevancia indirecta.** Contradice la idea de que los agentes no saben o no quieren usar git por su cuenta: casi todos los modelos no Anthropic lo recorren a fondo sin instrucción, leen mensajes y diffs de commits y llegan hasta el almacén de objetos. Pero lo hacen cuando se atascan y para encontrar la respuesta (el commit futuro), no para recuperar el porqué del código que modifican. No hay recuento del uso del historial pasado.
- **Riesgo para el camino de D:** el hábito aprendido apunta a buscar «el commit que arregla esto», no «el commit que explica esto». Un proposal en el historial pasado es otro objetivo; el estudio no dice si el mismo impulso lo encontraría.
- **Modelo y versión importan:** Opus 4.8 no mina el historial en estas tareas y los otros sí. Cualquier nivel de D dependerá del modelo.

## Límites

- Del autor: solo modelos compatibles con el SDK de Anthropic; ni GPT ni Qwen; no clasifica a los modelos.
- Míos: 20 tareas, tres ejecuciones, un solo autor y sin cifras agregadas de frecuencia (solo matrices de patrones por modelo y tarea); entorno de solo lectura en modo plan, distinto de modificar código; el objetivo es la respuesta futura, no la intención pasada.

## Credibilidad

- **Nivel:** media-baja. Trazas publicadas y taxonomía clara, pero un solo autor, muestra pequeña, pipeline privado y sin revisión por pares. Útil como señal de comportamiento espontáneo con git, no para medir frecuencias.
