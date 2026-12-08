---
title: "An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software (Abubakar et al., 2026)"
source: "https://arxiv.org/abs/2608.04661"
type: papers
ingested: 2026-12-08
tags: [agent-plans, planning-artifacts, coding-agents, mining-software-repositories, intent]
summary: "Busca planes de agente guardados en los directorios de plan de Claude Code, Cursor y Gemini (.claude/plans, .cursor/plans, .gemini/plans) en 36.710 repositorios de software de código abierto: solo encuentra 85 ficheros en 10 repositorios. 78 aparecen en un único commit y solo 7 se revisan después; los autores los describen como registros efímeros de tarea, y advierten que muchos planes se quedan en la máquina del desarrollador. No busca en carpetas de herramientas de spec-driven development como openspec/."
---

# An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software

> Muhammad Auwal Abubakar, Seyedmoein Mohsenimofidi, Jai Lal Lulla, Jie M. Zhang, Christoph Treude, Sebastian Baltes y Matthias Galster. ESEM 2026, categoría «Emerging Results, Vision & Reflection» (DOI 10.4230/LIPIcs.ESEM.2026.53). arXiv v1, 5 de agosto de 2026. Leído el 2026-12-08 en https://arxiv.org/abs/2608.04661.

## Qué se midió

- Repositorios de GitHub de «engineered software projects»: de 40.585 filtrados por metadatos, 36.710 clasificados como tales.
- Ficheros Markdown en los directorios de plan de tres herramientas: «.claude/plans/*.md .cursor/plans/*.md .gemini/plans/*.md» (figura 1). No se buscan otras ubicaciones, como las carpetas de herramientas de spec-driven development.
- Para separar lo compartido a propósito de lo guardado por accidente, si cada plan se revisó después, si se cita en incidencias o PR, y si el directorio se añadió luego a `.gitignore`.
- Qué trabajo apoyan los planes y qué información llevan (975 encabezados codificados a mano).

## Resultados

- Corpus final: 85 ficheros de plan en 10 repositorios, muy concentrado (66 en un solo repositorio).
- Conservación. Cita literal: «Most plan files (n = 78) appeared in one single commit, and 73 of these had no observed issue or pull-request reference. Only seven files were revised across multiple commits, and only two of those were also externally referenced. No repository later added the plan-file directory to .gitignore.»
- Conclusión de los autores. Cita literal: «committed plan files are therefore better characterized as ephemeral task records than as intentionally maintained project artifacts.»
- Lo que no ven. Cita literal: «Importantly, not all Agent Plans are preserved in public repository history; some may remain local artifacts on a developer's machine.»
- Contenido: sobre todo pasos de implementación, ficheros y ubicaciones concretas, y pruebas y validación.
- Los autores describen los planes como artefactos híbridos: «they may be drafted by the agent, reviewed or revised by the developer, and then used to guide execution».

## Qué dice sobre la thesis

- **Enunciado central, «el plan revisado ya existe»: matiza en contra, relevancia directa para los planes de agente genéricos.** Fuera de las herramientas de spec-driven development, guardar el plan en el repositorio es raro (85 ficheros en 36.710 repositorios), y lo guardado casi nunca se mantiene. Que el plan exista en la sesión no implica que se guarde.
- **Alcance:** no cubre OpenSpec ni herramientas equivalentes, que guardan los cambios en su propia carpeta (`openspec/changes/`), fuera de los directorios buscados. No mide si los planes se revisaron antes de ejecutarlos.
- **A favor del enunciado, de rebote:** lo que se pierde es un plan que ya existía; los autores dicen que muchos se quedan en local.

## Límites

- De los autores: estudio exploratorio de resultados emergentes; solo tres directorios de plan; los planes locales o guardados en otras rutas no se ven; corpus muy concentrado.
- Míos: código abierto público; un repositorio aporta el 78 % del corpus; nada sobre OpenSpec ni sobre revisión humana del plan.

## Credibilidad

- **Nivel:** media. Revisado en ESEM 2026 (pista de resultados emergentes), método de cribado descrito; muestra final pequeña y concentrada.
