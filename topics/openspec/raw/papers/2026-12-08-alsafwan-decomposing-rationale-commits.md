---
title: "Decomposing the Rationale of Code Commits: The Software Developer's Perspective (Al Safwan y Servant, 2019)"
source: "https://people.cs.vt.edu/~khsaf/public/papers/fse19.pdf"
type: papers
ingested: 2026-12-08
tags: [commit-rationale, design-rationale, information-needs, developer-survey, documentation]
summary: "Entrevistas a 20 desarrolladores y encuesta a 24 más sobre el porqué de los commits. Lo descomponen en 15 componentes; los más difíciles de encontrar son efectos secundarios y alternativas, y los menos registrados, alternativas, alternativa elegida, restricciones y madurez. En general dicen encontrar el porqué a menudo (solo el 11 % rara vez o casi nunca), pero en los casos difíciles el 47 % dedica más de 30 minutos. Es autoinforme de una muestra pequeña y no mide si lo encontrado es correcto."
---

# Decomposing the Rationale of Code Commits: The Software Developer's Perspective

> Khadijah Al Safwan y Francisco Servant (Virginia Tech). 2019. ESEC/FSE 2019, Tallin, pp. 397-408, revisado por pares. Leído el 2026-12-08 en https://people.cs.vt.edu/~khsaf/public/papers/fse19.pdf (copia de los autores). Las cifras de las figuras se citan solo cuando el texto las da; las barras no se midieron.

## Qué se midió

- Métodos mixtos (sección 3). Entrevistas semiestructuradas de unas dos horas a 20 desarrolladores (tras descartar 3), con un modelo preliminar de 9 componentes sacado de la literatura que los participantes criticaban y ampliaban; encuesta a 24 desarrolladores más (tras descartar 4) con preguntas tipo Likert sobre necesitar, encontrar y registrar el porqué y cada componente.
- Reclutamiento por bola de nieve en listas de correo de la universidad (incluye estudiantes de posgrado con experiencia profesional), canales públicos y redes sociales; tarjetas regalo (sección 3.1 y 3.2).
- Definición de partida: el porqué es la respuesta a «why is the code this way?» (sección 3.1).
- Mide necesidad, frecuencia y dificultad percibidas, y frecuencia de registro. **No mide si el porqué encontrado es el verdadero.** No separa si el autor estaba disponible.
- Código humano; no hay modelos de IA.

## Resultados

- 15 componentes en cuatro temas (tabla 2): objetivo (goal, need, benefits), diseño del cambio (constraints, alternatives, selected alternative, dependency), ejecución (committer, time, location, modifications, explanation of modifications) y evaluación (validation, maturity stage, side effects).
- Necesidad (RQ1, sección 4): varias veces al día 27 %, varias por semana 29 %, varias por mes 27 %, varias por año 13 %. El 86 % lo necesita: 7 % no puede terminar su trabajo sin él, 31 % lo termina con dificultad, 47 % puede terminarlo pero lo necesita.
- Encontrarlo (RQ1): dificultad media neutral; «Most software developers find the rationale of code commits often or almost always. Only a few participants (11%) rarely or almost never find the rationale of code commits.» En casos normales, el 54 % tarda menos de 10 minutos; en los difíciles, el 47 % más de 30 minutos. Un participante: el tiempo «depends how responsive the other person is».
- Registro (RQ1): el 30 % dice registrarlo a menudo y el 40 % casi siempre.
- Componentes (RQ3): los más encontrados y fáciles son los que guarda el control de versiones (committer, modifications, location), seguidos de goal y time; «the frequency (and easiness) of finding quickly drops for all other components».
- Cruce (RQ4, sección 4): «Developers most struggled to find side effects and alternatives, even if they need to find them on average multiple times per month and per year, respectively.» «The rarely recorded components were: alternatives, selected alternative, maturity stage, and constraints».
- Sobre abandonar la búsqueda (RQ4): «I would completely give up if I couldn't find any record in our system and the author was someone who either is no longer at our company or is somebody who just doesn't write code anymore.»

## Qué dice sobre la thesis

- **F1:** matiza, relevancia indirecta. En su conjunto, los encuestados dicen encontrar el porqué a menudo, lo que va a favor de F1 en la parte (b). Pero las piezas del porqué que importan para decidir si una línea se puede tocar (alternativas descartadas, restricciones, efectos secundarios) son las que menos se registran y más cuesta encontrar. «Encontrarlo» es lo que el participante cree haber encontrado; no hay medida de (c).
- **F5 («Con esfuerzo, se recuperaba el porqué»):** apoya en lo que mide: casi la mitad dedica más de 30 minutos en los casos difíciles, y la cita sobre el autor que se fue muestra el límite.
- **D1:** apoya indirectamente: lo que sobrevive sin el autor es lo que guarda el control de versiones (quién, dónde, qué), no el porqué del diseño.

## Límites

- De los autores (sección 6): sesgo de respuesta y de recuerdo; riesgo de sesgo de confirmación por el modelo preliminar (lo mitigaron mostrándolo después); población quizá no representativa.
- Míos: muestra pequeña (44) y de conveniencia; autoinforme sin observación. «Encontrar» no equivale a acertar. No distingue código propio, del equipo o ajeno (eso lo añade el artículo de 2022). Su extensión en revista (Al Safwan, Elarnaoty y Servant, 2022) repite estas preguntas con datos de encuesta casi iguales y añade preguntas nuevas.

## Credibilidad

- **Nivel:** media. ESEC/FSE, revisado por pares, método descrito con cuidado; pero muestra pequeña, reclutamiento universitario y autoinforme.
