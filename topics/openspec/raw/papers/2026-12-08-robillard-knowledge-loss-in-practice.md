---
title: "Turnover-Induced Knowledge Loss in Practice (Robillard, 2021)"
source: "https://www.cs.mcgill.ca/~martin/papers/esecfse2021.pdf"
type: papers
ingested: 2026-12-08
tags: [developer-turnover, knowledge-loss, design-rationale, interview-study, program-comprehension]
summary: "Estudio cualitativo con entrevistas a 27 desarrolladores y responsables de tres empresas sobre qué pasa cuando se va quien conocía un código. Quien hereda el código adivina su intención, busca en documentación e historial, pregunta a colegas o reconstruye el conocimiento depurando; lo describen como posible pero lento y estresante (por ejemplo, tres o cuatro días a tiempo completo para localizar un fallo), y las ausencias temporales (fines de semana de guardia) producen el mismo efecto. No cuantifica con qué frecuencia se recupera el porqué ni cuánto cuesta."
---

# Turnover-Induced Knowledge Loss in Practice

> Martin P. Robillard. 2021. ESEC/FSE 2021 (29th ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering), revisado por pares. Leído el 2026-12-08 en https://www.cs.mcgill.ca/~martin/papers/esecfse2021.pdf (versión de autor, texto completo).

## Qué se midió

- Entrevistas cualitativas, abiertas y poco estructuradas, a 27 profesionales (desarrolladores, arquitectos, responsables y dos directivos) de **tres empresas**: una multinacional de soluciones empresariales (17 participantes, todos de un departamento de mantenimiento), una pequeña de software contable (4) y una pequeña de venta en línea (6) (sección 3.1, tabla 1). Reclutados por contactos personales. Entrevistas de 10 a 45 minutos (media 25), sobre situaciones en las que necesitaron información que solo tenían uno o pocos colegas, o que se había perdido (figura 2). No se da la fecha de las entrevistas; el artículo es de 2021. Sin IA.
- Análisis temático reflexivo (Braun y Clarke): 134 extractos, 22 códigos iniciales (entre ellos «trying to guess the intent of the code»), 4 temas y 20 observaciones; además, 41 situaciones de salida clasificadas en tres dimensiones (permanente o temporal, súbita o anticipada, completa o parcial) (secciones 3.3 y 4).
- Validación por los propios participantes: respondieron 9 de 26 (sección 6, figura 3).
- Mide: qué hacen y qué sienten quienes heredan código cuyo conocedor no está. **No mide**: con qué frecuencia recuperan el porqué, cuánto tardan en promedio ni si lo que reconstruyen es correcto. No hay cifras de resultado, solo testimonios.

## Resultados

- Tema «Lacking Guidance and Information» (sección 5.1, tabla 3): «Practitioners can be left feeling uncertain about a specification or guessing the intent of the code.» Citas de participantes: «What’s the intent behind this code? What was he trying to do, here?» (A1-Man); «there’s a few things that were completely ignored and the question is, why did they ignore these?» (A11-Dev); «What’s the reason behind doing it in such way? So that reasoning here the person would have lost it and we would have to figure it out ourselves» (A8-Dev).
- Lo que se pierde no es solo el porqué escrito: «he would not be able to give us the [...] particular knack in that solution» (A8-Dev), y la documentación de traspaso no sustituye a la experiencia (sección 5.1).
- Tema «Recreating the Knowledge» (sección 5.4): reconstruir es posible pero caro. «it will take much more time, but it’s always possible [...] but unfortunately it’s stressful...» (A12-Dev, sección 5.1); «I had to work for at least three or four days [...] maybe more than eight hours a day to be able to just understand, “OK, where is the issue”...» (A12-Dev); «We had to rebuild the knowledge [...] But of course we wasted much more time than if we would have had the expert from the start.» (A1-Man). Los medios son depurar, leer incidencias antiguas, entrevistar a usuarios del dominio y trabajar en grupo.
- Tema «Relying on Documentation» (sección 5.2): la documentación puede sustituir al experto en el mejor caso («So if this is given and stated then we have no problem», A7-Arc), pero según el autor esa experiencia fue minoritaria; lo habitual fue documentación ausente, desordenada, desactualizada o en un formato inútil. El historial (correos, incidencias) ayuda «with its own inefficiencies».
- Contextos de salida (sección 4): un traslado interno puede equivaler a una salida completa; quien sigue localizable puede no ser consultado por reparo; y las ausencias temporales tienen el mismo efecto ante urgencias: «On weekend support you’re responsible for any incoming critical customer incidents [...] for an area which you know nothing about.» (A15-Dev, sección 4.3).
- Validación (sección 6): la observación sobre adivinar la intención la apoyaron 7 de 9; un detractor de una empresa pequeña escribió «I find the context of a developer or a development team having to figure out the intent of a piece of code troubling...», y el autor señala que los datos sobre adivinar la intención procedían solo de la empresa A.

## Qué dice sobre la thesis

- **F5 («Con esfuerzo, se recuperaba el porqué»):** apoya con matices, relevancia directa. Los participantes describen la reconstrucción como posible («it’s always possible») a costa de días de trabajo y con ayuda de colegas, historial y depuración. Pero el estudio no mide si el porqué reconstruido es el verdadero ni con qué frecuencia se logra; hay testimonios de preguntas sin respuesta («why did they ignore these?»).
- **F5 («el autor se iba de vez en cuando»):** matiza en contra. El autor no está disponible en muchas más situaciones que la baja definitiva: traslados internos, reparo a contactar a quien se fue, vacaciones y guardias de fin de semana ante incidentes críticos. Para quien atiende un fallo urgente, la situación «el autor no está» es frecuente también con código humano.
- **F1 («otro profesional bien preparado la adivina casi siempre»):** matiza en contra. Los profesionales de la empresa A describen adivinar la intención como una dificultad recurrente, no como algo que se resuelve casi siempre; pero es testimonio, no tasa de acierto.
- **D1:** apoya indirectamente la idea de que el código humano huérfano también lo es «en la práctica» y con frecuencia, aunque llegue con el tiempo o con la ausencia, no desde el primer día. No compara con código de agente (es anterior a ellos).
- Nota: parte del material trata del olvido del autor (traslados internos en los que el autor ya no recuerda); el brief excluye el olvido humano como argumento, así que solo sirve aquí para describir cuándo «el autor no está».

## Límites

- Del autor (sección 3.4): número de participantes limitado, sin evaluar saturación; posibles recuerdos imperfectos de los entrevistados; los temas son «a shared but partial view». La validación tuvo 9 respuestas de 26.
- Míos: empresas elegidas por contactos personales, con 17 de 27 participantes de un mismo departamento de mantenimiento de una multinacional; entrevistas cortas; ninguna medida cuantitativa de esfuerzo ni de acierto. Es la experiencia de quienes buscaron y a veces no encontraron, no una tasa.

## Credibilidad

- **Nivel:** media. Revisado por pares en un congreso principal, método cualitativo explícito y validado con participantes. Sin datos cuantitativos y con una muestra de conveniencia; sirve para describir el fenómeno, no para medir su frecuencia ni su coste.
