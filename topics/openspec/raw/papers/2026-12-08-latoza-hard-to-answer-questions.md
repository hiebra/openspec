---
title: "Hard-to-Answer Questions about Code (LaToza y Myers, 2010)"
source: "https://people.cs.gmu.edu/~tlatoza/papers/plateau2010.pdf"
type: papers
ingested: 2026-12-08
tags: [developer-questions, design-rationale, information-needs, code-comprehension, survey]
summary: "Encuesta a desarrolladores de Microsoft (179 respuestas, 371 preguntas difíciles de responder sobre código). Las preguntas de rationale son la categoría más frecuente (42 informes), por delante de intención e implementación (32). Los autores señalan que preguntar a un compañero no funciona si se fue de la empresa y que la mayoría de las decisiones por las que se pregunta no se pueden probar con tests."
---

# Hard-to-Answer Questions about Code

> Thomas D. LaToza y Brad A. Myers (Carnegie Mellon). 2010. Taller PLATEAU 2010 (no es una revista; la revisión por pares es la de un taller). Leído el 2026-12-08 en https://people.cs.gmu.edu/~tlatoza/papers/plateau2010.pdf.

## Qué se midió

- Encuesta a desarrolladores de Microsoft: se invitó a unos 2000 elegidos al azar, respondieron 469, y 179 contestaron la pregunta abierta «otras preguntas difíciles de responder» (sección 3). Mediana de experiencia 10 años; mediana de 1 año en su código actual.
- 371 preguntas, agrupadas en 21 categorías y 94 preguntas distintas. Mide qué preguntan los desarrolladores y cuáles les resultan difíciles, no con qué frecuencia fallan al responderlas.
- Es autodeclarado y de una sola organización. Código humano, antes de los agentes: no compara con código de agente.

## Resultados

- Categorías más frecuentes (figura 1): Rationale (42), Intención e implementación (32), Depuración (26), Refactorización (25), Historia (23).
- Dentro de Rationale (sección 4.1.4): «Why was it done this way?» (14), «Why wasn't it done this other way?» (15), «Was this intentional, accidental, or a hack?» (9), «How did this ever work?» (4).
- Cita literal, sección 4.1.4: «Developers attempted to understand the rationale for surprising design decisions by contemplating what hidden criteria motivated the choice». Y: «Others speculated whether the decision reflected a hack made in haste, was erroneously overlooked, reflected a lack of knowledge, was the right decision to make at the time, or was a considered judgment reflecting a deeper understanding of the problem».
- Cita literal, sección 4.1.4, sobre los tests: «While some rationale questions could be answered by implementing a change and testing, most of the reported decisions concerned non-functional properties where testing or verification is not possible.»
- Cita literal, sección 4.1.4, sobre preguntar: «A popular strategy – ask an expert teammate [20] – interrupts the teammate, interrupts the question asker when the teammate is unavailable, and does not work when the teammate has left the company.»
- Los comentarios «require future questions to be anticipated, the comments to be correctly updated, and the author to make the time investment» (misma sección).

## Qué dice sobre la thesis

- **A2 (los lectores reconstruyen igual de bien con código humano):** en parte en contra de A2 en el sentido de la thesis, pero a favor de su premisa. Con código humano, los desarrolladores no pueden suponer sin más el motivo: preguntan si algo era «intencional, accidental o un hack» y deducen «criterios ocultos». Reconstruir el porqué del código humano ya es difícil y es la categoría más frecuente. Esto *no* prueba que con código de agente sea peor; la thesis (A) sostiene una diferencia de grado que este estudio no mide. Relevancia indirecta.
- **C1 (los proyectos humanos sin intención registrada sufren lo mismo):** apoya C1 en lo que dice del código humano: suponer es difícil y preguntar falla si el autor no está. Es el hallazgo que más debilita la parte comparativa de C («con código humano quedan dos recursos»). Relevancia directa para el código humano; indirecta para la comparación.
- **C3 (las pruebas y la revisión bastan):** refuta C3 en lo que mide: la mayoría de las decisiones por las que se pregunta son propiedades no funcionales que los tests no verifican. Es una afirmación de los autores sobre sus datos, no una cifra.
- Dirección global: matiza. Sostiene que la intención del código humano tampoco se recupera bien (lo que acerca el registro a «igual de necesario»), y que los tests no la suplen. No dice nada sobre agentes.

## Límites

- De los autores (sección 5): una sola organización; autoinformes sujetos a sesgos de percepción de dificultad y de recuerdo.
- Míos: cuenta preguntas difíciles que se reportaron, no cuántas veces se respondió mal ni qué coste tuvo. Una pregunta frecuente no es una pregunta sin respuesta. De 2010, sin código de agente. No separa el porqué del código propio y del ajeno.

## Credibilidad

- **Nivel:** media.
- Autores de referencia en el campo, muestra grande al azar de una empresa, categorización manual explícita; pero taller, una sola empresa y autoinforme. Se lee como indicador de dificultad, no de tasas de fallo.
