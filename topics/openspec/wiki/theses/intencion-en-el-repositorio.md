---
title: "Thesis: la intención del código de un agente solo se conserva registrada, revisada y guardada en el mismo repositorio"
type: thesis
status: investigating
created: 2026-12-08
updated: 2026-12-08
verdict: pending
confidence: low
volatility: hot
core_claim: "La intención que hay detrás del código generado por un agente no se puede reconstruir a partir del código: solo se puede contar con la que quedó escrita en la planificación acordada con la persona, revisada por ella y guardada en el mismo repositorio que el código; por eso registrarla, revisarla y guardarla ahí es mucho más importante con código de agente que con código humano."
key_variables: [autor del código, código sin motivo, recursos para recuperar la intención sin registro, revisión del plan, lugar donde se guarda el plan, quién toca el código después, modelo y versión]
falsification: "El código sin motivo es igual de frecuente en proyectos humanos o raro en el código de agente que llega a quedarse; la intención se recupera igual de bien sin registro; revisar el plan no detecta lo que nadie decidió; u otro sitio distinto del repositorio la conserva igual de bien, ligada a la versión y al alcance del siguiente agente."
tags: [thesis, intent, planning-artifacts, coding-agents, openspec]
summary: "Si la intención que hay detrás del código generado por un agente solo se conserva cuando queda escrita en un plan acordado, revisado por la persona y guardado en el mismo repositorio que el código, y si por eso importa mucho más que con código humano. Cuatro afirmaciones encadenadas (A–D), cada una con sus criterios de refutación. OpenSpec es el ejemplo. En investigación, sin evidencia recogida todavía."
sources:
  - raw/notes/2026-12-08-formulacion-intencion-en-el-repositorio.md
  - raw/notes/2026-12-08-enunciado-global-y-reserva-sobre-d.md
---

# Thesis: la intención del código de un agente solo se conserva registrada, revisada y guardada en el mismo repositorio

> Formulación acordada con la persona el 8 de diciembre de 2026, afirmación por afirmación: [nota de la sesión](../../raw/notes/2026-12-08-formulacion-intencion-en-el-repositorio.md). La nota recoge también el diseño reducido de la investigación. El visto bueno al enunciado global y la reserva de la persona sobre D están en una [segunda nota](../../raw/notes/2026-12-08-enunciado-global-y-reserva-sobre-d.md). OpenSpec es la herramienta de ejemplo. En investigación: todavía no hay evidencia recogida.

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

(Sin recoger todavía.)

## Evidence Against

(Sin recoger todavía.)

## Nuances & Caveats

- **D se gradúa, no se aprueba o suspende.** La persona duda de que haga falta ser tan tajante con que la intención tenga que estar en el repositorio. D se mantiene como se acordó, y la investigación dice cuál de tres niveles sostiene la evidencia: el repositorio es el único sitio con el que se puede contar; es el más fiable, pero otros también sirven en ciertas condiciones; o es uno de varios equivalentes. Si sale el segundo o el tercero, D y el enunciado global se reescriben después. Que D salga debilitada no arrastra a A, B ni C.
- **Dos salvedades que no refutan.** Que en la práctica los planes se acepten sin revisar, y que lo guardado en el repositorio no lo consulte nadie. La thesis dice justo que un plan sin revisar no cuenta; si la revisión real o la consulta resultan raras, es un dato sobre la práctica que el veredicto debe recoger.
- **Lo que se argumenta y no se mide.** Que del código de un agente «nadie responde», y el «mucho más» de C, que es una diferencia de clase y no un factor.
- **C es sobre todo una deducción de A y B.** Su contenido propio son sus tres criterios.
- **La premisa está por comprobar.** Qué guarda OpenSpec en el repositorio, en qué artefacto queda el porqué, cómo vuelven al plan las correcciones y qué pasa con los proposals al archivar. Se comprueba en el texto del producto, anotando la versión.
- **Hay pruebas propias sin ingerir.** La cosecha de la sesión del 8 de diciembre de 2026, en la bandeja de entrada del tema `sesiones-enfocadas`, tiene pruebas con OpenSpec 1.17.0 destinadas a este tema. No cuentan como evidencia hasta que se ingieran.
- Lo que la literatura muestre en general no sustituye a comprobarlo en el flujo de la persona.

## Verdict

**Status**: Investigating
