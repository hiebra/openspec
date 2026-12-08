---
title: "Developers' Need for the Rationale of Code Commits: An In-breadth and In-depth Study (Al Safwan, Elarnaoty y Servant, 2022)"
source: "https://riuma.uma.es/bitstreams/901b235b-6b48-41d0-b682-9c1adbdbb025/download"
type: papers
ingested: 2026-12-08
tags: [commit-rationale, giving-up, developer-turnover, information-needs, developer-survey]
summary: "Extensión en revista del estudio de 2019 con datos nuevos: 20 entrevistas y dos encuestas de 26 respuestas cada una. Añade en qué tareas se busca el porqué (sobre todo depuración, lectura y revisión), sobre qué código (53 % del propio equipo, 24 % externo) y por qué se abandona la búsqueda: estado del código 20 %, falta de documentación 19 %, esfuerzo 17 %, cambios de personal 12 %. Los autores advierten que, tras abandonar, los desarrolladores pueden especular su propio porqué e introducir errores. Autoinforme; no mide acierto."
---

# Developers' Need for the Rationale of Code Commits: An In-breadth and In-depth Study

> Khadijah Al Safwan (Virginia Tech), Mohammed Elarnaoty (Virginia Tech y Universidad de El Cairo) y Francisco Servant (Universidad Rey Juan Carlos y Virginia Tech). 2022. Journal of Systems and Software 189, 111320, revisado por pares. Leído el 2026-12-08 en https://riuma.uma.es/bitstreams/901b235b-6b48-41d0-b682-9c1adbdbb025/download (versión aceptada de los autores, 28 páginas). Las cifras de las figuras se citan solo cuando el texto las da.

## Qué se midió

- Extiende Al Safwan y Servant (ESEC/FSE 2019) con tres preguntas nuevas con datos nuevos: RQ1 (en qué tareas se necesita el porqué), RQ2 (código interno o externo) y RQ6 (qué hace abandonar la búsqueda). Las demás preguntas «analyze the same data and provide the same results» que el artículo de 2019 (sección 1).
- Participantes (sección 4): 20 entrevistados; encuesta I con 26 respuestas válidas (necesidad, búsqueda y registro); encuesta II con 26 respuestas válidas de personas distintas (tras descartar 60 respuestas basura de 86), con las preguntas abiertas de RQ1 y RQ6. Bola de nieve, listas de la universidad, Slack y redes; tarjetas regalo.
- RQ6 se respondió con codificación abierta de la pregunta «When do you give up the search for rationale of code changes?» (46 respuestas; saturación en la respuesta 20; acuerdo inicial entre codificadores del 85 % en entrevistas y del 46 % en la encuesta, con discrepancias resueltas en sesión conjunta; sección 7.3.1).
- No mide si el porqué encontrado es el correcto. Código humano; no hay modelos de IA.

## Resultados

- Tareas (RQ1, sección 5.1.2): las ocho del catálogo de Begel y Simon y 23 de 34 subtareas; las más mencionadas, programación (32 % de menciones), trabajo con errores (22 %) y comunicación (14 %); dentro de ellas, depuración, lectura de código, revisión, aprendizaje y búsqueda de documentación.
- Código (RQ2, sección 5.2.2): «Our participants mostly investigated the rationale of internal code changes (53%), but they also investigated it for external code changes (24%)». Del interno, 41 % era de otros miembros del equipo y 12 % propio. Depuración y revisión aparecen solo con código interno.
- Abandono (RQ6, sección 7.3.2): 8 factores mencionados 69 veces por 46 participantes. Por categorías: del proyecto 39 %, humanos 30 %, del equipo 19 %, sin especificar 12 % (6 % respuesta no válida, 6 % dicen no rendirse nunca). Por factor: estado del código 20 %, documentación pobre o ausente 19 %, esfuerzo 17 %, cambios de personal 12 %, conocimiento del desarrollador 9 %, emociones 4 % (tabla 4, figura 6).
- Cambios de personal (sección 7.3.2): «[The change] was a decision made by [the previous project manager] that is not even here anymore. We do not really understand the reason, but we make a new decision from this point forward.»
- Dependencia del autor: «Essentially, if I cannot talk to the person who committed it, I will usually just postpone until they are back online.» Y, como factor compuesto, la ausencia de documentación junto con la ausencia del autor (3 veces), «which deprives the developer seeking the rationale from, possibly, the two most helpful information sources» (sección 7.3.2).
- Tras abandonar (sección 8.2): «after giving up their search for rationale, developers may resort to speculating their own understanding, which may lead to introducing code errors.» Con este ejemplo de un participante: «At one point, I gave up understanding why they did what they did. I was confused as to why [input check was done] redundantly and gave up trying to figure out. I removed the [redundant check] later on as it made more sense [to me].» El artículo no dice si quitarlo fue un error.
- Componentes difíciles de encontrar (sección 3, recuadro de hallazgos de RQ5): «alternatives, side effects, constraints, dependency, selected alternative, benefits, and validation». Poco registrados (sección 7.4.2): «side effects, alternatives, constraints, selected alternative, maturity stage, and benefits».
- Experiencia general (sección 7.1.2, con la encuesta I ampliada a 26): solo el 11 % rara vez o casi nunca encuentra el porqué; 55 % tarda menos de 10 minutos en casos normales; en los difíciles, 46 % más de 30 minutos y 68 % más de 20.

## Qué dice sobre la thesis

- **F1 («la adivina casi siempre»):** matiza, relevancia indirecta. Los desarrolladores dicen encontrar el porqué a menudo, pero cuando falta el autor y el registro abandonan o deciden de nuevo («we make a new decision from this point forward»), es decir, no lo adivinan: lo sustituyen. La cita sobre especular y quitar una comprobación «redundante» es el riesgo de (c), pero es una anécdota y una advertencia de los autores, no una medida.
- **F5:** apoya la primera mitad con matiz: con esfuerzo a menudo se recupera, y lo que lo impide son, entre otros, los cambios de personal (12 %) y la falta de documentación (19 %).
- **D1:** apoya indirectamente: el abandono por personal ausente es un factor nombrado, y la falta del autor junto con la falta de registro deja al desarrollador sin las dos fuentes más útiles.
- **D2 («está ahí por algo»):** el ejemplo de la comprobación quitada ilustra la suposición contraria («no está ahí por nada») tras no encontrar el porqué. Sin cifra.

## Límites

- De los autores (sección 9): sesgo de respuesta y de recuerdo, compensación económica, población quizá no representativa.
- Míos: autoinforme y muestra de conveniencia; «encontrar» es percepción, no acierto. Los porcentajes de RQ6 son de menciones, no de personas. Las cifras de necesidad y búsqueda son casi las del artículo de 2019 (misma encuesta con dos respuestas más), no una réplica independiente.

## Credibilidad

- **Nivel:** media. Revista revisada por pares, codificación descrita y saturación declarada; pero acuerdo inicial bajo en la encuesta II (46 %), muestra pequeña y autoinforme.
