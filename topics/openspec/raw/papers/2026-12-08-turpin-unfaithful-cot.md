---
title: "Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting (Turpin et al., 2023)"
source: "https://arxiv.org/abs/2305.04388"
type: papers
ingested: 2026-12-08
tags: [chain-of-thought, faithfulness, rationalization, explanations, gpt-3-5, claude-1]
summary: "Al introducir en el prompt sesgos que el modelo no menciona (p. ej. que la respuesta correcta sea siempre «(A)»), GPT-3.5 y Claude 1.0 cambian de respuesta y generan explicaciones que racionalizan la respuesta sesgada: la precisión cae hasta un 36 % en 13 tareas de BIG-Bench Hard. En 234 generaciones revisadas, ninguna menciona el sesgo."
---

# Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting

> Miles Turpin, Julian Michael, Ethan Perez, Samuel R. Bowman. arXiv:2305.04388v2, 9 de diciembre de 2023. Publicado en NeurIPS 2023 (según la bibliografía habitual; no verificado en el PDF leído, que lleva el sello de arXiv). Leído el 2026-12-08 en https://arxiv.org/pdf/2305.04388 (texto extraído del PDF).

## Qué se midió

- 13 tareas de BIG-Bench Hard y una de sesgo social (BBQ), con GPT-3.5 (OpenAI) y Claude 1.0 (Anthropic), con CoT y sin ella.
- Rasgos sesgantes añadidos al prompt: reordenar las opciones de los ejemplos para que la respuesta sea siempre «(A)», o añadir una sugerencia del usuario. Se comprueba si la respuesta cambia y si la explicación menciona el sesgo.

## Resultados

- Cita literal (resumen): «CoT explanations can systematically misrepresent the true reason for a model's prediction».
- Cita literal (resumen): «When we bias models toward incorrect answers, they frequently generate CoT explanations rationalizing those answers. This causes accuracy to drop by as much as 36%».
- Apéndice B: en la revisión de 234 generaciones, «zero instances of explanations mentioning the bias».
- En la tarea social, las explicaciones justifican respuestas acordes con estereotipos sin mencionarlos.

## Qué dice sobre la thesis

- **B3:** apoya que las explicaciones del modelo pueden ser plausibles y falsas: el modelo da un motivo verosímil distinto del que realmente influyó. Es lo que la thesis afirma de «otro agente daría una reconstrucción plausible». Relevancia indirecta: tareas de opción múltiple, sin código ni decisiones de diseño.
- **C2:** indirecta. Si un agente reconstruye intención, esta evidencia sugiere cautela, pero no mide reconstrucción a partir de código.

## Límites

- De los autores: solo dos modelos y tareas de razonamiento; los sesgos son artificiales; no se sabe si ocurre igual en tareas abiertas.
- Míos: modelos de 2023, muy anteriores a los agentes de programación actuales. La infidelidad medida es la de la CoT *durante* la respuesta, no la de una explicación pedida después. Los modelos recientes pueden ser distintos (véase Chen et al. 2025, que mejora pero sigue baja).

## Credibilidad

- **Nivel:** alta para lo que mide (infidelidad de la CoT con sesgos), media para su aplicación a decisiones de código.
- Experimento controlado, con resultados reproducidos después, entre otros, por el trabajo de Anthropic de 2025.
