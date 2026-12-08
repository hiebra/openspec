---
title: "HAFixAgent: History-Aware Program Repair Agent (Shi et al., 2026)"
source: "https://arxiv.org/pdf/2511.01047v3"
type: papers
ingested: 2026-12-08
tags: [program-repair, git-blame, git-history, coding-agents, context-injection, deepseek]
summary: "Agente de reparación que no consulta el historial por sí mismo: el arnés ejecuta `git blame` sobre las líneas defectuosas y mete en el prompt información del commit culpable. Con DeepSeek-V3.2-Exp, el historial sube los arreglos plausibles un 4,4 % en Defects4J (545 frente a 522 de 854) y un 38,6 % en BugsInPy (377 frente a 272 de 501), sin aumentar de forma significativa pasos ni coste. Los autores señalan que la mayoría de los sistemas trabajan solo con la instantánea actual y pasan por alto el historial."
---

# HAFixAgent: History-Aware Program Repair Agent

> Yu Shi, Hao Li, Bram Adams, Ahmed E. Hassan (Queen's University). arXiv 2511.01047, v1 del 2 de noviembre de 2025, v3 del 1 de abril de 2026 (cs.SE). Manuscrito enviado a ACM, sin publicación indicada. Leído el 2026-12-08 en https://arxiv.org/pdf/2511.01047v3.

## Qué se midió

- RQ0 (estudio previo): con qué frecuencia existe un commit culpable (`git blame`) para las líneas del arreglo y en cuántos commits se reparte, en 854 fallos de Defects4J (Java) y 501 de BugsInPy (Python).
- RQ1: efectividad frente a RepairAgent y BIRCH-feedback replicados con el mismo modelo, y ablación con historial frente a sin historial.
- RQ2: robustez con localización ruidosa (líneas desplazadas +1/+3/+5) y coste (pasos, dólares).
- Diseño clave (sección 4.3): el agente solo tiene herramientas de bash (grep, sed, find, head/tail, compile, test; tabla 1), **sin git**. El historial lo extrae el arnés antes del bucle. Cita literal: «A key design choice is that the historical context is not an interactive tool, but is instead modularized and prepared by the History Extractor and injected directly into the agent’s context before the execution loop begins.»
- Tres formas de historial del commit culpable (sección 4.1.3): nombres de todas las funciones de los ficheros cambiados (`fn_all`), la función antes y después (`fn_pair`) y el diff a nivel de fichero (`fl_diff`). Ninguna es el mensaje de commit. Si hay varios commits culpables, un LLM elige uno; si el arreglo solo añade líneas, se culpa la línea más cercana.
- Modelo: DeepSeek-V3.2-Exp para todo, baselines incluidas. Métrica: Plausible@1 (el parche pasa toda la batería de pruebas), sin revisión manual de corrección.

## Resultados

- RQ0: el historial existe casi siempre: 71,1 % de los fallos de Defects4J y 87,4 % de BugsInPy tienen al menos un commit culpable; en Defects4J el 99,5 % de los que lo tienen apunta a un solo commit, en BugsInPy el 58,4 %.
- Tabla 3, total: Defects4J sin historial 522 (61,1 %), mejor con historial `fl_diff` 545 (63,8 %), +4,4 %; BugsInPy sin historial 272 (54,3 %), mejor `fn_all` 377 (75,2 %), +38,6 %. En fallos de varios bloques en un fichero de BugsInPy, `fl_diff` arregla 157 (77,7 %) frente a 54 (26,7 %).
- No todo mejora: en fallos de varios ficheros de Defects4J, sin historial arregla más (50) que cualquier configuración con historial (43-48), aunque la unión de las tres añade 24 fallos únicos (sección 6.1). Las tres formas son complementarias: la unión llega a 684 en Defects4J y 463 en BugsInPy.
- Resumen: con localización ruidosa, «history provides increasing resilience, maintaining 40 to 56% success on SFMH bugs where the non-history baseline collapses to 0%», y el historial «does not significantly increase agent steps or token costs on either benchmark».
- Diagnóstico del campo (resumen): «most systems rely on local snapshot context, overlooking repository history.»

## Qué dice sobre la thesis

- **D, efecto de llegar al historial: apoya que vale la pena el camino; relevancia indirecta.** Cuando el historial llega al agente, ayuda, sobre todo donde el modelo sabe menos de antemano (BugsInPy). Es evidencia de que lo que hay detrás de `git blame` cambia el resultado.
- **D1 y D2: no los mide, pero el diseño es un indicio.** Los autores deciden no dejar el historial en manos del agente y lo inyectan desde el arnés, y describen a los sistemas habituales como ciegos al historial. Es la tercera vía que la thesis no gradúa: que el camino lo recorra el arnés y no el agente, como Gloaguen mostró para AGENTS.md.
- **No toca la intención en sentido estricto.** Lo inyectado es código (diffs, funciones), no el mensaje de commit ni un documento con el porqué; y el objetivo es reparar un fallo, no respetar una decisión.

## Límites

- De los autores: un solo modelo y un solo bucle; localización de fallos perfecta en el experimento principal; Plausible@1 sin verificar corrección; posible contaminación de Defects4J en el entrenamiento (los autores lo usan para explicar la ganancia menor allí); dos benchmarks clásicos, SWE-bench como trabajo futuro.
- Míos: fallos de proyectos con historial humano y commits cuidados, no código de agente; el historial está a un commit de distancia y lo elige el arnés, el caso más favorable; no se compara con un agente que tenga `git` y decida usarlo.

## Credibilidad

- **Nivel:** media. Grupo con trayectoria en minería de repositorios (Adams, Hassan), ablación controlada con el mismo modelo, código publicado. Preprint sin revisión indicada y métrica de plausibilidad, no de corrección. La relevancia para D es indirecta: mide el valor del historial, no si el agente lo busca.
