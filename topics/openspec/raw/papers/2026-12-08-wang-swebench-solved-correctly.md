---
title: "Are \"Solved Issues\" in SWE-bench Really Solved Correctly? An Empirical Study (Wang, Pradel, Liu, 2026)"
source: "https://arxiv.org/html/2503.15223v2"
type: papers
ingested: 2026-12-08
tags: [swe-bench, plausible-patches, behavioral-divergence, agent-patches, test-adequacy]
summary: "Con las tres soluciones de agente de SWE-bench Verified que revisan, el 7,8 % de los parches que pasan la validación falla las pruebas completas de los desarrolladores, y el 29,6 % se comporta distinto del parche humano. De los divergentes revisados a mano, el 28,6 % es seguro incorrecto y el 27,3 % de las causas es un parche que añade más comportamiento que el humano."
---

# Are "Solved Issues" in SWE-bench Really Solved Correctly? An Empirical Study

> You Wang, Michael Pradel, Zhongxin Liu. arXiv 2503.15223 v2, 9 sep 2025. ICSE 2026 (Rio de Janeiro, 12-18 abr 2026). Leído el 2026-12-08 en https://arxiv.org/html/2503.15223v2.

## Qué se midió

- Parches "plausibles" (los que pasan la validación de SWE-bench) de tres sistemas en SWE-bench Verified: CodeStory (Midwit Agent + swe-search), LearnByInteract y OpenHands (CodeAct v2.1). El modelo base de cada uno no se tomó aquí.
- RQ1: ejecutar todas las pruebas de los desarrolladores, no solo el subconjunto de SWE-bench. RQ2-RQ4: PatchDiff (usa gpt-4o-mini-2024-07-18) genera pruebas que enfrentan cada parche con el parche humano de referencia; revisión manual de 77 parches divergentes.

## Resultados

- Resumen: la validación "causes 7.8% of all patches to count as “correct” while failing the developer-written test suite." Caída absoluta de la tasa de resolución: 4,5 puntos.
- Resumen: "even more (29.6%) plausible patches induce different behavior than the ground truth patches."
- Resumen: las diferencias vienen de "similar, but divergent implementations (46.8%)" y de "generated patches that adapt more behavior than the ground truth patches (27.3%)"; además, "28.6% of behaviorally divergent patches are certainly incorrect." Estimación de parches incorrectos: 11,0 % de los plausibles (Sección 4.4). Inflación total de la tasa de resolución: 6,4 puntos en esta versión (6,2 en el resumen de otra).
- Tabla 7 (n = 77): implementación divergente 46,8 % (36); cambio semántico suplementario 27,3 % (21), repartido en "gestiona más situaciones" 16,9 % y "cambios suplementarios en la lógica" 10,4 %; sin alineación 20,8 %; cambio ausente 5,2 %.

## Qué dice sobre la thesis

- **A3: refuta en parte la lectura "raro tras probar", relevancia directa.** Que un parche compile y pase las pruebas no filtra el comportamiento añadido: casi un tercio de los parches plausibles diverge del humano y, entre los divergentes, algo más de una cuarta parte de las causas es comportamiento extra. Pasar las pruebas tampoco prueba corrección (7,8 %).
- **A1: sin comparación humana directa.** La referencia humana es el parche de oficio de cada incidencia, mínimo y revisado; no se mide cuánto comportamiento extra mete una persona en las mismas tareas.
- Matiz: "comportamiento extra" no es sin motivo: 16,9 % son casos que quizá un revisor aceptaría como defensa razonable.

## Límites

- De los autores: tres sistemas y un solo benchmark (SWE-bench Verified, Python); la extrapolación del 11,0 % supone reparto uniforme; la revisión manual es de 77 casos.
- Míos: parches de 2024-25, caducan con cada modelo; benchmark de incidencias con un parche de referencia pequeño, no PR reales ni revisados; "adapta más comportamiento" no equivale a "nadie lo pidió" (la incidencia puede pedirlo implícitamente).

## Credibilidad

- **Nivel:** alta para lo que mide (ICSE 2026, método y datos abiertos); media para trasladarlo a código de agente "que llega a quedarse" (benchmark, sin revisión humana real).
