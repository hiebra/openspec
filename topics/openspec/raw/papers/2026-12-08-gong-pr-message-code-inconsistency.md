---
title: "Analyzing Message-Code Inconsistency in AI Coding Agent-Authored Pull Requests (Gong, Pinna, Bian y Zhang, 2026)"
source: "https://arxiv.org/pdf/2601.04886v2"
type: papers
ingested: 2026-12-08
tags: [agentic-pull-requests, pr-descriptions, message-code-inconsistency, ai-coding-agents, msr-2026]
summary: "Mide, en 23.247 PR de cinco agentes (AIDev), cuánto se aparta la descripción del PR de los cambios reales. Con una métrica heurística, el 1,7 % tiene inconsistencia alta (8,7 % en GitHub Copilot, 0,4 % en Devin); entre 432 casos parciales o desalineados, el tipo más frecuente es describir cambios que no están (45,4 %), seguido de omitir cambios importantes (22,0 %). La métrica tiene recall 0,548 y mira tipos de fichero, extensión y tipo de tarea, no si los motivos que se dan son verdaderos."
---

# Analyzing Message-Code Inconsistency in AI Coding Agent-Authored Pull Requests

> Jingzhi Gong, Giovanni Pinna, Yixin Bian, Jie M. Zhang. 2026. 23rd International Conference on Mining Software Repositories (MSR '26), 5 páginas (formato corto), revisado por pares; DOI 10.1145/3793302.3793583. Leído el 2026-12-08 en https://arxiv.org/pdf/2601.04886v2 (v2, 26 de enero de 2026, texto completo).

## Qué se midió

- Datos: subconjunto AIDev-pop (33.596 PR de 2.807 repositorios con más de 100 estrellas) del dataset AIDev; tras filtrar PR cerrados, licencia MIT o Apache 2.0 y las seis tareas más comunes, quedan 23.247 PR de cinco agentes: GitHub Copilot, Cursor, Claude Code, OpenAI Codex y Devin (sección 3). El artículo no da las fechas de los PR ni las versiones de los modelos detrás de cada agente.
- PR-MCI: grado en que la descripción (título y cuerpo) diverge del código. Se calcula con una puntuación heurística `s = 0,3·s_s + 0,4·s_f + 0,3·s_t`: si la extensión de la descripción corresponde al volumen de cambio, si los tipos de fichero mencionados (tests, documentación) se modificaron de verdad y si el lenguaje corresponde al tipo de tarea (sección 3.1). Umbral 0,61, calibrado con 600 PR anotados a mano por dos autores (κ = 0,892).
- Taxonomía: GPT-5.2 propone un libro de códigos inicial de ocho categorías; dos anotadores lo refinan y clasifican a mano 432 PR parciales o desalineados de 974 anotados (sección 3.2).
- Resultado de revisión: tasa de aceptación y tiempo hasta merge, con regresión que controla volumen, ficheros, tarea y agente (sección 3.3).
- **No mide** si los motivos o justificaciones que da la descripción son verdaderos, ni el código no pedido que la descripción no menciona salvo que cambie la extensión o el tipo de fichero, ni explicaciones a posteriori pedidas al agente.

## Resultados

- Prevalencia: «406 out of 23,247 Agentic-PRs (1.7%) exhibited high PR-MCI» (sección 4.1). Por agente (tabla 1): GitHub Copilot 8,7 %, Cursor 4,5 %, Claude Code 0,9 %, OpenAI Codex 0,8 %, Devin 0,4 %. Por tarea: chore 4,0 %, refactor 3,5 %, bug fix 2,1 %, feature 1,5 %, docs y test 1,0 %.
- Validación de la métrica (tabla 1, n = 600): precisión 0,742, recall 0,548, F1 0,630. Un modelo de embeddings (Qwen3-Embedding-0.6B) da F1 0,150.
- Tipos (sección 4.2, figura 3, sobre 432 casos): «the most common PR-MCI type was Phantom Changes (45.4%), where PR descriptions claim unimplemented changes. This was followed by Scope Understated (22.0%), where descriptions omit significant changes, and Placeholder/Incomplete (18.8%)». En GitHub Copilot, Phantom Changes es el 74,0 %; en Cursor (52,8 %) y Devin (41,0 %) domina Scope Understated. En refactor domina Scope Understated (40,5 %).
- Efecto: «high-MCI PRs had 51.7% lower acceptance rates (28.3% vs. 80.0%) and took 3.5× longer to merge (55.8 vs. 16.0 hours)» (sección 1 y 4.3); la asociación se mantiene en la regresión con controles.
- Recomendaciones a revisores (sección 5.1): «(1) verify the diff is not empty, (2) check if descriptions seem too brief for the amount of code changed, and (3) check for template markers».

## Qué dice sobre la thesis

- **D3 (las descripciones no distinguen acierto de invento):** matiza. Apoya que existen descripciones que afirman cambios inexistentes o callan cambios importantes, y que esto ocurre sin intervención humana a escala. Pero, con esta métrica, la inconsistencia alta afecta al 1,7 % de los PR, con una variación de 20 veces entre agentes; no permite decir que las descripciones de los agentes sean en general infieles. La cifra es probablemente un mínimo (recall 0,548 y los casos «parciales» no cuentan en RQ1), pero el artículo no da una prevalencia de los parciales sobre el total.
- **F6 (las 280 líneas sin decisión):** indirecta. «Scope Understated» (22,0 % de los casos problemáticos) es exactamente cambio importante que la descripción no menciona, pero la métrica solo lo detecta cuando la descripción es corta para el volumen del diff; no mide qué parte de un diff normal queda sin mencionar.
- **F4 (motivo convincente aunque no lo haya):** no lo mide. Aquí el agente describe su cambio en la misma sesión, no explica después el porqué de unas líneas. La recomendación de comprobar que el diff no está vacío sugiere (inferencia mía, no medida) que parte de las «Phantom Changes» son cambios que el agente no llegó a hacer o a confirmar, no motivos inventados.
- **Diferencia con el código humano:** el artículo no compara con PR humanos.

## Límites

- De los autores (sección 5.4): la métrica es un proxy heurístico que «may miss subtle mismatches or penalize concise but accurate descriptions»; el umbral se calibra con el conjunto de validación, lo que «weakens absolute prevalence claims»; muestras desiguales por agente (Claude Code, unos 220 PR); taxonomía derivada de 432 casos; estudio observacional, sin causalidad.
- Míos: el libro de códigos inicial lo generó GPT-5.2; no se sabe qué modelo había detrás de cada agente ni en qué fechas; solo PR públicos de repositorios populares con licencia permisiva; artículo corto, con detalles (regresión, ejemplos) solo en material suplementario.

## Credibilidad

- **Nivel:** media. Revisado por pares (MSR 2026), muestra grande y anotación manual con acuerdo alto, datos publicados. Pero la medida principal es heurística con recall bajo, y el formato corto deja fuera detalles. Sin conflicto de interés aparente.
