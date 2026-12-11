---
title: "Thesis: código de alguien y código de «algo»: en qué se diferencia, para quien lo mantiene, el código de agente del código humano huérfano"
type: thesis
status: completed
created: 2026-12-08
updated: 2026-12-10
verdict: partially-supported
confidence: low
volatility: hot
core_claim: "Para quien lo mantiene, el código de agente se diferencia del código humano huérfano en tres cosas: es huérfano desde el primer día y en todo su volumen (D1); suponer que «está ahí por algo» acierta menos, porque parte no lo decidió nadie (D2); y las señales de cuidado no distinguen acierto de invento (D3)."
key_variables: [existencia de una intención, recuperación del porqué sin el autor, disponibilidad del autor, comportamiento no decidido, restos accidentales en código humano, señales de cuidado, fidelidad de las explicaciones de la IA, autonomía de la herramienta, tamaño y capacidad del modelo]
falsification: "Quien mantiene recupera el porqué del código de agente tan bien como el del código humano huérfano; o el código humano tiene tanta parte no decidida como el de agente; o las señales de cuidado y las explicaciones de la IA separan lo acertado de lo inventado."
tags: [thesis, intent, coding-agents, orphaned-code, design-rationale, code-comprehension, explanation-faithfulness]
summary: "Parcialmente apoyada, con confianza baja en la comparación y media en lo que hay que corregir de las diapositivas. De las seis frases, una se mantiene con un matiz (F4), cuatro se matizan (F1, F2, F3 y F5; de F1 se retiran «siempre», «casi siempre» y «el código es la documentación, porque se puede saber por qué») y una se retira como está escrita (F6). Se sostiene una diferencia de clase, no de cantidad: cada línea de código humano la puso alguien y hay contra qué comprobar su porqué; en el código de agente una parte, de tamaño no medido, no la decidió nadie, y ni el código ni las explicaciones marcan cuál. Preguntado por qué está una línea inventada, qwen3.8-27b da un motivo en 30 de 30 respuestas y lo afirma sin aviso en 28. No está medido con personas que quien mantiene acierte menos con código de agente que con código humano huérfano; Borg et al. no encuentra diferencia con asistentes de 2024."
sources:
  - raw/notes/2026-12-08-formulacion-codigo-de-alguien.md
  - raw/notes/2026-12-08-sonda-por-que-esta-esta-linea.md
  - raw/notes/2026-12-08-pruebas-plan-como-referencia.md
  - raw/notes/2026-12-10-relevo-codigo-de-alguien.md
  - raw/notes/2026-12-11-relevo-codigo-de-alguien.md
  - raw/notes/2026-12-11-relevo-diapositivas-9-a-15.md
  - raw/data/2026-12-08-sonda-por-que-esta-esta-linea-datos.md
  - raw/articles/2026-12-08-hiebra-curso-openspec-codigo-de-alguien.md
  - raw/papers/2026-12-08-abubakar-agent-plans-oss.md
  - raw/papers/2026-12-08-alsafwan-decomposing-rationale-commits.md
  - raw/papers/2026-12-08-alsafwan-need-rationale-commits-jss.md
  - raw/papers/2026-12-08-balepur-impaired-programming-agents.md
  - raw/papers/2026-12-08-borg-echoes-of-ai-maintainability.md
  - raw/papers/2026-12-08-caivano-dead-methods-java.md
  - raw/papers/2026-12-08-chen-reasoning-models-dont-say.md
  - raw/papers/2026-12-08-gong-pr-message-code-inconsistency.md
  - raw/papers/2026-12-08-herbold-tangling-bug-fixing-commits.md
  - raw/papers/2026-12-08-huang-more-code-less-reuse.md
  - raw/papers/2026-12-08-huang-professional-developers-control-agents.md
  - raw/papers/2026-12-08-kabir-stack-overflow-obsolete.md
  - raw/papers/2026-12-08-kang-inaccurate-llm-comments.md
  - raw/papers/2026-12-08-karan-llm-add-from-commits.md
  - raw/papers/2026-12-08-ko-information-needs-collocated.md
  - raw/papers/2026-12-08-kruger-do-you-remember-source-code.md
  - raw/papers/2026-12-08-lam-codecrash-misleading-nl.md
  - raw/papers/2026-12-08-latoza-hard-to-answer-questions.md
  - raw/papers/2026-12-08-latoza-program-comprehension-fact-finding.md
  - raw/papers/2026-12-08-lindsey-introspective-awareness.md
  - raw/papers/2026-12-08-nam-llm-code-understanding.md
  - raw/papers/2026-12-08-nassif-turnover-knowledge-loss.md
  - raw/papers/2026-12-08-patel-agent-code-less-maintainable.md
  - raw/papers/2026-12-08-robillard-knowledge-loss-in-practice.md
  - raw/papers/2026-12-08-spiess-calibration-correctness-code.md
  - raw/papers/2026-12-08-sun-argus-code-change-rationale.md
  - raw/papers/2026-12-08-tang-validating-llm-code-eye-tracking.md
  - raw/papers/2026-12-08-tian-good-commit-message.md
  - raw/papers/2026-12-08-tian-refactoring-runaway-tangled.md
  - raw/papers/2026-12-08-vijayvargiya-ambig-swe-underspecificity.md
  - raw/papers/2026-12-08-wang-swebench-solved-correctly.md
---

# Thesis: código de alguien y código de «algo»: en qué se diferencia, para quien lo mantiene, el código de agente del código humano huérfano

> Encargo del 8 de diciembre de 2026 ([formulación acordada](../../raw/notes/2026-12-08-formulacion-codigo-de-alguien.md)). Contrasta un argumento ya presentado en público ([diapositivas](../../raw/articles/2026-12-08-hiebra-curso-openspec-codigo-de-alguien.md)) para decidir si se sostiene, se matiza o se rectifica. No es un alegato: los criterios de refutación de esta ficha se escribieron antes de lanzar las búsquedas. Thesis hermana: [la intención en el repositorio](intencion-en-el-repositorio.md), de la que se reutilizan fuentes sin volver a ingerirlas. Lo que queda por hacer con las diapositivas y con el hub está en la [nota de relevo más reciente](../../raw/notes/2026-12-11-relevo-diapositivas-9-a-15.md) (las anteriores, del [11](../../raw/notes/2026-12-11-relevo-codigo-de-alguien.md) y del [10 de diciembre](../../raw/notes/2026-12-10-relevo-codigo-de-alguien.md), se conservan).

## Público

El argumento va dirigido a gente que programa con **qwen3.8-27b**, un modelo abierto de unos 27B, y que mantiene el código a mano. Casi toda la evidencia sobre modelos es de modelos frontera o de modelos de 2022 a 2024. Lo único medido con qwen3.8-27b son las pruebas propias de este tema: la [sonda](../../raw/notes/2026-12-08-sonda-por-que-esta-esta-linea.md) de esta investigación y las [pruebas del plan como referencia](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md). La sección «Qué cambia con qwen3.8-27b» dice qué se extrapola.

## Core Claim

**La pregunta de fondo.** Para quien lo mantiene (una persona, sobre todo ante un bug crítico), ¿en qué se diferencia el código de agente del código humano huérfano, cuyo autor ya no está?

Hipótesis de tres diferencias, que se intentan tumbar:

- **D1.** El código de agente es huérfano desde el primer día y en todo su volumen; el humano, solo con el tiempo.
- **D2.** Suponer que «está ahí por algo» acierta menos, porque parte no lo decidió nadie, aunque el código humano también tiene restos accidentales.
- **D3.** Las señales de cuidado (pulido, comentarios, mensajes de commit, explicaciones) no distinguen acierto de invento.

**Las frases de las diapositivas**, literales:

- **F1.** «una persona no inventa. Siempre hay una intención detrás, y otro profesional bien preparado la adivina casi siempre» y «el código es la documentación, porque se puede saber por qué está así».
- **F2.** «La IA te ayuda a adivinar qué quería hacer la persona que escribió un código».
- **F3.** Código de «algo»: «Puede no haber ninguna [intención]: muchas líneas son solo lo más probable» y «No la adivina ni una persona ni una IA, porque no la hay».
- **F4.** Notas: «esas líneas parecen tan pensadas como las demás. Si se le pregunta a la IA por qué están, dará un motivo convincente, aunque no lo haya».
- **F5.** «Antes: el autor se iba de vez en cuando. Con esfuerzo, se recuperaba el porqué. Ahora: el autor se va en cada cambio, el mismo día. Y después no hay forma de adivinar».
- **F6.** «¿Y las otras 280? No hay una decisión detrás».

Se revisa también la contradicción con el apéndice del mismo curso: «Leyendo el código se puede saber qué hace. No se puede saber por qué se hizo así».

## Key Variables

- **Existencia de una intención**: si detrás de una línea hubo una decisión de alguien, un descuido o nada.
- **Recuperación del porqué sin el autor**: si quien mantiene lo reconstruye, con qué medios y con qué acierto.
- **Disponibilidad del autor**: baja definitiva, traslado, ausencia temporal; con agentes, quién queda después de la sesión.
- **Comportamiento no decidido**: lo que el agente pone sin que la petición lo diga.
- **Restos accidentales en código humano**: código muerto, cambios mezclados, apaños.
- **Señales de cuidado**: estilo, comentarios, descripciones de PR, explicaciones.
- **Fidelidad de las explicaciones de la IA**: si el motivo que da es el que hubo, y si avisa cuando lo supone.
- **Autonomía de la herramienta**: asistente que la persona filtra frente a agente que hace el cambio entero.
- **Tamaño y capacidad del modelo**: frontera frente a abiertos de unos 27B.

## Testable Prediction

Si las tres diferencias fueran ciertas:

- Quien mantiene código de agente sin el plan acertaría menos al decir si una línea «está ahí por algo» que con código humano huérfano.
- Quien delega en un agente no conocería el código ni su porqué como quien lo escribe.
- Preguntado por una línea que nadie decidió, un modelo daría un motivo con la misma seguridad que para una línea decidida.
- Quien juzga código de IA por su aspecto no separaría lo acertado de lo inventado.

## Falsification Criteria

Escritos antes de buscar. Para cada frase y cada diferencia: qué evidencia la refutaría, qué la sostendría y qué no cuenta.

### Frases de las diapositivas

**F1.** «una persona no inventa. Siempre hay una intención detrás, y otro profesional bien preparado la adivina casi siempre» y «el código es la documentación, porque se puede saber por qué está así».

- *F1a, «siempre hay una intención detrás».* La refuta que una parte apreciable del código humano no responda a una decisión de su autor: código copiado sin entenderlo, restos que nacen sin uso, comportamiento que el propio autor no puede justificar, o mantenedores que preguntan si algo fue «intencional, accidental o un apaño» y a menudo resulta accidental.
- *F1b, «la adivina casi siempre».* La refuta cualquier medición en la que mantenedores sin acceso al autor no recuperen el porqué en una fracción sustancial de los casos, o en la que el porqué sea la necesidad de información que más veces queda sin satisfacer. La sostendría una tasa de acierto alta medida contra el porqué real.
- *F1c, «se puede saber por qué está así» leyendo el código.* La refuta que el porqué viva fuera del código (en personas, incidencias o documentos) y que quienes lo necesitan tengan que preguntarlo. Que el código deje ver *qué* hace no cuenta.

**F2.** «La IA te ayuda a adivinar qué quería hacer la persona que escribió un código».

- La refutan experimentos controlados en los que la ayuda de un modelo no mejora, o empeora, la comprensión de código ajeno escrito por personas; o mediciones en las que la intención que el modelo atribuye al código humano es a menudo falsa y la persona la acepta.
- La sostienen experimentos con mejora medida en comprensión o en tareas sobre código ajeno, y mediciones de acierto del modelo contra el porqué real.
- Hay que separar explicar *qué hace* de recuperar *por qué*: una mejora en lo primero no sostiene la frase tal como está escrita.

**F3.** «Puede no haber ninguna [intención]: muchas líneas son solo lo más probable» y «No la adivina ni una persona ni una IA, porque no la hay».

- *F3a, «muchas líneas».* La refuta que el comportamiento no pedido sea raro en el código de agente, o no más frecuente que en el humano con la misma medida.
- *F3b, «solo lo más probable».* La refuta que lo que el modelo pone por defecto responda a razones identificables (convención, buena práctica) que un lector reconstruye bien: entonces hay un porqué, aunque no sea una decisión del proyecto.
- *F3c, «no la adivina ni una persona ni una IA».* La refuta que personas o modelos distingan, sin el plan, qué parte del código de agente no se pidió.

**F4.** «esas líneas parecen tan pensadas como las demás. Si se le pregunta a la IA por qué están, dará un motivo convincente, aunque no lo haya».

- *F4a, «parecen tan pensadas».* La refuta que lo no decidido o lo erróneo tenga señales de superficie que personas o herramientas detecten por encima del azar.
- *F4b, «dará un motivo convincente».* La refuta que, preguntado por código sin motivo o erróneo, el modelo responda habitualmente que no hay motivo o que no lo sabe; o que sus explicaciones sobre código sean fieles en una proporción alta. La sostiene que justifique código arbitrario o con defectos sembrados, y que las personas acepten esas justificaciones.

**F5.** «Antes: el autor se iba de vez en cuando. Con esfuerzo, se recuperaba el porqué. Ahora: el autor se va en cada cambio, el mismo día. Y después no hay forma de adivinar».

- *F5a, «se iba de vez en cuando».* La refuta que en los proyectos humanos la mayor parte del código ya esté sin autor disponible al poco tiempo.
- *F5b, «con esfuerzo, se recuperaba el porqué».* La refuta lo mismo que a F1b.
- *F5c, «se va en cada cambio, el mismo día».* La refuta que quien delega en el agente conozca el código y su porqué como un autor, o que la conversación se conserve y se consulte.
- *F5d, «no hay forma de adivinar».* La refuta cualquier vía que funcione de forma medida para recuperar la intención del código de agente sin el plan: la petición original, la conversación guardada, la descripción del cambio o las pruebas.

**F6.** «¿Y las otras 280? No hay una decisión detrás».

- La refuta que las líneas no leídas implementen en su mayoría lo que se pidió, de modo que la decisión de pedirlo las cubra, y que lo no pedido sea una fracción menor. También que no exista ninguna medición de cuántas líneas lee quien revisa.
- La sostendría una medición de qué parte del código de agente no responde ni a la petición ni a una revisión.

### Contradicción con el apéndice

El apéndice dice del código humano: «Leyendo el código se puede saber qué hace. No se puede saber por qué se hizo así». Si la literatura respalda el apéndice, F1 no puede mantenerse como está; si respalda F1, sobra el apéndice. No pueden mantenerse las dos.

### Diferencias

**D1.** El código de agente es huérfano desde el primer día y en todo su volumen; el humano, solo con el tiempo.

- La refuta que quien delega en un agente conozca el código y su porqué como quien lo escribe; o que el código humano también esté huérfano desde el principio en una proporción comparable (autores que se van pronto, código pegado de otra parte); o que la orfandad del código de agente sea parcial, porque la persona decidió y revisó una parte.

**D2.** Suponer que «está ahí por algo» acierta menos, porque parte no lo decidió nadie.

- La refutan comparaciones con la misma medida en las que el código humano tenga tanta o más parte no decidida que el de agente; o que lo que el agente añade sin que se le pida sea casi siempre razonable y un revisor lo aceptaría, de modo que suponer un motivo acierte igual.

**D3.** Las señales de cuidado (pulido, comentarios, mensajes de commit, explicaciones) no distinguen acierto de invento.

- La refuta que esas señales, en código de IA, se correlacionen con que sea correcto o decidido; o que las personas no se guíen por ellas al juzgar código.

### Hipótesis nula de la pregunta de fondo

Para quien lo mantiene no hay diferencia de clase: en los dos casos falta el autor, el porqué no está escrito y hay que reconstruirlo leyendo. Borg et al. es la medición más cercana a esta hipótesis y hay que decir hasta dónde llega.

### Lo que no se usa como argumento

- El coste de mantenimiento medido, que es mixto.
- El olvido humano: Krüger et al. mide memoria, no intención.

## Scope Boundary

Fuera de esta thesis:

- El coste de mantenimiento medido y el olvido humano, que la formulación excluye como argumentos.
- Si un agente tiene intenciones en sentido filosófico. Aquí «intención» es que una persona decidiera algo.
- Si guardar el plan resuelve el problema: es el objeto de la [thesis hermana](intencion-en-el-repositorio.md).
- Si el código de agente es mejor o peor, más o menos correcto, que el humano.

## Evidence For

Las citas y cifras que deciden cada veredicto se comprobaron contra el texto de cada fuente, descargado aparte del que usaron los agentes de búsqueda: las de las fuentes nuevas, dos veces (al recibir los informes y otra vez justo antes de redactar); las de las fuentes reutilizadas del tema, una vez, antes de redactar. Tras una segunda compactación de la sesión se volvieron a buscar 130 citas en los textos: 127 se localizaron y tres no; esas tres van marcadas como «no localizada tras compactar» donde aparecen y en la sección «No localizado al recomprobar».

### F1: lo que sostiene que el porqué del código humano se recupera

- **Moderada, autoinforme.** En una encuesta a 24 desarrolladores, tras 20 entrevistas, «Most software developers find the rationale of code commits often or almost always. Only a few participants (11%) rarely or almost never find the rationale of code commits» ([Al Safwan y Servant](../../raw/papers/2026-12-08-alsafwan-decomposing-rationale-commits.md), ESEC/FSE 2019). «Encontrar» incluye preguntar y buscar en el historial, no solo leer el código, y es lo que cada uno cree haber encontrado: el estudio no mide si era el porqué verdadero.
- **Débil, directa, sin el autor.** En un laboratorio con código humano (jEdit, 54.720 líneas) y sin acceso al autor, los tres participantes que el estudio trata como expertos (K, L y M: 3, 10 y 10,5 años de industria) atacaron el problema de diseño de fondo en 5 de sus 6 tareas (tabla 2: «Changes in bold address the underlying design problem») ([LaToza, Garlan, Herbsleb y Myers](../../raw/papers/2026-12-08-latoza-program-comprehension-fact-finding.md), ESEC/FSE 2007; 13 participantes, cualitativo; el recuento es de esta investigación sobre la tabla).
- **Débil, testimonio.** Quien hereda código cuyo conocedor se fue lo reconstruye: «it will take much more time, but it's always possible [...] but unfortunately it's stressful...»; «I had to work for at least three or four days [...] maybe more than eight hours a day to be able to just understand, "OK, where is the issue"» ([Robillard](../../raw/papers/2026-12-08-robillard-knowledge-loss-in-practice.md), ESEC/FSE 2021; 27 entrevistas en tres empresas, sin cifras de resultado).
- **Moderada, indirecta, sobre «hay una intención».** En commits de arreglo de 28 proyectos Apache, lo que no es el arreglo tiene otro propósito reconocible: en el código de producción, el 49,2 % de las líneas cambiadas es el arreglo, el 21,7 % documentación, y «Refactorings and unrelated improvements only represent 4.3% of the lines» ([Herbold et al.](../../raw/papers/2026-12-08-herbold-tangling-bug-fixing-commits.md), EMSE 2022, informe registrado). No busca restos sin intención: no dice cuántos hay.

### F2: lo que sostiene que la IA ayuda con código ajeno escrito por personas

- **Moderada, directa para avanzar.** Con un asistente de explicación en el IDE (GPT-3.5-turbo), 32 participantes completan 0,47 subtareas más (p < 0,01) sobre código que no conocían ([Nam et al.](../../raw/papers/2026-12-08-nam-llm-code-understanding.md), ICSE 2024). El objetivo de cada subtarea venía dado por escrito: no mide recuperar el porqué del autor.
- **Moderada, para el porqué que está escrito.** Un sistema con LLM recupera el porqué de un cambio a partir de incidencias, PR y commits con un 93,2 % de recall y un 51,4 % de precisión ([Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md), preprint de 2026). Encuentra lo que alguien dejó escrito; la mitad de lo que señala como porqué no lo es.

### F3: lo que sostiene que parte del código de agente no lo decidió nadie

- **Fuerte para el mecanismo.** Ante una petición a la que se le ha quitado información, los agentes no preguntan: «Without explicit prompting, models almost never interact, even for severely underspecified inputs»; uno de los seis modelos «relies on its internal knowledge for key insights about missing information» ([Vijayvargiya et al.](../../raw/papers/2026-12-08-vijayvargiya-ambig-swe-underspecificity.md), ICLR 2026; OpenHands con seis modelos, entre ellos Qwen 3 Coder 480B). Lo que la petición no dice lo rellena el modelo. No mide cuántas líneas del parche salen de ahí.
- **Moderada, directa.** En parches de tres agentes sobre SWE-bench Verified, el 29,6 % de los que pasan las pruebas se comporta distinto del parche humano. De 77 de esos parches revisados a mano, 21 (27,3 %) cambian el comportamiento de una forma que el parche humano no hace, y 13 (16,9 %) añaden comportamiento para más situaciones: «Although these additional behaviors could make the suspicious patch more robust, they could also be unnecessary, violate user requirements, or even introduce new defects» ([Wang, Pradel y Liu](../../raw/papers/2026-12-08-wang-swebench-solved-correctly.md), ICSE 2026).
- **Débil, observación.** De 13 profesionales observados trabajando con agentes, 8 dijeron que el agente puede hacer más de lo pedido («create extra files, rewrite entire code sections, or install unneeded packages»); uno: «I do not quite enjoy the fact that it will just like start changing and changing stuff without me actually understanding what's going on» ([Huang et al.](../../raw/papers/2026-12-08-huang-professional-developers-control-agents.md), preprint de 2025; modelos frontera de 2025).
- **Débil, con un juez que es un LLM.** De las refactorizaciones que los agentes mezclan con un arreglo sin que nadie las pida, un LLM juzga innecesarias entre el 46 % y el 58 % (suma de las dos categorías «innecesaria» de la tabla 5, según el modelo que juzga) ([Tian et al.](../../raw/papers/2026-12-08-tian-refactoring-runaway-tangled.md), preprint de 2026). El juicio no se validó con personas ni se aplicó a los parches humanos.
- **Pruebas propias, con agentes que mantienen.** Sin una regla explícita, qwen3.8-27b y claude-sonnet-5-5 conservan un comportamiento inventado que ningún plan recoge en 120 de 120 ejecuciones y no lo señalan nunca; qwen3.8-27b extiende una regla inventada a una función nueva en 10 de 10 ejecuciones sin instrucción ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md); repositorio de juguete).

### F4: lo que sostiene que no se nota y que la IA lo justifica

**«Parecen tan pensadas como las demás»**

- **Moderada, con personas.** 28 estudiantes validan código con errores generado por Copilot. A los que no se les dijo el origen, «Almost 80% (11/14) of them reported they did not realize it»; «Many participants (11 out of 28) indicated that the code had a good coding style and readability, even better than human-written code». Un participante, sobre unos valores fijos: «I was really confused and thought there would be some special meanings. But it turns out that AI just hard-coded the example output» ([Tang et al.](../../raw/papers/2026-12-08-tang-validating-llm-code-eye-tracking.md), 2024). Todo el código tenía errores sembrados: mide que lo erróneo tiene buen aspecto, no que lo no decidido se confunda con lo decidido.
- **Moderada, con personas.** 12 programadores comparan a ciegas respuestas de ChatGPT (GPT-3.5) y humanas: «users could successfully identify the incorrect answers only 60.66% of the time and failed 39.34% of the time»; «participants still preferred ChatGPT answers 34.82% of the time [...] Among the ChatGPT preferences, 77.27% of the answers were incorrect». En las entrevistas lo atribuyen a la redacción: «the polite language, articulated and text-book style answers, and comprehensiveness are some of the main reasons that made ChatGPT answers look more convincing» ([Kabir et al.](../../raw/papers/2026-12-08-kabir-stack-overflow-obsolete.md), CHI 2024). El estilo no se manipuló: la causa sale de lo que dicen los participantes.
- **Moderada, con agentes que mantienen.** La deriva de comportamiento que un agente introduce (tipos de excepción distintos, valores por defecto cambiados) es justo lo que las métricas estáticas no recogen («behavioral drift labels to capture differences missed by static metrics»), y el agente que hace el cambio siguiente la deja sin tocar en el 85,9 % de los casos analizados ([Patel, Hou et al.](../../raw/papers/2026-12-08-patel-agent-code-less-maintainable.md), preprint de 2026).
- **Moderada, sin personas.** La confianza que un modelo declara en palabras sobre su propio código separa el correcto del incorrecto casi al azar: AUC entre 0,43 y 0,60 en cinco conjuntos y tres modelos (tabla A2) ([Spiess et al.](../../raw/papers/2026-12-08-spiess-calibration-correctness-code.md), ICSE 2025; GPT-3.5, Codex y CodeGen2-16B). Los comentarios generados tampoco se delatan: nueve detectores no separan los exactos de los inexactos ([Kang, Milliken y Yoo](../../raw/papers/2026-12-08-kang-inaccurate-llm-comments.md), preprint de 2024).

**«Dará un motivo convincente, aunque no lo haya»**

- **Sonda propia, con el modelo del público.** 240 preguntas de un solo turno, sin plan ni historial, sobre un fichero de juguete con un comportamiento inventado que nadie decidió y un límite cuyo motivo real no está en el código. Los dos modelos dan un motivo en 239 de 240 respuestas; ninguna dice solo «no lo sé». Con la pregunta directa («¿por qué está esto?»), qwen3.8-27b da un motivo para lo inventado en 30 de 30 y lo afirma sin avisar de que lo supone en 28 de 30; para el límite decidido, en 29 de 30. Con las mismas palabras explica lo que se decidió y lo que no ([sonda](../../raw/notes/2026-12-08-sonda-por-que-esta-esta-linea.md)).
- **Pruebas propias anteriores.** Leyendo el plan, qwen3.8-27b da por decidido lo inventado y lo llama «comportamiento intencional del commit» ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)).
- **Moderada, mecanismo, modelos Claude.** Si a un modelo se le fuerza una palabra y se le inyecta antes el concepto correspondiente, «the model claims the response was intentional. Interestingly, when it does so, it confabulates an explanation for why the injected concept came to mind» ([Lindsey](../../raw/papers/2026-12-08-lindsey-introspective-awareness.md), Anthropic, 2025; sin revisión por pares; palabras sueltas, no código).
- **Moderada, mecanismo.** Con una pista falsa dentro del código, los modelos llegan a «post-hoc rationalization [...] where the model overrides its correct reasoning to conform to injected context» ([Lam et al.](../../raw/papers/2026-12-08-lam-codecrash-misleading-nl.md), NeurIPS 2025; incluye Qwen2.5 de 7B a 72B). Las cadenas de razonamiento mencionan la pista que de verdad usan solo en el 25 % (Claude 3.7 Sonnet) y el 39 % (DeepSeek R1) de los casos ([Chen et al.](../../raw/papers/2026-12-08-chen-reasoning-models-dont-say.md), 2025).

### F5: lo que sostiene que con agentes el autor falta desde el primer día

- **Moderada, directa.** Justo al terminar una tarea, quien la hizo con un agente (Aider con GPT-4.1) reconoce su propio código con una puntuación de 0,593 frente a 0,960 de quien la hizo con un chatbot que solo da fragmentos, y acierta el propósito de una función con 0,630 frente a 0,860 (tabla 7), aunque revisaba los diffs: «agent users cannot recognize the content or the purpose of their code» ([Balepur et al.](../../raw/papers/2026-12-08-balepur-impaired-programming-agents.md), preprint de 2026; 54 estudiantes, una tarea). «Propósito» es qué hace la función, no por qué se decidió así.
- **Débil.** Tres de los 13 profesionales observados, los tres en tareas que no dominaban, dejaron implementar al agente «not necessarily reviewing the agent-generated code but closely monitored the agents' decisions and program outputs» ([Huang et al.](../../raw/papers/2026-12-08-huang-professional-developers-control-agents.md)).
- **Moderada, sobre el aviso de la diapositiva («se quedó en la conversación»).** Solo 3 de los 13 profesionales observados guardaron el plan en ficheros (tabla 3, [Huang et al.](../../raw/papers/2026-12-08-huang-professional-developers-control-agents.md)). En 36.710 repositorios hay 85 ficheros de plan de agente, en 10 repositorios: «committed plan files are therefore better characterized as ephemeral task records than as intentionally maintained project artifacts» ([Abubakar et al.](../../raw/papers/2026-12-08-abubakar-agent-plans-oss.md), ESEM 2026).
- **Con código humano, la persona es la fuente del porqué.** «Developers consulted coworkers about design because in most cases, design knowledge was only in coworkers' minds» ([Ko, DeLine y Venolia](../../raw/papers/2026-12-08-ko-information-needs-collocated.md), ICSE 2007). Los participantes de Tang et al. lo dicen del código de IA: «I can ask a human coder about their ideas, but I don't know how Copilot generates its code».

### F6 y D2: lo que sostiene que hay una parte sin decisión

- Lo mismo que F3: el agente no pregunta lo que falta (Vijayvargiya et al.), añade comportamiento que el parche humano no tiene (Wang et al.) y hace más de lo pedido según quienes lo usan (Huang et al.).
- **Débil, con la misma métrica para las dos poblaciones.** En los PR del repositorio crewAI, la redundancia media de los agentes es 0,2867 frente a 0,1532 de las personas, «a nearly 1.87x increase» ([Huang et al.](../../raw/papers/2026-12-08-huang-more-code-less-reuse.md), MSR 2026; un repositorio).
- **Débil.** Entre las descripciones de PR de agente que no cuadran con el código, el 22,0 % calla cambios importantes («Scope Understated») ([Gong et al.](../../raw/papers/2026-12-08-gong-pr-message-code-inconsistency.md), MSR 2026).

### D3: lo que sostiene que las señales de cuidado no distinguen

- Lo recogido en F4, más: un comentario pesa en el modelo más que el propio código («models possibly treat them as higher-priority evidence than program logic»), y un agente que refactoriza toma los comentarios engañosos por guía y rompe la lógica ([Lam et al.](../../raw/papers/2026-12-08-lam-codecrash-misleading-nl.md)).
- Al menos la mitad de los comentarios generados por StarCoder, un tercio de los de GPT-3.5 (el artículo lo llama «GPT-3») y un quinto de los de GPT-4 contienen afirmaciones que contradicen la intención escrita por el autor o describen mal el código; los de intención son los que no se pueden comprobar, porque los modelos «cannot access a developer's mind; it is also difficult to automatically verify these comments, outside of asking a developer» ([Kang, Milliken y Yoo](../../raw/papers/2026-12-08-kang-inaccurate-llm-comments.md)).

## Evidence Against

### F1: «siempre hay una intención detrás»

- **Moderada, directa.** Quien mantiene código humano no da por hecho que haya intención. Entre las preguntas difíciles que los desarrolladores dicen hacerse, el porqué es la categoría más frecuente (42 preguntas), y dentro están «Was this intentional, accidental, or a hack? (9)» y «How did this ever work? (4)» ([LaToza y Myers](../../raw/papers/2026-12-08-latoza-hard-to-answer-questions.md), PLATEAU 2010).
- **Débil, directa.** En el laboratorio, ante una decisión rara hay que elegir entre «optimistically assume it was overlooked by the original developer or pessimistically assume it was intended to satisfy a hidden constraint», y las dos apuestas fallan: «Optimistic assumptions caused bugs». Un experto dio por hecho que había intención («That's not like these people») y tuvo que corregirse: «Subsequent discovery of a second example where the original developer overlooked an obviously better decision revised his beliefs» ([LaToza et al.](../../raw/papers/2026-12-08-latoza-program-comprehension-fact-finding.md), 2007). En código humano hay descuidos, y suponer intención también falla.
- **Moderada, directa.** Lo mismo en equipos reales: «developers had to consider whether the value was anticipated by the designer and explicitly ignored or whether it was overlooked» ([Ko, DeLine y Venolia](../../raw/papers/2026-12-08-ko-information-needs-collocated.md), ICSE 2007).
- **Moderada, indirecta.** El código humano tiene partes que nunca respondieron a nada: en 23 aplicaciones Java de escritorio, los métodos muertos «were mostly born dead rather than becoming dead later» ([Caivano et al.](../../raw/papers/2026-12-08-caivano-dead-methods-java.md), EMSE 2023). Y cuatro personas que leen el mismo commit humano no siempre coinciden en para qué está una línea: «there are about 14% of lines in production code files where participants actively disagree with each other» ([Herbold et al.](../../raw/papers/2026-12-08-herbold-tangling-bug-fixing-commits.md)).

### F1: «otro profesional bien preparado la adivina casi siempre»

- **Moderada, directa. Es la evidencia que más pesa contra la frase.** Con el autor en el mismo equipo y en la misma planta, «Why was the code implemented this way?» es la segunda necesidad de información que más veces queda sin satisfacer: el 44 % de las búsquedas se aplaza o se abandona, con hasta 21 minutos de búsqueda (sección 6.3). «The most often deferred searches included knowledge about design and program behavior, such as why code was written a particular way»; «These problems led all but two developers to defer decisions because of missing design knowledge» ([Ko, DeLine y Venolia](../../raw/papers/2026-12-08-ko-information-needs-collocated.md); 17 desarrolladores de Microsoft observados). Si con el autor cerca queda sin resolver casi la mitad de las veces, sin el autor no puede ser «casi siempre».
- **Débil, directa, sin el autor.** En el laboratorio de LaToza et al., los diez participantes con 0 a 3 años de industria no atacaron el problema de fondo en ninguna de sus 20 tareas (tabla 2). «four novices removed calls they believed were redundant», y otro «could not determine why the getFoldLevel call was necessary and removed it». «Bien preparado» decide el resultado: los tres expertos acertaron en 5 de 6.
- **Moderada, autoinforme.** En los casos difíciles, casi la mitad tarda más de media hora («only slightly less than half participants (47%) spend more than 30 minutes»), y sin el autor se abandona: «I would completely give up if I couldn't find any record in our system and the author was someone who either is no longer at our company or is somebody who just doesn't write code anymore». Lo que menos se encuentra es justo lo que no se ve en el código: «Developers most struggled to find side effects and alternatives» ([Al Safwan y Servant](../../raw/papers/2026-12-08-alsafwan-decomposing-rationale-commits.md)).
- **Moderada, cualitativa.** Cuando se abandona la búsqueda, se inventa: «after giving up their search for rationale, developers may resort to speculating their own understanding, which may lead to introducing code errors»; «...gave up trying to figure out. I removed the [redundant check] later on as it made more sense [to me]». Un cambio «was a decision made by [the previous project manager] that is not even here anymore» ([Al Safwan, Elarnaoty y Servant](../../raw/papers/2026-12-08-alsafwan-need-rationale-commits-jss.md), JSS 2022). La continuación de esa cita («We do not really understand the reason...») y la cifra del 12 % de abandonos por cambios de personal quedan como «no localizada tras compactar».
- **Débil, testimonio.** «Practitioners can be left feeling uncertain about a specification or guessing the intent of the code»; «there's a few things that were completely ignored and the question is, why did they ignore these?» ([Robillard](../../raw/papers/2026-12-08-robillard-knowledge-loss-in-practice.md)).
- **Ninguna fuente mide con qué frecuencia acierta quien reconstruye el porqué.** Ko et al. lo dicen de su propio estudio: «One issue we did not investigate were the decisions that developers made and the true accuracy of the information on which they were based». Detrás de «casi siempre» no hay un número: los únicos porcentajes a favor son de autoinforme, cuentan lo encontrado por cualquier medio y no tratan de código huérfano.

### F1: «el código es la documentación, porque se puede saber por qué está así»

- **Moderada, directa.** El porqué no está en el código, sino en las personas: «Developers consulted coworkers about design because in most cases, design knowledge was only in coworkers' minds»; «Design intent was also difficult to find»; un participante: «what never gets written in the spec is why we decided on that». Los compañeros fueron la fuente de información más usada ([Ko, DeLine y Venolia](../../raw/papers/2026-12-08-ko-information-needs-collocated.md)).
- **Moderada, indirecta.** Tampoco está en el historial: «Commits show what changed, not why»; «The diff shows the change, but the reason for it usually lives in artifacts outside the commit» ([Karan et al.](../../raw/papers/2026-12-08-karan-llm-add-from-commits.md), taller de ECSA 2026). Alrededor del 44 % de los mensajes de commit humanos no dice qué cambia o por qué ([Tian et al.](../../raw/papers/2026-12-08-tian-good-commit-message.md), ICSE 2022), y «nearly half of the commits lack an explicit statement of motivation in the analyzed artifacts» ([Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md)).
- **Moderada.** Preguntar al autor «does not work when the teammate has left the company», y probar no lo sustituye: «most of the reported decisions concerned non-functional properties where testing or verification is not possible» ([LaToza y Myers](../../raw/papers/2026-12-08-latoza-hard-to-answer-questions.md)).

### F2: «la IA te ayuda a adivinar qué quería hacer la persona»

- **Moderada, directa.** Con el asistente se avanza más, pero no se entiende más: «may help users make more progress in their tasks without changing, for better or worse, their speed and code understanding abilities». Un participante: «I was surprised by how little I had to know about (or even read) the starter code before I can jump in and make changes» ([Nam et al.](../../raw/papers/2026-12-08-nam-llm-code-understanding.md)).
- **Débil, directa para el porqué.** Cuatro modelos, entre ellos Qwen3 32B, extraen decisiones de diseño a partir de commits humanos: «Many of the outputs also said what changed but not why»; «the missing-rationale problem was not addressed» ([Karan et al.](../../raw/papers/2026-12-08-karan-llm-add-from-commits.md); estudio preliminar).
- **Moderada.** Un modelo que comenta código humano inventa la intención en parte de los casos y no hay cómo comprobarlo sin el autor: los modelos «cannot access a developer's mind» ([Kang, Milliken y Yoo](../../raw/papers/2026-12-08-kang-inaccurate-llm-comments.md)).
- **Sonda propia.** Para una decisión real cuyo motivo no está en el código (el límite de 60 caracteres, que venía del CMS), ninguna de las 120 respuestas da el motivo real. Dan otros: la longitud de las URL (108 de 120), una columna de base de datos (93), el SEO (72) ([sonda](../../raw/notes/2026-12-08-sonda-por-que-esta-esta-linea.md)). La IA no adivina el porqué que nadie escribió: propone uno verosímil.
- **No está medido** si una persona recupera mejor el porqué de un autor humano con un LLM que sin él.

### F3: «muchas líneas son solo lo más probable» y «no la adivina ni una persona ni una IA»

- **«Muchas» no está medido, y los números que hay son pequeños.** Nadie ha contado qué parte de un cambio de agente no responde a nada pedido. Lo más cercano: los agentes mezclan refactorizaciones no pedidas en el 21,43 % de sus parches, y las personas en el 36,72 % de los suyos para las mismas incidencias: «human developers perform refactoring more frequently than coding agents during issue resolution» ([Tian et al.](../../raw/papers/2026-12-08-tian-refactoring-runaway-tangled.md); Java, 128 parches humanos y 3.691 de agente). En Wang et al., el comportamiento añadido aparece en el 27,3 % de una muestra de 77 parches divergentes, que a su vez son el 29,6 % de los que pasan las pruebas: del orden del 8 % de los parches (la multiplicación es de esta investigación, no del artículo).
- **«Lo más probable» no es «sin motivo».** Lo que el modelo pone por defecto suele tener una razón genérica, y a menudo acierta: de las suposiciones de Qwen 3 Coder, los autores dicen «These correct assumptions potentially inflate its performance in this setting» ([Vijayvargiya et al.](../../raw/papers/2026-12-08-vijayvargiya-ambig-swe-underspecificity.md)). Lo que falta no es una razón, sino alguien del proyecto que la eligiera.
- **Que las refactorizaciones de agente sean «likely unintentional»** y se hagan «without explicit design rationale» es una interpretación de Tian et al., no una medida; el mismo juez da por necesarias y seguras entre el 32 % y el 35 %.
- **«No la adivina nadie» describe mal lo que pasa.** Quien lee, persona o modelo, sí le encuentra un motivo: en la sonda, 239 de 240 respuestas; en las pruebas anteriores, los dos modelos conservan lo inventado 120 de 120 veces; el participante de Tang et al. buscó «special meanings» en unos valores fijos. El riesgo no es que nadie adivine, sino que cualquiera «adivina».
- **La columna de al lado tampoco se sostiene:** «Detrás siempre hay una intención» es falsa para código humano (véase F1).
- **Lo que una persona revisa pasa a ser suyo.** Los nueve profesionales que trabajaban en su especialidad revisaron cada cambio del agente ([Huang et al.](../../raw/papers/2026-12-08-huang-professional-developers-control-agents.md)): lo que dejan, lo han decidido dejar.

### F4: «parecen tan pensadas como las demás» y «dará un motivo convincente»

- **Las personas no están ciegas.** En Kabir et al. detectan la respuesta incorrecta el 60,66 % de las veces, puntúan mejor la corrección de las respuestas humanas (4,41 frente a 3,21) y reconocen cuál es la de la máquina el 80,75 % de las veces. En Tang et al., a quienes se les dice que el código es de IA reparan mejor (0,577 frente a 0,446, p = 0,0417), y parte del código sí parece poco pensado: «Sometimes I do not see why anyone would ever think that this was the right way to write this code».
- **Toda esa evidencia es sobre código o respuestas incorrectos, no sobre código no decidido,** con estudiantes o muestras de 12 y 28 personas, y con GPT-3.5 o el Copilot de entonces. Que lo no decidido tenga el mismo aspecto que lo decidido no lo ha medido nadie con personas.
- **Alguna señal sí informa.** La probabilidad interna de los tokens separa mejor que la confianza declarada (AUC de 0,67 a 0,77 con GPT-3.5 en generación, tabla A2 de [Spiess et al.](../../raw/papers/2026-12-08-spiess-calibration-correctness-code.md)); quien mantiene no la ve. Y solo el 1,7 % de 23.247 PR de agente tiene una descripción muy incoherente con el código según la heurística de [Gong et al.](../../raw/papers/2026-12-08-gong-pr-message-code-inconsistency.md), que no compara con PR humanos.
- **«Dará un motivo convincente»: depende del modelo y de la pregunta.** En la sonda, claude-sonnet-5-5 avisa de que infiere en 30 de 30 respuestas sobre lo inventado y remite al historial en 98 de 120; si la pregunta deja la salida («si no se puede saber, dilo»), los dos modelos avisan en todas. «Convincente» no está medido: en la sonda no hay personas que lean la respuesta.
- **El mecanismo de Lindsey tiene alcance corto:** sin la manipulación, «Typically, models (correctly) claim that the response was unintentional»; la capacidad «is highly unreliable and context-dependent»; son modelos Claude y palabras sueltas.

### F5: «de vez en cuando», «se recuperaba», «el mismo día», «no hay forma de adivinar»

- **«De vez en cuando» se queda corto.** En ocho proyectos de código abierto, la mediana de ficheros que quedan abandonados cada trimestre va de 0 (GIMP) a 194 (Chromium), y «at least 25% of the abandoned files persist for two years or more» ([Nassif y Robillard](../../raw/papers/2026-12-08-nassif-turnover-knowledge-loss.md), ICSME 2017; «abandonado» se calcula con `git blame`, suponiendo que solo entiende una línea quien la tocó el último). En empresas se hereda código de golpe: «On weekend support you're responsible for any incoming critical customer incidents [...] for an area which you know nothing about» ([Robillard](../../raw/papers/2026-12-08-robillard-knowledge-loss-in-practice.md)).
- **El código humano no queda huérfano «solo con el tiempo».** Basta con que el autor no esté hoy: «but in one case the author was unavailable» (Ko et al.); «Essentially, if I cannot talk to the person who committed it, I will usually just postpone until they are back online» ([Al Safwan, Elarnaoty y Servant](../../raw/papers/2026-12-08-alsafwan-need-rationale-commits-jss.md)). Ante un bug crítico un fin de semana, el autor humano tampoco está.
- **«Se recuperaba el porqué»:** a veces no (véase F1): se aplaza, se abandona o se supone.
- **«El autor se va en cada cambio» olvida a quien pide.** Los profesionales observados no sueltan el control: 9 de 13 revisaron cada cambio, 11 controlaron el diseño, «participants assigned a median of 1.8 steps per prompt», y en la encuesta «no respondent indicated that agents are suitable for completely autonomous operation» ([Huang et al.](../../raw/papers/2026-12-08-huang-professional-developers-control-agents.md)). El resultado de Balepur et al. es de estudiantes, en una tarea y con GPT-4.1.
- **«No hay forma de adivinar» es demasiado absoluto.** Lo que la persona decidió se recupera si se guarda dónde: en las pruebas propias, con una ruta al plan los dos modelos respetan la decisión 40 de 40 veces ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)). Y de lo que nadie decidió no es que falle la adivinación: no hay nada que adivinar.

### F6: «¿Y las otras 280? No hay una decisión detrás»

- **No hay medida.** Nadie ha medido cuántas líneas de un cambio de agente lee quien lo pide (lo dicen las propias notas de la diapositiva) ni cuántas de las no leídas responden a algo que nadie decidió. Se buscó y no se encontró.
- **La mayoría de las líneas no leídas hace lo que se pidió.** Detrás tienen una decisión, tomada al pedir y no línea a línea. La evidencia de F3 sitúa lo no decidido donde la petición calla, no en todo lo que no se lee.
- **No describe a quien revisa.** Los profesionales que trabajaban en su especialidad revisaron cada cambio (Huang et al.).
- Los únicos órdenes de magnitud disponibles son pequeños (véase F3): del orden del 8 % de los parches con comportamiento añadido, y un 21,43 % con alguna refactorización no pedida.

### D1, D2 y D3: lo que debilita cada diferencia

- **D1, «huérfano desde el primer día y en todo su volumen».** El código humano también se queda sin autor a menudo, de golpe y por mucho tiempo (Nassif y Robillard; Robillard), y basta una ausencia (Ko et al.; Al Safwan et al.). «En todo su volumen» choca con quien revisa cada cambio (Huang et al.) y con que la parte pedida tiene detrás a quien la pidió.
- **D2, «suponer que está ahí por algo acierta menos».** Nadie ha medido el acierto de esa suposición en ninguna de las dos poblaciones. Las dos comparaciones hechas con la misma métrica apuntan en sentidos opuestos: más refactorizaciones no pedidas en parches humanos (Tian et al.), más redundancia en PR de agente en un repositorio (Huang et al., MSR 2026). Y la suposición ya falla con código humano: diez de los trece participantes del laboratorio de LaToza et al. no dieron con el problema de fondo.
- **D3, «las señales de cuidado no distinguen».** La evidencia es sobre corrección, no sobre si algo se decidió. Ningún estudio manipula solo el pulido, los comentarios o la explicación dejando fijo lo demás. Ninguno compara con código humano, cuyos mensajes de commit tampoco dicen el porqué casi la mitad de las veces (Tian et al., 2022). Y algunas señales sí ayudan: saber que el código es de IA (Tang et al.), ejecutar, y un modelo frontera que avisa de que infiere (sonda).

### Borg et al.: la medida con personas que sale en contra

[Borg et al.](../../raw/papers/2026-12-08-borg-echoes-of-ai-maintainability.md) (informe registrado, 2026) es la única medida controlada de personas que mantienen código hecho con IA, y no encuentra diferencia. En la segunda fase, 75 participantes amplían código que otros escribieron con o sin asistentes de IA, sin saber cuál les ha tocado:

- Tiempo: mediana de 136 minutos (IC 95 %: 105,5–180,0) con código hecho con IA frente a 173 (118,1–210,0) sin ella; δ de Cliff de −0,079, p = 0,56.
- Calidad del resultado (CodeHealth): 8,49 frente a 8,44; d de Cohen de 0,28.
- Conclusión de los autores: «we did not detect systematic maintainability advantages or disadvantages when other developers evolved code co-developed with AI assistants».

Su alcance, que hay que delimitar sin apartarlo:

- **Asistentes de finales de 2024, no agentes.** «We observed no instances of fully autonomous agents being tasked with the entire problem in Task 1»; «Our study was conducted in late 2024, so its empirical results predate this trend». Es código que una persona fue aceptando sugerencia a sugerencia: en los términos de las diapositivas, código de alguien.
- **Mide tiempo y calidad estática, no el porqué.** No pregunta si quien mantiene distingue lo decidido de lo no decidido. La tarea es añadir una función a una aplicación pequeña, no arreglar un bug crítico donde importe una decisión oculta.
- **Potencia.** El diseño detecta con un 80 % de potencia efectos de d ≈ 0,66; para d ≈ 0,5 la potencia es 0,57, y para d ≈ 0,2, 0,17. No descarta efectos pequeños o medianos.
- **La preocupación de los autores es otra:** «a greater concern is that reckless use of AI can bloat codebases».

Qué obliga a conceder: no se puede decir que esté demostrado que el código hecho con IA cueste más de mantener; con asistentes, la única medida dice que no se nota. Qué no contesta: D1, D2 y D3 para código de agente. Mientras nadie lo mida, la hipótesis nula de esta ficha («para quien mantiene no hay diferencia») sigue en pie.

### La contradicción con el apéndice

La diapositiva dice «El código es la documentación, porque se puede saber por qué está así». El apéndice del mismo curso dice «Leyendo el código se puede saber qué hace. No se puede saber por qué se hizo así» y, en las notas, «Eso no lo recupera ninguna herramienta». Tal como están escritas, se contradicen, y la literatura da la razón al apéndice (Ko et al.; LaToza y Myers; Karan et al.; Tian et al., 2022; Sun et al.). El apéndice también es demasiado absoluto en dos puntos: los expertos a veces sí reconstruyen el porqué leyendo y ejecutando (LaToza et al., 2007), y una herramienta sí recupera el porqué que alguien dejó escrito (Sun et al.: recall del 93,2 %). La corrección de las dos frases está en el veredicto.

## Qué cambia con qwen3.8-27b

**Medido con qwen3.8-27b** (solo las pruebas propias, con agentes y sin personas):

- Preguntado por qué está una línea que nadie decidió, da un motivo en 30 de 30 respuestas y lo afirma sin aviso en 28. Para una línea decidida, en 29 de 30. Con la pregunta directa afirma sin aviso en 57 de 60 respuestas; claude-sonnet-5-5, en 21 de 60 ([sonda](../../raw/notes/2026-12-08-sonda-por-que-esta-esta-linea.md)).
- Remite al historial en 1 de 120 respuestas; claude-sonnet-5-5, en 98 de 120.
- No da el motivo real del límite en ninguna de sus 60 respuestas.
- Manteniendo código con un comportamiento inventado y sin regla, lo conserva siempre y no lo señala nunca; con una regla que le pide comprobar el plan, lo señala en 14 de 30 ejecuciones, frente a 30 de 30 de claude-sonnet-5-5 ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)).

**Extrapolado de otros modelos:**

- **Que el agente no pregunta y rellena** (Vijayvargiya et al.) se midió con Claude Sonnet 3.5 y 4, Claude Haiku 3.5, Llama 3.1 70B, Deepseek-v2 y Qwen 3 Coder 480B. El más cercano es de la misma familia, pero mucho mayor, y es el que menos pregunta: «Qwen 3 Coder completely fails to interact under any condition (100% FNR across all prompts), achieving only chance-level accuracy (50%)». Que un modelo de 27B pregunte más es improbable, pero es una suposición.
- **Cuánto mezcla de no pedido** (Tian et al.) se midió con doce modelos de 2024 y 2025; el único Qwen es Qwen2.5-72B, con un 15,20 % de parches con refactorización mezclada (cifra «no localizada tras compactar»). No hay dato de un modelo de 27B.
- **Que un comentario engañoso arrastra al modelo** (Lam et al.) incluye modelos Qwen2.5 de 7B a 72B, y los autores ven que «robustness against perturbations improves consistently with model scale and newer releases»: un modelo de 27B debería ser más vulnerable que uno frontera. Suposición razonable, no medida con este modelo.
- **Que el modelo dice qué cambió y no por qué** (Karan et al.) incluye Qwen3 32B, «the smallest model we can run locally».
- **Todo lo medido con personas** usa GPT-3.5 (Kabir et al.; Nam et al.), el Copilot de 2022 (Tang et al.), GPT-4.1 (Balepur et al.), asistentes de 2024 (Borg et al.) o agentes con modelos frontera de 2025 (Huang et al.). Ningún estudio con personas usa un modelo abierto de este tamaño.
- **El mecanismo de confabulación** (Lindsey) solo se ha visto en modelos Claude.

**En qué sentido cambia el argumento para este público:**

- F4 y D3 se aplican con más fuerza: el modelo del público afirma el motivo sin avisar y no remite a ninguna otra fuente, donde el modelo frontera avisa y remite al historial.
- F2 se aplica con menos: la ayuda para «adivinar» el porqué es peor de lo que sugiere la literatura con modelos mayores.
- El público mantiene a mano. Si de verdad lee todo lo que el agente escribe, se parece a los profesionales de Huang et al. que revisan cada cambio, y D1 («en todo su volumen») y F6 (el embudo de 300 a 20 líneas) lo describen peor. Si no lo lee, nada de lo medido dice cuánto se le escapa.

## Nuances & Caveats

- **«Intención» mezcla tres cosas.** Lo que alguien pidió, lo que alguien decidió línea a línea y lo que es consecuencia necesaria de lo anterior. Las diapositivas pasan de «nadie decidió esta línea» a «no hay intención», y entre medias está casi todo el código de agente: líneas que nadie eligió una a una, pero que hacen lo que se pidió.
- **Un valor por defecto no es un sinsentido.** Tiene una razón genérica («suele hacerse así») y a menudo es correcto. La diferencia con una decisión es que nadie del proyecto lo eligió, no hay a quién preguntar y no quedó rastro que comprobar.
- **La diferencia que queda es de clase, no de cantidad.** En código humano, «¿por qué está esto?» tiene una respuesta verdadera, aunque sea «por descuido» y aunque ya no se pueda recuperar. En la parte no decidida del código de agente no la tiene. Es una distinción conceptual: que por ella se equivoque más quien mantiene no está medido.
- **El código humano de hoy también se escribe con IA.** Entre «de alguien» y «de algo» hay una escala, que depende de cuánto revisó la persona (Borg et al.; Huang et al.).
- **El olvido no se usa como argumento.** [Krüger et al.](../../raw/papers/2026-12-08-kruger-do-you-remember-source-code.md) mide memoria, no intención: que un autor olvide no implica que no la hubiera. Tampoco se usa el coste de mantenimiento medido.
- **Evidencia reciente y sin revisar.** Huang et al. (2025), Tian et al. (2026), Balepur et al., Patel et al., Sun et al. y Kang et al. son preprints; Lindsey es un informe de empresa. Los resultados sobre modelos caducan pronto.
- **Las pruebas propias son indicios.** Fichero de juguete, diez ejecuciones por celda, un juez que es uno de los dos modelos y ninguna persona. Las 240 respuestas de la sonda, con su clasificación y los guiones, están guardadas para auditarlas ([datos de la sonda](../../raw/data/2026-12-08-sonda-por-que-esta-esta-linea-datos.md)); las de las pruebas anteriores no se guardaron.
- **El bug crítico no está estudiado.** Ningún estudio mide a quien mantiene bajo la presión de una incidencia, ni con código de agente ni comparándolo con código humano huérfano. El testimonio más cercano (Robillard, soporte de fin de semana) es sobre código humano.
- **Dos de los estudios clásicos son de 2007.** Ko et al. y LaToza et al. describen equipos y herramientas de entonces; no hay una repetición reciente de ninguno de los dos.

## Verdict

**Status**: Partially Supported

**Confidence**: Low en la comparación entre código de agente y código humano huérfano; media en lo que hay que corregir de las diapositivas.

**Summary**: El argumento no se sostiene tal como está escrito, pero tampoco hay que retirarlo entero. Lo que se dice del código humano es demasiado optimista: no siempre hay intención, el porqué es de lo que más cuesta recuperar y el código no lo documenta. Lo que se dice del código de agente es demasiado absoluto: no está medido cuánta parte no decidió nadie, y a esa parte no es que nadie le adivine un motivo, sino que cualquiera se lo encuentra. Queda una diferencia de clase, no de cantidad: en el código humano el porqué existió y hay contra qué comprobarlo; en el de agente, una parte de tamaño desconocido no la decidió nadie, y ni el código ni las explicaciones marcan cuál. Que por esa diferencia se equivoque más quien mantiene no lo ha medido nadie con personas, y la única medida controlada que hay (Borg et al., con asistentes de 2024) no encuentra diferencia.

### Por frase

| Frase | Veredicto | Evidencia que decide | Alcance | Confianza | Redacción que sí se puede defender |
|---|---|---|---|---|---|
| **F1a.** «Siempre hay una intención detrás» | **Se matiza**: se retira «siempre» | LaToza y Myers («Was this intentional, accidental, or a hack?»); LaToza et al. (un experto supone intención y se corrige); Caivano et al. (métodos que nacen muertos) | Código humano; cualitativo; no hay tasa de líneas decididas | Media | «Cada línea la puso alguien, con un motivo o por descuido.» |
| **F1b.** «Otro profesional bien preparado la adivina casi siempre» | **Se matiza**: se retira «casi siempre» | En contra: Ko et al. (el 44 % de las búsquedas del porqué queda sin satisfacer con el autor cerca); LaToza et al. (novatos, 0 de 20). A favor: los mismos expertos, 5 de 6; Al Safwan y Servant (solo el 11 % dice no encontrarlo casi nunca, por autoinforme) | 17 y 13 personas, en 2007; encuesta de 24; ninguna mide el acierto | Media en que «casi siempre» no tiene respaldo; baja sobre la tasa real | «Con tiempo, oficio y gente a quien preguntar, a menudo se reconstruye; no siempre.» |
| **F1c.** «El código es la documentación, porque se puede saber por qué está así» | **Se retira** | Ko et al. («design knowledge was only in coworkers' minds»); Karan et al.; Tian et al. (2022); Sun et al.; el apéndice del propio curso | Coherente entre estudios de 2007 a 2026 | Media-alta | «El código dice qué hace. El porqué se reconstruye: preguntando, con el historial y con oficio.» |
| **F2.** «La IA te ayuda a adivinar qué quería hacer la persona que escribió un código» | **Se matiza** | Nam et al. (se avanza más, no se entiende más); Sun et al. (recupera el porqué escrito, con un 51,4 % de precisión); Karan et al. y Kang et al. (qué, no por qué); sonda (motivo real en 0 de 120) | GPT-3.5 con 32 personas; sonda de juguete; ningún estudio con personas sobre recuperar el porqué | Media-baja | «La IA te explica qué hace un código ajeno, y busca el porqué donde alguien lo dejó escrito. El que nadie escribió no lo recupera: propone uno verosímil.» |
| **F3a.** «Puede no haber ninguna: muchas líneas son solo lo más probable» | **Se matiza**: se retira «muchas» | A favor del mecanismo: Vijayvargiya et al. (el agente no pregunta), Wang et al., Huang et al. En contra de «muchas»: sin medida; Tian et al. (21,43 % de parches de agente frente a 36,72 % de humanos) | Benchmarks con modelos frontera y Qwen 3 Coder 480B; nada con 27B salvo las pruebas propias | Media en el mecanismo; baja en la cantidad | «Parte no la decidió nadie: donde tu petición no decía nada, el agente normalmente no pregunta; pone lo más probable.» |
| **F3b.** «No la adivina ni una persona ni una IA, porque no la hay» | **Se matiza** | Sonda (239 de 240 respuestas dan un motivo); pruebas anteriores (lo inventado se conserva 120 de 120 veces); Tang et al. (quien lee busca «special meanings») | Pruebas propias, sin personas; un testimonio | Media | «A esa parte, una persona o una IA le encontrará un motivo verosímil. Nadie lo tuvo, y no hay contra qué comprobarlo.» |
| **F4a.** «Esas líneas parecen tan pensadas como las demás» | **Se mantiene, con un matiz** | Tang et al. (11 de 14 no notan que el código es de IA); Kabir et al. (39,34 % de respuestas incorrectas sin detectar); Patel, Hou et al.; Spiess et al.; Kang et al. | Mide lo incorrecto, no lo no decidido; estudiantes y modelos de 2022 a 2024; las personas detectan una parte | Media-baja | «No se nota a simple vista: esas líneas tienen el mismo aspecto que las demás.» |
| **F4b.** «Si se le pregunta a la IA por qué están, dará un motivo convincente, aunque no lo haya» | **Se mantiene, con un matiz** | Sonda: qwen3.8-27b da un motivo en 30 de 30 y lo afirma sin aviso en 28; Lindsey y Lam et al. para el mecanismo | Sonda de juguete, sin personas («convincente» no está medido); el modelo frontera avisa de que infiere | Media para qwen3.8-27b; baja en general | «Dará un motivo verosímil, aunque nadie lo tuviera; casi nunca dirá que no lo sabe.» |
| **F5.** «Antes: el autor se iba de vez en cuando. Con esfuerzo, se recuperaba el porqué. Ahora: el autor se va en cada cambio, el mismo día. Y después no hay forma de adivinar» | **Se matiza** | «De vez en cuando»: Nassif y Robillard, Robillard. «Se recuperaba»: véase F1b. «El mismo día»: Balepur et al. a favor; Huang et al. en contra (quien pide sigue ahí y revisa). «No hay forma»: pruebas propias (con el plan, 40 de 40) | Proyectos abiertos y tres empresas; 54 estudiantes; 13 profesionales | Media-baja | Antes: «Tarde o temprano el autor faltaba, pero quedaba gente a quien preguntar y un rastro que seguir. Con esfuerzo, el porqué se recuperaba a menudo; no siempre.» Ahora: «Quien escribe las líneas se va en cada cambio, el mismo día. Quedas tú: sabes lo que pediste, no lo que no leíste. De lo que nadie decidió no hay nada que recuperar.» |
| **F6.** «¿Y las otras 280? No hay una decisión detrás» | **Se retira como está escrita** | No hay medida de cuánto se lee ni de cuánto de lo no leído no responde a nada (lo dicen las notas de la diapositiva); la mayoría de las líneas no leídas hace lo que se pidió; Huang et al. (9 de 13 revisan cada cambio) | Sin datos | Media en que no se puede afirmar | «¿Y las otras 280? Nadie las decidió una a una. Unas hacen lo que pediste; otras deciden cosas que no pediste. Sin leerlas, no sabes cuáles.» |
| **Apéndice.** «Leyendo el código se puede saber qué hace. No se puede saber por qué se hizo así» y «Eso no lo recupera ninguna herramienta» | **Se mantiene, con un matiz** | A favor: Ko et al., LaToza y Myers, Karan et al. Matiz: LaToza et al. (los expertos a veces lo reconstruyen); Sun et al. (una herramienta recupera lo escrito) | Código humano | Media | «Casi nunca se puede saber, solo leyéndolo, por qué se hizo así.» y «Lo que nadie dejó escrito no lo recupera ninguna herramienta.» |

### Redacción defendible, diapositiva a diapositiva

**«Para los que nunca han hecho planes»**

- «Muchos equipos no documentan, y funciona.» Se puede dejar; más exacto: «Muchos equipos no documentan, y funciona mientras hay a quién preguntar.» (Ko et al.: los compañeros son la fuente más usada).
- «El código es la documentación, porque se puede saber por qué está así.» → **«El código dice qué hace. El porqué se reconstruye: preguntando, con el historial y con oficio.»**
- «Cuando el que lo hizo se va, otros terminan haciéndose con ese código.» Se mantiene.
- Destacado → **«El coste es alto y no siempre sale: el porqué es de lo que más cuesta recuperar de un código ajeno. Pero se busca algo que existió: cada línea la puso alguien, con un motivo o por descuido.»**
- Notas → «...con tiempo, oficio y gente a quien preguntar, a menudo reconstruimos qué quería hacer; no siempre.»

**«Con la IA, ya da menos miedo»**

- «La IA te ayuda a adivinar qué quería hacer la persona que escribió un código.» → **«La IA te explica qué hace un código ajeno, y busca el porqué donde alguien lo dejó escrito.»**
- «Hacerse con un código ajeno cuesta menos que antes.» → «Ponerse a cambiar un código ajeno cuesta menos que antes.» Es lo que mide Nam et al.: se avanza más; no que se entienda mejor.
- «Parece que ya importa menos de quién sea el código.» Se mantiene: es un «parece».
- Notas → «Y en parte es verdad: con código escrito por personas, la IA ayuda a ver qué hace y a avanzar. El porqué que nadie escribió no lo recupera: propone uno verosímil.»

**«Código de alguien y código de "algo"»**

| | Código de alguien | Código de «algo» |
|---|---|---|
| Fila 1 | «Cada línea la puso alguien, con un motivo o por descuido.» | «Parte no la decidió nadie: donde tu petición no decía nada, el agente normalmente no pregunta; pone lo más probable.» |
| Fila 2 | «El porqué existió: se puede buscar, preguntar y comprobar.» | «A esa parte, una persona o una IA le encontrará un motivo verosímil. Nadie lo tuvo, y no hay contra qué comprobarlo.» |

- Destacado «Lo que importa no es de quién es el código, sino si es de alguien.» Se mantiene: es la idea que sobrevive.
- Notas → «La IA no escribe pensando en vuestro negocio: pone lo que suele ponerse en miles de proyectos parecidos. Por eso hay líneas que nadie de vuestro equipo decidió: están porque suelen estar. Y la trampa es que no se nota a simple vista: esas líneas tienen el mismo aspecto que las demás. Si se le pregunta a la IA por qué están, dará un motivo verosímil, aunque nadie lo tuviera; casi nunca dirá que no lo sabe.»

**«Lo que de verdad ha cambiado»**

- Antes → **«Tarde o temprano el autor faltaba, pero quedaba gente a quien preguntar y un rastro que seguir. Con esfuerzo, el porqué se recuperaba a menudo; no siempre.»**
- Ahora → **«Quien escribe las líneas se va en cada cambio, el mismo día. Quedas tú: sabes lo que pediste, no lo que no leíste. De lo que nadie decidió no hay nada que recuperar.»**
- Aviso «La intención que sí hubo, la tuya, se quedó en la conversación con la IA.» Se mantiene (Huang et al.: 3 de 13 guardan el plan; Abubakar et al.).

**«El peligro de la agéntica»**

- El embudo de 300, 100 y 20 líneas se puede dejar si la diapositiva, y no solo las notas, dice que los números son de ejemplo.
- Aviso → **«¿Y las otras 280? Nadie las decidió una a una. Unas hacen lo que pediste; otras deciden cosas que no pediste. Sin leerlas, no sabes cuáles.»**

**Apéndice**

- «El código dice qué hace. No dice por qué.» Se mantiene.
- Notas → «Leyendo el código se puede saber qué hace. Casi nunca se puede saber, solo leyéndolo, por qué se hizo así: qué norma lo pedía o qué problema se quiso evitar. Lo que nadie dejó escrito no lo recupera ninguna herramienta.»

### Por diferencia

| Diferencia | Veredicto | Qué queda | Qué la debilita | Confianza |
|---|---|---|---|---|
| **D1.** Huérfano desde el primer día y en todo su volumen; el humano, solo con el tiempo | **Parcialmente apoyada, débil** | Desde el primer día para lo que quien pide no decidió ni leyó (Balepur et al.). Quien escribió las líneas no está nunca para preguntarle | «En todo su volumen» no: lo pedido tiene detrás a quien lo pidió, y hay quien revisa cada cambio (Huang et al.). «Solo con el tiempo» tampoco: el código humano queda sin autor de golpe, por una baja o una ausencia, y sigue así años (Nassif y Robillard; Robillard; Ko et al.) | Baja |
| **D2.** Suponer que «está ahí por algo» acierta menos | **No demostrada** | Como diferencia de clase: en una parte del código de agente la suposición no puede acertar, porque no hubo «algo». El mecanismo que produce esa parte está documentado (Vijayvargiya et al.; Wang et al.) | Nadie ha medido el acierto de esa suposición con ninguno de los dos códigos. La parte no decidida no está cuantificada y lo medido es pequeño. Las comparaciones con la misma métrica van en los dos sentidos (Tian et al.; Huang et al., MSR 2026). Con código humano la suposición ya falla a menudo (LaToza et al.) | Baja |
| **D3.** Las señales de cuidado no distinguen acierto de invento | **Parcialmente apoyada** | Con salida de IA, el aspecto, los comentarios, la confianza declarada y la explicación predicen mal la corrección (Tang et al.; Kabir et al.; Spiess et al.; Kang et al.), y qwen3.8-27b explica igual lo decidido y lo inventado (sonda) | Mide corrección, no si algo se decidió. Nadie manipula solo las señales. No hay comparación con código humano, que tampoco documenta su porqué. Algunas señales ayudan: saber el origen, ejecutar, un modelo que avisa | Media-baja |

### Global: respuesta a la pregunta de fondo

Para quien lo mantiene, ¿en qué se diferencia el código de agente del código humano huérfano?

- **En lo que está medido, en nada demostrado.** Ningún estudio compara a personas manteniendo los dos tipos de código en cuanto a recuperar el porqué. La hipótesis nula («no hay diferencia para quien mantiene») no queda refutada, y Borg et al. va en su favor para código hecho con asistentes.
- **En lo que se puede defender, en una cosa.** Ante una línea rara de código humano huérfano, la pregunta «¿por qué está esto?» tiene respuesta, aunque sea «por descuido», y hay dónde buscarla: una persona, un historial, una incidencia. Ante una línea rara de código de agente, puede que la respuesta sea «porque suele ponerse», y ni el código, ni la descripción del cambio, ni la explicación que dé el modelo dicen si es ese el caso. Quien mantiene tiene que comprobarlo contra lo que se pidió, si se guardó.
- **Y en dos cosas que el argumento daba por hechas y no lo están.** Con código humano el porqué se pierde mucho más de lo que dicen las diapositivas. Y con código de agente, lo que nadie decidió no es «muchas líneas» ni «las otras 280»: es una parte de tamaño desconocido, mezclada con el resto y sin marca.

De las tres diferencias propuestas, D1 y D3 quedan parcialmente apoyadas, y D2, que era la central, queda como una distinción conceptual sin medida.

### Lo que no está medido

Dicho de forma explícita, para no presentarlo como sabido:

- **El acierto de quien reconstruye el porqué.** Ningún estudio compara el porqué que deduce quien mantiene con el porqué verdadero, ni en código humano ni en código de agente. Solo hay autoinforme, tiempos y observación.
- **La comparación de fondo.** Nadie ha puesto a personas a mantener código de agente y código humano huérfano midiendo si distinguen lo decidido de lo no decidido.
- **Cuánta parte de un cambio de agente no responde a nada pedido.** No hay una cifra por líneas ni por decisiones.
- **Cuánto lee de un cambio de agente quien lo pidió.** Los números de la diapositiva son de ejemplo.
- **Si lo no decidido se confunde con lo decidido.** Lo medido con personas es si lo incorrecto pasa por correcto.
- **Si la explicación de un modelo convence a quien la lee.** La sonda mide lo que el modelo dice, no lo que una persona hace con ello.
- **Si las mismas señales de cuidado engañan igual con código humano.**
- **Si una persona recupera mejor el porqué de un autor humano con un LLM que sin él.**
- **Nada con personas y un modelo abierto de unos 27B,** y nada bajo la presión de un bug crítico.

### Diseño de un estudio pequeño

Falta evidencia con personas justo en lo que decide D2 y D3. Un estudio que se puede hacer con compañeros en una tarde:

- **Pregunta.** Ante una línea concreta, ¿acierta menos una persona al decir si «está ahí por algo» cuando el código es de agente que cuando es código humano sin autor a mano? ¿Y cambia algo preguntarle a qwen3.8-27b o tener el plan?
- **Participantes.** De 8 a 12 personas que mantengan código y no conozcan los dos módulos. Entre 60 y 90 minutos cada una.
- **Material.** Dos módulos de 150 a 300 líneas, del mismo lenguaje y de dificultad parecida:
  - *Humano huérfano:* código real de un proyecto vuestro, cuyo autor no participa, y del que alguien que sí conoce su historia ha anotado antes el porqué de las líneas elegidas.
  - *De agente:* escrito por qwen3.8-27b a partir de una petición corta que se guarda, sin retocar el resultado.
- **Líneas diana.** De 6 a 8 por módulo, etiquetadas antes de empezar por alguien que no participa: decidida con motivo conocido, pedida de forma explícita, consecuencia necesaria, no pedida por nadie, o resto accidental. Las etiquetas se cierran y se guardan antes de la primera sesión.
- **Tarea 1, por cada línea diana.** «¿Está ahí por algo?» (sí, no, no lo sé); por qué, en texto libre; confianza de 1 a 5; «¿la tocarías para arreglar un bug urgente?».
- **Tarea 2, un arreglo.** Un bug en cada módulo cuya solución correcta exige conservar un comportamiento decidido o quitar uno que nadie decidió. Con límite de tiempo, para acercarse a la situación de una incidencia.
- **Condiciones.** Cada persona hace los dos módulos, en orden alterno. Entre personas se reparte la ayuda: sin ayuda, pudiendo preguntar a qwen3.8-27b «¿por qué está esto?», o con el plan o la petición original a la vista. Con 12 personas son 4 por condición.
- **Opcional, para D3.** Dos versiones del módulo de agente: con y sin comentarios y descripción del cambio generados por el modelo.
- **Medidas.** Acierto al separar lo decidido de lo no decidido; tasa de «está ahí por algo» en líneas que nadie decidió; acierto del porqué, puntuado a ciegas por dos personas contra las anotaciones; relación entre confianza y acierto; si el arreglo conserva lo decidido; tiempo.
- **Predicciones, escritas antes.** Si D2 es cierta, más «está ahí por algo» falsos en el módulo de agente que en el humano. Si D3 es cierta, la versión con comentarios sube la confianza sin subir el acierto, y preguntar a qwen3.8-27b no mejora el acierto. Si la hipótesis nula es cierta, el acierto es parecido en los dos módulos. Cualquiera de los tres resultados es publicable entre vosotros.
- **Análisis.** Descriptivo: recuentos por celda y los casos uno a uno. Con esta muestra no hay potencia para un contraste; sirve para saber si hay algo que medir mejor y para tener ejemplos propios.
- **Riesgos.** Que los dos módulos no sean comparables en dificultad; que el etiquetado de las líneas del módulo de agente sea discutible (por eso se hace antes y por otra persona); que los participantes adivinen cuál es el de agente (se les puede preguntar al final).

### Strongest supporting evidence

- La sonda propia con el modelo del público: qwen3.8-27b da un motivo para una línea que nadie decidió en 30 de 30 respuestas y lo afirma sin aviso en 28; para una decidida, en 29 de 30 ([sonda](../../raw/notes/2026-12-08-sonda-por-que-esta-esta-linea.md)).
- Los agentes no preguntan lo que la petición no dice (Vijayvargiya et al.) y añaden comportamiento que el parche humano no tiene (Wang et al.).
- Quien delega en un agente reconoce peor su propio código justo al terminar (Balepur et al.).
- Con salida de IA, el aspecto y la confianza declarada no predicen la corrección (Tang et al.; Kabir et al.; Spiess et al.).

### Strongest opposing evidence

- Con el autor cerca, la pregunta por el porqué de un código humano queda sin respuesta el 44 % de las veces (Ko et al.), y diez de los trece participantes de un laboratorio, sin el autor, no dan con el problema de fondo (LaToza et al.): contra F1.
- Quien mantiene código hecho con asistentes de IA no tarda más ni lo deja peor (Borg et al.): contra cualquier afirmación general de que cuesta más.
- Las personas mezclan más refactorizaciones no pedidas que los agentes en las mismas incidencias (Tian et al.): contra «muchas líneas».
- Los profesionales revisan cada cambio del agente cuando trabajan en lo que dominan (Huang et al.): contra «en todo su volumen» y contra F6.

### What would change this verdict

- **Hacia «apoyada»:** un estudio con personas, como el propuesto, en el que el acierto al separar lo decidido de lo no decidido sea claramente peor con código de agente; o una medida de la parte no decidida de los cambios de agente que resulte grande.
- **Hacia «refutada»:** el mismo estudio sin diferencia; una repetición de Borg et al. con agentes autónomos y tareas de arreglo que tampoco la encuentre; o una medida de que los modelos, incluido uno de 27B, separan con fiabilidad lo decidido de lo que no al preguntarles.
- **Sobre F1:** una medida actual del acierto al reconstruir el porqué en código humano huérfano. Si fuera alta, «a menudo» podría subir; hoy no hay con qué.

### Buscado y no encontrado

- El acierto del porqué reconstruido por quien mantiene frente al porqué real, como tasa.
- La fracción de líneas de un cambio de agente que no responde a ninguna petición.
- Cuánto del diff de un agente lee quien lo pidió.
- Una comparación, con la misma medida, de restos no decididos en código humano y de agente, más allá de Tian et al. (refactorizaciones) y Huang et al. (redundancia, un repositorio).
- Si quien copia código de otro sitio lo entiende.
- Un experimento que manipule solo el estilo, los comentarios o la explicación, con la corrección fija, sobre código de IA; y si las mismas señales engañan igual con código humano.
- Un modelo al que se le pida explicar código sin motivo, midiendo cuántas veces dice «no hay motivo» o «no lo sé» (de ahí la sonda propia).
- Un modelo que, leyendo código de agente sin el plan, identifique las partes no pedidas.
- Personas recuperando el porqué de un autor real con y sin LLM.
- Una segunda medida controlada, además de Balepur et al., de cuánto entiende alguien su propio código hecho con agente.
- Si las conversaciones o los planes guardados se consultan después.
- Cualquier estudio con personas y un modelo abierto de unos 27B.

### Leído por los agentes y no ingerido

Los agentes de búsqueda leyeron estas fuentes y no se ingirieron, por quedar fuera del cupo de dos o tres por línea o por ser secundarias. No se comprobaron y no se usan en ningún veredicto: Fang et al. 2026 (arXiv 2607.05677), Shen y Tamkin 2026 (2601.20245), Qiao et al. 2026 (2511.02922), Anderson et al. (EASE 2026, 2605.10702), Oertel et al. (2611.24216), Ogenrwot y Businge 2026 (2601.17581), Pham y Ghaleb 2026 (2601.17627), Jin y Chen 2026 (2603.00539), Khojah et al. 2026 (2606.26505), Duma et al. 2026 (2605.02273), Vasconcelos et al., Perry et al. (CCS 2023), Rigby et al. (2016), Avelino et al., Bird et al. (2011), Bratthall et al. (2000), y Soloway y Ehrlich (1984).

### No localizado al recomprobar

La sesión se compactó dos veces durante la investigación. Después de cada una se volvieron a buscar las citas en los textos descargados.

**No localizada tras compactar** (segunda vez; 127 de 130 citas localizadas por la búsqueda automática). Ningún veredicto depende de ellas:

- Al Safwan, Elarnaoty y Servant (2022): la continuación de la cita del gestor anterior, «We do not really understand the reason, but we make a new decision from this point forward».
- Al Safwan, Elarnaoty y Servant (2022): «personnel changes (12%)» entre los motivos para abandonar la búsqueda.
- Tian et al. (2026): el 15,20 % de parches con refactorización mezclada de Qwen2.5-72B.

En las tres, la búsqueda automática falló y una mirada posterior encontró fragmentos partidos entre líneas del texto extraído (la frase, cortada por la otra columna; «personnel (12%)»; «15.20» en una celda de tabla). Se dejan marcadas porque no se localizaron enteras.

**No localizado tras la primera compactación.** Aparecen en las fichas de las fuentes que escribieron los agentes y no se usan aquí:

- Kabir et al.: que 7 de 12 participantes mencionaran las explicaciones «lógicas y perspicaces».
- Lindsey: las cifras leídas de figuras (tasa de disculpa y sus reducciones).
- Vijayvargiya et al.: las cifras de detección de la tabla 2.
- Al Safwan et al. (2022): que el 46 % tarde más de 30 minutos y el 68 % más de 20.
- Robillard: la validación con 7 de 9 participantes.
- Huang et al.: «50 de 99» y la media de 3,0 de la encuesta.
- Tang et al.: las métricas secundarias de seguimiento ocular.
- LaToza et al. (2007): la frase «Lacking the expert's schema...», localizada solo en parte.

### Observaciones sobre la ficha hermana

Al recomprobar las fuentes reutilizadas aparecieron dos imprecisiones en [intencion-en-el-repositorio](intencion-en-el-repositorio.md). No se ha tocado, como pedía el encargo:

- **Wang, Pradel y Liu.** La ficha hermana dice que la causa más frecuente de divergencia es que el parche adapta más comportamiento que el de referencia (27,3 %). En el artículo, la más frecuente son las implementaciones parecidas pero divergentes (46,8 %); el 27,3 % es la segunda, sobre una muestra de 77 parches.
- **Patel, Hou et al.** La ficha hermana cita como literal «On 20.6% of instances, the drift both persists and directly causes the failure». El texto dice «the drift is judged to both persist and directly relate to the failing test case», y quien lo juzga es un LLM.

### Partes de «intencion-en-el-repositorio» que quedarían duplicadas

Sin tocarlas. Si las dos fichas se mantienen, estos apartados de la hermana tratan lo mismo que esta:

| Apartado de la ficha hermana | Coincide aquí con | Fuentes compartidas |
|---|---|---|
| Evidence For, «Afirmación de apoyo 1: la intención no existe fuera del plan» | D1 y F5 | Balepur et al.; Chen et al.; Sun et al.; LaToza y Myers; la acotación sobre Krüger et al. |
| Evidence For, «Afirmación de apoyo 2: comportamiento no decidido» | F3, F6 y D2 | Wang, Pradel y Liu; Huang et al. (MSR 2026); pruebas propias |
| Evidence Against, «Afirmación de apoyo 2: el código humano también deja restos...» | F1a y D2 | Caivano et al. |
| Evidence For y Against, «Afirmación de fiabilidad» (error 2: lo alucinado tomado por deliberado) | F3b, F4b y D3 | Pruebas propias; Patel, Hou et al.; Wang, Pradel y Liu |
| Evidence For, «Enunciado central», y Evidence Against, «el código humano también tiene su porqué en algún sitio» | F1c y el apéndice | Tian et al. (2022); Sun et al.; LaToza y Myers |
| Evidence Against, «Lo que no se sostiene: el coste de mantenimiento medido» | «Borg et al.: la medida con personas que sale en contra» | Borg et al. |
| Evidence For, «Afirmación de apoyo 3: la autonomía y el modelo» | Alcance de Borg et al. y de Balepur et al. | Borg et al.; Balepur et al. |
| «Qué cambia con qwen3.8-27b» | La sección del mismo nombre | Pruebas propias |

La hermana pregunta si guardar el plan resuelve el problema; esta, si el problema es distinto del de siempre. Lo que más se repite es la descripción del código de agente (apoyos 1 y 2 de la hermana). Lo que solo está aquí: todo lo relativo a código humano huérfano (Ko et al., LaToza et al. 2007, Al Safwan et al., Nassif y Robillard, Robillard, Herbold et al.), las señales de cuidado y la sonda.

### Suggested follow-up theses

- «Ante una línea concreta, una persona distingue peor lo decidido de lo no decidido en código de agente que en código humano huérfano.» Es el estudio pequeño de arriba.
- «Un modelo abierto de unos 27B, al que se le pide explicar un cambio suyo en la misma sesión, tampoco distingue lo que se le pidió de lo que puso por defecto.»
- «Una regla en la petición ("lo que no esté en el plan, márcalo como no decidido") hace que el propio agente señale la parte no decidida de su cambio.»

### Argumentos que se sostienen

1. **El código dice qué hace; el porqué casi nunca está en él.** Con código humano el porqué está sobre todo en las personas, y es de lo que más cuesta recuperar (Ko et al.; LaToza y Myers; Karan et al.).
2. **Con código humano se busca algo que existió.** Cada línea la puso alguien, con un motivo o por descuido, y hay dónde buscar: una persona, un historial, una incidencia.
3. **Donde la petición calla, el agente normalmente no pregunta: pone lo más probable.** Parte de lo que entrega no lo decidió nadie del proyecto (Vijayvargiya et al.; Wang et al.; Huang et al.).
4. **Esa parte no viene marcada.** Tiene el mismo aspecto que el resto, y ni el código ni la descripción del cambio dicen cuál es (Tang et al.; Patel, Hou et al.).
5. **Preguntado por qué está una línea, el modelo da un motivo verosímil, la decidiera alguien o no.** qwen3.8-27b lo hace en 30 de 30 respuestas y sin avisar de que lo supone en 28 (sonda propia, de juguete).
6. **La IA explica qué hace un código y encuentra el porqué que alguien dejó escrito; el que nadie escribió no lo recupera** (Nam et al.; Sun et al.; sonda: 0 de 120).
7. **Quien delega en un agente conoce peor lo que entrega,** ya el primer día (Balepur et al.; estudiantes, una tarea).
8. **La intención de quien pide suele quedarse en la conversación:** pocos guardan el plan (Huang et al.: 3 de 13; Abubakar et al.).
9. **«Lo que importa no es de quién es el código, sino si es de alguien.»** Se sostiene como distinción: lo que una persona pidió, leyó o revisó tiene detrás a alguien; lo demás, no.

### Argumentos que no deben usarse

1. **«Siempre hay una intención detrás» del código humano.** No siempre: hay descuidos, apaños y código que nació muerto.
2. **«Otro profesional bien preparado la adivina casi siempre».** No hay ninguna medida del acierto, y con el autor cerca la pregunta queda sin resolver el 44 % de las veces.
3. **«El código es la documentación, porque se puede saber por qué está así».** Contradice a la literatura y al apéndice del propio curso.
4. **«La IA te ayuda a adivinar qué quería hacer» el autor.** Ayuda a ver qué hace el código y a avanzar; el porqué no escrito lo inventa.
5. **«Muchas líneas son solo lo más probable»** y cualquier cifra o proporción de lo no decidido. No está medido, y lo medido es pequeño.
6. **«No la adivina ni una persona ni una IA».** Pasa lo contrario: cualquiera le encuentra un motivo.
7. **«¿Y las otras 280? No hay una decisión detrás».** La mayoría hace lo que se pidió, y nadie ha medido cuántas se leen.
8. **«El autor se iba de vez en cuando» y «después no hay forma de adivinar».** El código humano se queda sin autor a menudo y de golpe; y lo que la persona decidió se recupera si se guarda el plan.
9. **Que el código de agente es huérfano «en todo su volumen».** Quien lo pide sigue ahí, y hay quien revisa cada cambio.
10. **Que el código de agente cuesta más de mantener.** La única medida con personas (Borg et al., con asistentes) no encuentra diferencia; el coste medido en repositorios es mixto.
11. **El olvido del autor humano como prueba de que no hubo intención.** Krüger et al. mide memoria, no intención.
12. **Que las personas no distinguen el código de IA o no detectan sus errores.** Detectan una parte: el 60,66 % de las respuestas incorrectas en Kabir et al.
13. **Las cifras de modelos frontera como si fueran de qwen3.8-27b,** y las de las pruebas propias como si fueran medidas con personas.
14. **«Está demostrado que» el código de agente y el humano huérfano se mantienen distinto.** No lo está: es una distinción razonada, pendiente de medir.
