---
title: "La intención en el repositorio: ajuste del enunciado central (2026-12-08)"
type: notes
source: session
ingested: 2026-12-08
tags: [intent, planning-artifacts, coding-agents, openspec, hypothesis, method]
summary: "La persona ajusta el enunciado central: la comparación humano/IA no se sostiene como titular ni en coste de mantenimiento (Borg et al.) ni en olvido a largo plazo (Krüger et al.). El nuevo enunciado: con código humano, documentar la intención es trabajo extra que casi nadie hace; con agentes, el plan revisado ya existe y está pagado, y enterrarlo es tirar la única captura de la intención, en el código con más comportamiento no decidido, cuando guardarlo cuesta casi cero. De la comparación se rescatan tres afirmaciones de apoyo con su alcance; la diferencia es de existencia de la intención, no de memoria, y lo único que no se sostiene es el coste de mantenimiento medido."
---

# La intención en el repositorio: ajuste del enunciado central

> Sesión del 8 de diciembre de 2026. Prevalece sobre la [reorientación hacia el daño a largo plazo](2026-12-08-reorientacion-enterrar-el-plan.md) donde choque. Marcas: [C] comprobado, [S] decisión o supuesto.

## Por qué se ajusta

La comparación humano/IA no se sostiene como titular a nivel de coste de mantenimiento (Borg et al.) ni de olvido a largo plazo (Krüger et al.), así que no va en el enunciado central. [S: decisión de la persona, a la vista de la investigación anterior]

## Enunciado central

> Con código humano, documentar la intención es trabajo extra que casi nadie hace; con agentes, el plan revisado ya existe y su coste ya está pagado, así que enterrarlo es tirar la única captura de la intención que se hizo, en el código con más comportamiento no decidido, cuando guardarlo (commit atómico con `tasks.md`) cuesta casi cero.

Se contrasta, incluido si de verdad el plan revisado existe en la práctica (Abubakar et al.: los planes rara vez se guardan). [S]

## Afirmaciones de apoyo, rescatadas de la comparación humano/IA

Cada una con su fuente, su alcance y su confianza: [S]

1. **No hay ventana en la que alguien sepa por qué.** El autor humano conoce su código al principio y lo olvida en uno o dos meses; quien delega en un agente no lo conoce ni el primer día (Balepur et al.: 59 % frente a 96 %). El plan es la única fuente desde el primer día, no solo a largo plazo.
2. **Comportamiento no decidido.** Los agentes hacen más de lo pedido (27,3 % de las divergencias) y dejan más código redundante (1,87 veces, un solo repositorio); sin plan, eso no se distingue de lo deliberado.
3. **La diferencia crece con la autonomía de la herramienta** (Borg et al. mide asistentes filtrados, no agentes autónomos) y previsiblemente con modelos más débiles como qwen3.8-27b, lo que la serie de pruebas puede apoyar o no.

## Corrección de la persona sobre el punto 1 y el olvido

En la misma sesión, la persona corrige el ajuste: [S: decisión de la persona]

- El olvido humano (Krüger et al.) no es un argumento en contra y no aparece como «lo que no se sostiene». Mide memoria, no intención: que el autor olvide no implica que no hubiera una intención en lo que programó, y su código sigue reflejando decisiones que se pueden reconstruir.
- La diferencia con el código de agente es de **existencia, no de memoria**: parte de su comportamiento no responde a ninguna decisión (hace más de lo pedido, código redundante), así que no hay un porqué que reconstruir, y solo el plan revisado separa lo decidido de lo accidental.
- El punto 1 se reformula en esos términos, y Krüger et al. se usa solo para acotar: muestra que la memoria no protege la intención en ningún caso, no que humano e IA converjan.

## Lo que no se sostiene

Solo el coste de mantenimiento medido (Borg et al., con su alcance: asistentes filtrados, no agentes autónomos). Se deja explícito para que nadie lo use como argumento. [S]

## Lo que sigue igual

El público (qwen3.8-27b), la sección práctica de qué significa guardar bien el plan (why, what, camino por el historial, premisa en 1.17.0 y 2.3.0), wiki limpia, commit final único y comprobación de las citas decisivas por el coordinador. [S]
