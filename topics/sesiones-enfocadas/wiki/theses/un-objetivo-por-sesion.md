---
title: "Thesis: un agente de programación rinde mejor con un único objetivo por sesión"
type: thesis
status: investigating
created: 2026-12-08
updated: 2026-12-08
verdict: pending
confidence: low
volatility: hot
core_claim: "Un agente de programación rinde mejor si cada sesión tiene un único objetivo y solo el contexto que ese objetivo necesita, que si una misma sesión acumula varios."
key_variables: [objetivos por sesión, longitud del contexto, composición del contexto, tipo de tarea, modelo y versión, medida de rendimiento]
falsification: "Las sesiones largas con contexto acumulado rinden igual o mejor en tareas de programación, o la degradación solo aparece en tamaños muy superiores a los de una sesión de trabajo normal, o la interferencia entre objetivos desaparece al controlar la longitud."
tags: [thesis, focused-context, context-rot, sessions, coding-agents]
summary: "Si enfocar cada sesión de un agente de programación en un único objetivo, con solo el contexto que necesita, da mejor resultado que acumular varios objetivos en una sesión. Dos mecanismos separados: degradación por longitud del contexto e interferencia entre objetivos. En investigación, sin evidencia recogida todavía."
sources:
  - raw/notes/2026-12-08-hipotesis-contexto-enfocado.md
---

# Thesis: un agente de programación rinde mejor con un único objetivo por sesión

> Primera afirmación del método de sesiones enfocadas. Formulación acordada con la persona el 8 de diciembre de 2026: [nota de la sesión](../../raw/notes/2026-12-08-hipotesis-contexto-enfocado.md). En investigación: todavía no hay evidencia recogida.

## Core Claim

Un agente de programación rinde mejor si cada sesión tiene un único objetivo y solo el contexto que ese objetivo necesita, que si una misma sesión acumula varios.

El objetivo de una sesión es una tarea de un plan o un artefacto de planificación.

La afirmación se apoya en dos mecanismos distintos, que se investigan por separado:

1. **Longitud.** El rendimiento del modelo baja al crecer el contexto.
2. **Interferencia.** Varios objetivos en una misma sesión se estorban, aunque el contexto sea corto.

## Key Variables

- **Objetivos por sesión**: uno, o varios acumulados.
- **Longitud del contexto**, en tokens.
- **Composición del contexto**: cuánto es relevante para el objetivo y cuánto no.
- **Tipo de tarea**: programación con agentes, frente a otras tareas donde se haya medido.
- **Modelo y versión**: los resultados caducan con cada generación.
- **Medida de rendimiento**: éxito de la tarea, calidad del resultado, obediencia a las instrucciones.

## Testable Prediction

Con la misma tarea y el mismo modelo, una sesión nueva que recibe solo lo necesario la resuelve al menos igual de bien que una sesión que ya lleva otros objetivos o mucho contexto acumulado. La diferencia a favor de la sesión nueva crece con la longitud del contexto acumulado y con el número de objetivos previos.

## Falsification Criteria

- Las sesiones largas con contexto acumulado rinden igual o mejor en tareas de programación, porque el contexto compartido ayuda.
- La degradación por longitud solo aparece en tamaños muy superiores a los de una sesión de trabajo normal.
- La interferencia entre objetivos desaparece cuando se controla la longitud.

## Scope Boundary

Fuera de esta thesis:

- El coste en tokens o en dinero de trocear el trabajo.
- La revisión humana de lo que deja cada sesión.
- La cosecha del conocimiento de la sesión antes de desecharla.
- La recuperación de documentos, salvo cuando mida el efecto de la longitud o de los distractores.
- Los sistemas de varios agentes como arquitectura, salvo en lo que aíslen el contexto.

## Evidence For

(Sin recoger todavía.)

## Evidence Against

(Sin recoger todavía.)

## Nuances & Caveats

- Trocear gasta más en bruto: el coste queda fuera de esta thesis, pero no se debe confundir «enfocar» con «ahorrar».
- Lo que la literatura muestre en general no sustituye a medirlo en el flujo de la persona.

## Verdict

**Status**: Investigating
