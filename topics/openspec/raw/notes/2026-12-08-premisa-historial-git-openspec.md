---
title: "Premisa de la thesis en OpenSpec 1.17.0 y 2.3.0: del código al proposal por el historial de git (2026-12-08)"
type: notes
source: session
ingested: 2026-12-08
tags: [openspec, git-history, planning-artifacts, intent, experiment]
summary: "Comprobado en el texto y con la CLI de OpenSpec 1.17.0 y 2.3.0. OpenSpec no hace commits: el commit por tarea es del flujo de la persona. La skill de implementar marca la casilla de tasks.md al terminar cada tarea, así que el commit de la tarea lleva tasks.md. Archivar mueve el cambio a openspec/changes/archive/YYYY-MM-DD-<nombre>/. En un repositorio de prueba, git blame → commit → git show <commit>:<ruta del cambio>/proposal.md devuelve el proposal tras archivar, en las dos versiones; en un clon superficial que no llega al commit de la tarea, el camino se rompe."
---

# Premisa de la thesis en OpenSpec 1.17.0 y 2.3.0: del código al proposal por el historial de git

> Comprobación del agente coordinador, 8 de diciembre de 2026. Paquetes npm `@fission-ai/openspec` 1.17.0 y 2.3.0, leídos (`dist/core/templates/workflows/`) y ejecutados con Node 22.23.5. Marcas: [C] comprobado, [S] supuesto.

## Qué hace OpenSpec

- **No hace commits.** Ni la skill de implementar (`apply-change.js`) ni la de archivar (`archive-change.js`) mencionan `git commit`, en ninguna de las dos versiones. [C]
- **El commit por tarea es del flujo de la persona**: cada sesión empieza con el árbol limpio y su resultado se acepta con un commit, fuera de la sesión (cosecha de la sesión del 8 de diciembre de 2026, en la bandeja de entrada de `sesiones-enfocadas`). [S: regla de la persona, no del producto]
- **El commit de la tarea lleva `tasks.md`.** La skill de implementar, igual en las dos versiones, manda «Update task checkbox immediately after completing each task» y marcar la tarea «`- [ ]` → `- [x]`» en su `sourcePath` y `line`. Si la sesión implementa una tarea y se acepta con un commit, ese commit incluye el código y `openspec/changes/<nombre>/tasks.md`. [C en el texto; S que se cumpla siempre: depende de que el agente marque la casilla]
- **Archivar mueve el cambio entero** a `openspec/changes/archive/YYYY-MM-DD-<nombre>/` (`mv "<changeRoot>" "<planningHome.changesDir>/archive/<target-name>"`), con la misma regla de nombre en las dos versiones. [C]

## Prueba en un repositorio de juguete

Guion de shell, no conservado; sus pasos: un `slug.js`, `openspec init`, `openspec new change add-max-length`, un proposal con «## Why», una spec y un `tasks.md` con una tarea; commit del proposal; commit de la tarea con el código y la casilla marcada; `openspec archive add-max-length --yes`; commit del archivo. Igual en las dos versiones. [C]

| Paso | 1.17.0 | 2.3.0 |
|---|---|---|
| Ruta tras archivar | `openspec/changes/archive/2026-12-08-add-max-length/` | la misma |
| `git blame slug.js` | commit «apply 1.1: maxLength» | el mismo |
| Ficheros de ese commit | `slug.js` y `openspec/changes/add-max-length/tasks.md` | los mismos |
| `git show <commit>:openspec/changes/add-max-length/proposal.md` | devuelve el proposal con su «Why» | lo mismo |
| `git log --follow` del proposal archivado | sigue el renombrado hasta el commit del proposal | lo mismo |

**Clon superficial.** Con `git clone --depth 1`, `git blame` atribuye la línea al commit frontera (el del archivo, marcado `^`), y `git show` de la ruta original falla: «path 'openspec/changes/add-max-length/proposal.md' does not exist». Con profundidad suficiente para llegar al commit de la tarea, el camino funciona. [C] Las sesiones en la nube clonan con historial limitado (50 commits por defecto al crear una sesión): meses después, el commit de la tarea puede quedar fuera, y hace falta `git fetch --unshallow`. [S: dato de la herramienta de sesiones, no probado aquí]

## Qué dice sobre la thesis

- **Premisa de D:** confirmada en las dos versiones, con dos condiciones que no pone el producto: que el flujo haga un commit por tarea y que el historial llegue al commit de la tarea. [C]
- **D:** el camino es atómico y sobrevive al archivo. Se rompe con historial incompleto. [C]
- **Squash.** En otro repositorio de prueba, dos tareas de un mismo cambio fusionadas con `git merge --squash` y luego archivadas: `git blame` señala el commit del squash, que incluye `tasks.md`, y `git show` del proposal en ese commit funciona. Se pierde el detalle por tarea, no el camino. Un squash que mezcle varios cambios dejaría varios `tasks.md` en el commit, sin saber a cuál pertenece cada línea. [C para un cambio; S para varios]

## Límites

Repositorios de juguete, un cambio y una o dos tareas; no se probó un rebase, ni se usó un agente para recorrer el camino.
