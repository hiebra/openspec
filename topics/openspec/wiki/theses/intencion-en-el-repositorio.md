---
title: "Thesis: la intención del código de un agente solo se conserva registrada, revisada y guardada en el mismo repositorio"
type: thesis
status: completed
created: 2026-12-08
updated: 2026-12-08
verdict: partially-supported
confidence: low
volatility: hot
core_claim: "La intención que hay detrás del código generado por un agente no se puede reconstruir a partir del código: solo se puede contar con la que quedó escrita en la planificación acordada con la persona, revisada por ella y guardada en el mismo repositorio que el código; por eso registrarla, revisarla y guardarla ahí es mucho más importante con código de agente que con código humano."
key_variables: [autor del código, código sin motivo, recursos para recuperar la intención sin registro, revisión del plan, lugar donde se guarda el plan, quién toca el código después, modelo y versión]
falsification: "El código sin motivo es igual de frecuente en proyectos humanos o raro en el código de agente que llega a quedarse; la intención se recupera igual de bien sin registro; revisar el plan no detecta lo que nadie decidió; u otro sitio distinto del repositorio la conserva igual de bien, ligada a la versión y al alcance del siguiente agente."
tags: [thesis, intent, planning-artifacts, coding-agents, openspec]
summary: "Parcialmente apoyada, con confianza baja. Se sostiene la mitad que habla del agente: lo no pedido pasa las pruebas y se queda, sus explicaciones no son fiables y ningún agente reconstruye el porqué que no se escribió. Se debilita la comparación con el código humano: también está lleno de restos sin motivo y su porqué también cuesta recuperarlo, así que la diferencia es de grado, no de clase. D queda en el nivel 2: el repositorio es el sitio más fiable, pero no el único que sirve. Que la revisión del plan funcione está sin medir."
sources:
  - raw/notes/2026-12-08-formulacion-intencion-en-el-repositorio.md
  - raw/notes/2026-12-08-enunciado-global-y-reserva-sobre-d.md
  - raw/articles/2026-12-08-openspec-2-3-0-artefactos-y-stores.md
  - raw/papers/2026-12-08-caivano-dead-methods-java.md
  - raw/papers/2026-12-08-huang-more-code-less-reuse.md
  - raw/papers/2026-12-08-wang-swebench-solved-correctly.md
  - raw/papers/2026-12-08-kraishan-not-all-agents-equal.md
  - raw/papers/2026-12-08-latoza-hard-to-answer-questions.md
  - raw/papers/2026-12-08-turpin-unfaithful-cot.md
  - raw/papers/2026-12-08-chen-reasoning-models-dont-say.md
  - raw/papers/2026-12-08-sun-argus-code-change-rationale.md
  - raw/papers/2026-12-08-tufano-dl-code-reviews-double-edged.md
  - raw/papers/2026-12-08-tian-good-commit-message.md
  - raw/papers/2026-12-08-chatlatanagulchai-agent-readmes.md
  - raw/articles/2026-12-08-bockeler-sdd-kiro-speckit-tessl.md
---

# Thesis: la intención del código de un agente solo se conserva registrada, revisada y guardada en el mismo repositorio

> Formulación acordada con la persona el 8 de diciembre de 2026, afirmación por afirmación: [nota de la sesión](../../raw/notes/2026-12-08-formulacion-intencion-en-el-repositorio.md). La nota recoge también el diseño reducido de la investigación. El visto bueno al enunciado global y la reserva de la persona sobre D están en una [segunda nota](../../raw/notes/2026-12-08-enunciado-global-y-reserva-sobre-d.md). OpenSpec es la herramienta de ejemplo. Investigada el mismo día en una sola ronda: tres agentes de búsqueda, uno por pregunta, y 13 fuentes, con las citas decisivas comprobadas contra el texto. Veredicto por afirmación y global al final.

## Core Claim

La intención que hay detrás del código generado por un agente no se puede reconstruir a partir del código. Solo se puede contar con la que quedó escrita en la planificación acordada con la persona, revisada por ella y guardada en el mismo repositorio que el código. Por eso registrarla, revisarla y guardarla ahí es mucho más importante con código de agente que con código humano.

Este enunciado global lo redactó el agente a partir de las cuatro afirmaciones y la persona lo aprobó. Las cuatro afirmaciones están acordadas en lectura práctica: dicen con qué se puede contar, no qué es posible.

### A. El código de agente no permite suponer un motivo

Quien lee código escrito por una persona puede suponer dos cosas: que todo lo que hay en él está ahí porque su autor quiso ponerlo, y que lo puso por un motivo. La suposición normalmente acierta, porque en una persona escribir código porque sí es una negligencia, y por tanto la excepción. Por eso tanto lo que se quería como su porqué se pueden reconstruir en parte a partir del código.

Con código generado por un agente ninguna de las dos suposiciones vale. El agente genera lo plausible, no lo que responde a un propósito. Producir código que nadie pidió o decisiones sin motivo no es en él un fallo excepcional, sino un resultado normal de cómo funciona, y nadie responde de ello. La alucinación es el caso más claro: si las pruebas no pasan por ella, se queda en el código con el mismo aspecto que una decisión deliberada. El código por sí solo no permite distinguir lo deliberado de lo accidental.

### B. La intención es de la persona y está en el plan revisado

La intención que hay detrás del código de un agente no es del agente: es de la persona que lo encargó. Solo se puede contar con la que quedó escrita en la planificación que ambos acordaron. Escribirla no basta: el plan lo redacta normalmente el agente, y solo es intención de la persona en la medida en que esta lo revisó de verdad antes de aceptarlo. Lo aceptado sin revisar es texto plausible, igual que el código. Esa planificación incluye el porqué del cambio, las correcciones que se dan durante la implementación, que se llevan de vuelta al plan, y las reglas permanentes del proyecto. Se asume un esfuerzo razonable por mantenerla al día, no que sea completa. Lo que aun así no recoge queda sin intención comprobable: puede responder a algo o no, y no hay forma de saberlo.

### C. Por eso importa mucho más que con código humano

Quien revisa o cambia un código después, sea persona o agente, necesita saber qué es deliberado en él. Con código humano, si la intención no está registrada, quedan dos recursos: las suposiciones de A, que permiten reconstruirla en parte, y preguntar a quien lo escribió, que responde de ello. Con código de agente ninguno de los dos es fiable: las suposiciones no valen, la sesión que lo generó se desecha, y otro agente daría una reconstrucción plausible, no el motivo original. La única intención con la que se puede contar es la registrada y revisada (B). Por eso registrarla y revisarla es mucho más importante con código de agente: con código humano completa lo que se puede reconstruir; con código de agente es lo único con lo que se puede contar.

### D. El mismo repositorio es el único sitio con el que se puede contar

La intención registrada y revisada solo sirve si quien toca el código después la encuentra, y si corresponde a la versión del código que tiene delante. Guardarla en el mismo repositorio es la única forma con la que se puede contar para eso: va adonde va el código, cada versión del código tiene al lado la del plan que le corresponde, y los cambios de ambos pasan por la misma revisión. Además, el repositorio es lo único que un agente tiene seguro al empezar una sesión nueva. Fuera de él la intención puede existir, pero nada garantiza que siga ligada al código ni que el siguiente agente la lea.

## Key Variables

- **Autor del código**: una persona o un agente.
- **Código sin motivo**: código que nadie pidió y decisiones que no responden a nada. Su frecuencia, y cuánto queda después de compilar, probar y revisar.
- **Recursos para recuperar la intención sin registro**: suponer un motivo, preguntar al autor, pedírsela a un agente.
- **Revisión del plan**: quién lo redacta, cuánto se revisa antes de aceptarlo y si se mantiene al día.
- **Lugar donde se guarda el plan**: el mismo repositorio que el código, u otro sitio.
- **Quién toca el código después**: una persona, o un agente en una sesión nueva.
- **Modelo y versión**, y versión de la herramienta: los resultados caducan con cada generación.

## Testable Prediction

- Quien cambia código de agente sin el plan no distingue lo deliberado de lo accidental, y se equivoca más que con código humano en las mismas condiciones: respeta lo accidental o rompe lo deliberado.
- Con el plan revisado a la vista, esa diferencia se reduce.
- La intención guardada fuera del repositorio se pierde, se desliga de la versión del código o no llega al siguiente agente más a menudo que la guardada dentro.

## Falsification Criteria

A:

- El código sin motivo es igual de frecuente en proyectos humanos (copiado, por costumbre, restos que nadie quitó).
- Los lectores reconstruyen lo que se quería y su porqué igual de bien en los dos casos.
- En el código de agente, lo que no responde a nada es raro en el código que llega a quedarse, después de compilar, probar y revisar.

B:

- Revisar no basta: ni leyendo con atención se detecta lo que nadie decidió, porque un texto plausible se acepta sin más.
- El esfuerzo razonable no basta: buena parte de lo que se quería no llega al plan, o el plan deja de reflejar lo acordado cuando la implementación cambia de rumbo.
- Las explicaciones del agente sobre sus propias decisiones son fiables: habría otra fuente de intención además del plan.

C:

- Los proyectos humanos sin intención registrada sufren lo mismo: suponer y preguntar fallan tan a menudo que el registro es igual de necesario.
- Con código de agente hay otro recurso que funciona, por ejemplo que un agente reconstruya la intención de forma fiable a partir del código y su historial.
- No saber qué es deliberado cuesta poco en la práctica: las pruebas y la revisión del código bastan para cambiar código con seguridad.

D:

- Otro sitio la conserva igual de bien y ligada a la versión del código (incidencias, descripciones de PR, mensajes de commit, transcripciones de sesión).
- Estar en el mismo repositorio no ayuda a mantenerla al día ni a revisarla.
- Un agente en una sesión nueva usa igual de bien la intención guardada fuera, por ejemplo a través de un conector.

## Scope Boundary

Fuera de esta thesis:

- Si OpenSpec es mejor que otras herramientas.
- Si planificar así mejora la calidad o la productividad.
- El coste.
- Si un agente tiene intenciones en sentido filosófico: se eligió la lectura práctica.

## Evidence For

Ordenada por afirmación y criterio. Todas las fuentes se leyeron el 8 de diciembre de 2026; las citas que deciden el veredicto las comprobó el coordinador contra el texto descargado.

**A. El código de agente no permite suponer un motivo**

- **Moderada, directa (A3: lo accidental sobrevive a las pruebas).** En parches de tres agentes sobre SWE-bench Verified, el 7,8 % de los que pasan la validación falla la batería completa de pruebas del proyecto, y el 29,6 % de los parches plausibles se comporta distinto del parche humano. La causa más frecuente de esa divergencia es que el parche «adapt[s] more behavior than the ground truth patches (27.3%)»: hace más que el parche humano. No todo eso es algo que nadie pidió: la mayor parte (16,9 % de las causas) es gestionar más situaciones, que un revisor podría aceptar como defensa razonable. De los divergentes revisados a mano, el 28,6 % es seguro incorrecto ([Wang, Pradel y Liu](../../raw/papers/2026-12-08-wang-swebench-solved-correctly.md), ICSE 2026).
- **Débil, directa (A1: misma métrica para las dos poblaciones).** En los PR del repositorio crewAI del conjunto AIDev, la redundancia media de los agentes es 0,2867 frente a 0,1532 de las personas, casi 1,87 veces (p < 0,001): «LLM Agents frequently disregard code reuse opportunities». Los revisores reaccionan de forma más neutra o positiva que ante PR humanos ([Huang et al.](../../raw/papers/2026-12-08-huang-more-code-less-reuse.md), MSR 2026; un solo repositorio, Python).

**B. La intención es de la persona y está en el plan revisado**

- **Moderada, indirecta (B3: las explicaciones del modelo no son fiables).** Las cadenas de razonamiento de modelos de razonamiento mencionan la pista que de verdad usan solo en el 25 % (Claude 3.7 Sonnet) y el 39 % (DeepSeek R1) de los casos, y en el 20 % y el 29 % con pistas de desalineamiento; los autores lo consideran una cota superior ([Chen et al.](../../raw/papers/2026-12-08-chen-reasoning-models-dont-say.md), Anthropic, 2025). Antes, las explicaciones de modelos sin razonamiento ya racionalizaban respuestas sesgadas sin mencionar el sesgo ([Turpin et al.](../../raw/papers/2026-12-08-turpin-unfaithful-cot.md), 2023). Ninguno mide la explicación que da un agente de programación sobre su propio código.
- **Débil, indirecta (B1: el texto plausible ancla al revisor).** Con una revisión de código generada por GPT-4 como punto de partida, 29 profesionales conservan de media el 89 % de lo que propone, se centran en los sitios que señala y no encuentran más fallos graves que revisando a mano ([Tufano et al.](../../raw/papers/2026-12-08-tufano-dl-code-reviews-double-edged.md)). Es revisión de código, no de planes: apoya que «lo aceptado sin revisar es texto plausible», no mide si revisar un plan con atención funciona.
- **Comprobado en el producto (B2, premisa).** En OpenSpec 2.3.0 el porqué va en el «Why» del proposal y el de las decisiones en design.md. Las correcciones vuelven al plan solo si el agente lo sugiere y la persona acepta: la skill de implementar manda «suggest updating artifacts» y existe una skill `update-change` para hacerlo ([OpenSpec 2.3.0](../../raw/articles/2026-12-08-openspec-2-3-0-artefactos-y-stores.md)).

**C. Por eso importa mucho más que con código humano**

- **Moderada (C2 no se cumple).** El mejor sistema que extrae el porqué de un cambio lo hace de lo ya escrito en incidencias, PR y commits, con un 51,4 % de precisión y un 93,2 % de recall usando GPT-o4-mini; con GPT-5.2 y Gemini 3 Flash la precisión es menor. No se probó a inferirlo desde el código solo, y nadie lo ha probado ([Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md), preprint de 2026). Un agente recupera lo registrado; no hay evidencia de que reconstruya lo que no se escribió.
- **Débil (C3 no se cumple).** «most of the reported decisions concerned non-functional properties where testing or verification is not possible» ([LaToza y Myers](../../raw/papers/2026-12-08-latoza-hard-to-answer-questions.md), 2010; autoinforme en una organización). Los parches de agente que pasan las pruebas y divergen ([Wang et al.](../../raw/papers/2026-12-08-wang-swebench-solved-correctly.md)) muestran lo mismo desde el otro lado: las pruebas no bastan para saber qué es deliberado.

**D. El mismo repositorio es el único sitio con el que se puede contar**

- **Moderada (D2 no se cumple).** Los ficheros de contexto para agentes guardados en el repositorio (CLAUDE.md, AGENTS.md y similares) se mantienen: en 2.303 ficheros de 1.925 repositorios, entre el 59 % y el 67 % se modifica en varios commits, con cambios pequeños y seguidos ([Chatlatanagulchai et al.](../../raw/papers/2026-12-08-chatlatanagulchai-agent-readmes.md), preprint de 2025). No se compara con otro sitio, y son reglas permanentes, no planes.
- **Comprobado en el producto, a favor de las razones de D.** Los Stores de OpenSpec, que sacan la planificación a un repositorio propio, declaran justo los riesgos que D atribuye a guardar fuera: registro en cada máquina, «No sync, by design [...] A stale checkout shows stale specs until you pull», y un mecanismo aparte (Worksets, beta) para que el agente vea a la vez el plan y el código ([OpenSpec 2.3.0](../../raw/articles/2026-12-08-openspec-2-3-0-artefactos-y-stores.md)).

## Evidence Against

**A. La mitad humana no es tan limpia (A1, en parte)**

- **Moderada.** En 23 aplicaciones Java de código abierto hay métodos muertos en todos los commits analizados, de media entre el 0,45 % y el 36,7 % de los métodos según la aplicación. El 89,5 % nace muerto, y de los muertos queda sin tocar de media el 41,3 % ([Caivano et al.](../../raw/papers/2026-12-08-caivano-dead-methods-java.md), EMSE 2023). Código que nadie usa no es lo mismo que código sin motivo, pero «escribir código porque sí es [...] la excepción» no se sostiene tal cual: los restos que nadie quitó son normales en proyectos humanos.
- **Débil (A2, matiz).** Con código humano, el porqué ya es lo más difícil de recuperar: las preguntas de motivo son la categoría más frecuente entre las 371 preguntas difíciles que reportan 179 desarrolladores, e incluyen «¿esto era intencional, accidental o un apaño?» ([LaToza y Myers](../../raw/papers/2026-12-08-latoza-hard-to-answer-questions.md)). Ningún estudio compara la reconstrucción entre código humano y de agente.

**A. Lo que se queda no da más problemas visibles (A3, matiz)**

- **Débil.** En 37.623 PR de AIDev, los PR de agentes no se revierten más que los humanos a 90 días (humanos 11,5 %; Codex 6,1 %; Claude Code 10,5 %; Devin 14,5 %), y ninguno de los cinco agentes «imposes a measurably higher per-line maintenance burden than human contributors» ([Kraishan](../../raw/papers/2026-12-08-kraishan-not-all-agents-equal.md), preprint de un autor, 2026). Mide fallo visible, no código sin motivo: lo accidental inofensivo no se revierte.

**C. Los recursos humanos también fallan (C1, en parte)**

- **Moderada.** Preguntar al autor «does not work when the teammate has left the company» ([LaToza y Myers](../../raw/papers/2026-12-08-latoza-hard-to-answer-questions.md)). En commits de cinco proyectos Java maduros, el objetivo consta casi siempre (61 de 63), la necesidad solo en 34 y las alternativas en 9: «nearly half of the commits lack an explicit statement of motivation» ([Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md)). Alrededor del 44 % de los mensajes de commit humanos no explica a la vez qué y por qué ([Tian et al.](../../raw/papers/2026-12-08-tian-good-commit-message.md), ICSE 2022). Con código humano, suponer y preguntar fallan a menudo; no se ha medido si tanto como con código de agente.

**B. Revisar y mantener al día cuesta (B1 y B2, en parte; salvedades)**

- **Débil, testimonio.** Probando Kiro, spec-kit y Tessl, Böckeler encontró los markdown generados «very verbose and tedious to review» y concluye «I'd rather review code than all these markdown files»; señala que suele quedar «vague or totally open what the spec maintenance strategy over time is meant to be», y que el agente a menudo no seguía todas las instrucciones de la especificación ([Böckeler](../../raw/articles/2026-12-08-bockeler-sdd-kiro-speckit-tessl.md), martinfowler.com, 2025). Es la salvedad de B: la revisión real puede ser rara por volumen.
- **Comprobado en el producto, salvedad de D.** En OpenSpec 2.3.0, archivar mueve el cambio entero a `openspec/changes/archive/`; al spec principal solo pasa el `## Purpose` de una capacidad nueva, y ninguna skill de trabajo vuelve a leer lo archivado ([OpenSpec 2.3.0](../../raw/articles/2026-12-08-openspec-2-3-0-artefactos-y-stores.md)). El porqué queda guardado, pero el flujo no lo consulta.

**D. Otros sitios también conservan intención (D1, en parte)**

- **Moderada.** El porqué de un cambio está repartido entre incidencias, PR y mensajes de commit, y «no single artifact type consistently captures all components»; un agente lo recupera de ahí con un recall del 93,2 % ([Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md)). Esos sitios sirven, pero fragmentados y con precisión baja.
- **Moderada.** Los mensajes de commit, ligados a la versión por construcción, llevan algún porqué en algo más de dos tercios de los casos ([Tian et al.](../../raw/papers/2026-12-08-tian-good-commit-message.md)). Están en el mismo repositorio, así que no refutan D: muestran que el historial también sirve, no solo el plan. Es el porqué de un cambio ya hecho, escrito por personas, no la intención acordada antes.
- **Comprobado en el producto.** El propio fabricante de OpenSpec ofrece, desde la serie 2.x y en beta, guardar la planificación en un repositorio propio, compartido por varios repositorios de código, con versión y revisión por git: «One source of truth your whole team and every coding agent can read, across every repo» ([OpenSpec 2.3.0](../../raw/articles/2026-12-08-openspec-2-3-0-artefactos-y-stores.md)). Es una opción de diseño, no una medición.

## Nuances & Caveats

- **La diferencia entre código humano y de agente es de grado, no de clase.** Donde se mide con la misma métrica, el agente deja más (redundancia 1,87 veces, en un repositorio). Pero el código humano también tiene muchos restos sin motivo y su porqué también cuesta recuperarlo. A y C están redactadas como diferencia de clase; la evidencia sostiene una de grado.
- **Nadie ha medido el caso central.** No hay estudios que comparen a quien cambia código de agente sin plan con quien cambia código humano, ni que midan si revisar un plan generado detecta lo que nadie decidió, ni que comparen la intención guardada dentro y fuera del repositorio. La evidencia es indirecta en casi todos los criterios.
- **Lo que se argumenta y no se mide.** Que del código de un agente «nadie responde» y el «mucho más» de C siguen siendo argumentos; la evidencia no los refuta ni los confirma.
- **Las dos salvedades se confirman como dato de práctica, sin medir.** La revisión de planes es tediosa y probablemente rara (Böckeler), y OpenSpec no vuelve a leer lo archivado. No refutan B ni D, que dicen justo que sin revisión y sin consulta el plan no cuenta.
- **D3 y los Stores están sin evidencia.** Nadie ha comparado un agente que lee la intención por un conector con uno que la tiene en el repositorio.
- **La premisa se comprobó en OpenSpec 2.3.0, no en la 1.17.0** que probó la persona. Las pruebas propias con la 1.17.0 siguen en la bandeja de entrada del tema `sesiones-enfocadas`, sin ingerir.
- **Caduca pronto.** Las fuentes directas sobre agentes son de 2025 y 2026, varias son preprints, y casi ninguna fija la versión del modelo.
- Lo que la literatura muestre en general no sustituye a comprobarlo en el flujo de la persona.

## Verdict

**Status**: Partially Supported
**Confidence**: Low

**Summary**: Se sostiene lo que la thesis dice del agente: lo que hace de más pasa las pruebas y se queda, sus explicaciones no son fiables y ningún agente reconstruye el porqué que no se escribió, así que solo se puede contar con la intención registrada y revisada. Se debilita la comparación con el código humano, que también acumula restos sin motivo y cuyo porqué también cuesta recuperar: «mucho más» es una diferencia de grado. D queda en el nivel 2. Que revisar el plan funcione está sin medir.

**Por afirmación**:

| | Veredicto | Confianza | Criterios de refutación |
|---|---|---|---|
| A | Parcialmente apoyada | Baja | A1 se cumple en parte (el código humano también deja muchos restos; con la misma métrica, el agente deja más); A2 sin evidencia directa; A3 no se cumple (lo no pedido pasa las pruebas). |
| B | Parcialmente apoyada | Baja | B1 sin medir para planes, con indicios de anclaje en texto plausible; B2 en parte (las correcciones dependen de sugerirlas y aceptarlas; la estrategia de mantenimiento suele ser vaga); B3 no se cumple (las explicaciones del modelo no son fiables). |
| C | Parcialmente apoyada | Baja | C1 se cumple en parte (con código humano, suponer y preguntar también fallan a menudo); C2 no se cumple (un agente recupera lo escrito, no lo que falta); C3 no se cumple (las pruebas no bastan). |
| D | **Nivel 2**: el sitio más fiable, pero otros también sirven en ciertas condiciones | Baja | D1 en parte (incidencias, PR y commits conservan porqué, fragmentado; el fabricante ofrece Stores fuera del repositorio del código); D2 no se cumple (lo guardado en el repositorio se mantiene); D3 sin evidencia. |

**Graduación de D.** No se sostiene el nivel 1: ninguna fuente muestra que fuera del repositorio no se pueda contar con la intención, y otros sitios la conservan en parte. Tampoco el nivel 3: nada muestra que otro sitio la conserve igual de bien, ligada a la versión y al alcance del siguiente agente, y las condiciones que el propio OpenSpec declara para sus Stores (registro por máquina, sin sincronización, checkout que puede quedarse viejo) son las razones de D. Según la [segunda nota](../../raw/notes/2026-12-08-enunciado-global-y-reserva-sobre-d.md), D y el enunciado global se reescriben ahora con la persona, con esta evidencia delante; esta investigación no los cambia.

**Strongest supporting evidence**: los parches que pasan las pruebas y hacen más de lo pedido ([Wang et al.](../../raw/papers/2026-12-08-wang-swebench-solved-correctly.md)); la baja fidelidad de las explicaciones de los modelos ([Chen et al.](../../raw/papers/2026-12-08-chen-reasoning-models-dont-say.md)); la redundancia de los PR de agentes ([Huang et al.](../../raw/papers/2026-12-08-huang-more-code-less-reuse.md)).

**Strongest opposing evidence**: los métodos muertos en todo el código humano estudiado ([Caivano et al.](../../raw/papers/2026-12-08-caivano-dead-methods-java.md)); el porqué del código humano, ya difícil de recuperar y ausente en casi la mitad de los commits ([LaToza y Myers](../../raw/papers/2026-12-08-latoza-hard-to-answer-questions.md), [Sun et al.](../../raw/papers/2026-12-08-sun-argus-code-change-rationale.md)); los Stores de OpenSpec.

**What would change this verdict**:

- Un experimento en que personas o agentes cambien el mismo código, escrito por una persona o por un agente, con y sin el plan a la vista.
- Una medición de cuánto de lo que nadie decidió detecta una persona al revisar un plan generado, y con qué esfuerzo.
- Una comparación de la intención guardada en el repositorio frente a la guardada fuera (store aparte, incidencias, conector), leída por un agente en una sesión nueva.
- Un estudio de código muerto o no pedido en código de agente con la misma métrica que en el humano, en varios repositorios.

**Buscado y no encontrado**: ninguna comparación de la reconstrucción de la intención entre código humano y de agente; ningún intento de un LLM de inferir el porqué solo desde el código; ninguna medición de la fidelidad de la explicación que un agente de programación da sobre su código; ningún estudio de revisión de planes o especificaciones generados; nada sobre conectores frente a repositorio; ningún dato de pérdida de enlaces a incidencias o de historial al migrar.

**No leído por el límite de fuentes**: Naur (1985), los estudios de rotación y pérdida de conocimiento, GitClear sobre duplicación con asistentes, Spracklen et al. sobre paquetes alucinados, los estudios de rechazo de PR de agentes y la evaluación de AGENTS.md (arXiv 2602.11988).

**Suggested follow-up theses**:

- El código de agente deja más código sin motivo que el humano, medido con la misma métrica.
- Revisar un plan generado detecta lo que nadie decidió, con un esfuerzo asumible.
- Un agente en una sesión nueva usa igual de bien la intención guardada fuera del repositorio si tiene acceso garantizado.
