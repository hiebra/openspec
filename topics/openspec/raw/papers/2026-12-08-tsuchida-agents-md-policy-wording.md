---
title: "Do Coding Agents Follow AGENTS.md? The Effect of Policy Wording on Instruction Compliance (Tsuchida et al., 2026)"
source: "https://arxiv.org/pdf/2611.04367"
type: papers
ingested: 2026-12-08
tags: [agents-md, instruction-following, open-weight-models, coding-agents, policy-wording]
summary: "Añade una sola norma comprobable (marcar con un comentario cada función Python tocada) al AGENTS.md o CLAUDE.md real de 86 tareas de CTXbench, en cuatro redacciones, y mide cuántas sesiones la cumplen en cuatro combinaciones de arnés y modelo, con tres repeticiones. En Claude Code, claude-opus-5 la cumple entre el 64,2 % y el 78,0 % y claude-sonnet-5 entre el 17,3 % y el 71,6 %; en qwen-code, gpt-oss-120b entre el 0,4 % y el 20,4 % y Qwen3-Coder-Next menos del 1,5 % en todas. Las redacciones condicionales se cumplen menos, y el modelo menos capaz depende más de la redacción."
---

# Do Coding Agents Follow AGENTS.md? The Effect of Policy Wording on Instruction Compliance

> Rikuto Tsuchida, Youmei Fan, Kazumasa Shimari, Raula Gaikovina Kula, Kenichi Matsumoto (NAIST, Wakayama, Osaka). arXiv 2611.04367, v1 del 3 de noviembre de 2026 (cs.SE). Carta enviada a IEICE Transactions on Information and Systems, sin revisión por pares todavía. Leído el 2026-12-08 en https://arxiv.org/pdf/2611.04367; lo relevante está en las secciones 2-5 y las tablas 2 y 3.

## Qué se midió

- 86 tareas de CTXbench (el benchmark de Gloaguen et al., con ficheros de contexto escritos por los desarrolladores) de 10 repositorios. Al final del AGENTS.md o CLAUDE.md existente se añade una norma, separada por una línea en blanco; el resto del fichero no cambia.
- La norma pide algo positivo y comprobable en cada cambio (tabla 1, redacción prescriptiva, literal): «Add the comment “# @tracked” on the line directly below the def line of every Python function you add or modify.» Otras tres redacciones: con un porqué (explicativa), condicional («If you add or modify a Python function, …») y prohibitiva («Never add or modify a Python function without …»).
- Combinaciones (tabla 2): Claude Code 2.1.227 con claude-opus-5 y con claude-sonnet-5; qwen-code 0.21.2 con gpt-oss-120b y con Qwen3-Coder-Next (ejecutados en local). Tres repeticiones por tarea y redacción; 1.032 sesiones por redacción.
- Cumplimiento: proporción de sesiones en las que todas las funciones añadidas o modificadas llevan el comentario; se excluyen las sesiones que no tocan ninguna función Python.

## Resultados

- Tabla 3 (porcentaje de cumplimiento, prescriptiva / explicativa / condicional / prohibitiva):
  - Claude Code / claude-opus-5: 78,0 / 77,2 / 64,2 / 70,7.
  - Claude Code / claude-sonnet-5: 71,6 / 49,4 / 35,6 / 17,3.
  - qwen-code / gpt-oss-120b: 6,7 / 20,4 / 0,8 / 0,4.
  - qwen-code / Qwen3-Coder-Next: 1,3 / 0,8 / 0,4 / 0,0.
- Sección 4, literal: «For Qwen3-Coder-Next, the compliance rate remained below 1.5% across all writing styles.»
- Sección 5, literal: «Writing style only matters once the agent follows the policy at all. On qwen-code, the two open-weight models stayed under 21% for every style we wrote. Because we ran these two models on qwen-code alone, we cannot tell whether the ceiling comes from the models, from the harness, or from the pair.»
- Dentro de Claude Code, el modelo menos capaz depende más de la redacción (sección 5): «for claude-sonnet-5 it ranged from 17.3% to 71.6% […] The less capable of the two models was the one whose compliance moved more with the writing style.»
- Las redacciones condicionales se cumplen menos que las directas en las tres combinaciones con diferencias significativas (rank-biserial 0,29 a 0,97); cuál es mejor entre prescriptiva y explicativa depende de la combinación.

## Qué dice sobre la thesis

- **Público (qwen3.8-27b), camino del código al plan — apoya que un modelo abierto puede seguir mucho peor una instrucción de `AGENTS.md`; relevancia directa para la instrucción, indirecta para el modelo.** Una norma que pide hacer algo en cada cambio, escrita en el fichero de contexto del repositorio, se cumple en tres de cada cuatro sesiones con el mejor modelo frontera y casi nunca con los dos abiertos. Si la instrucción para llegar al plan («antes de modificar, consulta el proposal por `git blame` y `git show`») vive solo en `AGENTS.md`, con un modelo abierto puede no cumplirse.
- **Matiza a Gloaguen et al.**, que en el mismo benchmark vio que los agentes, incluido Qwen Code con Qwen3-30b-coder, usan las herramientas que menciona el fichero. Una herramienta útil para la tarea se adopta; una norma que no ayuda a resolver la tarea (marcar funciones, o ir a buscar el plan) se ignora más.
- **Contradice a Chen (2026)**, donde Qwen3.6-27B cumple una prohibición visible igual que los frontera. Diferencias: aquí la norma está en el fichero de contexto de un agente real, al final de un fichero largo y escrito por otros, pide una acción y no una abstención, y se ejecuta con otro arnés.
- **Revisar el what / instrucciones**: la redacción importa más cuanto menos capaz es el modelo; las condicionales se cumplen menos. Para el público: instrucciones directas, no condicionales.

## Límites

- De los autores: un solo texto por redacción; una sola norma (un comentario marcador) y un criterio estricto (todas las funciones); exclusión de sesiones sin funciones Python, que sube los niveles; 10 repositorios, valores p quizá optimistas.
- Míos, y decisivo para el público: **modelo y arnés están confundidos**. Los abiertos solo corrieron en qwen-code y los frontera solo en Claude Code; los autores no pueden decir si el techo viene del modelo, del arnés o del par. Ninguno de los modelos es de unos 27B densos (gpt-oss-120b y Qwen3-Coder-Next son MoE con pocos parámetros activos); qwen3.8-27b no se evaluó. Mide una norma de forma, no una instrucción de consultar el historial.

## Credibilidad

- **Nivel:** media. Diseño sencillo y comprobable mecánicamente, tareas reales con ficheros de contexto reales, paquete de replicación; pero carta breve, sin revisión, con el confundido arnés-modelo que impide atribuir la diferencia al tamaño.
