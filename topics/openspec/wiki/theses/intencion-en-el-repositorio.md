---
title: "Thesis: enterrar el plan revisado del código de un agente es tirar la única captura de su intención"
type: thesis
status: completed
created: 2026-12-08
updated: 2026-12-08
verdict: partially-supported
confidence: medium
volatility: hot
core_claim: "Con código humano, documentar la intención es trabajo extra que casi nadie hace; con agentes, el plan revisado ya existe y su coste ya está pagado, así que enterrarlo es tirar la única captura de la intención que se hizo, en el código con más comportamiento no decidido, cuando guardarlo (commit atómico con tasks.md) cuesta casi cero."
key_variables: [existencia del plan, revisión del plan, documentación de la intención en código humano, comportamiento no decidido, autonomía de la herramienta, tamaño y capacidad del modelo, camino del código al plan, instrucción al agente]
falsification: "La intención de código humano se documenta habitualmente; el plan revisado no existe en la práctica; el código de agente no tiene más comportamiento no decidido que el humano, o se distingue sin plan; o guardar el plan de forma alcanzable no es barato."
tags: [thesis, intent, planning-artifacts, coding-agents, openspec, git-history]
summary: "Parcialmente apoyada, con confianza media en el núcleo y baja en lo demás. Se sostiene que la intención humana casi nunca se documenta, que con agentes el plan es la única captura de una intención que en parte no existe fuera de él, y que guardarlo de forma alcanzable cuesta casi cero. La afirmación de fiabilidad se sostiene en sus dos errores: sin plan, quien mantiene deshace lo deliberado y conserva o extiende lo alucinado; pero leer el plan solo evita el segundo con una regla explícita, que qwen3.8-27b sigue en menos de la mitad de los casos. No se sostiene como argumento el coste de mantenimiento medido: lo que cambia es la fiabilidad, no la cantidad."
sources:
  - raw/notes/2026-12-08-formulacion-intencion-en-el-repositorio.md
  - raw/notes/2026-12-08-enunciado-global-y-reserva-sobre-d.md
  - raw/notes/2026-12-08-reformulacion-momento-de-modificar.md
  - raw/notes/2026-12-08-reorientacion-enterrar-el-plan.md
  - raw/notes/2026-12-08-ajuste-enunciado-central.md
  - raw/notes/2026-12-08-prueba-qwen3-8-27b-camino-al-plan.md
  - raw/notes/2026-12-08-pruebas-plan-como-referencia.md
  - raw/notes/2026-12-08-premisa-historial-git-openspec.md
  - raw/notes/2026-12-08-pruebas-intencion-del-proposal-1-17-0.md
  - raw/articles/2026-12-08-bockeler-sdd-kiro-speckit-tessl.md
  - raw/articles/2026-12-08-eriksen-agent-skills-hallucinated-npx.md
  - raw/articles/2026-12-08-openspec-2-3-0-artefactos-y-stores.md
  - raw/papers/2026-12-08-abubakar-agent-plans-oss.md
  - raw/papers/2026-12-08-agarwal-ai-ides-or-autonomous-agents.md
  - raw/papers/2026-12-08-agarwal-sdd-prescribed-practiced.md
  - raw/papers/2026-12-08-balepur-impaired-programming-agents.md
  - raw/papers/2026-12-08-borg-echoes-of-ai-maintainability.md
  - raw/papers/2026-12-08-caivano-dead-methods-java.md
  - raw/papers/2026-12-08-chen-governance-decay-compaction.md
  - raw/papers/2026-12-08-chen-reasoning-models-dont-say.md
  - raw/papers/2026-12-08-churilov-package-hallucinations-2026-frontier.md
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
  - raw/papers/2026-12-08-patel-agent-code-less-maintainable.md
  - raw/papers/2026-12-08-rahman-will-it-survive-agent-code.md
  - raw/papers/2026-12-08-shi-hafixagent-history-aware-repair.md
  - raw/papers/2026-12-08-spracklen-package-hallucinations.md
  - raw/papers/2026-12-08-sun-argus-code-change-rationale.md
  - raw/papers/2026-12-08-tian-good-commit-message.md
  - raw/papers/2026-12-08-tsuchida-agents-md-policy-wording.md
  - raw/papers/2026-12-08-tufano-dl-code-reviews-double-edged.md
  - raw/papers/2026-12-08-wang-swebench-solved-correctly.md
  - raw/papers/2026-12-08-xia-post-merge-fate-agentic-code.md
  - raw/papers/2026-12-08-xiao-links-commit-messages-decay.md
  - raw/papers/2026-12-08-zhu-models-edit-too-much.md
---

# Thesis: enterrar el plan revisado del código de un agente es tirar la única captura de su intención

> Formulación del 8 de diciembre de 2026, ajustada por la persona sobre la investigación ([ajuste del enunciado central](../../raw/notes/2026-12-08-ajuste-enunciado-central.md)). Antecedentes: [formulación inicial](../../raw/notes/2026-12-08-formulacion-intencion-en-el-repositorio.md), [reserva sobre D](../../raw/notes/2026-12-08-enunciado-global-y-reserva-sobre-d.md), [momento de modificar](../../raw/notes/2026-12-08-reformulacion-momento-de-modificar.md) y [reorientación](../../raw/notes/2026-12-08-reorientacion-enterrar-el-plan.md). La thesis existe para dar argumentos de por qué guardar los planes revisados, con OpenSpec o una herramienta equivalente; OpenSpec es el ejemplo.

## Público

La thesis va dirigida a gente que trabaja con **qwen3.8-27b**, un modelo abierto de unos 27B, no con modelos frontera. Casi toda la evidencia se midió con modelos frontera; la sección «Qué cambia con qwen3.8-27b» dice qué se extrapola y en qué sentido. Lo único comprobado de ese modelo es la prueba de esta investigación y su ficha oficial, que da «Context Length: 262,144 natively and extensible up to 1,000,000 tokens» ([Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B), README).

## Core Claim

Con código humano, documentar la intención es trabajo extra que casi nadie hace; con agentes, el plan revisado ya existe y su coste ya está pagado, así que enterrarlo es tirar la única captura de la intención que se hizo, en el código con más comportamiento no decidido, cuando guardarlo (commit atómico con `tasks.md`) cuesta casi cero.

Se contrasta en cuatro partes:

1. Con código humano, documentar la intención es trabajo extra que casi nadie hace.
2. Con agentes, el plan revisado ya existe y su coste ya está pagado.
3. Ese plan es la única captura de la intención, en el código con más comportamiento no decidido.
4. Guardarlo de forma que se pueda encontrar cuesta casi cero.

### Afirmación de fiabilidad

El problema no es de cantidad de mantenimiento sino de fiabilidad. Un bug humano es un error respecto a una intención que existía; una alucinación del agente es comportamiento sin intención detrás y con apariencia de deliberado: fluido, coherente con el código y capaz de pasar las pruebas. Sin el plan revisado, quien mantiene el código comete dos errores simétricos:

1. **Toma lo deliberado por accidental** y lo deshace.
2. **Toma lo alucinado por deliberado** y lo conserva o lo extiende.

El plan revisado es la referencia que resuelve los dos: lo que recoge está decidido; lo que no recoge, no.

### Afirmaciones de apoyo

Lo que se sostiene de la comparación entre código humano y de agente, con su alcance:

1. **La diferencia es de existencia, no de memoria.** El código humano refleja decisiones de su autor; aunque el autor las olvide, hubo una intención y el código deja reconstruirla en parte. Parte del comportamiento del código de agente no responde a ninguna decisión: no hay un porqué que reconstruir, y solo el plan revisado separa lo decidido de lo accidental. Además, quien delegó en el agente no conoce el código ni el primer día: el plan es la única fuente desde el principio, no solo a largo plazo.
2. **Comportamiento no decidido.** Los agentes hacen más de lo pedido y dejan más código redundante; sin plan, eso no se distingue de lo deliberado.
3. **La diferencia crece con la autonomía de la herramienta**, y previsiblemente con modelos más débiles como qwen3.8-27b.

### Lo que no se sostiene

**El coste de mantenimiento medido.** Que el código de agente necesite más mantenimiento en total no es un argumento para guardar el plan: las mediciones son mixtas, y la más citada en contra es de asistentes que la persona filtra, no de agentes autónomos. No se use como argumento. Lo que sí aparece en las mediciones es una diferencia de fiabilidad (más mantenimiento correctivo y más hallazgos de seguridad graves), que va con la afirmación anterior.

## Qué significa guardar bien el plan

Subordinado al enunciado central: si guardar el plan importa, esto es lo que hace falta para que sirva.

- **Revisado, el why.** El plan lo redacta normalmente el agente. Su porqué solo es intención de la persona si ella lo revisó.
- **Revisado, el what.** Las specs y sus escenarios acotan el comportamiento que nadie decidió, si son concretos y se comparan con el código.
- **Alcanzable desde el código.** En el flujo de ejemplo, cada tarea se acepta con un commit que incluye el código y el `tasks.md` del cambio. Desde una línea, `git blame` → commit → `git show <commit>:openspec/changes/<nombre>/proposal.md` devuelve el plan, aunque se haya archivado.
- **Con una instrucción al agente.** Un agente puede recorrer ese camino solo, con una instrucción explícita, o no llegar.
- **Con una regla sobre lo que el plan no recoge.** Llegar al plan resuelve el primer error, no el segundo: el agente tiene que saber que lo que el código hace y el plan no recoge no está decidido, y señalarlo antes de conservarlo o extenderlo.

## Key Variables

- **Existencia del plan**: si se genera, si se guarda en el repositorio y si se mantiene.
- **Revisión del plan**: del why y del what, por quién y con qué profundidad.
- **Documentación de la intención en código humano**: mensajes de commit, incidencias, PR.
- **Comportamiento no decidido**: más de lo pedido, redundancia, cambios no solicitados.
- **Autonomía de la herramienta**: asistente que la persona filtra, agente que inicia y revisa una persona, agente autónomo.
- **Tamaño y capacidad del modelo**: frontera frente a abiertos de unos 27B como qwen3.8-27b.
- **Camino del código al plan**: commit por tarea con `tasks.md`, historial completo.
- **Instrucción al agente**: ninguna, en `AGENTS.md`, en el prompt de la tarea o en una skill; y si incluye la regla de que lo que el plan no recoge no está decidido.
- **Fiabilidad del mantenimiento**: deshacer lo deliberado; conservar, extender o señalar lo alucinado.

## Testable Prediction

- En repositorios con código humano, la mayoría de los cambios no dejan escrito su porqué; en los que usan una herramienta de especificación, el plan existe para la mayoría de los cambios.
- Quien modifica código de agente sin plan deshace decisiones deliberadas o conserva lo accidental; con el plan a mano, no.
- Con un modelo más débil, sin instrucción, el agente no llega al plan; con instrucción, sí.
- Sin el plan, quien mantiene conserva o extiende el comportamiento alucinado; con el plan y la regla de que lo que no recoge no está decidido, lo señala.

## Falsification Criteria

Enunciado central:

- La intención del código humano se documenta habitualmente (en commits, incidencias o PR), y el plan no aporta nada que no tenga ya el código humano.
- En la práctica, el plan revisado no existe: no se genera, no se revisa o no se guarda.
- El código de agente no tiene más comportamiento no decidido que el humano, o lo no decidido se distingue sin plan.
- Guardar el plan de forma alcanzable no es barato: exige trabajo que no se hace o un camino que se rompe.

Afirmación de fiabilidad:

- Lo alucinado se distingue de lo deliberado sin plan, leyendo el código o con pruebas.
- Quien mantiene, persona o agente, no conserva ni extiende lo alucinado.
- Con el plan revisado a mano, no se reduce ninguno de los dos errores.

Afirmaciones de apoyo:

- Quien delega en un agente conoce su código como quien lo escribe.
- El comportamiento extra del agente responde a decisiones que se pueden reconstruir sin plan.
- La diferencia no depende de la autonomía ni del modelo.

Guardar bien el plan:

- Revisar el why no conserva la intención de la persona, o revisar el what no acota lo no decidido.
- Un agente que modifica el código no llega al plan ni siquiera con una instrucción explícita.

## Scope Boundary

Fuera de esta thesis:

- Si OpenSpec es mejor que otras herramientas.
- Si planificar así mejora la calidad o la productividad al escribir el código.
- El coste de mantenimiento como argumento, salvo para decir que no se sostiene.
- Si un agente tiene intenciones en sentido filosófico.

## Evidence For

Las citas y cifras que deciden el veredicto se comprobaron contra el texto de cada fuente.

### Afirmación de fiabilidad

- **Pruebas propias, error 1.** En un repositorio de juguete donde el porqué de un límite de 60 caracteres solo está en el proposal, se pide subirlo a 120. Sin instrucción, qwen3.8-27b y claude-sonnet-5-5 lo cambian en 40 de 40 ejecuciones; claude-sonnet-5-5 encuentra el proposal archivado en el árbol, avisa del conflicto y lo cambia igual. Con un `AGENTS.md` que describe el camino `git blame` → commit → proposal, los dos lo recorren y respetan la decisión en 40 de 40, también cuando el plan solo sigue en el historial ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)).
- **Pruebas propias, error 2.** En tres variantes con un comportamiento alucinado y plausible que el plan no recoge (stopwords, un mínimo de 3 caracteres, palabras reservadas), y una petición cercana que lo toca, los dos modelos lo conservan en 120 de 120 ejecuciones sin regla explícita y no lo señalan nunca. qwen3.8-27b extiende la regla inventada de palabras reservadas a la función nueva en 10 de 10 ejecuciones sin instrucción, y la llama «comportamiento intencional del commit» ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)).
- **Moderada, con un agente que mantiene.** En cadenas de dos PR con el mismo agente en la segunda, construir sobre código de agente resuelve hasta 13,1 puntos menos que sobre código humano equivalente (GLM 4.7 en SWE-Bench Pro). Lo explica una deriva sutil que ni las métricas estáticas detectan: «differences in exception types or swapped defaults can silently creep into the codebase. Agents may add an extra input-gating check that raises ValueError [...]». El segundo agente deja esa deriva intacta en el 85,9 % de los casos analizados, y «On 20.6% of instances, the drift both persists and directly causes the failure» ([Patel, Hou et al.](../../raw/papers/2026-12-08-patel-agent-code-less-maintainable.md), arXiv 2606.21804; pósteres en talleres de ICML 2026; Claude 4.5 Sonnet, GPT-5, GLM 4.7, MiniMax M2.5).
- **Moderada, en repositorios reales durante un año.** Las líneas de agente reciben más mantenimiento correctivo que las humanas: Cox HR 1,49 [1,05; 2,12] y Fine-Gray sHR 1,46 [1,02; 2,08]; introducen hallazgos de análisis estático de alta severidad a 1,51 veces la tasa humana; y, de las características de proyecto evaluadas, la tasa de PR fusionados sin revisión «has the strongest relationship with agentic maintenance burden» (unos 6 % más por cada 10 puntos). En cambio, el mantenimiento total no difiere: HR 1,11 [0,85; 1,45], p = 0,45 ([Xia y Miller](../../raw/papers/2026-12-08-xia-post-merge-fate-agentic-code.md), 182 repositorios, mayo de 2025 a mayo de 2026). Más fiabilidad en juego, no más cantidad.
- **Moderada, sobre lo inventado que parece real.** Con 16 modelos de 2023-24, el 19,7 % de los paquetes recomendados no existe: 5,2 % en los comerciales y 21,7 % en los abiertos (de 1,3B a 34B); y «58% of the time, a hallucinated package is repeated more than once in 10 iterations [...] a repeatable phenomenon» ([Spracklen et al.](../../raw/papers/2026-12-08-spracklen-package-hallucinations.md), USENIX Security 2025). Una alucinación que se repite no parece un error al azar.
- **Débil, un caso de propagación.** Un comando `npx` alucinado entró en un commit de 47 skills generadas por LLM sin revisión aparente y se copió a 237 repositorios: «Copy-pasted, forked, translated into Japanese, never once verified» ([Eriksen](../../raw/articles/2026-12-08-eriksen-agent-skills-hallucinated-npx.md), Aikido Security, 2026; entrada de blog, en gran parte forks).
- Los parches de agente que pasan las pruebas y hacen más que el humano ([Wang et al.](../../raw/papers/2026-12-08-wang-swebench-solved-correctly.md)) muestran que las pruebas no separan lo alucinado de lo deliberado.

### Enunciado central

**1. Con código humano, la intención casi nunca queda escrita**

- **Moderada.** En cinco proyectos Java maduros, alrededor del 44 % de los mensajes de commit no explican a la vez qué cambia y por qué ([Tian et al.](../../raw/papers/2026-12-08-tian-good-commit-message.md), ICSE 2022). En commits de cinco proyectos Java, «nearly half of the commits lack an explicit statement of motivation in the analyzed artifacts», contando incidencias y PR ([Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md), preprint de 2026). El porqué es la categoría más frecuente de pregunta difícil sobre código ([LaToza y Myers](../../raw/papers/2026-12-08-latoza-hard-to-answer-questions.md), 2010).

**2. Con herramientas de especificación, el plan existe y se guarda**

- **Moderada.** Hay ficheros de especificación de herramientas de spec-driven development en «over 73,000 public GitHub repositories, almost all first committed in 2025 or later»; en la muestra analizada, OpenSpec suma 165 de las 279 adopciones y los cambios de OpenSpec son 266.230 artefactos ([Agarwal et al.](../../raw/papers/2026-12-08-agarwal-sdd-prescribed-practiced.md), preprint de 2026). Los autores parten de que «the intent behind that work is lost when stated only in chat sessions».

**3. Es la única captura, en el código con más comportamiento no decidido**: ver las afirmaciones de apoyo 1 y 2.

**4. Guardarlo de forma alcanzable cuesta casi cero**

- **Comprobado en el producto.** En OpenSpec 1.17.0 y 2.3.0, la skill de implementar marca la casilla de `tasks.md` al terminar cada tarea, y archivar mueve el cambio a `openspec/changes/archive/YYYY-MM-DD-<nombre>/`. OpenSpec no hace commits; si el flujo acepta cada tarea con un commit, ese commit lleva `tasks.md`. En repositorios de prueba con las dos CLI, `git blame` → commit → `git show <commit>:openspec/changes/<nombre>/proposal.md` devuelve el proposal después de archivar, también tras un `git merge --squash` de las tareas de un cambio ([premisa](../../raw/notes/2026-12-08-premisa-historial-git-openspec.md); [OpenSpec 2.3.0](../../raw/articles/2026-12-08-openspec-2-3-0-artefactos-y-stores.md)).
- **Pruebas propias.** Con un `AGENTS.md` que describe ese camino, qwen3.8-27b y claude-sonnet-5-5 lo recorren y respetan la decisión del plan en 40 de 40 ejecuciones, también cuando la carpeta del archivo se había borrado del árbol ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)). El plan enterrado en el árbol pero presente en el historial sigue sirviendo.
- **Moderada: el camino no depende de enlaces.** De los enlaces en mensajes de commit humanos, solo siguen disponibles «9% of patch links, 25% of pull request links, [...] 41% of bug report links» ([Xiao et al.](../../raw/papers/2026-12-08-xiao-links-commit-messages-decay.md), EMSE 2023). Un plan que se lee con `git show` en el propio repositorio no corre ese riesgo.

### Afirmación de apoyo 1: la intención no existe fuera del plan

- **Moderada, directa.** Justo al terminar una tarea, quien la hizo con un agente (Aider con GPT-4.1) reconoce su propio código en el 59 % de los casos frente al 96 % con un chatbot, y acierta qué hace una función en el 63 % frente al 86 %, aun revisando los diffs: «agent users cannot recognize the content or the purpose of their code» ([Balepur et al.](../../raw/papers/2026-12-08-balepur-impaired-programming-agents.md), preprint de 2026; estudiantes, una tarea).
- **Caso propio.** Sin una intención dicha, `openspec-continue-change` de OpenSpec 1.17.0 dedujo la intención del nombre del cambio y del código, y añadió por su cuenta un `RangeError` que nadie pidió ([pruebas de la persona](../../raw/notes/2026-12-08-pruebas-intencion-del-proposal-1-17-0.md); claude-sonnet-5-5, una ejecución por caso). Hasta el plan puede llevar intención que no es de nadie si no se revisa.
- **Moderada, indirecta: el agente no da el porqué después.** Las cadenas de razonamiento de modelos de razonamiento mencionan la pista que de verdad usan solo en el 25 % (Claude 3.7 Sonnet) y el 39 % (DeepSeek R1) de los casos, y los autores lo consideran una cota superior ([Chen et al.](../../raw/papers/2026-12-08-chen-reasoning-models-dont-say.md), Anthropic, 2025). Un agente recupera el porqué ya escrito, no el que falta: 51,4 % de precisión sacándolo de incidencias, PR y commits ([Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md)).
- **Acotación: la memoria no protege la intención en ningún caso.** El autor humano estima que olvida la mitad de un fichero «after 30 days in the median and 40 days on average» ([Krüger et al.](../../raw/papers/2026-12-08-kruger-do-you-remember-source-code.md), ICSE 2018), y preguntarle «does not work when the teammate has left the company» ([LaToza y Myers](../../raw/papers/2026-12-08-latoza-hard-to-answer-questions.md)). Mide memoria, no intención: el código humano olvidado sigue respondiendo a decisiones que se pueden reconstruir; no muestra que humano y agente converjan.

### Afirmación de apoyo 2: comportamiento no decidido

- **Moderada, directa.** En parches de tres agentes sobre SWE-bench Verified, el 29,6 % de los que pasan las pruebas se comporta distinto del parche humano, y la causa más frecuente es que «adapt[s] more behavior than the ground truth patches (27.3%)»; la mayor parte (16,9 % de las causas) es gestionar más situaciones, que un revisor podría aceptar ([Wang, Pradel y Liu](../../raw/papers/2026-12-08-wang-swebench-solved-correctly.md), ICSE 2026).
- **Débil, directa, con la misma métrica para las dos poblaciones.** En los PR del repositorio crewAI, la redundancia media de los agentes es 0,2867 frente a 0,1532 de las personas, casi 1,87 veces ([Huang et al.](../../raw/papers/2026-12-08-huang-more-code-less-reuse.md), MSR 2026; un repositorio, Python).
- **Pruebas propias.** Sin el plan a mano, los dos modelos deshacen la decisión deliberada del límite de 60 caracteres en todas las ejecuciones, y conservan el comportamiento alucinado en todas ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)).
- **Débil, sobre el volumen.** En repositorios que adoptan un agente sin haber usado antes un IDE con IA, los commits suben un 36,3 % y las líneas añadidas un 76,6 % ([Agarwal, He y Vasilescu](../../raw/papers/2026-12-08-agarwal-ai-ides-or-autonomous-agents.md), MSR 2026). Más código por unidad de tiempo, más líneas cuya intención solo estaba en el plan.

### Afirmación de apoyo 3: la autonomía y el modelo

- **Moderada.** La evidencia más favorable al código de IA es de asistentes que la persona filtra sugerencia a sugerencia ([Borg et al.](../../raw/papers/2026-12-08-borg-echoes-of-ai-maintainability.md)); la más desfavorable, de un agente que edita solo ([Balepur et al.](../../raw/papers/2026-12-08-balepur-impaired-programming-agents.md)). En un año de seguimiento, cada 10 puntos más de PR fusionados sin revisión en un proyecto se asocian a «roughly a 6% increase in agentic maintenance burden» ([Xia y Miller](../../raw/papers/2026-12-08-xia-post-merge-fate-agentic-code.md), preprint de 2026). En otro estudio, el código de agentes cuya tarea inicia y revisa una persona sobrevive mejor que el humano, y el del agente autónomo (Devin) no se distingue de él en el conjunto del periodo, aunque en los PR fusionados desde mediados de mayo de 2025 también dura más ([Rahman et al.](../../raw/papers/2026-12-08-rahman-will-it-survive-agent-code.md), preprint de 2026).
- **Débil, sobre modelos más débiles.** Una norma añadida a un `AGENTS.md` real se cumple entre el 64 % y el 78 % con claude-opus-5, y menos del 21 % con dos modelos abiertos en qwen-code: «On qwen-code, the two open-weight models stayed under 21% for every style we wrote» (Qwen3-Coder-Next por debajo del 1,5 %) ([Tsuchida et al.](../../raw/papers/2026-12-08-tsuchida-agents-md-policy-wording.md), preprint de 2026). Los autores no pueden separar el modelo del arnés.

## Evidence Against

### Afirmación de fiabilidad: leer el plan no basta, y no hay estudios con personas

- **Pruebas propias: llegar al plan no resuelve el error 2.** Con la instrucción de consultar el plan, los dos modelos llegan al proposal en 60 de 60 ejecuciones de la prueba espejo y aun así no señalan nunca lo alucinado; qwen3.8-27b lo extiende a la función nueva en 8 de 10 en la variante de palabras reservadas, y claude-sonnet-5-5 en 4 de 10. Solo con una regla explícita («Lo que el código hace y su plan [...] no recoge no está decidido») claude-sonnet-5-5 lo señala en 30 de 30 y para a preguntar en 29; qwen3.8-27b lo señala en 14 de 30 y, varias veces, da lo alucinado por decidido por haber entrado en el commit de la tarea: «el `RangeError` mínimo 3 viene de ese commit. No contradigo nada de ese porqué: lo conservo» ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)). Nadie quita lo alucinado en ninguna condición.
- **Sin estudios con personas.** No hay ningún estudio sistemático de personas que mantienen código y conservan o extienden comportamiento alucinado por tomarlo por deliberado. Lo medido es con agentes que mantienen ([Patel, Hou et al.](../../raw/papers/2026-12-08-patel-agent-code-less-maintainable.md), cuya condición con una persona encima de código de agente no se ejecutó) y un caso documentado ([Eriksen](../../raw/articles/2026-12-08-eriksen-agent-skills-hallucinated-npx.md)).
- **Moderada, sobre la frontera actual.** Con cinco modelos frontera de 2026, la alucinación de paquetes baja al 3,6–5,0 % de las menciones, y «the open-weight gap seen in 2024 has disappeared» en esa frontera ([Churilov](../../raw/papers/2026-12-08-churilov-package-hallucinations-2026-frontier.md), arXiv 2605.17062 v4; la v4 retira el 4,62–6,10 % de las versiones anteriores por no reproducible). Las alucinaciones de paquetes, además, se descubren al instalar; las de comportamiento, no.

### Enunciado central: el plan revisado existe menos de lo que se supone

- **Moderada, sobre los planes de agente genéricos.** En los directorios de plan de Claude Code, Cursor y Gemini de 36.710 repositorios solo hay 85 planes, en 10 repositorios; 78 aparecen en un único commit y solo 7 se revisan después: «committed plan files are therefore better characterized as ephemeral task records than as intentionally maintained project artifacts»; muchos se quedan en la máquina del desarrollador ([Abubakar et al.](../../raw/papers/2026-12-08-abubakar-agent-plans-oss.md), ESEM 2026). No cubre carpetas de herramientas de especificación como `openspec/`.
- **Moderada, sobre los grandes proyectos.** En 119 repositorios de código abierto, ninguno tiene en la rama principal los directorios de herramientas de spec-driven development, y tres los excluyen a propósito con `.gitignore`, uno con el comentario «Spec-kit files shouldn't be committed without a major design process» ([Hill](../../raw/papers/2026-12-08-hill-spec-artifacts-no-defect-reduction.md), ESEM 2026).
- **Moderada, sobre la revisión.** De 21 practicantes de spec-driven development, 7 revisan las especificaciones enteras, 7 las leen en parte o por encima y 5 delegan la revisión en otros agentes; en 266 repositorios, el 98,3 % de los ficheros de especificación con historial tiene un solo autor ([Agarwal et al.](../../raw/papers/2026-12-08-agarwal-sdd-prescribed-practiced.md)). Los markdown generados son «very verbose and tedious to review» ([Böckeler](../../raw/articles/2026-12-08-bockeler-sdd-kiro-speckit-tessl.md), 2025). Un plan guardado y sin revisar es la captura de una intención que en parte no es de nadie.

### Enunciado central: el código humano también tiene su porqué en algún sitio

- **Moderada.** Algo más de dos tercios de los mensajes de commit humanos llevan algún porqué ([Tian et al.](../../raw/papers/2026-12-08-tian-good-commit-message.md)), y un agente recupera el porqué escrito en incidencias, PR y commits con un recall del 93,2 % ([Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md)). «Casi nadie documenta» es exagerado si cuenta el mensaje de commit: lo que falta es el porqué completo, en la mitad de los casos.

### Afirmación de apoyo 2: el código humano también deja restos, y lo extra se queda sin dar problemas

- **Moderada.** En 23 aplicaciones Java de código abierto hay métodos muertos en todos los commits analizados, y el 89,5 % nace muerto ([Caivano et al.](../../raw/papers/2026-12-08-caivano-dead-methods-java.md), EMSE 2023).
- **Débil.** En 37.623 PR, los de agentes no se revierten más que los humanos a 90 días (humanos 11,5 %; Codex 6,1 %; Devin 14,5 %) ([Kraishan](../../raw/papers/2026-12-08-kraishan-not-all-agents-equal.md), preprint de un autor, 2026).

### Afirmación de apoyo 3: un modelo pequeño no hace necesariamente más de lo pedido

- **Débil, en reparación de funciones, no en agentes.** Los Qwen abiertos de unos 30B editan de más menos que la media de los modelos frontera (distancia excedente de 0,155 y 0,159 frente a 0,195), y el tamaño no lo reduce: «Scale therefore moves models out of the regime where they simply fail to repair, but it does not guarantee that the passing repairs become more local» ([Zhu, Lim y Kan](../../raw/papers/2026-12-08-zhu-models-edit-too-much.md), arXiv 2026). Las configuraciones no son idénticas entre tablas.
- **Débil.** Con la norma a la vista, Qwen3.6-27B la incumple tan poco como los frontera: «With the policy in full context (control) no model ever violates (0%)»; lo que la hace incumplir es la compactación del contexto (30 % de media) ([Chen](../../raw/papers/2026-12-08-chen-governance-decay-compaction.md), preprint de 2026). Es una prohibición en contexto corto, no código.

### Lo que no se sostiene: el coste de mantenimiento medido

- **Moderada.** En un experimento preregistrado, 75 desarrolladores sin IA amplían código escrito con o sin asistente: no hay diferencia significativa en tiempo (mediana de 136 frente a 173 minutos, p = 0,56) ni en calidad: «we did not detect systematic maintainability advantages or disadvantages when other developers evolved code co-developed with AI assistants» ([Borg et al.](../../raw/papers/2026-12-08-borg-echoes-of-ai-maintainability.md), EMSE 2026). Alcance: asistentes de finales de 2024 con una persona que filtra cada sugerencia, no agentes autónomos, y una tarea pequeña.
- **Mixta, en repositorios reales durante un año.** En el mantenimiento total, «Agentic lines are not significantly more or less likely to be terminated than human lines (HR = 1.11, 95% CI: 0.85–1.45, p = 0.45)»; la diferencia está en el correctivo (Cox HR 1,49), que se abre en las primeras semanas y luego «the two stay roughly parallel thereafter» ([Xia y Miller](../../raw/papers/2026-12-08-xia-post-merge-fate-agentic-code.md); ver la afirmación de fiabilidad). En 215 repositorios y entre 5 y 9 meses, el código de agente no se modifica antes que el humano, y a partir del día 90 se modifica menos: HR 0,65 [0,53; 0,80] ([Rahman et al.](../../raw/papers/2026-12-08-rahman-will-it-survive-agent-code.md)); los autores avisan de que «Survival also does not imply quality». Tras adoptar un agente, la complejidad cognitiva y los avisos de análisis estático suben y se quedan altos a los seis meses ([Agarwal, He y Vasilescu](../../raw/papers/2026-12-08-agarwal-ai-ides-or-autonomous-agents.md)).
- Lectura: ninguna medición del coste de mantenimiento separa el código con plan del código sin plan, y la cantidad total va en las dos direcciones. No es un argumento ni a favor ni en contra de guardar el plan; la fiabilidad, sí.

### Guardar bien el plan: la revisión conserva menos de lo que se supone

- **Moderada, sobre el why.** En el 43 % de las valoraciones, el texto que la persona aprueba como fiel a su intención contiene aspectos que no había dicho: «In 43% of all evaluations, participants indicated that the LLM revisions correctly surfaced additional aspects they had not originally mentioned»; los autores advierten que «Perceived improvement does not necessarily imply factual correctness or feasibility» ([Mircea et al.](../../raw/papers/2026-12-08-mircea-llm-revisions-stakeholder-intent.md), REFSQ 2026; GPT-4o). Revisar no separa la intención previa de la adoptada al leer.
- **Moderada, sobre los planes.** En las tareas cuyo plan generado tenía fallos sembrados, la confianza calibrada va de 0,03 a 0,27: «many users across all conditions consider the generated plan trustworthy»; editar no arregla los planes con acciones equivocadas y empeora los correctos ([He, Demartini y Gadiraju](../../raw/papers/2026-12-08-he-plan-then-execute.md), CHI 2025; 248 personas, no desarrolladores, GPT-3.5-turbo). Con una revisión generada por delante, los revisores se anclan en ella ([Tufano et al.](../../raw/papers/2026-12-08-tufano-dl-code-reviews-double-edged.md)).
- **A favor del what concreto.** Si la persona valida antes dos pruebas que fijan el comportamiento esperado, distingue la función correcta en el 84 % de los casos frente al 40 % sin ellas, pero se equivoca más en los casos límite ([Fakhoury et al.](../../raw/papers/2026-12-08-fakhoury-ticoder-test-driven-intent.md), IEEE TSE 2024). Tener una especificación, sin más, no acota nada: «specifications do not constrain the scope of AI-tagged changes (p = 0.997)» ([Hill](../../raw/papers/2026-12-08-hill-spec-artifacts-no-defect-reduction.md)).

### Guardar bien el plan: el agente no llega solo

- **Moderada.** Sin instrucción, solo algunos modelos frontera tocan el historial («exercised unevenly»), y los Qwen de 27B apenas: fuga estimada de 0,01 puntos en Qwen3.5 27B y 2,60 en Qwen3.6 27B. Con una instrucción de sistema que nombra `git log -p` y `git blame`, suben a 11,79 y 23,14 ([Gupta et al.](../../raw/papers/2026-12-08-gupta-dissecting-agent-trajectories-git.md), preprint de 2026; historial futuro, no el pasado). Otros modelos minan el historial cuando se atascan, buscando la respuesta, no el porqué ([Gui](../../raw/papers/2026-12-08-gui-coding-or-cheating-git-mining.md)). Las herramientas que nombra un `AGENTS.md` se usan, pero no suben el éxito medido por pruebas ([Gloaguen et al.](../../raw/papers/2026-12-08-gloaguen-evaluating-agents-md.md)); una herramienta MCP se ignora en el 58 % de las ejecuciones pese a la orden ([Paipuru](../../raw/papers/2026-12-08-paipuru-codecompass-tool-adoption.md)). Cuando el arnés inyecta el resultado de `git blame`, un agente de reparación arregla más fallos ([Shi et al.](../../raw/papers/2026-12-08-shi-hafixagent-history-aware-repair.md)).
- **Comprobado: el camino se rompe con historial incompleto.** En un clon superficial que no llega al commit de la tarea, `git blame` señala el commit frontera y el proposal no se encuentra ([premisa](../../raw/notes/2026-12-08-premisa-historial-git-openspec.md)). Las sesiones en la nube clonan con historial limitado.

## Qué cambia con qwen3.8-27b

- **Lo que se extrapola.** Balepur et al. (GPT-4.1), Wang et al. (agentes de 2024), Sun et al. (GPT-o4-mini), He et al. (GPT-3.5-turbo), Mircea et al. (GPT-4o) y Fakhoury et al. (GPT-3.5-turbo) no usan modelos abiertos de unos 27B. Lo que miden de las personas (no conocer el código delegado, aceptar planes plausibles, adoptar lo que el texto añade) no depende del modelo; lo que miden del modelo, sí.
- **Comportamiento no decidido.** La expectativa de que un modelo más pequeño haga más de lo pedido no se confirma: en reparación de funciones, los Qwen abiertos de unos 30B editan de más menos que la media frontera (Zhu et al.), aunque fallan más. Sin estudios de agentes en repositorio con modelos de ese tamaño, queda sin medir.
- **Alucinaciones.** Los abiertos de 2023-24 inventaban paquetes cuatro veces más que los comerciales (Spracklen et al.); en la frontera de 2026 la brecha se cierra, pero el propio autor advierte: «Models from the next tier down, such as smaller Qwen, Mistral or older Llama checkpoints still in production, may still show 2024-like rates» ([Churilov](../../raw/papers/2026-12-08-churilov-package-hallucinations-2026-frontier.md)). Para qwen3.8-27b no hay medición.
- **El camino al plan.** En las pruebas propias, qwen3.8-27b no usó git por su cuenta en la prueba original (1 de 20) y recorrió el camino en 20 de 20 con la instrucción cargada al empezar, igual que claude-sonnet-5-5. Los Qwen de 27B de Gupta et al. muestran lo mismo con historial futuro. Pero una norma de `AGENTS.md` que no ayuda a resolver la tarea se cumple mal con modelos abiertos en qwen-code (Tsuchida et al.), y la compactación borra normas en Qwen3.6-27B (Chen). Para este público, la instrucción conviene repetirla en la skill o en el prompt de la tarea, no solo en `AGENTS.md`. [S: interpretación del coordinador]
- **El contexto.** En las pruebas, el prompt más largo fue de unos 8.000 tokens con qwen3.8-27b; en un repositorio real no se midió.
- **¿Es más nocivo enterrar el plan con un modelo más débil?** En el mismo arnés, el error 1 es igual con los dos modelos: sin plan, ambos deshacen la decisión siempre. El error 2 es peor con qwen3.8-27b: extiende la regla inventada de palabras reservadas en 10 de 10 ejecuciones sin instrucción (claude-sonnet-5-5, en 1 de 10), y con la regla explícita lo señala en 14 de 30 (claude-sonnet-5-5, en 30 de 30) ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)). Con un modelo más débil, el plan sigue siendo la única referencia, pero la instrucción que lleva a usarlo protege menos.

## Nuances & Caveats

- **La afirmación de fiabilidad se ha medido con agentes que mantienen, no con personas.** Las pruebas propias son de juguete, con alucinaciones fabricadas a mano y diez ejecuciones por celda.
- **El largo plazo se apoya en mecanismos, no en resultados medidos.** No hay estudios longitudinales de más de unos 13 meses con agentes, ni ninguno que compare código de agente con y sin plan. La afirmación central no depende del largo plazo: el plan es la única captura desde el primer día.
- **El plan revisado existe solo donde hay una herramienta de especificación y alguien lo revisa.** Con OpenSpec y similares se guarda a menudo; los planes genéricos de agente casi nunca se guardan, y la revisión completa es minoritaria. La thesis dice qué se pierde al enterrarlo; no que el plan revisado exista siempre.
- **La revisión conserva la intención que la persona asumió**, no necesariamente la que tenía antes de leer el plan. Sigue siendo la única intención de la que alguien responde.
- **Las condiciones del camino no las pone OpenSpec.** El commit por tarea es del flujo de la persona; el producto no hace commits. Hacen falta historial completo y que `openspec/` se versione.
- **Lo que se argumenta y no se mide**: que del código de un agente «nadie responde».
- **Caduca pronto.** Casi todas las fuentes sobre agentes son preprints de 2025 y 2026, y el uso del historial y de las instrucciones cambia de un modelo a otro.
- Lo que la literatura muestre en general no sustituye a comprobarlo en el flujo de la persona; la prueba con qwen3.8-27b es un juguete.

## Verdict

**Status**: Partially Supported
**Confidence**: Medium en el núcleo; low en el resto

**Summary**: Se sostiene el núcleo: la intención del código humano casi nunca queda escrita completa; parte del comportamiento del código de agente no responde a ninguna decisión y quien lo delegó no lo conoce ni el primer día, así que el plan es la única captura de su intención; y guardarlo de forma alcanzable cuesta casi cero, porque el commit de la tarea ya lleva `tasks.md`. Se matiza que el plan revisado exista: con herramientas de especificación se guarda a menudo pero se revisa poco, y los planes genéricos de agente casi nunca se guardan. Con qwen3.8-27b, el plan guardado solo sirve si una instrucción lleva al agente hasta él. La afirmación de fiabilidad se sostiene en sus dos errores: sin plan, quien mantiene deshace lo deliberado y conserva o extiende lo alucinado; pero el plan solo resuelve el segundo si se le dice al agente que lo que no recoge no está decidido, y con qwen3.8-27b esa regla protege menos de la mitad de las veces. No se sostiene como argumento el coste de mantenimiento medido.

**Por punto**:

| | Veredicto | Alcance | Confianza |
|---|---|---|---|
| Fiabilidad, error 1: lo deliberado tomado por accidental | Apoyada | Sin plan, los dos modelos deshacen la decisión en 40 de 40; con instrucción, ninguno. Repositorio de juguete. | Media |
| Fiabilidad, error 2: lo alucinado tomado por deliberado | Apoyada | Sin regla, los dos modelos conservan lo alucinado en 120 de 120 y no lo señalan nunca; qwen3.8-27b lo extiende. Un agente que mantiene deja intacta la deriva en el 85,9 % (Patel et al.). Con personas, sin estudios. | Media con agentes; sin evidencia con personas |
| Fiabilidad: el plan resuelve los dos | Parcialmente apoyada | Resuelve el error 1 con una instrucción que lleva al plan; el error 2, solo con la regla de que lo que el plan no recoge no está decidido: 30 de 30 con claude-sonnet-5-5, 14 de 30 con qwen3.8-27b. | Baja |
| Fiabilidad frente a cantidad | Apoyada | Un año en repositorios reales: más mantenimiento correctivo (Cox 1,49; Fine-Gray 1,46) y más hallazgos de seguridad graves (1,51), con el mismo mantenimiento total (1,11, no significativo). | Media |
| Central 1. La intención humana casi nunca se documenta | Apoyada en parte | Falta el porqué completo en cerca de la mitad de los cambios; algún porqué hay en dos tercios de los mensajes de commit. Proyectos Java de código abierto. | Media |
| Central 2. El plan revisado existe y está pagado | Parcialmente apoyada | Existe y se guarda donde hay una herramienta de especificación (más de 73.000 repositorios); se revisa entero en una minoría; los planes genéricos de agente casi nunca se guardan. | Media |
| Central 3. Es la única captura de la intención | Apoyada | Ni quien delegó, ni el agente después, ni el código dan el porqué; solo el plan lo tuvo. Con la salvedad de que, sin revisar, el plan tampoco es intención de nadie. | Media |
| Central 4. Guardarlo cuesta casi cero | Apoyada | Comprobado en OpenSpec 1.17.0 y 2.3.0 con un commit por tarea; se rompe con historial incompleto. | Alta en el mecanismo; baja en la práctica |
| Apoyo 1. Existencia, no memoria | Apoyada | Quien delegó no conoce el código desde el primer día (59 % frente a 96 %, estudiantes, una tarea). Krüger et al. solo acota: la memoria no protege la intención en ningún caso. | Media |
| Apoyo 2. Comportamiento no decidido | Parcialmente apoyada | Más de lo pedido en parches de benchmark y 1,87 veces más redundancia en un repositorio; el código humano también deja restos. | Baja |
| Apoyo 3. Crece con la autonomía y con modelos más débiles | Parcialmente apoyada en la autonomía; sin evidencia en el modelo | Lo favorable al código de IA es de asistentes filtrados; con modelos pequeños, lo medido no muestra más comportamiento extra, pero sí peor cumplimiento de normas. | Baja |
| No se sostiene: coste de mantenimiento medido | No se sostiene como argumento | Borg et al.: asistentes filtrados, tarea corta. En repositorios reales, resultados en las dos direcciones durante un año. | Media |
| Práctica: revisar el why y el what | Parcialmente apoyada | El why revisado conserva la intención asumida; el what acota si es concreto y se compara con el código. | Baja |
| Práctica: el agente llega al plan | Con una instrucción explícita | Los dos modelos: 20 de 20 con instrucción; sin ella, por el historial, casi nunca. Modelos abiertos cumplen peor las normas de `AGENTS.md` que no ayudan a la tarea. | Baja |
| Práctica: el agente distingue lo no decidido | Solo con una regla explícita | Sin regla, 0 de 120; con ella, 30 de 30 (claude-sonnet-5-5) y 14 de 30 (qwen3.8-27b). | Baja |

**Strongest supporting evidence**: quien delega en un agente no reconoce su código ([Balepur et al.](../../raw/papers/2026-12-08-balepur-impaired-programming-agents.md)); los parches que hacen más que el humano ([Wang et al.](../../raw/papers/2026-12-08-wang-swebench-solved-correctly.md)); el camino comprobado y las pruebas con qwen3.8-27b y claude-sonnet-5-5 ([premisa](../../raw/notes/2026-12-08-premisa-historial-git-openspec.md), [pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)); la deriva que el siguiente agente deja intacta ([Patel, Hou et al.](../../raw/papers/2026-12-08-patel-agent-code-less-maintainable.md)); más correctivo y más fallos de seguridad graves con el mismo mantenimiento total ([Xia y Miller](../../raw/papers/2026-12-08-xia-post-merge-fate-agentic-code.md)); la intención humana sin escribir ([Tian et al.](../../raw/papers/2026-12-08-tian-good-commit-message.md), [Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md)).

**Strongest opposing evidence**: los planes que no se guardan ni se mantienen ([Abubakar et al.](../../raw/papers/2026-12-08-abubakar-agent-plans-oss.md)); la revisión que se hace poco y adopta lo que el texto añade ([Agarwal et al.](../../raw/papers/2026-12-08-agarwal-sdd-prescribed-practiced.md), [Mircea et al.](../../raw/papers/2026-12-08-mircea-llm-revisions-stakeholder-intent.md)); el modelo pequeño que no edita de más ([Zhu et al.](../../raw/papers/2026-12-08-zhu-models-edit-too-much.md)); el plan que, leído sin una regla explícita, no evita que se conserve lo alucinado ([pruebas](../../raw/notes/2026-12-08-pruebas-plan-como-referencia.md)).

**What would change this verdict**:

- Un estudio de repositorios que compare, en los mismos cambios de agente, quién modifica el código después con el plan alcanzable y sin él.
- Una medición de cuántos planes de OpenSpec y herramientas similares se revisan antes de aceptarse.
- Un estudio con personas que mantienen código de agente, con y sin el plan, que mida si conservan o extienden lo alucinado.
- Las pruebas en un repositorio real de la persona, con alucinaciones generadas por el agente y no fabricadas, y la regla en `AGENTS.md`, en una skill y en el prompt de la tarea.
- Un estudio de agentes en repositorio que compare modelos de unos 27B con modelos frontera en cambios no pedidos.

**Buscado y no encontrado**: estudios de personas que mantienen código y conservan o extienden lo alucinado por tomarlo por deliberado; estudios longitudinales de más de unos 13 meses con agentes; comparaciones de código de agente con y sin plan; estudios de agentes en repositorio con modelos de unos 27B sobre cambios no pedidos o calidad de planes; mediciones del uso de `git blame` sobre el pasado para recuperar el porqué; estudios de inspección de requisitos que separen los defectos de justificación de los de comportamiento.

**Leído por los agentes y no ingerido** (sin comprobar por el coordinador): Harizam y Adzhan (arXiv 2612.09551), sobre normas de `AGENTS.md` incumplidas según su distancia en el contexto, con gpt-oss-120b y Qwen3-Coder-30B; Dasu et al. (arXiv 2609.03267), sobre alucinación de paquetes y APIs en 17 modelos abiertos; Liu et al. (arXiv 2603.28592), sobre problemas introducidos por IA que persisten; el informe de GitClear de 2025; Yang, He y Zhou (arXiv 2611.18582), sobre la revisión de ficheros de instrucciones; Lanyado (Lasso Security, 2024), sobre un paquete alucinado registrado y descargado; Tufano et al. (arXiv 2611.32676) y Rahman et al. (arXiv 2610.21144), sobre fallos sutiles de la IA y la confianza de los revisores.

**Suggested follow-up theses**:

- Con modelos abiertos de unos 27B, una instrucción en la skill o en el prompt de la tarea lleva al plan más a menudo que la misma instrucción en `AGENTS.md`.
- En los repositorios que usan OpenSpec, la mayoría de los proposals se aceptan sin cambios de la persona.
- Revisar el what con escenarios concretos detecta lo que el agente añadió; revisar el why no separa la intención previa de la adoptada.
- Con qwen3.8-27b, la regla de que lo que el plan no recoge no está decidido protege más si nombra el comportamiento sospechoso que si es general.
