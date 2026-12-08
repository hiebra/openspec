---
title: "Echoes of AI: Investigating the Downstream Effects of AI Assistants on Software Maintainability (Borg et al., 2026)"
source: "https://arxiv.org/html/2507.00788v3"
type: papers
ingested: 2026-12-08
tags: [maintainability, ai-assisted-development, controlled-experiment, code-evolution, hand-off]
summary: "Experimento preregistrado en dos fases con 151 participantes (95 % profesionales): unos añaden una función a una aplicación Java con o sin asistente de IA, y otros, asignados al azar y sin IA ni acceso al autor, evolucionan esas soluciones. En la segunda fase no hay diferencias significativas: mediana de 136 frente a 173 minutos (p = 0,56) y CodeHealth 8,49 frente a 8,44 (p = 0,24). Datos de finales de 2024, con asistentes (Copilot, ChatGPT, Cursor), no con agentes autónomos."
---

# Echoes of AI: Investigating the Downstream Effects of AI Assistants on Software Maintainability

> Markus Borg, Dave Hewett, Nadim Hagatulah, Noric Couderc, Emma Söderberg, Donald Graham, Uttam Kini, Dave Farley. arXiv v1 1 de julio de 2025; v3 26 de febrero de 2026. Registered report con aceptación de principio en ICSME 2025; versión publicada en Empirical Software Engineering 31(6), noviembre de 2026 (en línea el 9 de junio de 2026, DOI 10.1007/s10664-026-10889-1), revisada por pares. Leído el 2026-12-08 en https://arxiv.org/html/2507.00788v3 (la v3 de arXiv; los metadatos de la revista se comprobaron en https://link.springer.com/article/10.1007/s10664-026-10889-1, no su texto).

## Qué se midió

- Diseño en dos fases (sección 1). Fase 1: los participantes añaden una función de búsqueda a RecipeFinder, una aplicación web Java pequeña con Spring Boot, con asistente de IA (AI-dev) o sin él (!AI-dev). Fase 2, un ensayo controlado aleatorizado: otros participantes, sin IA, evolucionan una solución de la fase 1 (añadir un parámetro de coste a la búsqueda).
- La premisa es la del criterio A2 en versión de mantenimiento. Cita literal, sección 1: «Our starting point is that maintainable code should be easy to reason about and modify by someone other than the original author.» Ningún grupo de la fase 2 podía preguntar al autor (inferencia mía: el diseño, remoto y con soluciones asignadas al azar, no prevé contacto con él).
- Variables dependientes: tiempo hasta completar, CodeHealth de CodeScene (1-10), cobertura de pruebas y productividad percibida (SPACE). Análisis frecuentista y bayesiano con priors neutros, pesimistas y optimistas.
- Muestra: 449 inscritos, 92,2 % profesionales. En la fase 1 quedaron 39 soluciones AI-dev y 37 !AI-dev; en la fase 2, 40 participantes en tratamiento y 35 en control (sección 4.1). La asignación a AI-dev en la fase 1 no fue aleatoria: entraban quienes preferían trabajar con IA.
- Herramientas declaradas en la fase 1 (tabla 6): GitHub Copilot 21, ChatGPT 13, Cursor 9, JetBrains AI 5, Claude 4, otras. Cita literal, sección 4.1.1: «We observed no instances of fully autonomous agents being tasked with the entire problem in Task 1». Modelos y versiones concretos: no constan.
- Fecha: «Our study was conducted in late 2024, so its empirical results predate this trend» (sección 1, sobre los agentes).
- No mide intención: ni si el segundo desarrollador distingue lo deliberado de lo accidental, ni si rompe algo deliberado. Mide tiempo y calidad estática del resultado.

## Resultados

- Tiempo en la fase 2 (sección 4.2.1): mediana de 136 minutos en tratamiento (IC 95 %: 105,5-180,0) y 173 en control (118,1-210,0); Wilcoxon p = 0,56; delta de Cliff -0,079 (despreciable). Bayesiano, con el autor de la fase 1 usuario habitual de IA: P(Δ<0) = 76 %, cambio medio -12,6 %, intervalo creíble del 95 % [-45 %, +33 %]. Con prior pesimista, la probabilidad de que el código hecho con IA acelere la evolución baja a un 38-39 %.
- CodeHealth en la fase 2 (sección 4.3.1): media de 8,49 frente a 8,44; Welch p = 0,24; d de Cohen 0,28. Bayesiano: +0,10 (IC creíble [+0,02, +0,19]), pequeño y estable con los tres priors.
- Cobertura de pruebas: mediana 0,70 en ambos grupos (p = 0,49). Productividad percibida: 3,95 frente a 4,06 (p = 0,37).
- Olores de código (sección 4.3.1, tabla 8): quien evolucionó código hecho con IA empeoró el olor «Complex Method» más a menudo (55 % frente a 31 %) e introdujo más «Complex Conditional» (18 % frente a 3 %); quien evolucionó código humano introdujo más «Primitive Obsession» (26 % frente a 8 %).
- Fase 1, observacional: el asistente redujo el tiempo una mediana del 30,7 %; en usuarios habituales, el efecto estimado es del 55,9 %.
- Conclusión de los autores. Cita literal, resumen: «Overall, we did not detect systematic maintainability advantages or disadvantages when other developers evolved code co-developed with AI assistants.»
- Potencia (sección 3.4.1): con 75 participantes en la fase 2, potencia del 80 % para d ≈ 0,66 y de aproximadamente 0,17 para d ≈ 0,2. Detecta efectos grandes, no pequeños.
- Advertencia de los autores (sección 7). Cita literal: «However, a greater concern is that reckless use of AI can bloat codebases. And large volumes of code, regardless of quality, are known to be hard for human developers to maintain.»

## Qué dice sobre la thesis

- **A2 (los lectores reconstruyen igual de bien en los dos casos):** apoya A2 en su versión de mantenimiento, y por tanto **en contra de la thesis** en esa versión. Es lo más cercano encontrado a la predicción «quien cambia código de agente sin el plan se equivoca más que con código humano en las mismas condiciones»: un tercero sin acceso al autor evoluciona código hecho con y sin IA, y no hay diferencia grande ni en tiempo ni en calidad. Relevancia **directa en el diseño, indirecta en el objeto**: asistentes de 2024 con una persona que filtra cada sugerencia, no agentes; tarea pequeña; y no mide intención, solo si el cambio se hace igual de rápido y limpio.
- **C1 (con código humano, suponer y preguntar fallan tanto que el registro es igual de necesario):** matiza. En la fase 2 ninguno de los dos grupos podía preguntar al autor y ambos rindieron igual: para una tarea de evolución acotada, leer el código basta en los dos casos. No dice nada de cuándo hace falta el porqué.
- **C3 (no saber qué es deliberado cuesta poco):** apoyo débil a C3 dentro del alcance del estudio: con pruebas de aceptación y el código delante, la evolución sale igual. Los propios autores avisan de que el riesgo que no midieron es el volumen de código y la «cognitive debt».
- **Grado frente a clase:** refuerza «de grado». Con asistentes, el código hecho con IA no es más difícil de evolucionar para un tercero; si hay diferencia de clase, tendría que aparecer con agentes autónomos o con decisiones que el código no deja ver, y eso no se ha medido.

## Límites

- De los autores (sección 6): solo efectos a corto plazo; desarrolladores individuales, sin equipo; sistema pequeño; sin seguridad; tiempos en parte autodeclarados (67 estimaciones sustituyeron a los registros; se descartaron 11 valores > 16 horas); la fase 1 no se aleatorizó; potencia baja para efectos pequeños. No estudiaron la evolución por desarrolladores que también usan IA, ni agentes de tercera generación.
- Míos: el código «co-developed with AI» lo aceptó, recortó y entregó una persona que respondía de él; es justo el caso que la thesis no discute. Una función de búsqueda en una aplicación de juguete apenas tiene decisiones no funcionales donde lo deliberado y lo accidental se confundan. La ausencia de diferencia significativa no es prueba de igualdad, con esta potencia.
- Leí la v3 de arXiv; no comparé con el texto de la revista.

## Credibilidad

- **Nivel:** alta para lo que mide (preregistrado, aleatorizado en la fase que importa, profesionales, análisis frecuentista y bayesiano con sensibilidad a priors, publicado en EMSE); **baja como prueba sobre código de agente**, por la generación de herramientas y por no medir intención.
