---
title: "(Im)Paired Programming: Coding Agents Improve Productivity but Harm Understanding (Balepur et al., 2026)"
source: "https://arxiv.org/html/2607.26375"
type: papers
ingested: 2026-12-08
tags: [coding-agents, code-comprehension, user-study, cognitive-debt, code-ownership]
summary: "Estudio entre sujetos con 54 estudiantes de informática que hacen una web con un agente que edita su código (Aider con GPT-4.1) o con un chatbot que solo da fragmentos genéricos. Justo después, los usuarios del agente aciertan menos qué hace una función de su propio código (0,63 frente a 0,86; p = 0,004) y reconocen mucho peor su propio código (0,59 frente a 0,96); no hay diferencia al predecir el efecto de un cambio. Preprint en curso."
---

# (Im)Paired Programming: Coding Agents Improve Productivity but Harm Understanding

> Nishant Balepur, Connor Baumler, Valerie Chen, Eunsol Choi, Rachel Rudinger, Jordan Lee Boyd-Graber. arXiv v1, 29 de julio de 2026. Preprint sin revisión por pares conocida (en arXiv, «In-progress Preprint»). Leído el 2026-12-08 en https://arxiv.org/html/2607.26375.

## Qué se midió

- Diseño entre sujetos (sección 3). 59 estudiantes de informática de dos universidades de EE. UU. (17 de grado, 31 de máster, 11 de doctorado); se descartan 5 por controles de atención y quedan 54. 5,4 ± 0,3 años programando y 16,2 ± 1,4 meses con IA.
- Tarea inicial de 50 minutos: un juego web (variante de tres en raya) en HTML, CSS y JavaScript, con uno de dos sistemas, ambos con GPT-4.1:
  - **Agente**: Aider, que propone ediciones como diffs sobre el código del usuario, que este acepta o rechaza, y resume lo que ejecuta.
  - **Chatbot**: solo da fragmentos genéricos de cinco líneas como mucho, sin ver el código del usuario; el usuario escribe o adapta él mismo.
- Comprensión, justo después de la tarea y sin ver el código salvo los fragmentos mostrados: 12 preguntas generadas por GPT-5.2 a partir de plantillas y del código de cada usuario, de cuatro tipos: nombres que existen en su código, reconocer cuál de dos fragmentos equivalentes escribió, **propósito** de una función («Which of these options best describes the primary purpose of this function?», apéndice, figura 17) y qué cambiaría en la web si cambiara un fragmento.
- Después, tarea de ampliación de 20 minutos sin agente (solo con el chatbot). Corrección con rúbrica por Gemini-3.1 Pro, validada contra dos autores (98 % de acuerdo en reglas).
- «Propósito» aquí es qué hace una función (por ejemplo, «Sync the displayed board with the current board state»), no por qué se decidió así. No mide intención ni distinguir lo deliberado de lo accidental, y no mide a un tercero: mide a quien encargó el código.

## Resultados

- Por tipo de pregunta (tabla 7, apéndice A.9.2), agente frente a chatbot:
  - Propósito de una función: 0,630 ± 0,057 frente a 0,860 ± 0,052; diferencia -0,230; p = 0,004; d de Cohen 0,826.
  - Reconocer el propio código: 0,593 ± 0,048 frente a 0,960 ± 0,022; diferencia -0,367; p < 0,001; d 1,873.
  - Nombres que existen en el código: 0,701 frente a 0,793; p = 0,035; d 0,592.
  - Efecto de un cambio en la web: 0,741 frente a 0,750; p = 0,916; sin diferencia.
- Cita literal, apéndice A.9.2: «Regardless, it is still concerning that agent users cannot recognize the content or the purpose of their code—impeding extension (Figure 7).»
- Cita literal, sección 4.1: «Agent users score much lower on recall and reasoning questions, despite access to mechanisms meant for understanding: diff reviews and summaries of execution traces.»
- Los usuarios del agente hacen mejor la tarea inicial, pero no mucho mejor la ampliación; según los autores, la ventaja inicial se compensa con la peor comprensión (sección 4.3, con un modelo de mediación en el apéndice A.5).
- Las formas de trabajo de poco esfuerzo se asocian a menos comprensión: copiar el enunciado en el prompt y aceptar cambios sin revisarlos (auto-accept) tienen coeficientes negativos en la regresión (apéndice A.4: -0,4685 para prompts copiados; -0,3343 para auto-accept). Quienes escriben prompts con sintaxis concreta comprenden más (tabla 1).
- Los usuarios dicen entender peor su código con el agente, pero lo prefieren por rápido y cómodo (sección 6).

## Qué dice sobre la thesis

- **C, segundo recurso («preguntar a quien lo escribió»):** apoya a la thesis. Con código de agente, la persona a la que se podría preguntar es quien lo encargó, y justo después de terminar ya no reconoce su código ni sabe qué hace una función en una proporción alta (63 % de aciertos en propósito frente a 86 %). El recurso no desaparece, pero es débil desde el primer día, aunque hubo revisión de diffs. Relevancia **directa** (agente real, código propio), aunque con estudiantes y una tarea pequeña.
- **C1 (con código humano, suponer y preguntar fallan tanto que el registro es igual de necesario):** matiza en contra de C1. La comparación es con código que el usuario escribió (con ayuda de fragmentos): ahí el autor reconoce su código en el 96 % y acierta el propósito en el 86 %. El recurso «preguntar» funciona bastante mejor con código humano reciente.
- **B1 (lo aceptado sin revisar es texto plausible):** apoyo indirecto: aceptar cambios sin revisarlos se asocia a menos comprensión. Es revisión de código, no de planes.
- **A2:** no lo mide (no hay un tercero que lea el código). Lo toca solo en que el autor humano de código de agente está, respecto a su código, más cerca de un lector ajeno.
- **Grado frente a clase:** «de grado», pero grande: efectos de d ≈ 0,8 a 1,9 en propósito y reconocimiento, frente a ninguna diferencia al razonar sobre el comportamiento. Con un asistente de chat que el usuario guía, otro experimento (Oertel et al., arXiv 2611.24216, no ingerido) encuentra, con otra medida (buscar mutaciones en el propio código), un hueco mucho menor: 32,5 s por mutación en código escrito a mano, 41,6 s en código hecho con el chat y 87,2 s en código ajeno. Juntos sugieren que el hueco crece con la autonomía de la herramienta, aunque las medidas no son comparables.

## Límites

- De los autores (sección 8): estudiantes y tareas de web; interfaz propia con menos personalización que las herramientas reales; preguntas y corrección generadas por LLM, revisadas a mano pero con posibles errores. En la sección 5: muestra moderada (n = 27 en el grupo del agente), por lo que los análisis de las formas de interacción son exploratorios.
- Míos: el grupo de control no escribe «sin IA», sino con un chatbot restringido; la comprensión se mide al momento, no semanas después, que es cuando se pregunta al autor en la práctica; «propósito» es qué hace el código, no su porqué; GPT-4.1 y Aider sin versión indicada, sin modo de planificación ni plan escrito. No compara con código ajeno.

## Credibilidad

- **Nivel:** media. Diseño controlado y aleatorizado, efectos grandes y coherentes entre tipos de pregunta y ficheros, datos publicados. Pero preprint en curso, estudiantes, una tarea, y medición con preguntas generadas por LLM.
