---
title: "La intención en el repositorio: reformulación centrada en el momento de modificar (2026-12-08)"
type: notes
source: session
ingested: 2026-12-08
tags: [intent, planning-artifacts, coding-agents, openspec, git-history, hypothesis, method]
summary: "La persona rehace la thesis sobre la intención del código de agente tras ver la primera investigación: separa el momento de implementar del de modificar el código meses después de archivar, y centra la thesis en el segundo. A y C pasan a diferencia de grado concentrada en el código reciente; B se separa en revisar el why y revisar el what; D se gradúa según si el agente llega al proposal por el historial de git solo, con una instrucción explícita o no llega. Pide una investigación limpia que reutilice las fuentes ya ingeridas."
---

# La intención en el repositorio: reformulación centrada en el momento de modificar

> Sesión del 8 de diciembre de 2026, después de la primera investigación de la thesis. Continúa la [formulación inicial](2026-12-08-formulacion-intencion-en-el-repositorio.md) y la [reserva sobre D](2026-12-08-enunciado-global-y-reserva-sobre-d.md), que no se editan. Marcas: [C] comprobado, [S] decisión o supuesto.

## Por qué se reformula

La persona señala que la investigación mezcló dos momentos: [S: decisión de la persona]

1. **Durante el cambio.** En OpenSpec el proposal va al principio por definición, así que el agente lo tiene al implementar. D no tiene nada que probar ahí.
2. **Después de archivar**, cuando una persona o un agente modifica ese código meses más tarde. Ese es el momento de la thesis.

En ese momento, D no es «dentro o fuera del repositorio» en abstracto. En su flujo, cada tarea se commitea junto con su `tasks.md`, así que `git blame` → commit → `git show` del proposal en ese commit lleva al proposal de forma atómica, aunque luego se archive. [S: afirmación de la persona; comprobado después en [la prueba de la premisa](2026-12-08-premisa-historial-git-openspec.md)]

La thesis solo es cierta en la medida en que el proposal se revise, y hay que distinguir qué se revisa: el why, lo único que no se reconstruye desde el código, o también el what, que acota el comportamiento que nadie decidió. [S]

## La nueva formulación

Encargada por la persona, redactada por el agente sin esperar confirmación: [S]

- **A y C**, como diferencia de grado concentrada en el código reciente.
- **B** separada en **B-why** (revisar el why conserva la intención) y **B-what** (revisar el what acota lo no decidido), y qué revisión hace falta para que la thesis se cumpla.
- **D** graduada según si el agente llega al proposal por el historial de git: solo, con una instrucción explícita (`AGENTS.md` o skill), o no llega.

Al redactarla, el agente añadió una consecuencia que la persona no dijo: si la diferencia de C se concentra en el código reciente y el momento de la thesis es meses después, en ese momento preguntar al autor falla también con código humano, y la diferencia que queda es sobre todo la de A. [S]

## Cómo se investiga

- Investigación limpia, no una ronda más sobre la anterior: la ficha se rehace desde cero, sin rastros de rondas (el historial queda en git). [S]
- Se reutilizan las 21 fuentes ya ingeridas, reasignadas a la nueva formulación; las que ya no aporten se dejan fuera. [S]
- Solo se busca lo nuevo: si los agentes usan el historial de git (blame, log, mensajes de commit) para recuperar contexto, y la revisión humana del why frente al what en especificaciones. [S]
- Premisa: comprobar en OpenSpec 1.17.0 y 2.3.0 si se commitea `tasks.md` con cada tarea y qué ruta queda tras archivar; ingerir las pruebas de la persona con la 1.17.0. [S]
- Modelos: la sesión con Opus 5.5 y esfuerzo alto; un agente de búsqueda por pregunta nueva, con Opus y esfuerzo alto, dos o tres fuentes primarias cada uno. El coordinador comprueba las citas que deciden el veredicto. [S]
- Un solo commit final en `main` del hub, sin commits intermedios mientras haya agentes escribiendo. [S]
