---
title: "Using an LLM to Help With Code Understanding (Nam, Macvean, Hellendoorn, Vasilescu y Myers, 2024)"
source: "https://arxiv.org/pdf/2307.08177v3"
type: papers
ingested: 2026-12-08
tags: [program-comprehension, llm-assistance, controlled-experiment, unfamiliar-code, gpt-3-5-turbo]
summary: "Experimento intra-sujetos con 32 participantes (16 estudiantes, 16 no estudiantes, casi todos investigadores) que modifican código desconocido de 43 y 101 líneas con un asistente de explicación en el IDE (GPT-3.5-turbo) o con buscador web. Con el asistente completan más subtareas (+0,47, p < 0,01), pero ni el tiempo ni la puntuación del test de comprensión cambian de forma significativa. Mide entender qué hace el código y sus API, no recuperar por qué se escribió así."
---

# Using an LLM to Help With Code Understanding

> Daye Nam, Andrew Macvean, Vincent Hellendoorn, Bogdan Vasilescu, Brad Myers (Carnegie Mellon University y Google). 2024. ICSE '24 (IEEE/ACM 46th International Conference on Software Engineering), Lisboa; revisado por pares. Leído el 2026-12-08 en https://arxiv.org/pdf/2307.08177v3 (arXiv v3, 16 de enero de 2024, versión final del congreso).

## Qué se midió

- Diseño: experimento de laboratorio intra-sujetos, contrabalanceado (2 condiciones × 2 órdenes). Cada persona hace una tarea con GILT (plugin de VS Code que pide explicaciones al LLM con el código seleccionado como contexto) y otra con buscador web, 20 minutos por tarea (sección 4).
- Modelo: GPT-3.5-turbo de OpenAI; se descartó GPT-4 porque respondía demasiado lento en el piloto (sección 3.2). El plugin no genera código: solo explica (sección 3.2, «We intentionally did not integrate a code generation feature»). Estudio de 2023 (arXiv v1, julio de 2023).
- Participantes: 32 válidos (de 33); 16 estudiantes, 1 ingeniero de software, 2 científicos de datos y 13 investigadores. Los autores llaman «profesionales» a los 16 no estudiantes (sección 4). Se seleccionó a quien no conocía las bibliotecas.
- Código y tarea: código inicial escrito por los autores a partir de ejemplos de tutoriales, sin comentarios: 101 líneas con Bokeh (visualización) y 43 líneas con Open3D (3D). Cuatro subtareas por tarea, cada una un cambio pequeño (de un parámetro a una línea), con la imagen de salida esperada (sección 4).
- Medidas: tiempo por subtarea, número de subtareas correctas y un test de comprensión de tres preguntas sobre la funcionalidad de las API y los conceptos del dominio (sección 5.1); además, cuestionarios TAM y NASA-TLX (sección 7.1).
- Qué NO mide: la recuperación de la intención o del porqué de un autor. El objetivo de cada subtarea se da por escrito y el test pregunta qué hacen las llamadas a API. Tampoco hay código heredado real ni bases de código grandes.

## Resultados

- Progreso: con GILT, 0,47 subtareas más (p < 0,01), controlando experiencia de dominio, de programación y familiaridad con IA (tabla 1, columna 1).
- Tiempo y comprensión: sin diferencia significativa. Coeficiente de GILT en tiempo −9,10 s (error típico 57,26) y en el test de comprensión 0,29 (0,28) (tabla 1, columnas 2 y 3). Texto: «the results suggest that GILT may help users make more progress in their tasks without changing, for better or worse, their speed and code understanding abilities» (sección 5.3).
- Por grupos: el efecto en progreso solo es significativo en los no estudiantes (+0,57, p < 0,05); en estudiantes, 0,29 sin significación (tabla 1, sección 5.4). Los autores lo atribuyen en parte a que los estudiantes formulan peor las preguntas (sección 6.2).
- Percepción: utilidad percibida y facilidad de uso (TAM) más altas con GILT, p < 0,001; en TLX, menos presión temporal y más sensación de éxito, p < 0,05 (sección 7.1).
- Respuestas erróneas: algunos participantes dicen que las respuestas eran a veces inexactas y les hicieron perder tiempo (sección 7.2).
- «Comprehension outsourcing»: algunos participantes delegaron la comprensión en el modelo y cambiaron el código sin leerlo. Cita de un participante: «I was surprised by how little I had to know about (or even read) the starter code before I can jump in and make changes» (sección 9).

## Qué dice sobre la thesis

- **F2 (la IA ayuda a adivinar qué quería hacer quien escribió el código):** matiza, relevancia directa para la parte (a) e indirecta para la (b). Con código humano desconocido y un asistente de explicación, la gente termina más subtareas, pero su comprensión medida no mejora de forma significativa. El estudio no prueba si el modelo recupera la intención del autor: la intención venía dada en el enunciado. Respalda «la IA ayuda a avanzar con código ajeno», no «la IA ayuda a entenderlo» ni «a adivinar qué quería hacer el autor».
- **Notas del curso («con código escrito por personas, la IA ayuda mucho a entenderlo»):** contradice la palabra «entenderlo» si se lee como comprensión medida; apoya «ayuda» si se lee como éxito en la tarea. La utilidad percibida sube más que la comprensión medida, aunque aquí no se midió calibración.
- **D3 (las señales de cuidado no distinguen acierto de invento):** indirecta. Los participantes valoran mucho la herramienta aunque a veces responde mal; el estudio no mide si detectan las respuestas erróneas.

## Límites

- De los autores (sección 8): tareas con salida visual, que facilitan detectar errores; bibliotecas de tamaño medio; laboratorio con presión de tiempo y posible efecto novedad; 32 participantes, sesgados hacia el ámbito académico; parte del beneficio puede venir de no salir del IDE y no del LLM; el modelo puede quedar obsoleto pronto.
- Míos: código de 43 y 101 líneas escrito por los autores, sin historia ni autor al que contrastar; el test de comprensión son tres preguntas por tarea sobre API, poco sensible. La potencia estadística es baja: «no significativo» no equivale a «sin efecto». GPT-3.5-turbo de 2023 es más débil que los modelos actuales, incluido qwen3.8-27b; el resultado sobre comprensión humana no depende solo del modelo, pero el de progreso sí puede cambiar.

## Credibilidad

- **Nivel:** media-alta. Revisado por pares en ICSE (congreso principal del área), diseño contrabalanceado, controles en la regresión y paquete de replicación público. Muestra pequeña, «profesionales» que son sobre todo investigadores, y un coautor de Google sin conflicto directo con el producto evaluado (GPT-3.5 de OpenAI).
