---
title: "Harness design for long-running application development (Rajasekaran, 2026)"
source: "https://www.anthropic.com/engineering/harness-design-long-running-apps"
type: articles
ingested: 2026-12-08
tags: [vendor-guidance, coding-agents, context-compaction, handoff, session-persistence, context-length]
summary: "Estudio de caso de Anthropic con ejecuciones únicas juzgadas por el autor, sin comparación controlada. Con Claude Sonnet 4.5 hacían falta reinicios de contexto; con Opus 4.5 se eliminaron y con Opus 4.6 también los sprints: el constructor trabajó más de dos horas seguidas en una ejecución de 3 h 50 min."
---

# Harness design for long-running application development

> Prithvi Rajasekaran (equipo Labs de Anthropic). 2026-03-24; modificado el 2026-10-18 según sus metadatos. Blog del fabricante, sin revisión por pares. Leído el 2026-12-08 en https://www.anthropic.com/engineering/harness-design-long-running-apps, que ese día redirige a https://www.anthropic.com/research/harness-design-long-running-apps.

## Qué se midió

- No hay medición controlada: ejecuciones únicas de un arnés de tres agentes (planificador, generador y evaluador) que construye aplicaciones desde un prompt de 1 a 4 frases. La calidad la juzga el autor.
- Modelos: Claude Sonnet 4.5 (arnés anterior), Opus 4.5 y Opus 4.6.
- Solo registra duración y coste, no tokens de contexto.

## Resultados

- Punto de partida, afirmado sin datos. Cita literal: «models tend to lose coherence on lengthy tasks as the context window fills» (sección «Why naive implementations fall short»).
- Sonnet 4.5: la compactación no bastaba y hacían falta reinicios de contexto con un artefacto de traspaso. Sin cifras.
- Opus 4.5. Cita literal: «Opus 4.5 largely removed that behavior on its own, so I was able to drop context resets from this harness entirely.» (sección «Scaling to full-stack coding»). Sesión continua con compactación automática, todavía con sprints.
- Opus 4.5, editor de juegos retro: agente solo, 20 min y 9 dólares; arnés completo, 6 h y 200 dólares, con 16 funciones en diez sprints. Según el autor, solo el juego del arnés funcionaba.
- Opus 4.6, estación de audio en el navegador, sin sprints: 3 h 50 min y 124,70 dólares. Cita literal: «Most of the time went to the builder, which ran coherently for over two hours without the sprint decomposition that Opus 4.5 had needed.» (sección «Results from the updated harness»).
- Planificador y evaluador siguieron aparte; el evaluador aún encontró funciones a medio hacer.

## Qué dice sobre la thesis

- **Mecanismo:** ambos, sin separarlos: longitud (pérdida de coherencia al llenarse la ventana) y varios objetivos por sesión.
- **Dirección:** matiza, inclinada en contra: con Sonnet 4.5 el contexto limpio era imprescindible; con Opus 4.5 y 4.6 una sesión continua construyó muchas funciones sin reinicios y luego sin sprints.
- **Relevancia:** directa (agentes de programación).

## Límites

- Del autor: el evaluador deja pasar errores; los supuestos de un arnés caducan con cada modelo.
- Míos: una ejecución por configuración; Opus 4.5 y 4.6 se prueban con prompts distintos; no compara con y sin reinicios en un mismo modelo; con compactación, una sesión continua no es un contexto largo íntegro.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares. Lo firma un empleado de Anthropic, empresa interesada en mostrar que cada modelo nuevo necesita menos andamiaje: es fuente autorizada de lo que hizo, no prueba de que una sesión continua rinda como sesiones separadas.
