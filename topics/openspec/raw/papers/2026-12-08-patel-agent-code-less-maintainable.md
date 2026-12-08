---
title: "Is Agent Code Less Maintainable Than Human Code? / Do AI Agents Write Less Maintainable Code Than Human Developers? (Patel, Hou et al., 2026)"
source: "https://arxiv.org/pdf/2606.21804v2"
type: papers
ingested: 2026-12-08
tags: [maintainability, agent-code, pr-chains, behavioral-drift, open-weight-models, controlled-experiment]
summary: "Experimento controlado con cadenas de dos PR en cuatro benchmarks: el mismo agente resuelve la segunda tarea peor sobre código de agente que sobre código humano funcionalmente equivalente, hasta 13,1 puntos menos (GLM 4.7 en SWE-Bench Pro). Las métricas estáticas no explican la diferencia; sí la explica una deriva sutil de comportamiento (validación de entradas, valores por defecto silenciosos, excepciones), que el segundo agente deja intacta en el 85,9 % de los casos analizados. Presentado en tres talleres de ICML 2026, no en la conferencia principal."
---

# Is Agent Code Less Maintainable Than Human Code?

> Shaswat Patel, Betty Li Hou, Arun Purohit, Kai Xu, Jane Pan, He He (New York University), Valerie Chen (Carnegie Mellon University). arXiv 2606.21804 v2, 29 sep 2026 (v1: 19 jun 2026). Leído el 2026-12-08 en https://arxiv.org/pdf/2606.21804v2. Con el título «Do AI Agents Write Less Maintainable Code Than Human Developers?» figura como póster en tres **talleres** de ICML 2026 (Deep Learning for Code: Towards Human-Centered Coding Agents, https://icml.cc/virtual/2026/82761; SCALE, https://icml.cc/virtual/2026/67407; Second Workshop on Agents in the Wild, https://icml.cc/virtual/2026/67974), no en la conferencia principal. El resumen de ICML y la v2 de arXiv dan los mismos modelos y el mismo rango de caídas.

## Qué se midió

- Marco CodeThread (§3): de cada instancia de un benchmark se vacían los cuerpos de las funciones objetivo (PR0). Tarea 1 (PR0 → PR1): restaurarlas a partir de un enunciado sintético generado por LLM; solo se conservan los PR1 de agente que pasan todas las pruebas Pass-to-Pass y fallan todas las Fail-to-Pass, así que las dos versiones de PR1 son funcionalmente equivalentes para esas pruebas. Tarea 2 (PR1 → PR2): la incidencia original del benchmark.
- Condiciones: HA (PR1 humano, PR2 agente) frente a AA (agente en los dos pasos). El autor de PR2 es siempre el mismo agente; solo cambia quién escribió PR1. No hay condición con personas en PR2 (AH), por coste (§3.2).
- 1.377 instancias filtradas de SWE-Bench Verified, SWE-Bench Multilingual, SWE-Bench Pro y FeatBench (Tabla 1). Cuatro modelos con SWE-Agent, esfuerzo de razonamiento alto, 250 pasos y 3 USD por instancia, una ejecución por par (§4.1, Apéndice C): Claude 4.5 Sonnet y GPT-5 (API) y dos abiertos servidos con vLLM, GLM 4.7 FP8 y MiniMax M2.5 (Tabla A2). Según la API de Hugging Face, unos 358.000 y 229.000 millones de parámetros en total; el artículo no da tamaños.
- Análisis (§5): regresión logística sobre 405 instancias discordantes con métricas estáticas, localización del parche, etiquetas de deriva de comportamiento (juez DeepSeek-V4 Pro, revisado a mano en 50 casos y repetido con Kimi K2.6) y dificultad de la instancia.

## Resultados

- Tabla 2 (instancias compartidas, tasa de resolución de PR2, HA → AA, en puntos): Claude −5,1 / −3,1 / −7,7 / +6,2 (Verified / Multilingual / Pro / FeatBench); GPT-5 −1,0 / +3,1 / +0,8 / −12,5; GLM 4.7 −3,0 / −3,1 / −13,1 / −6,2; MiniMax M2.5 −6,1 / −3,1 / −6,9 / 0,0. §4.2: «GLM shows the largest and most consistent effect of PR1 authorship, with AA underperforming HA on all benchmarks and dropping by 13.1% on SWE-Bench Pro.» El +6,2 de Claude en FeatBench sale de 16 instancias.
- Por tipo de tarea (Tabla 3, media de los cuatro modelos): corrección de errores −4,05; funcionalidad nueva −6,25; refactorización −8,21.
- De 454 instancias discordantes, el 64,3 % las gana HA (§5).
- Regresión (Tabla 4): ninguna métrica estática de PR1 es significativa (complejidad ciclomática y cognitiva, volumen de Halstead, líneas lógicas). Son significativas la deriva de contrato de entrada/error (IEC; OR 1,83, IC 95 % 1,15-2,92, p = 0,011), el exceso de líneas de AA en PR2 (OR 1,88, p = 0,042) y la dificultad (OR 1,42, p = 0,003). McFadden R² = 0,069: señal modesta.
- Qué es la deriva IEC (§5.1 y Tabla A5): «differences in exception types or swapped defaults can silently creep into the codebase. Agents may add an extra input-gating check that raises ValueError or use getattr with None as the default, while the human PR1 would raise an error. In both cases, neither static metrics nor patch location features would distinguish the agent from the human code.» Categorías: Input Gating, Silent Fallback («Agent silently substituted or coerced an input so that the main body still runs but on different data») y Error Handling.
- Persistencia (§5.3 y Tabla A4, 262 instancias ganadas por HA con PR1 de agente divergente): la deriva sobrevive intacta en PR2 en el 85,9 % (225), parcialmente corregida en el 7,3 %, reescrita en el 6,9 %. «On 20.6% of instances, the drift is judged to both persist and directly relate to the failing test case. The remaining 74.4% fail for reasons we have not isolated». Los autores: «The high persistence rate also suggests that on long-horizon tasks [...] this drift could compound across PRs».

## Qué dice sobre la thesis

- **Afirmación de fiabilidad: el apoyo más directo de los cuatro, con un mantenedor agente.** PR1 de agente y de persona pasan las mismas pruebas: el código de agente «parece deliberado». Lo que lo distingue es un cambio de contrato que nadie pidió (una comprobación de entrada añadida, un valor por defecto silencioso, otra excepción), invisible a las métricas. Y quien mantiene después lo trata como deliberado: en el 85,9 % de los casos lo deja tal cual y construye encima, y en una quinta parte eso es lo que rompe la tarea siguiente. Es el segundo error simétrico de la afirmación (tomar lo no decidido por deliberado y conservarlo), medido. Matices: el mantenedor es un agente, no una persona; «divergente del humano» no equivale a «sin intención», porque el enunciado de PR1 lo genera un LLM y puede ser ambiguo; la atribución causal la hace un juez LLM.
- **Coste de mantenimiento:** la thesis no usa el coste de mantenimiento medido como argumento. Este estudio es controlado y mide algo distinto: no el coste en horas, sino que construir sobre código de agente falla más. No contradice esa decisión; si se cita, como fiabilidad, no como coste.
- **Para el público (qwen3.8-27b): dos modelos abiertos, pero de otro tamaño.** Los dos abiertos son los que caen en todos o casi todos los benchmarks (GLM 4.7 en los cuatro, hasta −13,1; MiniMax M2.5 en tres de cuatro). Son modelos de unos 230.000 a 360.000 millones de parámetros, muy por encima de 27B, y servidos con arnés SWE-Agent. Extrapolación sin medir: un modelo más débil podría introducir más deriva o resolver menos en ambas condiciones.
- Lectura para el plan revisado [interpretación]: lo que distingue la deriva IEC de una decisión es justo lo que un plan revisado dice o calla («validar la entrada y lanzar X»). Este estudio no prueba que el plan lo evitara; el agente de PR2 no tenía plan en ninguna condición.

## Límites

- De los autores: solo cadenas de dos PR; el filtro de PR1 puede sesgar la muestra; sin la condición de una persona construyendo sobre código de agente (AH).
- Míos: benchmarks con enunciados de PR1 sintéticos, no PR reales; una ejecución por par, y diferencias de 1-6 puntos con muestras de decenas a cientos de instancias; la Tabla A1 (todas las instancias por modelo) cambia varias cifras (p. ej. Claude en Verified, −1,4 en vez de −5,1); el 74,4 % de los fallos queda sin causa aislada; para ahorrar, Claude y GPT-5 solo se ejecutaron en las instancias que pasaban el filtro con GLM y MiniMax.

## Credibilidad

- **Nivel:** media-alta para el resultado principal (diseño controlado que fija el autor de la segunda tarea, cuatro benchmarks, código y datos publicados, juez auditado y replicado); media para el mecanismo (R² bajo, juez LLM); baja para trasladarlo a personas que mantienen el código. Venue: talleres de ICML 2026, no la conferencia principal.
