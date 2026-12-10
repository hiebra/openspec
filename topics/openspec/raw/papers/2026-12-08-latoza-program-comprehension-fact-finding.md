---
title: "Program Comprehension as Fact Finding (LaToza, Garlan, Herbsleb y Myers, 2007)"
source: "https://people.cs.gmu.edu/~tlatoza/papers/fse2007.pdf"
type: papers
ingested: 2026-12-08
tags: [program-comprehension, design-intent, lab-study, expertise, hidden-constraints]
summary: "Estudio de laboratorio: 13 desarrolladores (3 con más experiencia, 10 con hasta 3 años de industria) trabajan 1,5 horas por tarea sobre jEdit (54.720 líneas, código humano) sin acceso al autor ni a la web, en dos tareas que exigen entender por qué el código está así. Los investigadores conocían la causa. En FOLDS, solo 2 de 13 explicaron por qué era necesaria la llamada; un novato la quitó por no saberlo. En CARETS, 4 novatos quitaron llamadas que creían sobrantes, cuando según los autores quitar cualquiera arriesga romper otras funciones; solo los 3 expertos atacaron la causa. Es cualitativo y pequeño, pero es la medida más cercana de acierto al reconstruir el porqué que encontré."
---

# Program Comprehension as Fact Finding

> Thomas D. LaToza, David Garlan, James D. Herbsleb y Brad A. Myers (Carnegie Mellon). 2007. ESEC/FSE 2007, Cavtat (Dubrovnik), revisado por pares. Leído el 2026-12-08 en https://people.cs.gmu.edu/~tlatoza/papers/fse2007.pdf (copia del primer autor).

## Qué se midió

- Estudio exploratorio de laboratorio (sección 3). 13 participantes de Carnegie Mellon (1 de grado, 4 de máster, 7 de doctorado, 1 empleado) con al menos dos prácticas o empleo como desarrollador. Se etiquetan 3 «expertos» (K con 3 años de industria; L con 10; M con 10,5) y 10 «novatos» (de 0 a 3 años; mediana 2,25). Los autores avisan que los «novatos» tenían experiencia sustancial y no son principiantes (sección 3.2).
- Código: jEdit 4.3pre5, 54.720 líneas de Java, escrito por otras personas. Dos tareas de 1,5 horas cada una con una crítica de diseño y la instrucción «investigate why this is the case and implement a better design» (sección 3.3). Sin navegador ni documentación externa; el experimentador no respondía preguntas sobre el código (sección 3.4). Sin acceso al autor.
- Los investigadores conocían la causa de cada situación. En FOLDS, una llamada `buffer.getFoldLevel(...)` con un comentario del autor; la llamada es necesaria porque los niveles de plegado se calculan de forma perezosa y porque `isFoldStart` no los pide al pintar la última línea. En CARETS, `updateCaretStatus` se llama 6 o 7 veces en un cambio de búfer; varias de esas llamadas sirven a otras funciones: «Removing any calls to updateCaretStatus risks breaking these features» (sección 3.3).
- Se analizaron pensamiento en voz alta, vídeo e instrumentación de Eclipse; 26 registros con 11.821 líneas (sección 3.6). El análisis es cualitativo: «Our analysis remained qualitative as we did not produce definitions sufficiently reliable to count».
- Mide si los cambios atacan la causa del problema (lo juzgan los autores) y describe cómo razonan sobre hechos intencionados o pasados por alto. No es una prueba con respuestas puntuadas. Código humano; no hay IA.

## Resultados

- Cambios (sección 4.1 y tabla 2; los recuentos son míos sobre la tabla):
  - FOLDS: 2 de 13 (los expertos L y M) atacaron la causa; 7 (6 novatos y el experto K) extrajeron un método, lo que trata el síntoma; uno renombró el método; uno disparó el evento a mano; uno abandonó; y uno (e) «could not determine why the getFoldLevel call was necessary and removed it».
  - CARETS: 3 de 13 (los tres expertos) atacaron la causa con un campo que detiene las actualizaciones; 4 novatos «removed calls they believed were redundant»; uno añadió una clase con una «(mistaken) intention»; 3 no cambiaron nada tras trabajar toda la sesión; 2 abandonaron.
  - En conjunto: los expertos atacaron la causa en 5 de 6 tareas; los novatos, en 0 de 20.
- Sobre explicar el porqué (sección 4.5): de la explicación del experto L de por qué la llamada era necesaria, «No other participant produced this explanation.» Y: «both better understood why the call was necessary» (L y M).
- La disyuntiva central, literal (sección 4.5): «Participants with a changeable fact that they could not explain faced a choice – optimistically assume it was overlooked by the original developer or pessimistically assume it was intended to satisfy a hidden constraint.» Y: «Optimistic assumptions caused bugs. Pessimistic assumptions led developers to abandon considered changes, freezing the fact and preventing consideration of changes».
- Error del experto en la dirección contraria (sección 4.5): M supuso que una decisión era intencionada porque los autores eran buenos («That's not like these people.»); después «Subsequent discovery of a second example where the original developer overlooked an obviously better decision revised his beliefs». El experto K abandonó un cambio tras afirmar, «without checking it», una hipótesis falsa sobre la intención de `BufferHandler`.
- Tres novatos estuvieron cerca de la solución de los expertos y la abandonaron por suposiciones pesimistas: uno creyó que rompía una restricción oculta (sección 4.5).
- Experiencia y esquemas (sección 4.3): «Applying the caching schema helped the expert infer the intent of the code. Lacking the expert's schema, novices were not able to uncover this intent and painfully worked through the code statement by statement.»
- Errores encadenados: «When participants believed false facts, explanations produced more false facts» (sección 4.5).

## Qué dice sobre la thesis

- **F1 («otro profesional bien preparado la adivina casi siempre»):** matiza con fuerza, relevancia directa en la parte (c). Para los más experimentados (10 años), en tiempo limitado y sin el autor, la reconstrucción del porqué funcionó a menudo (L y M en FOLDS; los tres expertos en CARETS); eso sostiene F1 si «bien preparado» significa muy experimentado. Para profesionales con hasta 3 años, que no son principiantes, no la reconstruyeron en ninguna de las 20 tareas, y 5 de ellos quitaron código que creían prescindible: en FOLDS, una llamada que los autores describen como necesaria; en CARETS, 4 quitaron llamadas que creían redundantes, cuando quitar cualquiera «risks breaking these features». «Casi siempre» no se sostiene para «otro profesional» en general.
- **F1 («el código es la documentación, porque se puede saber por qué está así»):** matiza. A veces se puede, pero en FOLDS había incluso un comentario del autor junto a la línea y solo 2 de 13 entendieron la causa de fondo; un novato «literally interpreted the provided comment».
- **D2 («suponer que está ahí por algo» acierta menos con código de agente):** aporta la línea de base humana. Con código humano, suponer «está ahí por algo» falló al menos una vez (M: lo que creyó intencionado estaba pasado por alto) y, según los autores, suponer lo contrario («lo pasaron por alto») causó errores: «Optimistic assumptions caused bugs». El estudio no compara con código de agente.
- **F5 («Con esfuerzo, se recuperaba el porqué»):** matiza: con 1,5 horas, la recuperación dependió de la experiencia más que del esfuerzo; varios novatos trabajaron toda la sesión sin lograrlo.

## Límites

- De los autores (sección 5 y 6): laboratorio; participantes nuevos en el código; tareas elegidas por difíciles; en la práctica se pregunta a otros desarrolladores y se usan los tests: «Developers working on code with unit tests might learn why functionality is necessary by commenting it out and finding failing unit tests». «our results do not carry the certainty of controlled experiments». Un experto (L) había participado en un estudio previo con jEdit.
- Míos: 13 personas, 2 tareas, sin estadística; los recuentos de «atacaron la causa» los hago sobre la tabla 2 y el criterio es de los autores. El tiempo (1,5 horas) es corto frente a un mantenimiento real. Las tareas eran de diseño, no de corregir un error crítico. Es código humano de 2007; no dice nada de código de agente ni de modelos.

## Credibilidad

- **Nivel:** media. ESEC/FSE, revisado por pares, autores de referencia, observación detallada con la causa conocida por los investigadores. Baja por el tamaño, el carácter exploratorio y que los criterios de éxito no se definieron antes.
