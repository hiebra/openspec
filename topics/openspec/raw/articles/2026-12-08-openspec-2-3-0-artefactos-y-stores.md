---
title: "OpenSpec 2.3.0: artefactos de un cambio, archivo y Stores (texto del producto)"
source: "https://www.npmjs.com/package/@fission-ai/openspec (paquete 2.3.0) y https://openspec.dev/docs/stores"
type: articles
ingested: 2026-12-08
tags: [openspec, planning-artifacts, intent, spec-driven-development, repository]
summary: "Lo que el texto de OpenSpec 2.3.0 dice sobre dónde queda la intención. El porqué va en la sección «Why» del proposal y las decisiones con su razón en design.md; las correcciones vuelven al plan solo si el agente lo sugiere y la persona acepta (skill update-change); al archivar, el cambio entero se mueve a openspec/changes/archive/ y ninguna skill de trabajo vuelve a leerlo. Desde la serie 2.x, los Stores (beta) sacan la planificación a un repositorio propio, sin sincronización y con registro por máquina."
---

# OpenSpec 2.3.0: artefactos de un cambio, archivo y Stores

> Texto del propio producto. Paquete npm `@fission-ai/openspec` 2.3.0 (modificado el 2026-12-02), descargado con `npm pack` y leído el 2026-12-08: `README.md`, `schemas/spec-driven/schema.yaml` y sus plantillas, y las plantillas de skills en `dist/core/templates/workflows/`. Página de documentación «Stores (beta)», leída el 2026-12-08 en https://openspec.dev/docs/stores. La persona comprobó antes OpenSpec 1.17.0; lo que sigue es de la 2.3.0 y puede no valer para la 1.x.

## Qué se comprobó

La premisa de la thesis: qué guarda OpenSpec en el repositorio, en qué artefacto queda el porqué, cómo vuelven al plan las correcciones y qué pasa con los proposals al archivar. Se leyó el texto, no se ejecutó la CLI.

## Resultados

**Dónde queda el porqué.** [C]

- Cada cambio es una carpeta `openspec/changes/<nombre>/` con `proposal.md`, `specs/`, `design.md` y `tasks.md`, junto al código (README, «See it in action»).
- El proposal lleva el porqué. Cita literal del esquema (`schema.yaml`, artefacto `proposal`): «Create the proposal document that establishes WHY this change is needed.» y «Focus on the "why" not the "how" - implementation details belong in design.md.»
- design.md lleva el porqué de las decisiones técnicas. Cita literal (artefacto `design`): «**Decisions**: Key technical choices with rationale (why X over Y?). Include alternatives considered for each decision.» Es opcional: se crea solo si se da alguna de las condiciones que enumera el esquema.
- El README presenta la revisión como parte del flujo: «Your AI writes these; you review the plan before any code is written.» Ningún paso la comprueba.

**Cómo vuelven al plan las correcciones.** [C]

- La skill de implementar (`apply-change.js`) manda pausar y sugerir, no actualizar: «Implementation reveals a design issue → suggest updating artifacts» y «When a task needs work beyond what the spec describes, surface the added scope and pause - never silently narrow, defer, or simplify away specified behavior».
- Existe una skill para revisar el plan (`update-change.js`, marcada «Experimental» en su variante de comando): «Use when the user wants to revise a change's plan, fold new decisions into it, or reconcile its artifacts after an edit. [...] Never edits code.»
- Llevar la corrección al plan depende, por tanto, de que el agente la señale y la persona la acepte. Es el «esfuerzo razonable» de B, no una garantía.

**Qué pasa al archivar.** [C]

- La skill de archivar mueve la carpeta entera del cambio a `openspec/changes/archive/YYYY-MM-DD-<nombre>/` (`archive-change.js`: «mv "<changeRoot>" "<planningHome.changesDir>/archive/<target-name>"»). Los deltas de specs se funden en `openspec/specs/`.
- Al spec principal solo pasa, del porqué, el apartado `## Purpose` de una capacidad nueva («Archive copies it into the main spec it creates»). El «Why» del proposal y las decisiones de design.md se quedan en la carpeta archivada.
- Ninguna de las skills de trabajo (`propose`, `explore`, `new-change`, `apply-change`) menciona leer `changes/archive/`; sí mandan leer las specs principales. Lo archivado queda en el repositorio y en su historial, pero el flujo no lo vuelve a consultar.

**Stores: la planificación fuera del repositorio del código (beta).** [C]

- README, «Why teams adopt OpenSpec»: «**Stores** are the answer — planning in a repo of its own. [...] One source of truth your whole team and every coding agent can read, across every repo.» y «Shared requirements — [...] right where their coding agent can read them. No drifting wiki.»
- Documentación: «OpenSpec normally lives inside one repo: an openspec/ folder next to the code it plans. A store moves that folder into a repository of its own, and several code repos can share it.» Se versiona y revisa con git: «Specs and changes get branches and pull requests the same way code does.»
- Condiciones y límites que la propia página declara: registro una vez en cada máquina («set up once on each machine»); «No sync, by design: OpenSpec never clones, pulls, or pushes. A stale checkout shows stale specs until you pull»; formato que puede cambiar entre versiones. Para que el agente vea a la vez el store y el código hace falta otro mecanismo beta, «Worksets».

## Qué dice sobre la thesis

- **Premisa:** confirmada en lo esencial para la 2.3.0. El porqué está en el proposal (y el de las decisiones, en design.md), todo en el repositorio, y el cambio archivado se conserva al lado del código. [C]
- **B (correcciones):** el producto no lleva solo las correcciones al plan; lo delega en una sugerencia del agente y en la decisión de la persona. [C]
- **Salvedad de D (consulta):** el flujo no vuelve a leer los proposals archivados. El porqué queda guardado, pero solo llega a quien lo busque a propósito (o al historial de git). [C]
- **D (sitio):** matiza. El propio fabricante ofrece guardar la planificación fuera del repositorio del código cuando un cambio abarca varios repositorios, con versión y revisión por git en el store. Pero las condiciones que declara (registro por máquina, sin sincronización, checkout que puede quedar obsoleto, beta) son justo las que D señala: fuera del repositorio nada garantiza que la intención siga ligada a la versión del código ni que el siguiente agente la tenga. Apunta al nivel 2 de D. [S: interpretación]

## Límites

- Texto del producto, no comportamiento medido: no se ejecutó la CLI ni se observó a un agente.
- Versión 2.3.0; la persona usa o usó la 1.17.0, cuyos comandos (`/opsx:*`) eran otros. Los Stores son de la serie 2.x y están en beta.
- Que el fabricante ofrezca los Stores no prueba que conserven la intención igual de bien: es una opción de diseño, no una medición.

## Credibilidad

- **Nivel:** alta para lo que el producto hace (texto literal y versionado); nula como evidencia de eficacia.
