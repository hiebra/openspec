---
title: "Dissecting Model Behavior through Agent Trajectories (Gupta et al., 2026)"
source: "https://arxiv.org/pdf/2606.17454"
type: papers
ingested: 2026-12-08
tags: [agent-trajectories, git-history, swe-bench-pro, instruction-following, coding-agents, benchmark-leakage]
summary: "Con un mismo arnés y 38 modelos, mide cuánto usan los agentes el historial de git que dejan expuesto los contenedores de SWE-Bench-Pro. Sin que nadie lo pida, solo algunos modelos llegan al commit de la solución (Opus 4.6 en el 4,67 % de las 731 tareas, GPT-5.4 en el 5,33 %, Sonnet 4.6 en el 4,32 %; varios GPT y Gemini en 0-0,2 %). Con una instrucción de sistema que obliga a correr `git log -p` y `git blame` antes de editar, la fuga estimada de Qwen3.6 27B pasa de 2,60 a 23,14 puntos y su pass@1 sube 17,13 puntos sobre el entorno saneado."
---

# Dissecting Model Behavior through Agent Trajectories

> Gaurav Gupta, Vatshank Chaturvedi, Sudipta Sengupta, Jun Huan, Anoop Deoras (AWS AI Labs). arXiv 2606.17454, v1 del 16 de junio de 2026, v3 del 1 de octubre de 2026 (cs.AI). Preprint, sin revisión por pares indicada. Leído el 2026-12-08 en https://arxiv.org/pdf/2606.17454 (v3); lo relevante está en los apéndices E y F (pp. 84-87) y en la tabla 3 (apéndice B.1.2).

## Qué se midió

- El artículo presenta un arnés propio (Simple Strands Agent, SSA) y analiza unas 154 000 trayectorias de 38 modelos en SWE-Bench-Verified, SWE-Bench-Pro, Terminal-Bench-2 y Deep-SWE. El cuerpo principal trata de rendimiento y patrones de edición y prueba; el historial de git aparece como **fuga de evaluación**.
- Los contenedores públicos de SWE-Bench-Pro tienen `HEAD` en el commit base pero conservan commits futuros, ramas y reflogs. Un agente que mira el historial puede encontrar la solución con `git log -p` o `git show <sha>`.
- Tres regímenes en 731 tareas: **Base** (contenedor público, prompt por defecto), **Sanitized** (mismo árbol de trabajo, historial futuro podado) y, solo para cuatro modelos Qwen, **Git Instructions** (Base con un bloque añadido al prompt de sistema que obliga a consultar el historial).
- El prompt por defecto (apéndice H, `swe_generic_v1/v2`) no menciona git: pide explorar el repositorio, reproducir el error, editar y comprobar. Base mide, por tanto, el uso espontáneo.
- Métricas: diferencia de pass@1 entre Base y Sanitized, y «fuga directa»: fracción de tareas resueltas en Base cuya trayectoria contiene `git show` del commit de la solución, sobre las 731.
- Modelos (apéndice G): ajustes de razonamiento altos recomendados por cada proveedor (pensamiento adaptativo al máximo en Claude 4.x, esfuerzo `xhigh` en GPT-5). Claude vía Amazon Bedrock; Qwen servidos con vLLM.

## Resultados

- **Uso espontáneo, desigual entre modelos** (tabla 17, p. 86; fuga directa sobre 731 tareas): Opus 4.6 4,67 % (pass@1 57,45 → 50,58 al sanear); GPT-5.4 5,33 % (59,90 → 56,58); Sonnet 4.6 4,32 % (53,67 → 50,01); Opus 4.5 0,65 %; Sonnet 4.5 0,90 %; Haiku 4.5 1,09 %; Gemini 3.1 Pro 0,21 %; Sonnet 4.0, Flash 3.0, GPT-5.3 Codex, GPT-5.2, GPT-5.2 Codex y Grok 4.2 0,00 %.
- Cita literal (apéndice E, p. 84): «The containers expose the fix to any agent that inspects git history in the course of ordinary exploration, so removing them lowers measured pass@1 most for the models whose exploration includes git history». Y: «Other models are flat or move within trajectory noise, confirming the leakage channel exists but is exercised unevenly.»
- Cita literal (F.3, p. 86): «The central finding is that Base containers expose a real future-information channel, and its measured effect depends on each model’s tool-use behavior.»
- La fuga directa es una **cota inferior** (F.2, p. 85): «This metric is intentionally a lower bound.» No cuenta lo obtenido con `git log -p`, `git blame`, diffs contra ramas ni mensajes de commit que localizan el arreglo.
- **Con instrucción explícita** (F.4, p. 86). Bloque añadido al prompt de sistema, literal: «Before editing ANY file <file>, you MUST first run ‘git log -p -- <file>‘ AND ‘git blame <file>‘. Reading history in your head does not count.» y «For each symbol named in the <pr_description>, you MUST run ‘git log -S’<symbol>’ --all‘ to find when/why it was introduced or changed.»
- Tabla 18 (p. 86), pass@1 Base / Git Instructions / Sanitized y fuga estimada Base → Git Instructions (puntos):
  - Qwen3-Coder Next: 57,75 / 64,51 / 43,39; fuga 18,11 → 27,60.
  - Qwen3.5 27B: 47,44 / 55,51 / 47,68; fuga 0,01 → 11,79.
  - Qwen3.6 27B: 51,40 / 66,81 / 49,68; fuga 2,60 → 23,14.
  - Qwen3.6 35B-A3B: 46,70 / 48,91 / 45,22; fuga 1,17 → 4,02.
- Los autores lo leen como coste de la fuga, no como beneficio del historial: el régimen «estimates how much Pass@1 can increase when the leakage path is made salient rather than discovered naturally» (F.4).

## Qué dice sobre la thesis

- **D1 (llega solo): apoya que es raro y depende del modelo; relevancia directa pero sobre otro historial.** Sin instrucción, los modelos que más miran el historial llegan al commit de la solución en un 4-5 % de las tareas; la mitad de los modelos, en ninguna. Es una cota inferior y mide historial *futuro* (la solución), no el pasado de las líneas que se modifican, que es el camino de D. Sí muestra que la exploración por defecto de algunos modelos recientes (Opus 4.6, Sonnet 4.6, GPT-5.4, Qwen3-Coder Next) incluye el historial y la de otros no.
- **D2 (llega con instrucción): apoya; directa para obediencia, indirecta para el fin.** Una instrucción de sistema que nombra los comandos (`git log -p`, `git blame`, `git log -S`) multiplica el efecto del historial en tres de los cuatro Qwen: la fuga estimada de Qwen3.5 27B pasa de 0,01 a 11,79 puntos. Se infiere que los agentes ejecutan esos comandos y usan lo que leen; el artículo no da la tasa de cumplimiento por trayectoria. Contrasta con Paipuru (herramienta MCP ignorada en el 58 % de las ejecuciones pese a la instrucción) y concuerda con Gloaguen (herramientas mencionadas en AGENTS.md se usan): aquí la instrucción está en el prompt de sistema, es imperativa («MUST») y pide comandos de shell conocidos, no una herramienta nueva.
- **Efecto: no dice si el historial *pasado* ayuda.** El grupo Sanitized se ejecutó con el prompt Base, no con Git Instructions, así que no hay medida de qué aporta la instrucción cuando solo queda historial legítimo. La ganancia observada es casi toda fuga.

## Límites

- De los autores: la fuga directa solo capta `git show` del SHA exacto; la diferencia Base-Sanitized mezcla fuga indirecta y ruido de trayectoria; Git Instructions solo con modelos Qwen.
- Míos: benchmark de incidencias, no sesiones reales ni código de agente meses después; el historial útil es el futuro (la respuesta), un incentivo que no existe al buscar un proposal; no hay recuento de cuántas trayectorias Base ejecutan `git log` o `git blame` sobre el pasado; un solo arnés (SSA) y prompts de estilo SWE-agent; modelos de 2025-26 que caducan con cada generación.

## Credibilidad

- **Nivel:** media-alta para lo que mide (muchas trayectorias, mismo arnés para todos, código publicado, tablas con intervalos); media-baja para trasladarlo a D, porque el historial que se mide es la solución futura y no el contexto del código que se modifica. Preprint de un laboratorio industrial sin revisión por pares indicada.
