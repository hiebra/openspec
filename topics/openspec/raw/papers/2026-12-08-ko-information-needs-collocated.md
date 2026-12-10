---
title: "Information Needs in Collocated Software Development Teams (Ko, DeLine y Venolia, 2007)"
source: "https://www.microsoft.com/en-us/research/wp-content/uploads/2007/05/icse07_ko.pdf"
type: papers
ingested: 2026-12-08
tags: [information-needs, design-rationale, developer-intent, field-study, coworkers]
summary: "Observación de 17 desarrolladores de Microsoft en su trabajo real (25 horas, 334 búsquedas de información). «Why was the code implemented this way?» se buscó 18 veces y quedó sin satisfacer en el 44 % (7 aplazadas, 1 abandonada; 5 adquiridas; 5 siguieron fuera de la observación), con un máximo de 21 minutos; es la segunda necesidad más insatisfecha. Equipos con el autor al lado: aun así el porqué se aplaza. No mide si las respuestas obtenidas eran correctas."
---

# Information Needs in Collocated Software Development Teams

> Amy J. Ko (Carnegie Mellon), Robert DeLine y Gina Venolia (Microsoft Research). 2007. ICSE 2007 (29th International Conference on Software Engineering), pp. 344-353, revisado por pares. Leído el 2026-12-08 en https://www.microsoft.com/en-us/research/wp-content/uploads/2007/05/icse07_ko.pdf (copia de IEEE Xplore alojada por Microsoft Research). El PDF codifica las cifras con glifos de uso privado; se restauraron al extraer el texto. La figura 3 es una imagen: sus valores para d3 se leyeron sobre la página renderizada y se transcriben al final del fichero de texto completo.

## Qué se midió

- Estudio de campo de dos meses en Microsoft: 17 desarrolladores de 17 grupos, sesiones de unos 90 minutos con un observador que tomaba notas a mano; 25 horas en total (secciones 3 y 4). 11 de los 17 equipos estaban en fase de corrección de errores (sección 6.3).
- Se codificaron 334 búsquedas de información en 21 tipos, con su resultado (adquirida, aplazada, abandonada, más allá de la observación), su duración y su fuente (sección 6, figura 3). Además, una encuesta a 42 desarrolladores (de 550 contactados) sobre importancia, disponibilidad y exactitud percibida de cada tipo (sección 6.1).
- Equipos **colocados**: el autor del código suele estar en el mismo edificio y se le puede preguntar. No es código heredado sin autor.
- Mide frecuencia, tiempo y si la búsqueda se resolvió. **No mide si la respuesta obtenida era correcta.** Los autores lo dicen: «One issue we did not investigate were the decisions that developers made and the true accuracy of the information on which they were based» (sección 8).
- Código escrito por personas, antes de los asistentes de IA. No hay modelos de lenguaje.

## Resultados

- Necesidad d3, «Why was this code implemented this way?» (figura 3, leída sobre la imagen): 18 búsquedas; 5 adquiridas, 7 aplazadas, 1 abandonada, 5 continuaron fuera de la observación. Tiempos: mínimo 0, mediana 2, máximo 21 minutos. Fuentes: código 4, intuición 4, historial 3, compañero 2, depurador 2, herramientas 2, comentario 1, informe de error 1. Encuesta: 61 % la considera importante, 37 % no disponible o difícil de obtener, 39 % de exactitud dudosa.
- Ranking de necesidades más insatisfechas (sección 6.3), con porcentaje de búsquedas no satisfechas y tiempo máximo: 1 «What code caused this program state?» 61 %, 21 min; **2 «Why was the code implemented this way?» 44 %, 21 min**; 3 «In what situations does this failure occur?» 41 %, 49 min; 6 «What is the program supposed to do?» 15 %, 21 min. Comprobación: (7 + 1) / 18 = 44 %.
- El resumen: «The most often deferred searches included knowledge about design and program behavior, such as why code was written a particular way, what a program was supposed to do, and the cause of a program state» (Abstract). Y: «The most difficult to satisfy were design questions: for example, developers needed to know the intent behind existing code and code yet to be written» (sección 1).
- Cómo se buscaba el porqué (sección 5.6): «when assessing whether a variable's value was "wrong," developers had to consider whether the value was anticipated by the designer and explicitly ignored or whether it was overlooked. They would do this by investigating the code's change history {AT} or by looking for bug reports that contained hints about its current design {ET}. Developers would seek this design rationale from the author of the code through face-to-face conversation or some other means {TV}, but in one case the author was unavailable {T}.»
- Seis participantes distintos tuvieron la necesidad d3 al menos una vez (figura 4: A, E, H, R, T, V).
- Sobre la documentación (sección 5.6): «Developers rarely searched these sources, because such sources were thought to be inaccurate and out of date». Cita de un participante: «what never gets written in the spec is why we decided on that. Keeping track of that is really hard.» Y: «These problems led all but two developers to defer decisions because of missing design knowledge.»
- Compañeros como fuente (sección 7.1): fueron la fuente más frecuente (83 de 334 búsquedas); para d3 se les consultó 2 veces. «Developers consulted coworkers about design because in most cases, design knowledge was only in coworkers' minds.» Y: «Design intent was also difficult to find. Information about rationale and intent existed sometimes in unsearchable places like whiteboards and personal notebooks or in unexpected places like bug reports» (sección 7.2).
- Sin relación entre aplazar una búsqueda y que la fuente fuera una persona (χ²(1)=.6, p > .05; sección 6).

## Qué dice sobre la thesis

- **F1 («otro profesional bien preparado la adivina casi siempre»; «se puede saber por qué está así»):** contradice en la parte (b), con relevancia directa. Con el autor a mano y profesionales de Microsoft, el porqué quedó sin resolver en el 44 % de las búsquedas observadas, y solo 5 de 18 se resolvieron dentro de la sesión. El código fue fuente del porqué en 4 de 19 menciones de fuente, no la principal. No dice nada de (c): no se comprobó si las 5 respuestas adquiridas eran correctas, y el 39 % de los encuestados duda de la exactitud de esa información.
- **F5 («Con esfuerzo, se recuperaba el porqué»):** matiza. A veces sí (5 adquiridas y la búsqueda dura una mediana de 2 minutos), pero aun con el autor cerca la mayoría de las búsquedas observadas no se cerró en la sesión. Que se aplacen no significa que no se recuperen nunca: el estudio no sigue las búsquedas aplazadas.
- **Apéndice del curso («Leyendo el código se puede saber qué hace. No se puede saber por qué se hizo así»):** apoya, con matiz. La intención de diseño «was only in coworkers' minds» y en notas personales; el código y la intuición se usaron, pero el estudio no dice si acertaron.
- **D1 (el código humano queda huérfano solo con el tiempo):** apoya indirectamente: en este estudio el remedio principal para el porqué era la persona, y cuando faltaba la tarea se bloqueaba.

## Límites

- De los autores (sección 7.3): un solo observador por sesión y un solo codificador; «We only had a single coder categorize our logs, which affects our quantitative data; however, we feel the orders of magnitude in our data are accurate». Una sola empresa; sesgo hacia lo que los participantes verbalizaban.
- Míos: la cifra de d3 se apoya en 18 búsquedas de 6 personas; es pequeña. 5 de las 18 quedaron fuera de la observación, así que el 44 % depende de cómo se cuenten. Los recuentos de la figura 3 los leí sobre la imagen; el 44 % del texto los confirma. El estudio es de 2006-2007, sin asistentes de IA. Mide resolución dentro de una sesión de 90 minutos, no a lo largo de días.

## Credibilidad

- **Nivel:** media-alta. ICSE, revisado por pares, observación directa del trabajo real (no autoinforme), autores de referencia y estudio muy citado. Baja por la muestra pequeña para cada necesidad concreta, el codificador único y una sola organización. Dos de los autores trabajaban en Microsoft Research, donde se hizo el estudio; no hay producto en juego.
