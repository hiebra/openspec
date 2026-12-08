---
title: "More with Less: An Empirical Study of Turn-Control Strategies for Efficient Coding Agents (Gao et al., 2025)"
source: "https://arxiv.org/abs/2510.16786"
type: papers
ingested: 2026-12-08
tags: [coding-agents, swe-bench, session-size, context-length]
summary: "Mide en 100 tareas de SWE-bench Verified con Trae Agent cómo cambia la tasa de resolución al limitar los turnos de la sesión, con Claude 4 Sonnet, Gemini 2.5 Pro y GPT 4.1. Ocho de nueve límites bajan el acierto: Claude 4 Sonnet pasa del 75 % sin límite al 60 % con el más estricto. La única mejora es Gemini 2.5 Pro con el límite del percentil 75 (del 63 % al 65 %)."
---

# More with Less: An Empirical Study of Turn-Control Strategies for Efficient Coding Agents

> Pengfei Gao y Chao Peng. 19 de octubre de 2025 (arXiv v1); versión leída: v2, 25 de noviembre de 2025. Publicado en las actas de ICSE 2026 (ACM, DOI 10.1145/3744916.3773250, comprobado en Crossref); revisado por pares. Leído el 2026-12-08 en https://arxiv.org/abs/2510.16786.

## Qué se midió

- Trae Agent sobre 100 tareas de SWE-bench Verified, muestreadas al azar conservando la proporción por repositorio. Un objetivo por sesión.
- Modelos: Claude 4 Sonnet, Gemini 2.5 Pro y GPT 4.1, sin identificador de versión más preciso.
- Configuraciones: sin límite de turnos; límite fijo en el percentil 25, 50 o 75 de los turnos de la configuración sin límite, con un recordatorio de los turnos restantes en cada paso; y límite dinámico, con una única ampliación.
- Métrica: tasa de resolución (pass@1), con una ejecución por celda. También turnos, tokens y coste.

## Resultados

- Turnos por tarea sin límite, percentiles 25 / 50 / 75: Claude 4 Sonnet 44 / 52 / 63,75; Gemini 2.5 Pro 19 / 28,5 / 44,5; GPT 4.1 38,75 / 49,5 / 66,25.
- Tasa de resolución sin límite → percentil 75 → 50 → 25:
  - Claude 4 Sonnet: 75 → 71 → 63 → 60 %.
  - Gemini 2.5 Pro: 63 → 65 → 52 → 26 %.
  - GPT 4.1: 62 → 57 → 57 → 49 %.
- Cita literal: «As the constraints were relaxed to the 50th and 75th percentile limits, performance across all models systematically improved, demonstrating a strong positive correlation between task success and the number of available interaction turns.» (sección 3.2.1).
- Límite dinámico del percentil 50 ampliable al 75: 70 %, 64 % y 59 %, frente a 71 %, 65 % y 57 % con el fijo en el 75.
- Tokens de entrada acumulados en las 100 tareas sin límite: 186,0 millones (Claude 4 Sonnet), 239,7 (Gemini 2.5 Pro) y 159,1 (GPT 4.1). Cálculo mío con sus turnos totales: unos 33.000, 61.000 y 28.000 tokens de entrada por turno.

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** matiza, con peso en contra: dentro de un mismo objetivo, dejar que la sesión se alargue resolvió más tareas que cortarla; solo una celda de nueve mejoró con límite.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: una sola ejecución por configuración; solo modelos cerrados; resultados ligados a su agente y a la redacción del recordatorio.
- Míos: con 100 tareas, la mejora de Gemini 2.5 Pro son 2 tareas y cabe en el ruido; cortar una sesión no equivale a reiniciar el contexto, porque el agente pierde turnos de trabajo y no historial; no se mide el contexto por turno.

## Credibilidad

- **Nivel:** media. La revisión por pares queda confirmada, pero mantengo el nivel por la muestra de 100 tareas con una ejecución.
- Firman dos empleados de ByteDance, que desarrolla Trae Agent.
