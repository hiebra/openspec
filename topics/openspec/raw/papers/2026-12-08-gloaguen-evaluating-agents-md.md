---
title: "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? (Gloaguen et al., 2026)"
source: "https://arxiv.org/html/2602.11988"
type: papers
ingested: 2026-12-08
tags: [agents-md, claude-md, context-files, coding-agents, instruction-following, swe-bench]
summary: "Mide el efecto de los ficheros de contexto del repositorio (AGENTS.md, CLAUDE.md) en cuatro agentes sobre SWE-bench Lite y un benchmark nuevo de 138 tareas de 12 repositorios con ficheros escritos por sus desarrolladores. Los agentes siguen bien sus instrucciones (uv se usa 1,6 veces por tarea si el fichero lo menciona, frente a menos de 0,01 si no), pero el éxito no cambia de forma significativa (+2,4 % con los de los desarrolladores, p = 0,21; −0,5 % y −2 % con los generados por LLM) y el coste sube más de un 20 %."
---

# Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?

> Thibaud Gloaguen, Niels Mündler-Sasahara, Mark Niklas Müller, Veselin Raychev, Martin Vechev (ETH Zurich y LogicStar.ai). arXiv 2602.11988, v1 del 12 de febrero de 2026, v3 del 29 de septiembre de 2026 (cs.SE). Preprint: sin comentario de publicación en arXiv. Leído el 2026-12-08 en https://arxiv.org/html/2602.11988 (v3).

## Qué se midió

- Tres condiciones por tarea: sin fichero de contexto (None), con uno generado por el propio agente con su comando de inicialización recomendado (LLM) y con el que los desarrolladores tienen en el repositorio (Dev, solo en el benchmark nuevo).
- Dos conjuntos: SWE-bench Lite (300 tareas, 11 repositorios populares sin ficheros de contexto) y CTXbench, creado por los autores: 138 tareas de 12 repositorios Python poco conocidos que ya tenían AGENTS.md o CLAUDE.md en la raíz. Las descripciones de tarea y parte de las pruebas las genera un LLM y se revisan a mano.
- Agentes y modelos: Claude Code con Sonnet-4.5; Codex con GPT-5.2 y GPT-5.1 mini; Qwen Code con Qwen3-30b-coder. Una ejecución por tarea. El fichero se escribe como CLAUDE.md o AGENTS.md y el arnés lo mete en el contexto.
- Métricas: tasa de resolución (pasan todas las pruebas), pasos y coste. Además, análisis de trazas: herramientas usadas, pasos hasta tocar un fichero del parche real y tokens de razonamiento.

## Resultados

- Efecto en el éxito (sección 4.2, tabla 3): los ficheros generados por LLM bajan la resolución de media un 0,5 % en SWE-bench y un 2 % en CTXbench (p = 0,87 y 0,37); los de los desarrolladores la suben un 2,4 % (p = 0,21) y superan a los generados (p = 0,038). Ninguno cambia el éxito de forma significativa frente a no tener fichero. Los de los desarrolladores mejoran a todos los agentes «but Claude Code» (sección 4.2).
- Coste: los generados suben el coste un 20 % y un 23 % de media (p < 0,001 %); los de los desarrolladores, hasta un 19 %.
- Los agentes siguen las instrucciones (sección 4.3): «uv is used 1.6 times per instance on average when mentioned in the context files, compared to fewer than 0.01 times when it is not mentioned, and repository-specific tools are used 2.5 times per instance on average when mentioned, compared to fewer than 0.05 times when they are not mentioned». Cita literal, misma sección: «this result implies that the absence of improvements when using context files is not due to a lack of instruction-following capabilities.»
- Cita literal (resumen): «we find that while instructions in the context files are well followed by coding agents, repository overviews, although popular and recommended by model providers, are not helpful.»
- Los resúmenes del repositorio no acortan el camino hasta los ficheros relevantes (figura 4). GPT-5.1 mini busca y relee el fichero de contexto varias veces aunque ya lo tiene en el contexto.
- Apéndice B: si se borra el resto de la documentación (`.md`, `docs/`, ejemplos), los ficheros generados por LLM sí mejoran el éxito un 2,7 % de media: lo que aportan ya estaba en el repositorio.
- Conclusión de los autores (sección 6): los ficheros de contexto «should only contain specific additional instructions beyond what is already available in the codebase».

## Qué dice sobre la thesis

- **Salvedad de D (que lo guardado en el repositorio no lo consulte nadie): la refuta para los ficheros que el arnés carga al empezar.** Lo que está en CLAUDE.md o AGENTS.md llega al agente y este lo sigue, con cuatro agentes y modelos distintos. Directa.
- **D3 (un agente en sesión nueva usa igual lo guardado fuera): apoya D de forma indirecta, por un solo lado.** Mide solo lo de dentro. Muestra que el mecanismo que hace fiable lo de dentro es que el arnés lo carga sin que el agente lo pida, no estar en el repositorio en sí: un fichero del repositorio que no se carga solo (por ejemplo, lo archivado en OpenSpec) no tiene esa garantía.
- **Matiza el valor práctico de D:** que el agente siga lo de dentro no mejora el éxito medido por pruebas, y lo que repite lo que ya está en el repositorio no aporta nada. Las pruebas no miden si se respetó la intención, así que esto no dice si un plan con intención real ayudaría.
- No trata de intención ni de planes: los ficheros contienen sobre todo comandos, herramientas y resúmenes del repositorio.

## Límites

- De los autores: solo Python, un lenguaje muy presente en el entrenamiento; solo tasa de resolución, no eficiencia ni seguridad.
- Míos: una ejecución por tarea; 12 repositorios en CTXbench; tareas y pruebas generadas en parte por LLM (revisadas a mano). Mide seguimiento de instrucciones operativas (qué herramienta usar), no de decisiones de diseño. Las cifras por agente solo están en figuras.

## Credibilidad

- **Nivel:** media-alta.
- Grupo con trayectoria en evaluación de agentes (ETH Zurich, SRI Lab), pruebas de significación (Cochran-Mantel-Haenszel, McNemar), tres versiones con ablaciones añadidas y código de evaluación descrito. Sin revisión por pares confirmada. Modelos de finales de 2025.
