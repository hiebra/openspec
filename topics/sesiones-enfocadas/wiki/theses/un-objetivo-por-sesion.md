---
title: "Thesis: un agente de programación rinde mejor con un único objetivo por sesión"
type: thesis
status: completed
created: 2026-12-08
updated: 2026-12-08
verdict: partially-supported
confidence: medium
volatility: hot
core_claim: "Un agente de programación rinde mejor si cada sesión tiene un único objetivo y solo el contexto que ese objetivo necesita, que si una misma sesión acumula varios."
key_variables: [objetivos por sesión, longitud del contexto, composición del contexto, tipo de tarea, modelo y versión, medida de rendimiento]
falsification: "Las sesiones largas con contexto acumulado rinden igual o mejor en tareas de programación, o la degradación solo aparece en tamaños muy superiores a los de una sesión de trabajo normal, o la interferencia entre objetivos desaparece al controlar la longitud."
tags: [thesis, focused-context, context-rot, sessions, coding-agents]
summary: "Parcialmente apoyada, con confianza media. Una sesión con un solo objetivo nunca rinde peor en las comparaciones directas, y rinde mejor cuando los objetivos se intercalan a medias, con modelos menos capaces, en regularidad entre ejecuciones y frente a historiales largos sin resumir. No se sostiene como ganancia general: con tareas seguidas y relacionadas, los modelos más fuertes empatan en acierto medio. Nadie ha separado longitud y número de objetivos en agentes de programación."
sources:
  - raw/notes/2026-12-08-hipotesis-contexto-enfocado.md
  - raw/papers/2026-12-08-switch-swe.md
  - raw/papers/2026-12-08-no-reset.md
  - raw/papers/2026-12-08-working-set-coherence-debt.md
  - raw/papers/2026-12-08-complexity-trap.md
  - raw/papers/2026-12-08-swe-agent.md
  - raw/papers/2026-12-08-mehtiyev-behavioral-drivers.md
  - raw/papers/2026-12-08-gao-turn-control.md
  - raw/papers/2026-12-08-salle-compaction-friendly.md
  - raw/papers/2026-12-08-satish-beyond-token-savings.md
  - raw/papers/2026-12-08-liu-failures-issue-solving.md
  - raw/papers/2026-12-08-tang-how-coding-agents-fail-users.md
  - raw/papers/2026-12-08-mcmillan-instruction-adherence.md
  - raw/papers/2026-12-08-saebo-asymmetric-goal-drift.md
  - raw/papers/2026-12-08-lyu-parallel-subagents.md
  - raw/papers/2026-12-08-swe-contextbench.md
  - raw/papers/2026-12-08-memdev-bench.md
  - raw/papers/2026-12-08-handoff-debt.md
  - raw/papers/2026-12-08-handoff-tax.md
  - raw/papers/2026-12-08-compact-bench.md
  - raw/papers/2026-12-08-tracelab.md
  - raw/papers/2026-12-08-copilot-in-the-wild.md
  - raw/papers/2026-12-08-nolima.md
  - raw/papers/2026-12-08-loca-bench.md
  - raw/papers/2026-12-08-du-context-length-alone.md
  - raw/papers/2026-12-08-levy-same-task-more-tokens.md
  - raw/papers/2026-12-08-longcodebench.md
  - raw/papers/2026-12-08-atlas.md
  - raw/papers/2026-12-08-helmet.md
  - raw/papers/2026-12-08-longbench-pro.md
  - raw/papers/2026-12-08-positional-failures.md
  - raw/papers/2026-12-08-locobench-agent.md
  - raw/papers/2026-12-08-laban-lost-in-multi-turn.md
  - raw/papers/2026-12-08-liu-intent-mismatch.md
  - raw/papers/2026-12-08-gupta-task-interference.md
  - raw/papers/2026-12-08-chen-multi-instance.md
  - raw/papers/2026-12-08-harada-instructions-multiply.md
  - raw/papers/2026-12-08-li-fragility-composition.md
  - raw/papers/2026-12-08-arike-goal-drift.md
  - raw/papers/2026-12-08-son-multi-task-inference.md
  - raw/papers/2026-12-08-wang-multiple-problems.md
  - raw/papers/2026-12-08-evalearn.md
  - raw/papers/2026-12-08-hankache-prior-context.md
  - raw/papers/2026-12-08-agarwal-many-shot-icl.md
  - raw/articles/2026-12-08-chroma-context-rot.md
  - raw/articles/2026-12-08-openai-gpt-5-5-mrcr.md
  - raw/articles/2026-12-08-anthropic-system-card-fable-5-mythos-5.md
  - raw/articles/2026-12-08-claude-code-best-practices.md
  - raw/articles/2026-12-08-claude-code-model-config.md
  - raw/articles/2026-12-08-openai-codex-best-practices.md
  - raw/articles/2026-12-08-anthropic-effective-context-engineering.md
  - raw/articles/2026-12-08-anthropic-harness-design.md
  - raw/articles/2026-12-08-cognition-dont-build-multi-agents.md
  - raw/articles/2026-12-08-cognition-multi-agents-working.md
---

# Thesis: un agente de programación rinde mejor con un único objetivo por sesión

> Primera afirmación del método de sesiones enfocadas, formulada con la persona el 8 de diciembre de 2026 ([nota](../../raw/notes/2026-12-08-hipotesis-contexto-enfocado.md)). Investigada ese día en una ronda: 53 fuentes primarias, leídas dos veces por agentes distintos y con las citas comprobadas contra los originales. Veredicto: **parcialmente apoyada**, con confianza media.

## Core Claim

Un agente de programación rinde mejor si cada sesión tiene un único objetivo y solo el contexto que ese objetivo necesita, que si una misma sesión acumula varios. El objetivo es una tarea de un plan o un artefacto de planificación.

Dos mecanismos, investigados por separado:

1. **Longitud.** El rendimiento baja al crecer el contexto.
2. **Interferencia.** Varios objetivos en un mismo contexto se estorban, aunque sea corto.

## Key Variables

Objetivos por sesión; longitud y composición del contexto; tipo de tarea; modelo y versión; medida de rendimiento.

## Testable Prediction

Con la misma tarea y el mismo modelo, una sesión nueva con solo lo necesario la resuelve al menos igual de bien que una que ya lleva otros objetivos o mucho contexto, y la ventaja crece con la longitud acumulada y con el número de objetivos previos.

## Falsification Criteria

1. Las sesiones largas con contexto acumulado rinden igual o mejor.
2. La degradación solo aparece en tamaños muy superiores a los de una sesión normal.
3. La interferencia desaparece al controlar la longitud.

## Scope Boundary

Fuera: el coste de trocear, la revisión humana, la cosecha del conocimiento, la recuperación de documentos y los sistemas de varios agentes como arquitectura.

## Evidence For

**Directa, en agentes de programación**

- **Moderada.** Intercalar el objetivo con otros cuatro a medias baja la resolución en los 7 agentes probados, 11,5 puntos de media (de 6,0 a 15,0; Claude Opus 5, de 53,5 a 41,5 %). Mostrar solo el historial de la tarea activa recupera casi toda la pérdida. Una ejecución, sin control de longitud ([Switch-SWE](../../raw/papers/2026-12-08-switch-swe.md)).
- **Moderada.** En una sesión persistente con hasta 40 incidencias seguidas, el modelo menos capaz pierde 6,1 puntos (DeepSeek v4 Pro, de 50,4 a 44,3) y los tres pierden regularidad: aciertan en las tres ejecuciones el 40,0 %, 36,9 % y 30,5 % de las tareas, frente al 44,0 %, 44,5 % y 41,2 % en sesiones nuevas. Con historial de hasta 900K tokens sin resumir, los tres bajan: −7,1, −4,3 y −15,1 puntos ([No Reset](../../raw/papers/2026-12-08-no-reset.md)).
- **Débil.** Una cadena de sesiones nuevas con notas en disco va por delante de la sesión reanudada en la primera hora y acaba parecida ([Lyu et al.](../../raw/papers/2026-12-08-lyu-parallel-subagents.md)). El cumplimiento de una regla decae con cada función generada en la sesión ([McMillan](../../raw/papers/2026-12-08-mcmillan-instruction-adherence.md)); las violaciones de una restricción crecen a lo largo de 12 peticiones, sobre todo bajo presión ([Saebo et al.](../../raw/papers/2026-12-08-saebo-asymmetric-goal-drift.md)). Recortar observaciones antiguas subió la resolución de 15,0 a 18,0 % con GPT-4 Turbo ([SWE-agent](../../raw/papers/2026-12-08-swe-agent.md)).
- **Moderada, sobre «solo lo necesario».** De una tarea anterior relacionada ayuda su resumen de 217 tokens (de 26,26 a 34,34 %), no su trayectoria de 25,6K (27,27 %) ([SWE-ContextBench](../../raw/papers/2026-12-08-swe-contextbench.md)). El historial no relacionado dentro de la ventana trae regresiones ([MemDev-Bench](../../raw/papers/2026-12-08-memdev-bench.md)).

**Mecanismo de longitud**

- **Fuerte, indirecta.** Agentes con modelos de finales de 2025 pierden acierto al crecer el contexto sin cambiar la tarea: Claude-4.5-Opus pasa de 96,0 (8K) a 65,3 (64K) y 14,7 (256K) ([LOCA-bench](../../raw/papers/2026-12-08-loca-bench.md), ICML 2026; al crecer el contexto crece también el trabajo).
- **Fuerte, indirecta, con modelos ya superados.** Caídas dentro de 2K–32K tokens ([NoLiMa](../../raw/papers/2026-12-08-nolima.md)) y a 3K ([Levy et al.](../../raw/papers/2026-12-08-levy-same-task-more-tokens.md)); longitud pura, sin distractores, en modelos pequeños ([Du et al.](../../raw/papers/2026-12-08-du-context-length-alone.md)); reparación de código, de 29 % a 3 % entre 32K y 256K con Claude 3.5 Sonnet ([LongCodeBench](../../raw/papers/2026-12-08-longcodebench.md)).
- **Moderada.** En 26 modelos, varios de 2026, el declive sigue entre 8K y 128K ([ATLAS](../../raw/papers/2026-12-08-atlas.md)); depende de la tarea ([HELMET](../../raw/papers/2026-12-08-helmet.md)); informe de proveedor sin tablas ([Chroma](../../raw/articles/2026-12-08-chroma-context-rot.md)).

**Mecanismo de interferencia**

- **Fuerte, indirecta.** A igual longitud, lo que baja el éxito es el número de elementos que procesar, no los tokens; el control de longitud cubre 12 de 16 modelos y deja fuera a los punteros ([Chen et al.](../../raw/papers/2026-12-08-chen-multi-instance.md), ACL 2026).
- **Moderada.** Seis problemas independientes en un mismo prompt cuestan 10,5 puntos de media, casi nada a Claude Opus 5 ([Li et al.](../../raw/papers/2026-12-08-li-fragility-composition.md)). Mezclar problemas de fuentes distintas rinde menos de lo esperado ([Wang et al.](../../raw/papers/2026-12-08-wang-multiple-problems.md)). Un historial de otro dominio perjudica más que uno del mismo ([Hankache et al.](../../raw/papers/2026-12-08-hankache-prior-context.md)). El 76 % de los errores con relleno parecido a la tarea reproducen la respuesta de otro problema del contexto ([Zhang et al.](../../raw/papers/2026-12-08-positional-failures.md)).
- **Débil.** Cambio de tarea en una conversación ([Gupta et al.](../../raw/papers/2026-12-08-gupta-task-interference.md); en un modelo, un historial aleatorio daña igual). Deriva del objetivo por imitación de lo anterior, casi nula en el modelo más fuerte ([Arike et al.](../../raw/papers/2026-12-08-arike-goal-drift.md)). Más instrucciones a la vez bajan su cumplimiento, no la corrección del código ([Harada et al.](../../raw/papers/2026-12-08-harada-instructions-multiply.md)).

**Recomendación de los fabricantes, sin datos.** Un contexto por tarea ([Claude Code](../../raw/articles/2026-12-08-claude-code-best-practices.md), [Codex](../../raw/articles/2026-12-08-openai-codex-best-practices.md), [Anthropic](../../raw/articles/2026-12-08-anthropic-effective-context-engineering.md)); revisor con contexto limpio ([Cognition, 2026](../../raw/articles/2026-12-08-cognition-multi-agents-working.md)).

## Evidence Against

**Directa, en agentes de programación**

- **Moderada.** Con tareas seguidas y relacionadas, los dos modelos más fuertes no pierden acierto medio en sesión persistente: Opus 4.6, 51,0 frente a 50,2; GPT-5.4, 53,8 frente a 53,6. Además exploran menos: entre un 20 % y un 60 % menos de tokens de salida ([No Reset](../../raw/papers/2026-12-08-no-reset.md)).
- **Débil, presentada como cota.** 96 tareas no relacionadas en una sesión de 140.000 tokens no borran 16 invariantes dados al principio, y la distancia al dato no importa ([Mohammadi et al.](../../raw/papers/2026-12-08-working-set-coherence-debt.md)).
- **Moderada, dentro de un solo objetivo.** Recortar o resumir el historial no sube la resolución, y en un caso la baja de forma significativa ([The Complexity Trap](../../raw/papers/2026-12-08-complexity-trap.md)); en Terminal-Bench, 11 de 12 políticas de compresión bajan el éxito frente al historial completo ([Satish et al.](../../raw/papers/2026-12-08-satish-beyond-token-savings.md)); compactar a 160K o a 380K da igual con modelos de ventana de 1M ([Salle et al.](../../raw/papers/2026-12-08-salle-compaction-friendly.md)); con más turnos se resuelve más ([Gao y Peng](../../raw/papers/2026-12-08-gao-turn-control.md)).
- **Moderada.** Que las trayectorias largas fallen más es un efecto de la dificultad de la tarea: controlándola, las resueltas son más largas ([Mehtiyev y Assunção](../../raw/papers/2026-12-08-mehtiyev-behavioral-drivers.md)). La pérdida de contexto es una causa menor de fallo: 2,2 % ([Liu et al.](../../raw/papers/2026-12-08-liu-failures-issue-solving.md)) y 4,30 % ([Tang et al.](../../raw/papers/2026-12-08-tang-how-coding-agents-fail-users.md)).
- **Moderada, sobre el corte.** Interrumpir un objetivo a medias cuesta: el sucesor resuelve entre 6,1 y 14,9 puntos más con la traza completa que solo con el repositorio ([Handoff Debt](../../raw/papers/2026-12-08-handoff-debt.md)); el historial heredado ayuda si lo escribió un modelo más fuerte ([Handoff Tax](../../raw/papers/2026-12-08-handoff-tax.md)); compactar pierde información ([CompAct-Bench](../../raw/papers/2026-12-08-compact-bench.md)). El historial relacionado dentro de la ventana ahorra un tercio de los pasos ([MemDev-Bench](../../raw/papers/2026-12-08-memdev-bench.md)).

**Contra los mecanismos**

- **Moderada.** Tareas relacionadas o del mismo tipo en un mismo contexto ayudan ([Son et al.](../../raw/papers/2026-12-08-son-multi-task-inference.md), [Agarwal et al.](../../raw/papers/2026-12-08-agarwal-many-shot-icl.md), [EvaLearn](../../raw/papers/2026-12-08-evalearn.md)). Muchos requisitos de un mismo objetivo dados de una vez no se estorban: lo que daña es repartirlos en turnos ([Laban et al.](../../raw/papers/2026-12-08-laban-lost-in-multi-turn.md), replicado con GPT-5.2 por [Liu et al.](../../raw/papers/2026-12-08-liu-intent-mismatch.md)).
- **Moderada.** La penalización por longitud se reduce con cada generación: Gemini 2.5 Pro casi plano hasta 256K ([LongBench Pro](../../raw/papers/2026-12-08-longbench-pro.md)); datos de proveedor en [OpenAI](../../raw/articles/2026-12-08-openai-gpt-5-5-mrcr.md) y [Anthropic](../../raw/articles/2026-12-08-anthropic-system-card-fable-5-mythos-5.md); agentes con herramientas que mantienen pequeña su ventana ([LoCoBench-Agent](../../raw/papers/2026-12-08-locobench-agent.md), métricas propias).
- **Sin datos.** Los fabricantes dicen que los modelos nuevos necesitan menos reinicios ([Anthropic](../../raw/articles/2026-12-08-anthropic-harness-design.md), [Claude Code](../../raw/articles/2026-12-08-claude-code-model-config.md)) y defienden el contexto continuo dentro de una tarea ([Cognition, 2025](../../raw/articles/2026-12-08-cognition-dont-build-multi-agents.md)).

## Nuances & Caveats

- **Nadie ha separado los dos mecanismos en agentes de programación.** Los dos estudios directos alargan la sesión a la vez que añaden objetivos.
- **Intercalar no es encadenar.** El daño claro aparece con objetivos a medias que se retoman; con objetivos terminados uno tras otro, casi desaparece en los modelos fuertes.
- **La relación entre tareas decide el signo.** Tareas relacionadas pueden ayudarse; las no relacionadas se estorban.
- **La media esconde la regularidad.** La sesión persistente empata en acierto medio y pierde en repetir el acierto.
- **Los tamaños se solapan.** Una sesión real lleva entre 60K y 470K tokens por paso ([TraceLab](../../raw/papers/2026-12-08-tracelab.md)) y una llamada típica, 68K ([Copilot](../../raw/papers/2026-12-08-copilot-in-the-wild.md)): dentro del rango en que se ha medido degradación.
- **Caduca pronto.** Las fuentes directas son prepublicaciones de noviembre de 2026.

## Lo que significa para el flujo de la persona

Esto es interpretación, no medición en su flujo.

- Su unidad, una tarea del plan tras otra en el mismo repositorio, es el caso de tareas seguidas y relacionadas. Ahí la evidencia predice empate en acierto medio con modelos fuertes y ventaja de la sesión nueva con modelos menos capaces. Coincide con su medición anterior: calidad no inferior.
- El beneficio de enfocar estaría en la regularidad, en los modelos menos capaces y en no mezclar trabajo a medias, más que en subir el acierto medio de un modelo fuerte.
- El corte debe caer entre objetivos, nunca a mitad de uno.
- Lo que solo vive en la conversación se pierde al compactar: un 19 % de las restricciones del usuario en sesiones reales ([Salle et al.](../../raw/papers/2026-12-08-salle-compaction-friendly.md)). Refuerza dejar el estado en disco.

## Verdict

**Status**: Partially Supported
**Confidence**: Medium

**Summary**: Una sesión con un único objetivo no rinde peor en ninguna comparación directa, y rinde mejor en cuatro condiciones: objetivos intercalados a medias, modelos menos capaces, regularidad entre ejecuciones e historiales largos sin resumir. No se sostiene como ganancia general de acierto medio: con tareas seguidas y relacionadas, los modelos más fuertes empatan y la sesión persistente explora menos.

**Criterios de refutación**: el primero se cumple en parte (empate en acierto medio con modelos fuertes); el segundo no se cumple (los tamaños se solapan); el tercero no se cumple en tareas generales con modelos no punteros y está sin medir en modelos punteros y en agentes de programación.

**Strongest supporting evidence**: Switch-SWE; la pérdida de regularidad y la del modelo menos capaz en No Reset; LOCA-bench.

**Strongest opposing evidence**: el empate de Opus 4.6 y GPT-5.4 en No Reset; The Complexity Trap; el control de dificultad de Mehtiyev y Assunção.

**What would change this verdict**:

- Un experimento con agentes de programación que mantenga la longitud y varíe solo el número de objetivos, o al revés.
- Objetivos seguidos y no relacionados en una sesión, frente a una sesión por objetivo.
- La réplica revisada por pares de Switch-SWE y No Reset, con más ejecuciones.
- La medición en el flujo de la persona, con sus modelos.

**Buscado y no encontrado**: una comparación en la que la sesión acumulada supere a la nueva en acierto medio de programación; curvas de éxito frente al tamaño del contexto en sesiones reales; datos de los fabricantes que respalden su recomendación; el origen o la medida del término «context cliff».

**Suggested follow-up theses**:

- Intercalar objetivos a medias perjudica más que encadenarlos terminados.
- La ventaja de la sesión nueva crece cuanto menos capaz es el modelo.
- Lo que no está en disco se pierde al compactar.
