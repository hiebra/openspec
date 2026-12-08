---
title: "Supporting Stakeholder Requirements Expression with LLM Revisions: An Empirical Evaluation (Mircea et al., 2026)"
source: "https://arxiv.org/pdf/2601.16699"
type: papers
ingested: 2026-12-08
tags: [requirements-elicitation, user-stories, intent-alignment, llm-revision, stakeholder-validation, gpt-4o]
summary: "26 personas escriben 130 historias de usuario (con su «so that», el porqué) y luego valoran la reescritura que hace GPT-4o de cada una. La reescritura sale mejor valorada en alineación con su intención, legibilidad, razonamiento y ambigüedad (mediana «mejor» en las cuatro; r = 0,88 por participante), y en el 43 % de los casos añade aspectos que la persona no había dicho y que acepta como suyos. Solo el 5 % se juzga con errores; 6 de 26 notan pérdida de significado. Es valoración percibida por la propia persona, sin comprobación externa."
---

# Supporting Stakeholder Requirements Expression with LLM Revisions: An Empirical Evaluation

> Michael Mircea, Emre Gevrek, Elisa Schmid, Kurt Schneider (Leibniz Universität Hannover). arXiv:2601.16699v1, 23 de enero de 2026. Aceptado en el research track de REFSQ 2026 (según los comentarios de arXiv; el PDF aún lleva "Preprint — do not distribute"). Leído el 2026-12-08 en https://arxiv.org/pdf/2601.16699 (texto extraído del PDF).

## Qué se midió

- 26 participantes (estudiantes de ingeniería del software y profesionales en Alemania; 16 de poca y 10 de mucha experiencia con IDE) escriben cinco requisitos para un IDE nuevo con el formato "As a [user], I want [goal] so that [benefit]": 130 historias. La cláusula "so that" es el porqué (§3.1, Pre-Survey).
- Un moderador mete los datos de la persona y sus historias en una plantilla de prompt; GPT-4o (instancia aislada conforme al RGPD) reescribe cada historia "for clarity, completeness, and understandability", con el papel de Product Owner (§3.1, LLM Intervention).
- La misma persona compara cada reescritura con su original en cinco puntos (much worse → much better) en cuatro dimensiones: **Alignment** ("Representation of stakeholder intent"), Readability, **Reasoning** ("Clarity of rationale behind the requirement") y Unambiguity. Además, preguntas sí/no: si la reescritura sacó a la luz algo no dicho pero importante, si le ayudó a entender su propio requisito y si introdujo errores; y preguntas abiertas sobre puntos fuertes, débiles y pérdidas (§3.1, Post-Survey).
- Sin grupo de control ni evaluación por expertos: el juicio es de la propia persona sobre su propio requisito.

## Resultados

- Las cuatro dimensiones mejoran con mediana "Better", W = 0, p < 0,001 y r = 0,876–0,878 por participante (Tabla 1, §4.2). Ninguna persona pone ninguna dimensión por debajo de "igual" en mediana.
- Tratando las 130 valoraciones por separado, la alineación mejora menos: "Readability, Reasoning, and Unambiguity showed similarly strong effects (r ≈ .85), whereas Alignment was slightly lower (r = .76)", y la alineación recibe "worse" más a menudo que las demás (§4.2).
- "In 43% of all evaluations, participants indicated that the LLM revisions correctly surfaced additional aspects they had not originally mentioned"; el 35 % dice que le ayudó a entender su requisito; "Only 5% of revisions (7 out of 130) were perceived to introduce factual or logical inaccuracies." Los expertos detectan más errores: seis de los siete casos (Fig. 3, §4.2).
- Puntos débiles (menciones, Tabla 3): ningún problema 17; "Loss of meaning, focus, or thematic deviation" 9; redacción demasiado elaborada 3. Pérdidas: "(20 out of 26) reported no loss of information in any of their five evaluated revisions"; de los demás, uno nota un cambio de palabras que sutilmente altera el sentido y otro que la revisión "missed the core content of their requirement" (§4.3).
- Solo 2 menciones destacan como punto fuerte que se conservó la idea original (Tabla 2).

## Qué dice sobre la thesis

- **B-why, criterio "lo que la persona aprueba sin escribirlo no refleja lo que quería": matiza, relevancia directa pero en otro contexto.** Es el caso más cercano a la revisión del why de un texto redactado por un LLM: la persona revisa una reescritura de su propio requisito, porqué incluido, y juzga si representa su intención. A favor de B-why: con la persona como única jueza, la reescritura se acepta casi siempre como alineada, y algunos detectan desviaciones (9 menciones de pérdida de sentido, 6 de 26 con alguna pérdida). En contra de que la revisión *conserve* la intención: en el 43 % de los casos el texto aprobado contiene cosas que la persona no había dicho y que pasa a tomar por suyas, y la alineación es la dimensión que menos mejora. El estudio no puede separar "el LLM sacó a la luz una intención tácita" de "la persona adoptó lo que el LLM propuso": los propios autores lo advierten ("Perceived improvement does not necessarily imply factual correctness or feasibility", §6).
- Lo que sí muestra: revisar el porqué es una tarea que la persona que encarga puede hacer y en la que detecta algunas desviaciones gruesas (un caso de "missed the core content"), con más acierto si tiene experiencia en el dominio. No muestra que lo aprobado coincida con lo que quería antes de leerlo.
- **B-what:** no lo toca; el estudio valora redacción y alineación, no comportamiento del código.

## Límites

- De los autores (§5.2, §6): solo valoración percibida, sin evaluación externa; dominio técnico (IDE) y participantes que saben expresarse; un solo modelo (GPT-4o) y un prompt; los participantes sabían que había IA (posible sesgo de autoridad o de rechazo); evaluaban sus propios requisitos; muestra pequeña (N = 26).
- Míos: es elicitación de requisitos sueltos, no la revisión de un proposal de un cambio de código; la reescritura se presenta junto al original, de modo que la persona compara con lo que acaba de escribir (condición más favorable que revisar un proposal escrito entero por el agente); no hay medida de la intención previa independiente del texto aprobado, que es justo lo que haría falta para refutar o confirmar B-why.

## Credibilidad

- **Nivel:** media. Revisado por pares (REFSQ 2026), datos y prompt publicados, estadística cuidadosa (agregación por participante, corrección de Bonferroni), pero N pequeño, sin control y con una medida subjetiva que no distingue intención conservada de intención adoptada.
