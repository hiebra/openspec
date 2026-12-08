---
title: "The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management (Lindenbauer et al., 2025)"
source: "https://arxiv.org/abs/2508.21433"
type: papers
ingested: 2026-12-08
tags: [coding-agents, swe-bench, context-compaction, context-length, session-size]
summary: "Compara en SWE-agent sobre SWE-bench Verified (500 instancias) el historial completo con el enmascarado de observaciones antiguas y con el resumen por LLM, en cinco configuraciones de modelo. Recortar el historial reduce el coste a cerca de la mitad en cuatro de ellas, pero no mejora la tasa de resolución de forma significativa en ninguna, y la empeora en Gemini 2.5 Flash con razonamiento (−4,0 y −9,0 puntos)."
---

# The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management

> Tobias Lindenbauer, Igor Slinko, Ludwig Felder et al. 29 de agosto de 2025 (v1); versión leída: v3, 27 de octubre de 2025. Taller DL4C de NeurIPS 2025 (póster según OpenReview; revisión de taller). Leído el 2026-12-08 en https://arxiv.org/abs/2508.21433.

## Qué se midió

- SWE-agent en SWE-bench Verified: 500 instancias por configuración, un objetivo por sesión, límite de 250 turnos.
- Tres estrategias: historial completo, que crece en cada turno; enmascarado, que sustituye por un marcador las observaciones anteriores a las 10 últimas y conserva razonamiento y acciones; y resumen por LLM de 21 turnos, dejando intactos los 10 últimos.
- Modelos: Qwen3-32B con y sin razonamiento (ventana de 122K tokens), Qwen3-Coder-480B-A35B-Instruct-FP8 (256K) y gemini-2.5-flash con y sin razonamiento (1M).
- Métricas: tasa de resolución y coste por instancia, con bootstrap pareado de 10.000 réplicas.

## Resultados

- Tasa de resolución (%), historial completo / enmascarado / resumen:
  - Qwen3-32B: 17,0 / 15,0 / 16,0.
  - Qwen3-32B con razonamiento: 23,0 / 24,6 / 24,8.
  - Qwen3-Coder 480B: 53,4 / 54,8 / 53,8.
  - Gemini 2.5 Flash: 32,8 / 35,6 / 36,0.
  - Gemini 2.5 Flash con razonamiento: 40,4 / 36,4 / 31,4.
- Ocho de las diez comparaciones con el historial completo no son significativas (p entre 0,09 y 0,87). Las otras dos son caídas, en Gemini 2.5 Flash con razonamiento: −4,0 puntos con enmascarado (p = 0,0406) y −9,0 con resumen (p < 0,0001).
- El coste baja entre el 41,5 % y el 57,1 % en cuatro configuraciones; en Qwen3-32B con razonamiento, con trayectorias de 15 turnos de mediana, no baja de forma significativa.
- Cita literal: «In three of our five setups, the most efficient strategy also achieved a higher solve rate than the Raw Agent baseline.» (sección 4.1).
- En una sonda con OpenHands v0.43.0 (50 instancias), la ventana de 10 observaciones degradó mucho el resultado; hizo falta subirla a 58.

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** matiza: quitar historial antiguo dentro de un mismo objetivo abarata sin cambiar de forma medible el acierto. El historial completo no perjudicó, y en una configuración quitarlo sí perjudicó.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: solo ingeniería de software, donde las salidas de herramientas son largas; disparadores fijos, no adaptativos; generalización a otros agentes solo inicial.
- Míos: no hay sesiones con varios objetivos; modelos de gama media de 2025; una ejecución por configuración; el texto dice que el acierto no baja de forma significativa, pero su tabla 4 marca dos caídas significativas.

## Credibilidad

- **Nivel:** media.
- Revisión de taller, más ligera que la de conferencia. Firman JetBrains Research, que desarrolla herramientas de programación con agentes, y la Technical University of Munich. Código y datos publicados.
