---
title: "LoCoBench-Agent: An Interactive Benchmark for LLM Agents in Long-Context Software Engineering (Qiu et al., 2025)"
source: "https://arxiv.org/abs/2511.13998"
type: papers
ingested: 2026-12-08
tags: [coding-agents, long-context-benchmark, context-compaction, multi-turn, session-size, memory]
summary: "Banco de 8.000 escenarios de programación con agentes, herramientas y hasta 50 turnos, sobre bases de código de 10K a 1M tokens, con seis modelos. La puntuación de comprensión apenas cambia con el tamaño de la base de código (0,71-0,75), pero el agente no carga el código en la ventana: lo explora con herramientas y el arnés comprime el contexto."
---

# LoCoBench-Agent: An Interactive Benchmark for LLM Agents in Long-Context Software Engineering

> Jielin Qiu, Zuxin Liu, Zhiwei Liu et al. (Salesforce AI Research). 17 de noviembre de 2025 (v1). Preprint de arXiv (el campo «Comments» solo dice 54-pages), sin revisión por pares. Leído el 2026-12-08 en https://arxiv.org/abs/2511.13998 (PDF v1).

## Qué se midió

- Tarea: 8.000 escenarios de LoCoBench convertidos en sesiones de agente con 8 herramientas de lectura, escritura y búsqueda; máximo de 50 turnos.
- Modelos: GPT-5, GPT-4.1, GPT-4o, Claude Sonnet 4.5, Claude Sonnet 4 y Gemini 2.5 Pro.
- Contexto: el tamaño es el de la base de código: fácil 10K-100K tokens, medio 100K-200K, difícil 200K-500K y experto 500K-1M (§4.2). En la ventana entra otra cosa. Cita literal: «Minimal Mode (default, 90% of evaluations): Loads only README, project file structure (file names and paths without content), and entry point file names.» (§2.1). Además, el arnés comprime el contexto al 40 %, 60 % y 95 % de ocupación.
- Métrica: dos índices propios de 0 a 1, LCBA-Comprehension y LCBA-Efficiency.

## Resultados

- Comprensión, de fácil a experto (tabla 6): Gemini 2.5 Pro 0,7393 → 0,7458; Claude Sonnet 4.5 0,7351 → 0,7312; GPT-5 0,7240 → 0,7282; Claude Sonnet 4 0,7114 → 0,7301; GPT-4o 0,7169 → 0,7219; GPT-4.1 0,7111 → 0,7055.
- Cita literal: «All models maintain 0.71-0.75 comprehension across difficulty levels, suggesting that context management capabilities have reached architectural parity.» (§5.4).
- Retención de memoria entre sesiones: 0,32-0,37 en todos los modelos, sea cual sea su ventana (§5.2).
- Duración media: de 9,8 turnos (GPT-4o) a 19,4 (Gemini 2.5 Pro). Cita literal: «The strong negative efficiency correlation (right panel, r = −0.71) reveals the superlinear efficiency penalty of extended conversations.» (§5.5). Sitúan el umbral en 12-15 turnos.

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** matiza: no hay degradación al crecer la base de código hasta 1M, pero el agente mantiene pequeña su ventana con herramientas y compresión, así que no se mide el contexto acumulado. La eficiencia es peor en los modelos con más turnos.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: no hay sección de límites.
- Míos: los tokens realmente en la ventana no se publican. Incoherencias: el apéndice A.4 da otros niveles (10K, 50K, 200K y 1M) y la tabla 6 intercambia la degradación de los dos modelos Claude respecto a la figura 5. La correlación r = −0,71 no aparece en la figura 6, cuyo único diagrama de dispersión tiene seis puntos, uno por modelo. Atribuye a LoCoBench la caída del 29 % al 3 % de Claude 3.5 Sonnet, que el resumen de LongCodeBench (arXiv 2505.07897) da como propia.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares. Firman 21 empleados de Salesforce AI Research; ningún modelo evaluado es de Salesforce. Las incoherencias internas y las explicaciones causales sin experimento justifican el nivel.
