---
title: "Best practices for Claude Code (Anthropic, 2026)"
source: "https://code.claude.com/docs/en/best-practices"
type: articles
ingested: 2026-12-08
tags: [vendor-guidance, coding-agents, multi-task, session-size, context-compaction, instruction-following]
summary: "Página de documentación de Claude Code, sin mediciones. Recomienda /clear entre tareas no relacionadas y una sesión nueva para construir a partir de una especificación, pero retira el consejo de gestionar el contexto con agresividad, porque los modelos actuales tienen ventana de 1M de tokens y compactación automática."
---

# Best practices for Claude Code

> Anthropic (documentación de Claude Code, sin firma). Sin fecha de publicación; modificada el 2026-12-03 según sus metadatos. Sin revisión por pares. Leído el 2026-12-08 en https://code.claude.com/docs/en/best-practices. Texto servido ese día: la página cambia.

## Qué se midió

- No se midió nada: es una guía de uso.
- Modelos que nombra: Claude Opus 5.5 (predeterminado), Fable 5.2, Sonnet 5.5 y Haiku 5.5.
- Tamaños: ventana de 1M de tokens en la mayoría de los modelos actuales; las sesiones inactivas de más de unos 200K tokens se compactan.

## Resultados

No hay resultados medidos. La página recomienda:

- `/clear` entre tareas no relacionadas. Lo argumenta por coste. Cita literal: «Every request sends the whole conversation, so a session that’s collected three unrelated tasks re-reads all three on every turn of the fourth.» (sección «Keep cost and context down»).
- La única frase que une contexto enfocado y calidad, afirmado sin datos. Cita literal: «/clear between tasks is still worth doing, because a focused context gets you better answers and costs less.» (sección «What you can stop doing»).
- Tras dos correcciones fallidas, empezar de cero. Cita literal: «/clear plus one new prompt that folds in what you learned works better almost every time.» (sección «Steer the session»). Afirmado sin datos.
- Sesión nueva, con contexto limpio, para construir a partir de `SPEC.md`; y `CLAUDE.md` corto, porque cada línea ocupa atención en todas las tareas. Afirmado sin datos.

Retira como consejos antiguos, sin datos:

- Gestionar el contexto con agresividad y usar subagentes para protegerlo: quedarse sin contexto ya es raro.
- Delegar la misma tarea en un subagente para mejorar la respuesta: no la mejora; un revisor que no ha visto el razonamiento sí ayuda.

## Qué dice sobre la thesis

- **Mecanismo:** ambos, solo afirmados. Interferencia: tareas no relacionadas, líneas de `CLAUDE.md` que no vienen al caso, intentos fallidos que el modelo relee. Longitud: la da por casi resuelta con la ventana de 1M y la compactación automática.
- **Dirección:** matiza. Mantiene la recomendación de un contexto por tarea, pero la justifica sobre todo por coste y declara obsoleta la gestión agresiva del contexto.
- **Relevancia:** directa (agentes de programación).

## Límites

- De la página: no declara ninguno; avisa de que otros consejos suyos pueden quedar obsoletos.
- Míos: ninguna afirmación lleva medición; no define qué es una respuesta mejor; mezcla coste y calidad; habla de tareas no relacionadas, no de tareas de un mismo plan.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares. Lo firma Anthropic, fabricante del producto, con interés comercial en él: es fuente autorizada de lo que recomienda, no prueba de que mejore los resultados.
