---
title: "Instruction Adherence in Coding Agent Configuration Files: A Factorial Study of Four File-Structure Variables (McMillan, 2026)"
source: "https://arxiv.org/abs/2605.10039"
type: papers
ingested: 2026-12-08
tags: [instruction-following, coding-agents, session-size, position-bias, interference]
summary: "Experimento factorial con 1.650 sesiones de Claude Code (16.050 funciones) que varía el tamaño, la posición, la arquitectura y los conflictos del archivo CLAUDE.md, con Sonnet 4.6 como modelo principal. Ninguna de las cuatro variables cambia el cumplimiento de una instrucción trivial. Sí baja dentro de la sesión: cada función generada de más reduce un 5,6% las probabilidades (odds) de cumplir (OR = 0,944), hallazgo no preespecificado."
---

# Instruction Adherence in Coding Agent Configuration Files: A Factorial Study of Four File-Structure Variables

> Damon McMillan. 11 de mayo de 2026 (v1). Preprint de arXiv de autor único, sin sede indicada; revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/pdf/2605.10039.

## Qué se midió

- Claude Code CLI 2.1.92 en modo de un solo turno (`--print`), sobre dos bases de código TypeScript. Modelos: Sonnet 4.6 (principal), Opus 4.6 (contraste) y Opus 4.7 (solo descriptivo, con otro CLI).
- Instrucción objetivo: empezar cada función nueva o modificada con `// @tracked`. Métrica: cumplimiento por función.
- Variables: tamaño de CLAUDE.md (de 25 a 500 líneas; 250 son unos 2.000-3.000 tokens), posición de la instrucción, número de archivos e instrucción contradictoria en AGENTS.md.
- Muestra: 1.650 sesiones, 16.050 funciones, 50 ejecuciones por condición.
- Objetivos: uno por sesión (una tarea); mediana de 14 turnos de agente, máximo 81.

## Resultados

- Tamaño: 60,0%, 65,2%, 67,7% y 64,0% (p=0,16; BF10=0,096).
- Posición: de 67,7% (línea 2) a 61,8% (línea 250), p=0,83; sin forma de U.
- Instrucción contradictoria: 63,7% sin ella y 64,1% con ella (p=0,76; BF10=0,053).
- Dentro de la sesión (Sonnet 4.6): OR=0,944 por función generada. Por tarea: T5 0,831, T4 0,955, T3 1,005 (no significativo). No es monótono; la mediana de la primera omisión está en la cuarta función.
- Se repite con Opus 4.6 (OR=0,971) y en la segunda base de código (OR=0,934).
- Cita literal: «Each additional function the agent generates within a session is associated with 5.6% lower odds of compliance (OR = 0.944, 95% Wald CI [0.937, 0.951]).» (4.6).

## Qué dice sobre la thesis

- **Mecanismo:** ambos. Longitud: el cumplimiento cae según avanza la sesión. Interferencia: una instrucción contradictoria no tuvo efecto.
- **Dirección:** matiza: apoya que la adhesión a una instrucción permanente decae a lo largo de una sesión con un solo objetivo, y contradice que el tamaño del archivo o una instrucción en conflicto la perjudiquen.
- **Relevancia:** directa (agentes de programación).

## Límites

- Del autor: el efecto dentro de la sesión se identificó durante el análisis y su mecanismo queda abierto; el modo de un solo turno no refleja el uso real con varios turnos y compactación; la instrucción es trivial; solo TypeScript, Claude Code y modelos de Anthropic.
- Míos: la «longitud» se mide en funciones generadas, no en tokens; un objetivo por sesión; el texto se contradice sobre el máximo (81 turnos en 3.7, 81 funciones en 6).

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares; autor único (HxAI Australia); no he visto enlace a datos o código. Estadística cuidadosa, pero el hallazgo principal es post hoc y no tiene réplica independiente.
