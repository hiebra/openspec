---
title: "A Fine-grained Data Set and Analysis of Tangling in Bug Fixing Commits (Herbold et al., 2022)"
source: "https://arxiv.org/pdf/2011.06244v4"
type: papers
ingested: 2026-12-08
tags: [tangled-commits, bug-fixing-commits, human-code, line-level-labeling, registered-report, apache-java]
summary: "Informe registrado: 64 participantes etiquetan línea a línea, con cuatro etiquetas por línea, los commits de arreglo de 28 proyectos Apache en Java (289.904 líneas cambiadas). En el código de producción, el 49,2 % de las líneas cambiadas es el arreglo, el 21,7 % documentación, el 7,4 % espacios y solo el 4,3 % refactorizaciones o mejoras no relacionadas; en el 14,3 % de las líneas cuatro desarrolladores no se ponen de acuerdo sobre si la línea es parte del arreglo. Mide código humano que no responde al propósito declarado del commit, no código sin decisión detrás; es anterior a los asistentes de IA."
---

# A Fine-grained Data Set and Analysis of Tangling in Bug Fixing Commits

> Steffen Herbold, Alexander Trautsch, Benjamin Ledel y otros 44 coautores (47 en total) (TU Clausthal, Universidad de Gotinga y otros). Publicado en Empirical Software Engineering en 2022 (doi 10.1007/s10664-021-10083-5, según OpenAlex), con revisión por pares como informe registrado (protocolo preinscrito en 2020). Leído el 2026-12-08 en https://arxiv.org/pdf/2011.06244v4 (v4 del 13 de octubre de 2021, texto completo).

## Qué se midió

- **Pregunta (RQ1)**: qué porcentaje de las líneas cambiadas en un commit de arreglo de fallo contribuye de verdad al arreglo, y qué es el resto (sección 3.2). Categorías por línea: arreglo, prueba, documentación, refactorización, mejora no relacionada, espacios en blanco (sección 3.4).
- **Muestra**: arreglos validados a mano de 39 proyectos Apache en Java (6.279 fallos, 10.389 commits); al final hay datos completos de 23 proyectos e incompletos de 5 (secciones 3.5.1 y 4.1.1). 289.904 líneas cambiadas, 144.863 de ellas en código de producción Java (tabla 4).
- **Etiquetado**: 64 participantes (de estudiantes de posgrado a catedráticos, con experiencia en Java), cuatro por commit; hay consenso si al menos tres coinciden. Fleiss κ = 0,67 (sección 4.1.1). Probabilidad estimada de error aleatorio por línea: 7,5 % (9,0 % en producción) (sección 4.1.3).
- **Población**: código humano anterior a los asistentes de IA, en proyectos maduros con procesos de desarrollo exigentes.
- **No mide**: si el autor decidió cada línea, código copiado sin entender, restos accidentales ni intención. Las refactorizaciones y mejoras no relacionadas son cambios con otro propósito, no cambios sin propósito. Tampoco mide código de agente.

## Resultados

- **Todas las líneas** (tabla 4): arreglo 25,1 %, pruebas 39,6 %, documentación 14,0 %, espacios 4,1 %, refactorización 1,8 %, mejora no relacionada 0,5 %, sin consenso 8,9 % (más 1,5 % y 4,5 % en dos categorías de desacuerdo sin la etiqueta «arreglo»).
- **Código de producción** (tabla 4, sección 4.1.2): arreglo 49,2 %, documentación 21,7 %, espacios 7,4 %, refactorización 3,7 %, mejora no relacionada 0,6 %, sin consenso con al menos un voto de arreglo 14,3 %. Literal: «Refactorings and unrelated improvements only represent 4.3% of the lines.» (sección 4.1.2).
- **Por commit**: mediana del 75,0 % de líneas de arreglo en producción; hay mejoras no relacionadas en el 2,9 % de los commits y refactorizaciones en el 7,8 %; cambios de formato en el 46,9 % (sección 4.1.2). Estimación final: entre el 22 % y el 38 % de las líneas por commit son arreglo si se cuentan todas, y entre el 69 % y el 93 % en producción (recuadro de la sección 4.2.1; el texto previo dice 60 %-93 %, y el resumen, 66 %-87 %: el artículo no aclara la diferencia).
- **Desacuerdo**: el 14,3 % de las líneas de producción no logra consenso, más del doble de lo esperable por errores aleatorios; los desacuerdos son sobre todo entre «arreglo», «refactorización» y «mejora no relacionada» (sección 4.1.3, tabla 5). Literal: «We also found that there are about 14% of lines in production code files where participants actively disagree with each other, which we see as an indication that these lines are especially difficult to label.» (sección 7.1). En la encuesta, el 55 % de los participantes dice que dudó en el 11-20 % de las líneas y otro 20 %, en el 21-30 % (sección 4.1.3).
- **Detección automática**: el 21,6 % de las 23.682 líneas que RefactoringMiner 1.0 marcaba como refactorización tenían consenso de ser arreglo (sección 4.1.2).
- Los autores insisten en que mezclar no es por definición malo: «tangling is not, by definition, bad. For example, adding new tests as part of a bug fix is actually a best practice.» (sección 4.2.2).

## Qué dice sobre la thesis

- **D2 (restos en código humano) — matiza, relevancia directa para la proporción.** En código humano maduro, lo que no responde al propósito del commit y no es prueba, documentación o formato (refactorizaciones y mejoras no relacionadas) es poco: 4,3 % de las líneas de producción, quizá algo más escondido en las líneas sin consenso. Da un orden de magnitud para comparar con el código de agente, aunque no hay estudio que aplique esta misma medida a agentes.
- **F1 («una persona no inventa. Siempre hay una intención detrás») — no la prueba ni la refuta.** Lo que el estudio encuentra fuera del arreglo tiene otro propósito reconocible (prueba, documentación, limpieza), lo que encaja con «hay una intención». Pero no busca restos sin intención, así que no dice cuántos hay.
- **F1 («otro profesional bien preparado la adivina casi siempre») — matiza, relevancia indirecta.** Con el código, el issue y el commit delante, cuatro desarrolladores con experiencia no se ponen de acuerdo sobre el papel del 14,3 % de las líneas de producción de un arreglo humano, y cada uno dice dudar en el 11-30 % de las líneas. Es una pregunta más fácil que adivinar el porqué (solo «¿es parte del arreglo?»), y aun así falla en una de cada siete líneas. «Casi siempre» es compatible con esto solo si se lee como «en la gran mayoría de líneas».
- **Lectura de otros estudios — aviso de método.** La detección automática de refactorizaciones confunde a menudo arreglo con refactorización; las cifras de «cambios de más» basadas en herramientas (también en agentes) tienen ese ruido.

## Límites

- De los autores: solo Java, proyectos Apache maduros y de código abierto, muestreo intencional y no aleatorio (sección 6.4); el número de líneas sin consenso pudo inflarse por usar categorías finas, y los participantes pudieron aceptar pre-etiquetas sin comprobarlas (sección 6.1).
- Míos: es código humano anterior a la IA, en proyectos con revisión estricta, no código huérfano típico; mide cambios en commits de arreglo, no el contenido del código ya existente (no dice cuánto código vivo es accidental o copiado); «mejora no relacionada» y «refactorización» son decisiones del autor, no restos accidentales, así que no responde a la pregunta «¿cuánto código humano no lo decidió nadie?».

## Credibilidad

- **Nivel:** alta para lo que mide. Informe registrado con hipótesis preinscritas, revisión por pares en EMSE, cuatro etiquetas por línea, acuerdo sustancial (κ = 0,67), datos y scripts publicados. Los etiquetadores son coautores, lo que los propios autores señalan como riesgo en las encuestas (sección 6.1).
