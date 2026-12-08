---
title: "LLM-based Test-driven Interactive Code Generation: User Study and Empirical Evaluation (Fakhoury et al., 2024)"
source: "https://arxiv.org/pdf/2404.10100"
type: papers
ingested: 2026-12-08
tags: [intent-formalization, test-driven, code-evaluation, user-study, gpt-3-5-turbo, specification-review]
summary: "Experimento intrasujeto con 15 programadores que deben decidir cuál de cinco funciones generadas por GPT-3.5-turbo es la correcta. Si antes validan dos pruebas generadas que fijan el comportamiento esperado (un qué concreto), aciertan el 84 % de las veces frente al 40 % sin ellas (p = 0,001), con menos carga cognitiva. Pero una prueba con una salida plausible y equivocada no siempre se detecta: cuando tienen que escribir ellos la salida, la mitad pone la incorrecta en un caso límite."
---

# LLM-based Test-driven Interactive Code Generation: User Study and Empirical Evaluation

> Sarah Fakhoury, Aaditya Naik, Georgios Sakkas, Saikat Chakraborty, Shuvendu K. Lahiri (Microsoft Research, University of Pennsylvania, UC San Diego). IEEE Transactions on Software Engineering, vol. 50, n.º 9, pp. 2254–2268, 2024 (revisado por pares; DOI 10.1109/TSE.2024.3428972). Leído el 2026-12-08 en https://arxiv.org/pdf/2404.10100 (arXiv v2, 2 de octubre de 2024; texto extraído del PDF).

## Qué se midió

- **RQ1, estudio con personas (§V–VI).** 15 participantes (más 3 de piloto; 8 profesionales o investigadores de Microsoft y el resto doctorandos). Diseño intrasujeto con cuadrado latino: tres tareas de MBPP (expresión regular, búsqueda binaria recursiva, programación dinámica), cada una con un asistente distinto. En cada tarea hay cinco funciones candidatas: cuatro incorrectas muestreadas de GPT-3.5-turbo (temperatura 1,0) y la de referencia. La persona debe decir si alguna es correcta y cuál.
  - Asistente 1 (control): muestra las cinco.
  - Asistente 2 (TiCoder-PASSFAIL): antes muestra dos pruebas generadas y la persona dice si deben pasar o fallar; se podan las funciones que contradicen sus respuestas.
  - Asistente 3 (TiCoder-OUTPUT): la persona escribe la salida esperada de la prueba; misma poda.
  - Medidas: acierto, tiempo y carga cognitiva (NASA TLX), con modelos de efectos mixtos y corrección FDR.
- **RQ2, simulación (§VII).** Con la solución de referencia como "usuario ideal", pass@1 en MBPP y HumanEval con code-davinci-002, text-davinci-003, gpt-3.5-turbo, gpt-4-turbo, gpt-4-32k, CodeGen-6B y CodeGen2.5-7B.

## Resultados

- Acierto (Tabla III, §VI-A): "The mean correctness was 0.40 for participants using Assistant 1, 0.84 Assistant 2, and 0.64 Assistant 3." Solo el asistente 2 es significativo: "the effect is significant for Assistant 2 only with (p=0.001)".
- Sin el qué validado, los que fallan eligen funciones distintas entre sí, y dos que escribieron sus propias pruebas "were not able to find a test to characterize the bug" (§VI-A).
- Carga cognitiva total (0–100): 45,46 control frente a 28,00 y 29,52 (Tabla III); menos exigencia mental, esfuerzo y estrés. El tiempo no cambia de forma significativa (327,7 s, 284,15 s y 253,88 s).
- El qué validado también puede estar mal: en la tarea FIRST MISSING, con la salida oculta (asistente 3), el 50 % escribe la salida incorrecta; los autores advierten que con una salida plausible y equivocada mostrada (asistente 2) "it may not always be the case that participants are able to catch this bug." Conclusión de la sección: "participants were also more prone to making mistakes while providing test outputs that dealt with edge cases." En la tarea 1, las dos pruebas mostradas tenían la salida equivocada y en el asistente 2 todos lo detectaron (§VI-A).
- RQ2: mejora absoluta media de 45,97 puntos de pass@1 en cinco interacciones simuladas (resumen).

## Qué dice sobre la thesis

- **B-what, criterio "lo que el código hace fuera de un qué revisado se puede reconocer": apoya, relevancia indirecta.** Con un comportamiento esperado fijado y validado por la persona antes de mirar el código, distinguir el código que cumple del que no pasa de 0,40 a 0,84. Es la mecánica de B-what a pequeña escala: el qué revisado da con qué comparar; sin él, incluso quien escribe pruebas propias no encuentra el fallo.
- **B-what, criterio "un qué plausible se acepta igual que el código": matiza.** La validación del qué no es infalible: en casos límite la persona se equivoca al fijar el comportamiento esperado, y entonces el qué revisado bendice el código equivocado. Revisar el qué ayuda en la medida en que el qué sea concreto (pruebas con valores, como los escenarios de una spec) y la persona sepa juzgar el caso.
- **B-why:** no lo toca; las tareas no tienen porqué que revisar.

## Límites

- De los autores: 15 participantes y tres tareas de MBPP (funciones de pocas líneas); el prompt está fijado y no se puede editar el código; la poda deja 3–4 candidatas al asistente 2 y 3, de modo que parte del efecto puede venir de mirar menos opciones (ellos mismos lo sugieren para la carga cognitiva, §VI-C); la RQ2 usa un usuario ideal simulado.
- Míos: el "qué" son dos pruebas generadas, no una spec con escenarios ni un design; el momento es el de generar el código, no meses después; la tarea es elegir entre candidatas, no reconocer comportamiento añadido en un cambio ya hecho; modelos de 2023-24 (GPT-3.5-turbo en el estudio con personas).

## Credibilidad

- **Nivel:** media-alta para lo que mide (TSE, revisado por pares, diseño intrasujeto con cuadrado latino y modelos mixtos, aprobado por comité ético). Baja para generalizar a specs de cambios reales: muestra y tareas pequeñas, y efecto mezclado con la poda de candidatas.
