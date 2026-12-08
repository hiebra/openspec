---
title: "La intención en el repositorio: reorientación hacia el daño a largo plazo de enterrar el plan (2026-12-08)"
type: notes
source: session
ingested: 2026-12-08
tags: [intent, planning-artifacts, coding-agents, openspec, long-term-maintenance, hypothesis, method]
summary: "La persona reorienta la thesis: existe para argumentar por qué guardar los planes revisados, no para describir la mecánica de OpenSpec. La afirmación central pasa a ser que enterrar el plan del código de un agente es más nocivo a largo plazo que no documentar código humano, porque esa intención solo existió en el plan. Retira tratar A y C como diferencia de grado concentrada en el código reciente, pide contrastarla por cuatro mecanismos y buscar lo que la tumbe, deja B, D y la premisa como sección práctica, y añade el público: gente que trabaja con qwen3.8-27b."
---

# La intención en el repositorio: reorientación hacia el daño a largo plazo de enterrar el plan

> Sesión del 8 de diciembre de 2026, después de la [reformulación centrada en el momento de modificar](2026-12-08-reformulacion-momento-de-modificar.md), que prevalece donde no choque. Marcas: [C] comprobado, [S] decisión o supuesto.

## El objetivo de la thesis

La thesis existe para dar argumentos sólidos de por qué guardar los planes revisados, con OpenSpec o una herramienta equivalente, no para describir la mecánica de OpenSpec. [S: decisión de la persona]

## La afirmación central

Va en el enunciado global y es lo primero que se contrasta: [S]

> Enterrar el plan de código hecho por agentes tiene consecuencias a largo plazo más nocivas que no documentar código humano, porque con código de agente la intención solo existió en el plan: nadie la tuvo nunca en la cabeza, no hay autor al que preguntar ni cuyo razonamiento reconstruir.

La persona retira tratar A y C como diferencia de grado concentrada en el código reciente: eso concede el largo plazo antes de contrastarlo. [S]

## Cómo se contrasta

Por sus mecanismos: [S]

1. La intención nunca existió fuera del plan (Balepur et al.: 59 % frente a 96 %).
2. Comportamiento que nadie decidió y que sin plan no se distingue de lo deliberado (27,3 % de las divergencias por hacer más de lo pedido; 1,87 veces más código redundante).
3. Volumen y velocidad de producción.
4. Si con el tiempo converge con el código humano olvidado (Krüger et al.) o si la diferencia persiste, y qué dice en contra Borg et al.

Se busca la evidencia que pueda tumbarla, no solo apoyarla: si a largo plazo converge, se dice. Si no hay estudios longitudinales, se dice que el largo plazo se apoya en mecanismos y no en resultados medidos, y la confianza se gradúa en consecuencia. [S]

Lo de B (why y what), D (el camino `git blame` → commit → proposal, los clones superficiales) y la premisa en 1.17.0 y 2.3.0 se queda como sección práctica de qué significa guardar bien el plan, subordinada a la afirmación central. [S]

## El público

La gente a la que va dirigida la thesis trabaja con el modelo qwen3.8-27b, abierto y de unos 27B, no con modelos frontera. Se tiene en cuenta en tres sitios: [S]

1. La mayoría de la evidencia se midió con modelos frontera: decir qué se extrapola y en qué sentido es probable que cambie con un modelo más pequeño (más comportamiento no decidido, más errores en el plan), y buscar evidencia con modelos abiertos de ese tamaño.
2. En D: si un modelo así sigue por sí solo el camino `git blame` → commit → proposal o necesita la instrucción explícita, y si cabe en su contexto.
3. En el argumento central: si un modelo más débil hace más nocivo enterrar el plan.

Si se puede ejecutar el modelo, se prueba con él el camino de D en el repositorio de juguete; si no, se dice y queda como prueba pendiente. No se verifican ni describen especificaciones del modelo que no se puedan comprobar. [S]

**Ejecutarlo.** Al principio, la credencial de `dashscope-intl.aliyuncs.com` del entorno devolvía «Invalid API-key provided», y la lista de modelos de `opencode.ai/zen` no incluía qwen3.8-27b. La persona guardó una clave nueva y la prueba se hizo: [prueba con qwen3.8-27b](2026-12-08-prueba-qwen3-8-27b-camino-al-plan.md). [C]

## Lo que sigue igual

Wiki limpia, un único commit final en `main` del hub, y el coordinador comprueba las citas decisivas. [S]
