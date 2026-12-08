---
title: "Do You Remember This Source Code? (Krüger et al., 2018)"
source: "https://jacobkrueger.github.io/assets/papers/Krueger2018Remember.pdf"
type: papers
ingested: 2026-12-08
tags: [forgetting, developer-memory, familiarity, program-comprehension, survey]
summary: "Encuesta a 60 desarrolladores de 10 proyectos de GitHub sobre un fichero en el que trabajaron, cruzada con su historial de commits. Por su propia estimación, olvidan la mitad de un fichero (quedan propósito y estructura, no los detalles) a los 30 días de mediana y 40 de media; con un solo commit, el ajuste da la mitad olvidada a unos 45 días. Repetir ediciones (rs = 0,67) y haber escrito más parte del fichero (rs = 0,55) se asocian a más familiaridad."
---

# Do You Remember This Source Code?

> Jacob Krüger, Jens Wiemann, Wolfram Fenske, Gunter Saake, Thomas Leich. ICSE 2018 (40th International Conference on Software Engineering), pp. 764-775, DOI 10.1145/3180155.3180215; revisado por pares. Leído el 2026-12-08 en la versión de los autores, https://jacobkrueger.github.io/assets/papers/Krueger2018Remember.pdf.

## Qué se midió

- Encuesta en línea a desarrolladores activos de 10 proyectos de GitHub (aframe, angular.js, astropy, ember.js, FeatureIDE, ipython, odoo, react, serverless, sympy): 722 invitados, 78 respuestas, 60 válidas (tabla 1). Cada uno elige un fichero en el que trabajó en 2016, sin mirarlo antes.
- Familiaridad autoevaluada de 1 («barely the purpose») a 9 («purpose, usage, and structure») (sección 4.2), cruzada con el historial: días desde el último commit, número de días con commits al fichero y proporción de líneas escritas por el participante. Se descartan respuestas que fallan mucho en el tamaño del fichero o la fecha del último cambio.
- Pregunta de estimación: «After how many days do you only remember the structure and purpose of a file, but have forgotten the details?» (sección 4.2).
- Ajuste a la curva de olvido de Ebbinghaus. Es código humano y familiaridad con su contenido; no mide el porqué de las decisiones.

## Resultados

- Cita literal, sección 5.2: «our participants state that they forget half of their files after 30 days in the median and 40 days on average».
- Solo con quienes hicieron un único commit al fichero (27 de 60), la fuerza de memoria mediana es 65. Cita literal, sección 5.2: «The median value of 65 indicates that after this number of days, developers remember only 36.79% of the original file. After approximately 45 days, half of the knowledge is lost.»
- Repetición: correlación entre número de commits y familiaridad rs = 0,67, τ = 0,55, p < 0,001. Proporción de código propio: rs = 0,55, τ = 0,42, p < 0,001. Seguir los cambios de otros: sin correlación (rs = 0,04, p > 0,78) (sección 5.1).
- La curva de Ebbinghaus solo se ajusta si no hay repetición: «The forgetting curve of Ebbinghaus [15] is only applicable for software developers if no other factors, mainly repetitions, occur» (sección 5.3).
- Cita literal, resumen: «The results show that forgetting is an important factor when considering familiarity and program comprehension of developers.»

## Qué dice sobre la thesis

- **C1 (con código humano, suponer y preguntar fallan tan a menudo que el registro es igual de necesario):** apoya C1 en parte, es decir, **en contra** de la ventaja que C atribuye al código humano. Preguntar al autor no solo falla cuando se ha ido (LaToza y Myers): aunque siga, a las pocas semanas, según su propia estimación, solo recuerda el propósito y la estructura de un fichero en el que trabajó una vez. El recurso «preguntar» se degrada con el tiempo incluso sin rotación. Relevancia **indirecta**: familiaridad con el contenido, no con el porqué, y autoinforme.
- **A2:** no lo toca directamente. Sí indica que la ventaja del autor depende de haber escrito el código y de volver a él (proporción de código propio y repetición), lo mismo que ponen en riesgo los agentes: quien encarga el código no lo escribe.
- **Grado frente a clase:** refuerza «de grado» y añade una dimensión temporal. Con código humano reciente, el autor es un recurso fuerte; con código humano de hace unos meses, débil; con código de agente, débil desde el principio (véase [Balepur et al.](2026-12-08-balepur-impaired-programming-agents.md)). La diferencia se concentra en el código reciente.

## Límites

- De los autores (secciones 5.3 y 6): preguntas que pueden malinterpretarse (participantes no nativos); factores no considerados, como revisar o probar código sin hacer commit, la reutilización o el lenguaje; familiaridad autoevaluada, no medida con tareas; la pregunta de estimación pide dos valores subjetivos y les parece menos fiable; la curva de Ebbinghaus puede no ser la adecuada.
- Míos: 60 personas de proyectos de código abierto, de 2016-2017; familiaridad con el contenido de un fichero, no capacidad de explicar por qué se decidió algo, que puede durar más (lo gordo se recuerda) o menos. No compara con código de IA.

## Credibilidad

- **Nivel:** media. ICSE, cruza autoinforme con historial real y filtra respuestas incoherentes; pero la medida es subjetiva, la muestra pequeña, y la cifra de los 30-45 días es una estimación, no una medición del olvido.
