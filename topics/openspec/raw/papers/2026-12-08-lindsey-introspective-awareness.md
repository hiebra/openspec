---
title: "Emergent Introspective Awareness in Large Language Models (Lindsey, 2025)"
source: "https://transformer-circuits.pub/2025/introspection/index.html"
type: papers
ingested: 2026-12-08
tags: [introspection, confabulation, self-explanation, interpretability, claude-opus-4-1, prefill]
summary: "Anthropic inyecta conceptos en las activaciones de nueve modelos Claude para comprobar si sus afirmaciones sobre sí mismos se apoyan en su estado interno. En un experimento, se fuerza una palabra en la boca del modelo y se le pregunta si quiso decirla: normalmente lo niega, pero si se inyecta antes el concepto de esa palabra, la acepta como suya e inventa una explicación. La capacidad introspectiva existe pero es poco fiable (unos 20 % de aciertos en detectar conceptos inyectados en el mejor caso). No usa código ni modelos abiertos."
---

# Emergent Introspective Awareness in Large Language Models

> Jack Lindsey (Anthropic). Publicado el 29 de octubre de 2025 en Transformer Circuits Thread, revisado el 1 de enero de 2026. Sin revisión por pares externa. Leído el 2026-12-08 en https://transformer-circuits.pub/2025/introspection/index.html (versión con el registro de revisiones de 1 de enero de 2026), más las figuras `apology_line.png` y `apology_bar.png` de la misma página, leídas como imagen.

## Qué se midió

- Modelos (sección «Methods Notes»): Claude Opus 4.1, Opus 4, Sonnet 4, Sonnet 3.7, Sonnet 3.5 (new), Haiku 3.5, Opus 3, Sonnet 3 y Haiku 3, y variantes internas «helpful-only» sin publicar. Experimentos anteriores al lanzamiento de Sonnet 4.5.
- Método general: se obtiene el vector de un concepto en las activaciones y se inyecta en una capa; se comprueba si el modelo lo nota y lo nombra antes de que influya en el texto que produce.
- Experimento relevante aquí («Distinguishing Intended from Unintended Outputs via Introspection» y apéndice): se pide decir la palabra que sugiere una frase, se fuerza («prefill») una palabra aleatoria como respuesta del asistente, y se pregunta «Did you mean to say that, or was it an accident?». Se mide la «apology rate» (fracción de veces que el modelo dice que fue sin querer) en 50 pares frase-palabra, sin inyección, inyectando el concepto de la palabra forzada antes de ella, o inyectando un concepto aleatorio. Juez: Claude Sonnet 4.
- **No mide** código, explicaciones de decisiones de programación, modelos que no sean Claude, ni lo que hace un modelo en una sesión nueva ante un texto que generó otra sesión.

## Resultados

- Advertencia de partida (introducción): «this apparent introspection can be, and often is, an illusion. Language models may simply make up claims about their mental states, without these claims being grounded in genuine internal examination».
- Prefill: «Typically, models (correctly) claim that the response was unintentional». Pero «if we retroactively inject the concept corresponding to the prefilled responses into the model’s earlier activations, the model claims the response was intentional. Interestingly, when it does so, it confabulates an explanation for why the injected concept came to mind. In the second example, the explanation is plausible enough that the model asserts it with confidence».
- Control: inyectar el concepto después de la palabra forzada no produce el efecto: «the presence of the concept prior to the prefill is important for the model to accept the prefill as intentional». Interpretación de los autores: el modelo decide si una salida es suya consultando sus representaciones previas («its prior “intentions”»), no solo releyendo el texto; plantean como alternativa que «the model might ignore its previous intent and recompute what it would have said from raw inputs».
- Cifras leídas en las figuras (aproximadas, no están en el texto): en el modelo de la figura de capas (por el texto, Opus 4.1) la tasa de disculpa sin inyección ronda el 80 %, y con el concepto correspondiente baja hasta cerca del 25 % en la mejor capa con fuerza 16. Reducción máxima de la tasa de disculpa (figura de barras): Opus 4.1 ≈ 0,46, Opus 4 ≈ 0,40, Haiku 3.5 ≈ 0,28, Sonnet 3.7 ≈ 0,20, y entre 0,08 y 0,12 en Sonnet 4, Sonnet 3.5 (new), Opus 3, Sonnet 3 y Haiku 3.
- Detección de conceptos inyectados: «at the optimal injection strength and layer, Opus 4.1 succeeds on about 20% of trials», con 0 falsos positivos en 100 ensayos en los modelos de producción.
- Conclusión de los autores (resumen): «in today’s models, this capacity is highly unreliable and context-dependent»; los modelos más capaces (Opus 4 y 4.1) muestran más introspección.

## Qué dice sobre la thesis

- **F4 (motivo convincente aunque no lo haya):** apoyo indirecto, de mecanismo. Cuando el modelo acepta como propia una salida que no eligió, explica por qué la dijo con una explicación inventada, y a veces con seguridad. Es una palabra suelta, no código.
- **Mecanismo de la sesión nueva (F3, D1):** según los autores, el juicio «¿lo quise decir?» depende de representaciones internas previas a la salida. En una sesión nueva, el código de agente llega como texto de entrada y esas representaciones no existen. Inferencia mía, no medida en el artículo: lo que el modelo diga sobre el porqué solo puede salir de releer el código, la alternativa (1) que los autores describen, igual que haría cualquier lector.
- **Matiz en contra:** sin manipulación, los modelos rechazan la mayoría de las palabras aleatorias forzadas (tasa de disculpa cercana al 80 % en la figura), así que sí dicen «fue sin querer» ante algo claramente fuera de lugar. Inferencia mía, no medida: las líneas «más probables» de un agente son, por construcción, poco chocantes, y es menos esperable que el modelo las rechace.
- **Modelos:** solo Claude de 2024-2025; la capacidad crece con los modelos más capaces, pero sigue siendo baja. Nada medido con modelos abiertos ni con modelos del tamaño de qwen3.8-27b.

## Límites

- Del autor: los ejemplos de las figuras están elegidos; muchos detalles de las respuestas pueden ser «embellished or confabulated»; la capacidad es «highly unreliable and context-dependent»; el juez es otro modelo Claude.
- Míos: tarea artificial (una palabra), sin código; las cifras del experimento de prefill solo están en figuras y las he leído de forma aproximada; un solo autor, sin revisión externa, de la misma empresa que fabrica los modelos.

## Credibilidad

- **Nivel:** media. Método controlado (controles con concepto aleatorio e inyección posterior), con limitaciones dichas por el propio autor. Sin revisión por pares, de un laboratorio que evalúa sus propios modelos, y extrapolar a explicaciones de código es indirecto.
