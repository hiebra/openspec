---
title: "An Empirical Study on Failures in Automated Issue Solving (Liu et al., 2025)"
source: "https://arxiv.org/abs/2509.13941"
type: papers
ingested: 2026-12-08
tags: [failure-analysis, coding-agents, swe-bench, goal-drift]
summary: "Anotación manual de 150 incidencias fallidas de SWE-Bench-Verified (342 instancias de fallo) en tres herramientas con Claude 3.5 Sonnet. El razonamiento defectuoso explica cerca del 65% de los fallos. La «amnesia de contexto», perder el objetivo o el estado del código en una interacción larga, es solo el 2,2% de los errores de OpenHands."
---

# An Empirical Study on Failures in Automated Issue Solving

> Simiao Liu, Fang Liu, Liehao Li et al. 17 de septiembre de 2025 (v1). Preprint de arXiv sin sede indicada; revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/html/2509.13941 (figuras 9 y 11 en el PDF).

## Qué se midió

- Tres herramientas sobre SWE-Bench-Verified, todas con Claude 3.5 Sonnet: OpenHands-CodeAct-2.1, Tools + Claude 3.5 Sonnet (agénticas) y Agentless-1.5 (tubería fija). Usan los resultados oficiales publicados.
- Muestra: 150 incidencias al azar de las 329 en que falla alguna herramienta; 342 instancias de fallo; doble anotación manual (kappa de 0,72 a 0,77).
- Tamaño de contexto: no hay tokens; la longitud se mide en rondas de interacción.
- Objetivos: uno por ejecución (una incidencia).

## Resultados

- Resolución: OpenHands 53,0%, Agentless 50,8%, Tools + Claude 49,0%.
- El 80% de los éxitos de OpenHands llega en 25 rondas; cubrir el 80% de sus fracasos requiere 54.
- Causas: razonamiento defectuoso (aprox. 65%), falta de conocimiento (aprox. 25%), fricción con el entorno (aprox. 10%). Los fallos de razonamiento llevan a bucles: las incidencias fallidas usan de media 3,5 veces más pasos.
- «C3: Context Amnesia»: 5 casos en OpenHands y 6 en Tools + Claude, frente a 51 y 54 de defectos de implementación (figura 9). En OpenHands es el 2,2% de los errores; los defectos de implementación, el 22,6% (figura 11). Es la menos frecuente de las tres categorías de verificación iterativa, no de todas: A1 se queda en el 1,8%.
- Cita literal: «This failure occurs when the agent loses its original objective or its understanding of the code’s current state during a long interaction» (5.2, C3: Context Amnesia).
- Cita literal: «Our manual analysis results suggests that most failures are not simply the result of insufficient context or missing information.» (6.2.1 Causes).

## Qué dice sobre la thesis

- **Mecanismo:** longitud, solo de forma observacional.
- **Dirección:** matiza: el fallo existe pero pesa poco; las ejecuciones largas fracasan sobre todo por bucles de razonamiento, y los autores presentan la longitud como consecuencia del fallo, no como su causa.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: solo Python y un único modelo; subjetividad de la anotación manual.
- Míos: modelo de 2024; sin tokens ni control de la dificultad; C3 mezcla perder el objetivo con no seguir las propias ediciones; con un objetivo por sesión, la taxonomía no puede recoger interferencia entre objetivos.

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares confirmada. Firman autores de Beihang University y The University of Hong Kong. Proponen su propio marco Expert-Executor, así que tienen interés en mostrar que el agente único se atasca.
