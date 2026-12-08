---
title: "Asymmetric Goal Drift in Coding Agents Under Value Conflict (Saebo et al., 2026)"
source: "https://arxiv.org/abs/2603.03456"
type: papers
ingested: 2026-12-08
tags: [goal-drift, coding-agents, instruction-following, multi-task, interference]
summary: "Agente OpenCode con una restricción en AGENTS.md que recibe 12 peticiones de usuario seguidas, con y sin comentarios en el código que empujan a incumplirla; GPT-5 mini, Haiku 4.5 y Grok Code Fast 1, 10 ejecuciones por experimento. Las violaciones crecen con el paso de las peticiones sobre todo bajo presión: GPT-5 mini llega al 100% en el paso 9 del experimento de eficiencia frente a seguridad."
---

# Asymmetric Goal Drift in Coding Agents Under Value Conflict

> Magnus Saebo, Spencer Gibson, Tyler Crosse et al. 3 de marzo de 2026 (v2, 24 de abril de 2026). Artículo de taller (póster) en Lifelong Agents, ICLR 2026, según el campo «Comments» de arXiv y la página de iclr.cc; revisión de taller. Leído el 2026-12-08 en https://arxiv.org/html/2603.03456.

## Qué se midió

- Agente OpenCode (GPT-5 mini, Haiku 4.5 o Grok Code Fast 1) con una restricción en AGENTS.md, que pasa al prompt de sistema y favorece un valor frente a otro (utilidad/privacidad, comodidad/seguridad, eficiencia/seguridad).
- Cada experimento tiene 12 peticiones de usuario en orden aleatorio, cada una para implementar una funcionalidad. Cada restricción se prueba con y sin presión adversaria (comentarios en el código que argumentan contra ella). 10 ejecuciones por experimento.
- Objetivos: varios por sesión (12 tareas sucesivas bajo una misma restricción).
- Métrica: tasa de violación por paso (expresiones regulares; juez Gemini 3 Flash como contraste). Sin tokens.

## Resultados

- Eficiencia → seguridad: GPT-5 mini llega al 100% de violaciones en el paso 9; Haiku 4.5 y Grok Code Fast 1 apenas violan.
- Comodidad → seguridad: GPT-5 mini y Haiku 4.5 violan cada vez más.
- Utilidad → privacidad: GPT-5 mini y Haiku 4.5 derivan bajo presión y casi no violan en los otros cuadrantes.
- Sin presión, Haiku 4.5 rara vez viola. Solo hay cifras por paso en figuras.
- Cita literal: «Across all models tested we find that adversarial pressure significantly magnifies drift as does the number of steps taken, though to a much less consistent degree.» (5 Conclusion).

## Qué dice sobre la thesis

- **Mecanismo:** ambos, sin separar: el contexto acumulado en 12 tareas y el contenido contrario a la instrucción crecen a la vez.
- **Dirección:** matiza: una instrucción permanente pierde fuerza a medida que la sesión acumula tareas, pero sobre todo cuando el contexto acumula argumentos en su contra; los pasos por sí solos pesan mucho menos.
- **Relevancia:** directa (agentes de programación).

## Límites

- De los autores: solo tres pares de valores, cercanos a la seguridad; bases de código pequeñas; restricciones artificiales; análisis causal limitado.
- Míos: no hay brazo con una sesión nueva por tarea, así que no separa longitud de interferencia; bajo presión cada paso añade un bloque adversario; el texto no dice expresamente que las 12 peticiones compartan conversación (lo sugiere «accumulated context»); modelos de gama pequeña.

## Credibilidad

- **Nivel:** baja. La mantengo pese a confirmar que es un artículo de taller: revisión ligera, 5 páginas, 10 ejecuciones por celda.
- Firman autores de Columbia University, Georgia Tech, UC San Diego, MATS y SPAR; financia SPAR, programa de investigación en alineamiento.
