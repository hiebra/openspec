---
title: "Handoff Debt: The Rediscovery Cost When Coding Agents Take Over Interrupted Tasks (KC et al., 2026)"
source: "https://arxiv.org/abs/2606.02875"
type: papers
ingested: 2026-12-08
tags: [coding-agents, swe-bench, handoff, session-persistence, memory]
summary: "Interrumpe a un agente de programación a mitad de tarea y mide cuánto le cuesta a un sucesor nuevo continuar según lo que recibe: solo el repositorio, la traza en bruto, notas libres o notas estructuradas. En 181 puntos de relevo, dar contexto reduce los eventos del sucesor entre un 20 % y un 59 %; la mejora en tareas resueltas es menor, de 1,1 a 14,9 puntos."
---

# Handoff Debt: The Rediscovery Cost When Coding Agents Take Over Interrupted Tasks

> Dipesh KC, Anjila Budathoki. 1 de junio de 2026 (v1); leída la v2, de 30 de agosto de 2026. Preprint en arXiv (cs.AI), sin campo «Comments»: revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/abs/2606.02875.

## Qué se midió

- 75 tareas de SWE-bench Verified. Un predecesor (Qwen/Qwen3.6-27B) empieza cada una y se le interrumpe tras la primera edición, tras la primera validación y tras la primera edición posterior a un fallo: 181 puntos de relevo.
- Un sucesor nuevo recibe el enunciado, el repositorio congelado y una de cuatro vistas: solo repositorio; traza en bruto; notas libres; notas estructuradas.
- Sucesores: Qwen/Qwen3.6-27B, google/gemma-4-31B-it y mistralai/Devstral-Small-2-24B-Instruct-2512, en un entorno de tipo OpenHands. 2.172 ejecuciones, una por punto, vista y sucesor.
- Primer prompt, mediana en caracteres (no da tokens): 7,2k solo repositorio; 9,8k y 10,0k las notas; 87k la traza.
- Métricas: resolución oficial, eventos del agente y tokens de prompt acumulados. Un solo objetivo por tarea.

## Resultados

Orden: solo repositorio → traza / notas libres / notas estructuradas (Tabla 2).

- Resueltas: Qwen 46,4 % → 52,5 / 51,4 / 50,8 %; Gemma 42,5 % → 49,2 / 44,2 / 43,6 %; Devstral 34,3 % → 49,2 / 43,6 / 44,8 %. La ganancia de las notas solo es significativa con Devstral.
- Eventos, mediana: Qwen 99 → 41 / 53 / 55; Gemma 49 → 21 / 33 / 39; Devstral 175 → 73 / 123 / 125. Tokens de prompt acumulados: de un 42 % a un 63 % menos.
- Cita literal: «A successor seeing only repository files cannot tell what was tested, what failed, or why the file changed.» (§5.4).
- Cita literal: «The larger initial context can still reduce total prompt tokens, since the successor needs fewer exploratory turns later.» (§5.3).

## Qué dice sobre la thesis

- **Mecanismo:** ninguno de forma directa: mide lo que se pierde al cortar una sesión dentro de un mismo objetivo.
- **Dirección:** matiza. El contexto previo ayuda, pero no exige la misma ventana: una nota de unos 10k caracteres recupera buena parte del ahorro de esfuerzo y, según el modelo, parte de la mejora de resolución.
- **Relevancia:** directa (agentes de programación).
- Dónde estaba la información útil: el sucesor es siempre una sesión nueva; la información llega en su primer prompt, como traza o como nota. No hay condición de sesión continua.

## Límites

- De los autores: un solo entorno; una ejecución por celda (una réplica con tres intentos en 40 puntos mantiene el ahorro de eventos); 75 tareas.
- Míos: modelos abiertos pequeños; el corte cae a mitad de un objetivo, no en la frontera entre objetivos; la traza supera a las notas libres en 1,1 a 5,6 puntos (resta mía), sin contraste estadístico.

## Credibilidad

- **Nivel:** media.
- Preprint. Firman un investigador independiente y una autora de la University of Tennessee, Knoxville; código publicado; sin interés comercial aparente.
