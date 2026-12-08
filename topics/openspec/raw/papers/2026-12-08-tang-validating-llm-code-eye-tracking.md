---
title: "A Study on Developer Behaviors for Validating and Repairing LLM-Generated Code Using Eye Tracking and IDE Actions (Tang, Chen, Ning, Bansal, Huang, McMillan, Li, 2024)"
source: "https://arxiv.org/pdf/2405.16081v1"
type: papers
ingested: 2026-12-08
tags: [eye-tracking, code-validation, code-provenance, github-copilot, user-study]
summary: "Estudio de laboratorio con 28 participantes (estudiantes universitarios) que validan y reparan código Java con errores generado por GitHub Copilot, con seguimiento ocular y del IDE; a la mitad se le dice que el código es de Copilot. Sin aviso, 11 de 14 no notan que es de IA; 11 de 28 lo ven con buen estilo y legibilidad, incluso mejor que el humano; quien sabe el origen repara más errores (tasa de éxito 0,577 frente a 0,446, p = 0,0417). Límite: estudiantes, tareas pequeñas con errores provocados a propósito y versión de Copilot no indicada."
---

# A Study on Developer Behaviors for Validating and Repairing LLM-Generated Code Using Eye Tracking and IDE Actions

> Ningzhi Tang, Meng Chen, Zheng Ning, Aakash Bansal, Yu Huang, Collin McMillan, Toby Jia-Jun Li (University of Notre Dame y Vanderbilt University). 2024. Preprint arXiv del 25 de mayo de 2024; la búsqueda lo sitúa en VL/HCC 2024 (sesión «AI-Assisted Development», 3 de septiembre de 2024), revisado por pares, aunque no he leído la versión publicada. Leído el 2026-12-08 en https://arxiv.org/pdf/2405.16081v1 (v1).

## Qué se midió

- Diseño entre sujetos (sección III): 28 participantes asignados al azar a dos grupos de 14. Al grupo Informed se le dice que el código lo generó Copilot; al Non-Informed no se le dice nada.
- Participantes (sección III-B): comunidad universitaria local; «10 are graduate students and 14 are undergraduate students» (las cifras del texto suman 24, no 28); media de 5,5 años programando; 12 acababan de terminar un curso introductorio de Java; 8 habían usado Copilot. Pago: tarjeta de 30 dólares.
- Tarea (secciones III-A y III-D): tres proyectos Java (algoritmo de programación dinámica, calculadora con interfaz gráfica, sistema de zoológico orientado a objetos) con métodos generados por Copilot a partir de comentarios-prompt. Los autores construyeron los prompts para que Copilot produjera errores representativos (12 errores de la taxonomía de Beizer). 20 minutos por tarea; podían usar Copilot pero no Internet. IntelliJ IDEA 2022.1.4 con el plugin de Copilot; la versión del modelo de Copilot no se indica (los ejemplos de registros llevan marcas de tiempo de septiembre a noviembre de 2022, lo que sugiere esas fechas, pero el artículo no lo dice).
- Datos: seguimiento ocular (Tobii Pro Fusion, 60 Hz), acciones del IDE (CodeGRITS), NASA-TLX tras cada tarea y entrevista semiestructurada de 20 minutos.
- Qué NO mide: no compara con código humano con los mismos errores (no hay condición de código humano); no manipula el estilo ni los comentarios; no mide confianza en el código, sino éxito al reparar, esfuerzo y percepción.

## Resultados

- Origen no reconocido (sección V-A): «Almost 80% (11/14) of them reported they did not realize it. This indicates that if not clearly informed, developers may not consider the provenance of the code, or they may implicitly assume that the code was written by a human.»
- Buen aspecto (sección V-A): «Many participants (11 out of 28) indicated that the code had a good coding style and readability, even better than human-written code.» P10: «it provides a pretty good starting point to validate.» Varios destacan que tiene «more detailed comments compared to human-written code».
- Pero con errores que una persona no cometería (sección V-A): P24: «Sometimes I do not see why anyone would ever think that this was the right way to write this code.» P21, sobre valores fijos en el código: «When I saw the hardcoded ‘1’, ‘2’, and ‘3’ in the path reconstruction, I was really confused and thought there would be some special meanings. But it turns out that AI just hard-coded the example output.»
- Sin acceso al porqué (sección V-B2): «another challenge of validating and repairing LLM-generated code is not knowing the reasoning behind LLM’s decisions and not being able to communicate with the author». P1: «I can ask a human coder about their ideas, but I don’t know how Copilot generates its code.»
- Efecto de saber el origen (sección V-C1): «the Informed group performs better than the Non-Informed group (average success rate 0.577 > 0.446, Student’s t-test, p-value = 0.0417 < 0.05)»; mejor en 8 errores, igual en 3, peor en 1. También más uso de navegación por el código (4,606 frente a 2,784, p = 0,078) y más esfuerzo declarado (6,394 frente a 5,595, p = 0,042) y tiempo de fijación (254,3 frente a 206,7 s, p = 0,050) (secciones V-C2 y V-C3).
- Conclusión (sección VIII): «Although the LLM-generated code exhibits good readability and style, it introduces errors that differ from typical human-made errors.»

## Qué dice sobre la thesis

- **F4, primera parte («esas líneas parecen tan pensadas como las demás»):** apoya, relevancia directa aunque con muestra pequeña. El código erróneo de Copilot se percibe como bien escrito, con buenos nombres y comentarios, a veces mejor que el humano, y sin aviso casi nadie nota que es de IA. El caso de P21 es justo lo que describe F3/F4: la persona supuso que unos valores fijos tenían un significado especial, y no lo tenían.
- **D3 (las señales de cuidado no distinguen acierto de invento):** apoya, indirecta. Estilo, legibilidad y comentarios son buenos en código que contiene los errores; el estudio no midió si esas señales separan código correcto de incorrecto, porque todo el código tenía errores.
- **D3, matiz importante:** una señal no de superficie sí cambia el resultado: saber que el código es de IA. El grupo informado repara más errores (0,577 frente a 0,446). Lo que engaña es en parte suponer que es humano; etiquetar el origen ayuda, a costa de más esfuerzo.
- **D2 / F1 («está ahí por algo»):** apoya, indirecta. Los participantes notan errores «que una persona no cometería» y la falta de alguien a quien preguntar el porqué, que es la diferencia que propone la thesis frente al código humano huérfano. Pero es percepción declarada por unos pocos participantes, no medida.
- **Comparación con código humano (pregunta 3):** no la responde con datos: no hay condición con código humano. Los participantes dicen que aplican las mismas estrategias de validación que con código humano (sección V-B1).

## Límites

- De los autores (sección VII): tareas ligeras que «may not fully capture the complexity and diversity of real-world programming tasks»; «Our participants consist of mostly undergraduate and graduate students, and their experience may not fully represent that of professional developers»; posible deriva del seguimiento ocular.
- Míos: 14 por grupo y varios resultados solo marginalmente significativos (p entre 0,05 y 0,10); los errores se provocaron a propósito eligiendo prompts, así que no es una muestra natural de errores de Copilot; los comentarios eran los propios prompts, lo que facilita contrastar comentario y código (en código de agente real puede no haber ese texto); modelo de Copilot de hacia 2022, sin versión, muy lejos de qwen3.8-27b o de un agente actual; incoherencia en el recuento de participantes (24 frente a 28).

## Credibilidad

- **Nivel:** media. Experimento con asignación aleatoria, medidas objetivas (ojos e IDE) y publicado en un congreso revisado (VL/HCC 2024, según el listado del congreso), pero con muestra pequeña de estudiantes, errores inducidos y resultados en parte marginales. Sin conflicto de interés aparente (financiación NSF, Google, NVIDIA).
