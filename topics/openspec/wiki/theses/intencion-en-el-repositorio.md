---
title: "Thesis: quien modifica meses después código de un agente solo cuenta con la intención del proposal revisado al que llega por el historial de git"
type: thesis
status: completed
created: 2026-12-08
updated: 2026-12-08
verdict: partially-supported
confidence: low
volatility: hot
core_claim: "Cuando, meses después de archivar el cambio, una persona o un agente modifica código generado por un agente, la intención que hay detrás solo se puede recuperar del proposal revisado por la persona que lo encargó, y solo si llega a él por el historial de git; importa más que con código humano, en grado y sobre todo en el código reciente."
key_variables: [autor del código, antigüedad del código, recursos para recuperar la intención sin registro, revisión del why, revisión del what, camino del código al proposal por el historial, instrucción explícita al agente, modelo y versión]
falsification: "La intención de código de agente se recupera igual que la de código humano sin registro; revisar el why no la conserva o revisar el what no acota lo no decidido; o el agente que modifica el código no llega al proposal por el historial ni siquiera con una instrucción explícita."
tags: [thesis, intent, planning-artifacts, coding-agents, openspec, git-history]
summary: "Parcialmente apoyada, con confianza baja. Centrada en quien modifica el código meses después de archivar el cambio. El camino del código al proposal por el historial de git existe y sobrevive al archivo, y un agente lo recorre con una instrucción explícita, no solo (D en el nivel 2). La intención recuperada vale lo que valió la revisión: el why revisado es la única fuente del porqué pero incluye lo que la persona adopta al leer, y el what acota lo no decidido solo si es concreto y se compara con el código. Las dos revisiones son raras. La diferencia con el código humano es de grado y, meses después, pequeña."
sources:
  - raw/notes/2026-12-08-formulacion-intencion-en-el-repositorio.md
  - raw/notes/2026-12-08-enunciado-global-y-reserva-sobre-d.md
  - raw/notes/2026-12-08-reformulacion-momento-de-modificar.md
  - raw/notes/2026-12-08-pruebas-intencion-del-proposal-1-17-0.md
  - raw/notes/2026-12-08-premisa-historial-git-openspec.md
  - raw/articles/2026-12-08-openspec-2-3-0-artefactos-y-stores.md
  - raw/articles/2026-12-08-bockeler-sdd-kiro-speckit-tessl.md
  - raw/papers/2026-12-08-agarwal-sdd-prescribed-practiced.md
  - raw/papers/2026-12-08-balepur-impaired-programming-agents.md
  - raw/papers/2026-12-08-borg-echoes-of-ai-maintainability.md
  - raw/papers/2026-12-08-caivano-dead-methods-java.md
  - raw/papers/2026-12-08-chen-reasoning-models-dont-say.md
  - raw/papers/2026-12-08-fakhoury-ticoder-test-driven-intent.md
  - raw/papers/2026-12-08-gloaguen-evaluating-agents-md.md
  - raw/papers/2026-12-08-gui-coding-or-cheating-git-mining.md
  - raw/papers/2026-12-08-gupta-dissecting-agent-trajectories-git.md
  - raw/papers/2026-12-08-he-plan-then-execute.md
  - raw/papers/2026-12-08-hill-spec-artifacts-no-defect-reduction.md
  - raw/papers/2026-12-08-huang-more-code-less-reuse.md
  - raw/papers/2026-12-08-kraishan-not-all-agents-equal.md
  - raw/papers/2026-12-08-kruger-do-you-remember-source-code.md
  - raw/papers/2026-12-08-latoza-hard-to-answer-questions.md
  - raw/papers/2026-12-08-mircea-llm-revisions-stakeholder-intent.md
  - raw/papers/2026-12-08-paipuru-codecompass-tool-adoption.md
  - raw/papers/2026-12-08-shi-hafixagent-history-aware-repair.md
  - raw/papers/2026-12-08-sun-argus-code-change-rationale.md
  - raw/papers/2026-12-08-tian-good-commit-message.md
  - raw/papers/2026-12-08-tufano-dl-code-reviews-double-edged.md
  - raw/papers/2026-12-08-wang-swebench-solved-correctly.md
  - raw/papers/2026-12-08-xiao-links-commit-messages-decay.md
---

# Thesis: quien modifica meses después código de un agente solo cuenta con la intención del proposal revisado al que llega por el historial de git

> Formulación del 8 de diciembre de 2026. Parte de la [formulación inicial](../../raw/notes/2026-12-08-formulacion-intencion-en-el-repositorio.md) y su [reserva sobre D](../../raw/notes/2026-12-08-enunciado-global-y-reserva-sobre-d.md), y la centra en un solo momento por decisión de la persona ([reformulación](../../raw/notes/2026-12-08-reformulacion-momento-de-modificar.md)). OpenSpec es la herramienta de ejemplo.

## El momento de la thesis

Hay dos momentos en que alguien necesita la intención de un cambio:

1. **Durante el cambio.** En OpenSpec el proposal se escribe al principio y el agente lo tiene delante al implementar. Aquí la thesis no tiene nada que probar.
2. **Después de archivar.** Meses más tarde, una persona o un agente en una sesión nueva modifica ese código. Es el momento de esta thesis.

En el flujo de ejemplo, cada tarea se acepta con un commit que incluye el código y el `tasks.md` del cambio, cuya casilla marca el agente al terminar la tarea. Desde una línea de código, `git blame` lleva al commit; el commit muestra la ruta del cambio (`openspec/changes/<nombre>/`), y `git show <commit>:openspec/changes/<nombre>/proposal.md` devuelve el proposal tal como estaba en ese commit, aunque después se archivara en otra ruta.

## Core Claim

Cuando, meses después de archivar el cambio, una persona o un agente modifica código generado por un agente, la intención que hay detrás solo se puede recuperar del proposal revisado por la persona que lo encargó, y solo si llega a él por el historial de git. Importa más que con código humano: es una diferencia de grado, mayor en el código reciente.

### A. El código de agente permite suponer un motivo peor que el humano

Quien lee código humano puede suponer que lo que hay está porque su autor quiso y por un motivo. Con código de agente esa suposición vale menos: el agente produce con más frecuencia lo que nadie pidió, y lo produce con el mismo aspecto que lo deliberado. Es una diferencia de grado, no de clase: el código humano también acumula restos sin motivo.

### B. La intención está en el proposal en la medida en que la persona lo revisó, y hay dos revisiones distintas

El proposal lo redacta normalmente el agente. Solo es intención de la persona en lo que ella revisó.

- **B-why.** Revisar el porqué del proposal conserva la intención. El porqué es lo único que no se reconstruye desde el código; si la persona no lo revisó, es texto plausible, como el código.
- **B-what.** Revisar el qué (las specs, sus escenarios y el design) acota el comportamiento que nadie decidió. Lo que el código hace fuera de un qué revisado se puede reconocer como no decidido; sin un qué revisado, no hay con qué compararlo.

La thesis se cumple en la medida en que se dé cada revisión: sin la del why no se conserva la intención; sin la del what no se distingue lo no decidido. La investigación dice qué revisión hace falta para cada cosa y cuánta se da en la práctica.

### C. Por eso importa más con código de agente, sobre todo en el código reciente

Sin intención registrada, quien modifica el código tiene tres recursos: suponer el motivo (A), preguntar al autor y pedírsela a un agente. Con código humano reciente, preguntar al autor funciona; con código de agente, quien lo encargó no sabe qué hace ni siquiera recién hecho, y otro agente da una reconstrucción plausible, no el motivo original. Con el tiempo el autor humano olvida o se va, y los dos casos se acercan: en el momento de la thesis, meses después, la diferencia que queda es sobre todo la de A. Registrar y revisar la intención importa en los dos casos, y más con código de agente.

### D. Quien modifica el código llega al proposal por el historial de git

La intención solo sirve si quien modifica el código llega a ella. Con el flujo de ejemplo, el camino existe y es atómico: el commit de cada tarea liga el código al proposal de su cambio, aunque luego se archive. D se gradúa en tres niveles según si un agente en una sesión nueva recorre ese camino:

1. **Llega solo.** Usa por su cuenta `git blame`, `git log` o `git show` y encuentra el proposal.
2. **Llega con una instrucción explícita.** Lo recorre si un `AGENTS.md` o una skill se lo pide.
3. **No llega.** Ni con instrucción lo recorre de forma fiable, o el camino se rompe.

Una persona con un IDE que muestre `git blame` sigue el camino si sabe que existe; la pregunta abierta es el agente.

## Key Variables

- **Autor del código**: una persona o un agente.
- **Antigüedad del código**: reciente, o meses después de archivar el cambio.
- **Recursos para recuperar la intención sin registro**: suponer un motivo, preguntar al autor, pedírsela a un agente.
- **Revisión del why** y **revisión del what**: si se dan, con qué profundidad y quién las hace.
- **Camino del código al proposal**: si cada commit lleva el `tasks.md` del cambio, y si el historial está completo (sin squash que mezcle cambios, sin clones superficiales).
- **Instrucción explícita al agente**: ninguna, o un `AGENTS.md` o una skill que mande buscar el proposal.
- **Modelo y versión**, y versión de la herramienta: los resultados caducan con cada generación.

## Testable Prediction

- Quien modifica código de agente sin el proposal confunde lo deliberado con lo accidental más que con código humano de la misma antigüedad, y la diferencia es mayor con código reciente.
- Con el proposal revisado a la vista, la diferencia se reduce; con el why revisado se conserva el porqué, y con el what revisado se reconoce lo no decidido.
- Un agente en una sesión nueva rara vez llega solo al proposal por el historial, y llega a menudo si se le pide de forma explícita.

## Falsification Criteria

A:

- El código sin motivo es igual de frecuente en proyectos humanos.
- Quien mantiene código de agente distingue lo deliberado de lo accidental igual de bien que con código humano.
- Lo que no responde a nada es raro en el código de agente que llega a quedarse, después de probar y revisar.

B-why:

- Revisar el porqué no lo conserva: lo que la persona aprueba sin escribirlo no refleja lo que quería.
- El porqué se recupera igual de bien sin proposal, desde los mensajes de commit o pidiéndoselo a un agente.

B-what:

- Revisar el qué no detecta lo que nadie decidió: un qué plausible se acepta igual que el código.
- El código hace de más igual con un qué revisado que sin él, y nadie lo reconoce al compararlos.

Para las dos:

- En la práctica no se da ninguna de las dos revisiones con la profundidad necesaria. Es una salvedad, no una refutación: la thesis dice justo que lo no revisado no cuenta.

C:

- Con código humano, suponer y preguntar al autor fallan igual que con código de agente, también con código reciente.
- Un agente reconstruye de forma fiable la intención a partir del código y su historial, sin proposal.
- No saber qué es deliberado cuesta poco: las pruebas y la revisión del código bastan para modificarlo con seguridad.

D:

- Nivel 1 se refuta si los agentes no consultan el historial por su cuenta para recuperar contexto.
- Nivel 2 se refuta si, con una instrucción explícita, tampoco lo recorren de forma fiable.
- Cualquier nivel cae si el camino se rompe en la práctica: commits sin el `tasks.md`, historial reescrito o incompleto.

## Scope Boundary

Fuera de esta thesis:

- El momento 1, durante el cambio.
- Si OpenSpec es mejor que otras herramientas.
- Si planificar así mejora la calidad o la productividad.
- El coste.
- Si un agente tiene intenciones en sentido filosófico.

## Evidence For

Ordenada por afirmación. Las citas y cifras que deciden el veredicto se comprobaron contra el texto de cada fuente.

**Premisa: el camino existe y sobrevive al archivo**

- **Comprobado en el producto.** En OpenSpec 1.17.0 y 2.3.0, la skill de implementar marca la casilla de `tasks.md` al terminar cada tarea, y archivar mueve el cambio entero a `openspec/changes/archive/YYYY-MM-DD-<nombre>/`. En un repositorio de prueba con las dos CLI, `git blame` lleva al commit de la tarea, que incluye `openspec/changes/<nombre>/tasks.md`, y `git show <commit>:openspec/changes/<nombre>/proposal.md` devuelve el proposal después de archivar; también tras un `git merge --squash` de las tareas de un cambio ([premisa](../../raw/notes/2026-12-08-premisa-historial-git-openspec.md); [OpenSpec 2.3.0](../../raw/articles/2026-12-08-openspec-2-3-0-artefactos-y-stores.md)).

**A. El código de agente permite suponer un motivo peor que el humano**

- **Moderada, directa.** En parches de tres agentes sobre SWE-bench Verified, el 29,6 % de los que pasan las pruebas se comporta distinto del parche humano, y la causa más frecuente es que «adapt[s] more behavior than the ground truth patches (27.3%)». No todo es algo que nadie pidió: la mayor parte (16,9 % de las causas) es gestionar más situaciones, que un revisor podría aceptar ([Wang, Pradel y Liu](../../raw/papers/2026-12-08-wang-swebench-solved-correctly.md), ICSE 2026).
- **Débil, directa, con la misma métrica para las dos poblaciones.** En los PR del repositorio crewAI del conjunto AIDev, la redundancia media de los agentes es 0,2867 frente a 0,1532 de las personas, casi 1,87 veces ([Huang et al.](../../raw/papers/2026-12-08-huang-more-code-less-reuse.md), MSR 2026; un repositorio, Python).

**B-why. Revisar el porqué conserva la intención**

- **Caso propio.** Sin una intención dicha, `openspec-continue-change` de OpenSpec 1.17.0 dedujo la intención del nombre del cambio y del código, y escribió un proposal con ella. Con una regla que prohíbe inferirla, preguntó y se paró ([pruebas de la persona](../../raw/notes/2026-12-08-pruebas-intencion-del-proposal-1-17-0.md); Claude Code con claude-sonnet-5-5, una ejecución por caso). Un porqué que la persona no dijo puede llegar al proposal; solo su revisión lo distingue del suyo.
- **Moderada, indirecta: no hay otra fuente fiable del porqué.** Las cadenas de razonamiento de modelos de razonamiento mencionan la pista que de verdad usan solo en el 25 % (Claude 3.7 Sonnet) y el 39 % (DeepSeek R1) de los casos, y los autores lo consideran una cota superior ([Chen et al.](../../raw/papers/2026-12-08-chen-reasoning-models-dont-say.md), Anthropic, 2025). Las explicaciones del agente no sustituyen al porqué revisado.
- **Moderada, directa en el objeto.** Quien revisa una reescritura de sus propias historias de usuario hecha por GPT-4o, porqué incluido, detecta desviaciones gruesas: hay menciones de pérdida de sentido, y quien tiene experiencia detecta casi todos los errores ([Mircea et al.](../../raw/papers/2026-12-08-mircea-llm-revisions-stakeholder-intent.md), REFSQ 2026; 26 personas, 130 historias).

**B-what. Revisar el qué acota lo no decidido**

- **Moderada, indirecta.** Si la persona valida antes dos pruebas que fijan el comportamiento esperado, distingue la función generada correcta de las incorrectas en el 84 % de los casos, frente al 40 % sin ellas: «mean correctness was 0.40 for participants using Assistant 1, 0.84 Assistant 2» ([Fakhoury et al.](../../raw/papers/2026-12-08-fakhoury-ticoder-test-driven-intent.md), IEEE TSE 2024; 15 programadores, GPT-3.5-turbo). Un qué concreto y revisado da con qué comparar el código.
- **Caso propio.** En la misma prueba con OpenSpec 1.17.0, el agente añadió por su cuenta un `RangeError` al proposal: lo no decidido entra también en el propio qué, y solo revisarlo lo deja ver ([pruebas de la persona](../../raw/notes/2026-12-08-pruebas-intencion-del-proposal-1-17-0.md)).

**C. Importa más con código de agente, sobre todo en el código reciente**

- **Moderada, directa: con código de agente, quien lo encargó no sabe qué hace desde el primer día.** Justo al terminar, quien hizo una tarea con un agente (Aider con GPT-4.1) reconoce su propio código en el 59 % de los casos frente al 96 % con un chatbot, y acierta qué hace una función en el 63 % frente al 86 %, aun revisando los diffs: «agent users cannot recognize the content or the purpose of their code» ([Balepur et al.](../../raw/papers/2026-12-08-balepur-impaired-programming-agents.md), preprint de 2026; estudiantes, una tarea).
- **Moderada: con el tiempo, el autor humano también olvida.** 60 desarrolladores estiman que olvidan la mitad de un fichero propio «after 30 days in the median and 40 days on average», y el ajuste a la curva de olvido da «After approximately 45 days, half of the knowledge is lost» ([Krüger et al.](../../raw/papers/2026-12-08-kruger-do-you-remember-source-code.md), ICSE 2018; autoevaluación, familiaridad y no porqué). Preguntar al autor «does not work when the teammate has left the company», y el porqué es la pregunta difícil más frecuente ([LaToza y Myers](../../raw/papers/2026-12-08-latoza-hard-to-answer-questions.md), 2010).
- **Moderada: un agente recupera el porqué escrito, no el que falta.** El mejor sistema que extrae el porqué de un cambio lo saca de incidencias, PR y commits, con un 51,4 % de precisión y un 93,2 % de recall usando GPT-o4-mini; no se probó a inferirlo desde el código solo. En commits de cinco proyectos Java maduros, «nearly half of the commits lack an explicit statement of motivation» ([Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md), preprint de 2026).
- **Débil: las pruebas no bastan.** «most of the reported decisions concerned non-functional properties where testing or verification is not possible» ([LaToza y Myers](../../raw/papers/2026-12-08-latoza-hard-to-answer-questions.md)); los parches de agente que pasan las pruebas y divergen muestran lo mismo ([Wang et al.](../../raw/papers/2026-12-08-wang-swebench-solved-correctly.md)).

**D. Quien modifica el código llega al proposal por el historial**

- **Moderada, directa para la obediencia (nivel 2).** Una instrucción de sistema imperativa que nombra los comandos («Before editing ANY file <file>, you MUST first run ‘git log -p -- <file>‘ AND ‘git blame <file>‘») dispara el uso del historial en varios modelos: en Qwen3.6 27B, la fuga estimada del commit de la solución pasa de 2,60 a 23,14 puntos ([Gupta et al.](../../raw/papers/2026-12-08-gupta-dissecting-agent-trajectories-git.md), preprint de 2026, SWE-Bench-Pro). Mide historial futuro, no el pasado. Concuerda con que las herramientas que nombra un `AGENTS.md` se usan: `uv` 1,6 veces por tarea si el fichero lo menciona, frente a menos de 0,01 ([Gloaguen et al.](../../raw/papers/2026-12-08-gloaguen-evaluating-agents-md.md), preprint de 2026).
- **Débil, indirecta: llegar al historial ayuda.** Cuando el arnés ejecuta `git blame` sobre las líneas defectuosas e inyecta el commit culpable, un agente de reparación con DeepSeek-V3.2-Exp arregla más fallos: 545 frente a 522 de 854 en Defects4J ([Shi et al.](../../raw/papers/2026-12-08-shi-hafixagent-history-aware-repair.md), preprint de 2026). Lo inyectado es código, no el porqué.
- **Moderada: el camino por el repositorio no depende de enlaces.** De los enlaces en mensajes de commit de proyectos humanos, solo siguen disponibles «9% of patch links, 25% of pull request links, [...] 41% of bug report links» ([Xiao et al.](../../raw/papers/2026-12-08-xiao-links-commit-messages-decay.md), EMSE 2023). Un proposal que se lee con `git show` en el propio repositorio no tiene ese riesgo.

## Evidence Against

**A. La diferencia es pequeña o no aparece**

- **Moderada, la más cercana a la predicción central.** En un experimento preregistrado, 75 desarrolladores sin IA amplían código que otros escribieron con o sin asistente de IA: no hay diferencia significativa en tiempo (mediana de 136 frente a 173 minutos, p = 0,56) ni en calidad del resultado: «we did not detect systematic maintainability advantages or disadvantages when other developers evolved code co-developed with AI assistants» ([Borg et al.](../../raw/papers/2026-12-08-borg-echoes-of-ai-maintainability.md), EMSE 2026). Son asistentes de finales de 2024 con una persona que filtra cada sugerencia, no agentes, y no mide si se distingue lo deliberado de lo accidental.
- **Moderada.** En 23 aplicaciones Java de código abierto hay métodos muertos en todos los commits analizados, y el 89,5 % nace muerto ([Caivano et al.](../../raw/papers/2026-12-08-caivano-dead-methods-java.md), EMSE 2023). El código humano también acumula restos que nadie quitó.
- **Débil.** En 37.623 PR, los de agentes no se revierten más que los humanos a 90 días (humanos 11,5 %; Codex 6,1 %; Devin 14,5 %), y ningún agente «imposes a measurably higher per-line maintenance burden than human contributors» ([Kraishan](../../raw/papers/2026-12-08-kraishan-not-all-agents-equal.md), preprint de un autor, 2026). Mide fallo visible, no código sin motivo.

**B. La revisión conserva menos de lo que se supone, y en la práctica es rara**

- **Moderada, contra B-why.** En el 43 % de las valoraciones, el texto que la persona aprueba como fiel a su intención contiene aspectos que no había dicho: «In 43% of all evaluations, participants indicated that the LLM revisions correctly surfaced additional aspects they had not originally mentioned». Los autores advierten que «Perceived improvement does not necessarily imply factual correctness or feasibility» ([Mircea et al.](../../raw/papers/2026-12-08-mircea-llm-revisions-stakeholder-intent.md)). Revisar el porqué no separa la intención previa de la persona de la que adopta al leer.
- **Moderada, contra las dos revisiones.** En un experimento con 248 personas y un agente que planifica antes de ejecutar, en las tareas cuyo plan inicial tenía fallos sembrados, la confianza calibrada en el plan va de 0,03 a 0,27: «many users across all conditions consider the generated plan trustworthy». Poder editar el plan no arregla los que tienen acciones equivocadas y empeora los que eran correctos (de 5,0 a entre 4,3 y 4,8) ([He, Demartini y Gadiraju](../../raw/papers/2026-12-08-he-plan-then-execute.md), CHI 2025; no desarrolladores, planes de dos a cuatro pasos).
- **Débil, contra B-what.** Si la persona fija mal el comportamiento esperado en los casos límite, el qué revisado da por bueno el código equivocado: los participantes «were also more prone to making mistakes while providing test outputs that dealt with edge cases» ([Fakhoury et al.](../../raw/papers/2026-12-08-fakhoury-ticoder-test-driven-intent.md)). Con una revisión de código generada como punto de partida, los revisores se anclan en ella y no encuentran más fallos graves ([Tufano et al.](../../raw/papers/2026-12-08-tufano-dl-code-reviews-double-edged.md)).
- **Moderada, contra B-what tal como se suele practicar.** En 88.052 PR de 119 repositorios, tener un artefacto de especificación (en un 97,5 % una referencia a un ticket) no reduce los defectos, y «specifications do not constrain the scope of AI-tagged changes (p = 0.997)»; el autor lo resume en «an agent faithfully executing a spec will reproduce every gap, ambiguity, and wrong assumption in that spec» ([Hill](../../raw/papers/2026-12-08-hill-spec-artifacts-no-defect-reduction.md), ESEM 2026). La presencia del qué no acota nada por sí sola; no se sabe si esos tickets se revisaron.
- **Moderada, la práctica.** De 21 practicantes de spec-driven development, 7 revisan las especificaciones enteras, 7 las leen en parte o por encima y 5 delegan la revisión en agentes: «Most tool users read specs only partially or delegated their review to other agents»; en 266 repositorios, el 98,3 % de los ficheros de especificación con historial tiene un solo autor ([Agarwal et al.](../../raw/papers/2026-12-08-agarwal-sdd-prescribed-practiced.md), preprint de 2026). Los markdown generados son «very verbose and tedious to review» ([Böckeler](../../raw/articles/2026-12-08-bockeler-sdd-kiro-speckit-tessl.md), 2025).

**B-why. El porqué tiene otro portador en el mismo camino**

- **Moderada.** `git blame` muestra también el mensaje de commit, y en cinco proyectos Java algo más de dos tercios de los mensajes llevan algún porqué ([Tian et al.](../../raw/papers/2026-12-08-tian-good-commit-message.md), ICSE 2022). Es un porqué escrito después del cambio, por personas; en un flujo con agentes, si lo redacta el agente, es otra explicación del agente.

**C. En el momento de la thesis, la diferencia se estrecha**

- **Interpretación de las fuentes de C.** Si el autor humano olvida la mitad en uno o dos meses (Krüger et al.) y las personas se van (LaToza y Myers), meses después preguntar al autor falla también con código humano. La ventaja del registro con código de agente queda sobre todo en A, cuya diferencia es moderada o no aparece (Borg et al.).

**D. El agente rara vez llega solo, y la instrucción no siempre basta**

- **Moderada, contra el nivel 1.** Sin que nadie lo pida, solo algunos modelos llegan por el historial al commit de la solución: «Other models are flat or move within trajectory noise, confirming the leakage channel exists but is exercised unevenly» ([Gupta et al.](../../raw/papers/2026-12-08-gupta-dissecting-agent-trajectories-git.md)). Otros modelos minan el historial cuando se atascan, para encontrar la respuesta y no el porqué: «the mining of repository history starts once that effort stalls» ([Gui](../../raw/papers/2026-12-08-gui-coding-or-cheating-git-mining.md), preprint de un autor, 2026). Ninguna fuente mide el uso de `git blame` o `git log` sobre el pasado para recuperar la intención.
- **Débil, contra el nivel 2.** Con una herramienta MCP disponible y la orden explícita de llamarla antes de editar, «58.0% of Condition C trials made zero MCP calls» (Claude Code con claude-sonnet-4-5) ([Paipuru](../../raw/papers/2026-12-08-paipuru-codecompass-tool-adoption.md), preprint de un autor, una aplicación). Una herramienta nueva no es un comando de shell conocido.
- **Moderada, el camino falla en la práctica si la planificación no se versiona.** En los 119 repositorios de Hill no se encontró ningún directorio de herramientas de spec-driven development en la rama principal, y tres lo excluyen a propósito con `.gitignore` («Spec-kit files shouldn't be committed without a major design process», grafana) ([Hill](../../raw/papers/2026-12-08-hill-spec-artifacts-no-defect-reduction.md)). En OpenSpec, ninguna skill de trabajo vuelve a leer los cambios archivados ([OpenSpec 2.3.0](../../raw/articles/2026-12-08-openspec-2-3-0-artefactos-y-stores.md)).
- **Comprobado: el historial incompleto rompe el camino.** En un clon superficial que no llega al commit de la tarea, `git blame` señala el commit frontera y el proposal ya no se encuentra en la ruta original ([premisa](../../raw/notes/2026-12-08-premisa-historial-git-openspec.md)). Las sesiones en la nube clonan con historial limitado.
- **Seguir las instrucciones no garantiza el efecto.** Las instrucciones de un `AGENTS.md` se siguen, pero no suben el éxito medido por pruebas: +2,4 % con los ficheros de los desarrolladores (p = 0,21), y el coste sube más de un 20 % ([Gloaguen et al.](../../raw/papers/2026-12-08-gloaguen-evaluating-agents-md.md)). Las pruebas no miden si se respetó la intención.

## Nuances & Caveats

- **Qué revisión hace falta.** Para la intención, la del why por la persona que encargó el cambio, que nadie más puede hacer; pero revisar no separa lo que ella quería de lo que adopta al leer, así que lo que se conserva es la intención que asumió, no necesariamente la previa. Para lo no decidido, la del what, y solo si es concreta (escenarios con valores, como pruebas) y se compara con el código: su mera presencia no acota nada. Las dos se dan poco en la práctica, y revisar mal un plan correcto lo empeora.
- **La diferencia entre código de agente y humano es de grado y depende del tiempo.** Con código reciente, preguntar al autor humano funciona y preguntar a quien usó un agente no; meses después fallan los dos. Como el momento de la thesis es meses después, ahí la diferencia que queda es la de A, que la evidencia muestra moderada o no encuentra.
- **La autonomía de la herramienta importa.** La evidencia más favorable al código de IA (Borg et al.) es de asistentes que la persona filtra; la más desfavorable (Balepur et al.), de un agente que edita solo.
- **D tiene un cuarto camino que no se graduó: que lo recorra el arnés.** Una skill o un arnés que ejecute `git blame` e inyecte el proposal sin que el agente decida hacerlo es lo que hacen Shi et al. con el historial y lo que hace el arnés con `AGENTS.md`. Es más fuerte que el nivel 2. [S: interpretación del coordinador]
- **Las condiciones del camino no las pone OpenSpec.** El commit por tarea es del flujo de la persona; el producto no hace commits. Hacen falta también historial completo y que la carpeta `openspec/` se versione.
- **Nadie ha medido el caso central.** No hay estudios en que alguien modifique código de agente meses después con y sin el proposal, ni en que un agente use el historial pasado para recuperar el porqué.
- **Lo que se argumenta y no se mide**: que del código de un agente «nadie responde».
- **Caduca pronto.** Las fuentes sobre agentes son de 2025 y 2026, casi todas preprints, y el uso del historial cambia de un modelo a otro.
- Lo que la literatura muestre en general no sustituye a comprobarlo en el flujo de la persona.

## Verdict

**Status**: Partially Supported
**Confidence**: Low

**Summary**: El mecanismo existe: con un commit por tarea, el proposal es alcanzable desde cada línea de código aunque se archive, y un agente lo recorre si una instrucción explícita le nombra los comandos, no por su cuenta. La intención que se recupera por ese camino vale lo que valió la revisión: el why revisado es la única fuente del porqué, pero conserva la intención que la persona asumió al leer, y el what solo acota lo no decidido si es concreto y se compara con el código. Las dos revisiones son raras en la práctica. La diferencia con el código humano es de grado y, meses después, pequeña.

**Por afirmación**:

| | Veredicto | Confianza | Por qué |
|---|---|---|---|
| A | Parcialmente apoyada | Baja | El agente deja más código redundante y más comportamiento que el humano en los parches; pero el código humano también acumula restos, y mantener código hecho con asistentes no cuesta más. Nadie ha medido si se distingue lo deliberado de lo accidental. |
| B-why | Parcialmente apoyada | Baja | No hay otra fuente fiable del porqué que la persona, y su revisión detecta desviaciones gruesas; pero lo que aprueba incluye lo que adopta al leer, y casi nunca se revisa entero. |
| B-what | Parcialmente apoyada | Baja | Un qué concreto y validado duplica la capacidad de distinguir el código correcto (84 % frente a 40 %); pero su presencia sola no acota nada, se equivoca en los casos límite y revisar planes con fallos rara vez los corrige. |
| C | Parcialmente apoyada | Baja | La diferencia es de grado y está en el código reciente: quien usó un agente no sabe qué hace su código desde el primer día, mientras el autor humano olvida en uno o dos meses. En el momento de la thesis queda sobre todo la diferencia de A. |
| D | **Nivel 2**: llega con una instrucción explícita | Baja | El camino existe y es atómico en las dos versiones. Sin instrucción, solo algunos modelos tocan el historial, y para otra cosa; con una instrucción imperativa que nombra los comandos, lo recorren. Cae si la planificación no se versiona o el historial está incompleto. |

**Qué revisión hace falta para que la thesis se cumpla**: la del why, hecha por quien encargó el cambio, para que el porqué sea suyo; y la del what, con escenarios concretos comparados con el código, para reconocer lo no decidido. Sin la primera, el proposal es texto plausible; sin la segunda, no hay con qué distinguir lo que el agente añadió.

**Strongest supporting evidence**: el camino comprobado en OpenSpec 1.17.0 y 2.3.0 ([premisa](../../raw/notes/2026-12-08-premisa-historial-git-openspec.md)); el qué validado que pasa del 40 % al 84 % ([Fakhoury et al.](../../raw/papers/2026-12-08-fakhoury-ticoder-test-driven-intent.md)); quien usa un agente no reconoce su código ([Balepur et al.](../../raw/papers/2026-12-08-balepur-impaired-programming-agents.md)); la instrucción que dispara el uso del historial ([Gupta et al.](../../raw/papers/2026-12-08-gupta-dissecting-agent-trajectories-git.md)).

**Strongest opposing evidence**: mantener código hecho con IA no cuesta más ([Borg et al.](../../raw/papers/2026-12-08-borg-echoes-of-ai-maintainability.md)); la revisión que adopta lo que el LLM añade ([Mircea et al.](../../raw/papers/2026-12-08-mircea-llm-revisions-stakeholder-intent.md)); los planes con fallos que se dan por buenos ([He et al.](../../raw/papers/2026-12-08-he-plan-then-execute.md)); la especificación que no acota nada ([Hill](../../raw/papers/2026-12-08-hill-spec-artifacts-no-defect-reduction.md)).

**What would change this verdict**:

- Un experimento en que personas o agentes modifiquen, meses después, código de agente y código humano, con y sin el proposal, midiendo si rompen lo deliberado o conservan lo accidental.
- Una medición con agentes en sesión nueva de si recorren `git blame` → proposal solos, con una instrucción en `AGENTS.md` o con una skill que lo haga por ellos.
- Una medición con desarrolladores de qué detectan al revisar el why y el what de un proposal generado, con fallos sembrados en cada uno.
- Probar el camino en el flujo de la persona: con su `AGENTS.md`, sus modelos y un cambio archivado de verdad.

**Buscado y no encontrado**: ningún estudio de inspección de requisitos que separe los defectos de justificación de los de comportamiento; ningún estudio de especificaciones generadas que distinga el porqué del qué; ningún experimento de revisión de código con y sin especificación que mida si se detecta lo no pedido; ninguna medición del uso de `git blame` o `git log` sobre el pasado por agentes; ningún experimento con y sin instrucción de buscar el porqué en el historial.

**Suggested follow-up theses**:

- Un agente en sesión nueva recorre el camino del código al proposal solo si una instrucción le nombra los comandos o el arnés lo hace por él.
- Revisar el what con escenarios concretos detecta lo que el agente añadió; revisar el why no separa la intención previa de la adoptada.
- La ventaja de registrar la intención con código de agente se concentra en el código reciente.
