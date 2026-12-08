---
title: "Best practices (OpenAI, 2026)"
source: "https://developers.openai.com/codex/learn/best-practices"
type: articles
ingested: 2026-12-08
tags: [vendor-guidance, coding-agents, multi-task, session-persistence, context-compaction]
summary: "Guía de OpenAI para Codex, sin fecha y sin mediciones. Recomienda un chat por unidad coherente de trabajo y cuenta como error usar un solo chat para todo un proyecto, pero también aconseja seguir en el mismo chat mientras el trabajo pertenezca al mismo problema, porque conserva el hilo del razonamiento."
---

# Best practices

> OpenAI (guía de Codex, sin firma). Sin fecha de publicación ni de modificación visibles; el año del título es el de la lectura. Sin revisión por pares. Leído el 2026-12-08 en https://developers.openai.com/codex/learn/best-practices, que ese día redirige a https://learn.chatgpt.com/guides/best-practices. El texto es el servido ese día: la página cambia.

## Qué se midió

- No se midió nada. Es una guía para quien empieza con Codex, sin experimentos, métricas ni muestras.
- Modelos que nombra: GPT-6.2 Sol, GPT-6.2 Astra, GPT-6 Luna y GPT-6 Astra.
- No da ningún tamaño de contexto en tokens ni umbral de compactación.

## Resultados

No hay resultados medidos. Lo que la página recomienda, todo ello afirmado sin datos:

- Los chats largos afectan a la calidad. Cita literal: «Chats accumulate context, decisions, and actions over time, so managing them well has a big impact on quality.» (sección «Organize long-running chats»).
- Un chat por unidad de trabajo, con continuidad dentro del mismo problema. Cita literal: «Keep one chat per coherent unit of work. If the work is still part of the same problem, staying in the same chat is often better because it preserves the reasoning trail. Fork only when the work truly branches.» (misma sección).
- Entre los errores frecuentes. Cita literal: «Using one chat for an entire project instead of one chat per coherent outcome. This leads to bloated context and worse results over time» (sección «Common mistakes»).
- Usar `/compact` cuando el chat se alarga; Codex también compacta solo.
- Descargar en subagentes el trabajo acotado (exploración, pruebas, triaje) para que el agente principal siga centrado en el problema central.
- Mantener `AGENTS.md` corto y preciso, y limitar cada skill a un solo trabajo.

## Qué dice sobre la thesis

- **Mecanismo:** ambos, solo afirmados y sin separar: contexto hinchado (longitud) y un resultado coherente por chat (objetivos).
- **Dirección:** matiza. Apoya como consejo no acumular un proyecto entero en un chat, pero la unidad que propone es el problema, no la tarea, y defiende la continuidad dentro de él.
- **Relevancia:** directa (agentes de programación).

## Límites

- De la página: no declara ninguno. Se dirige a usuarios nuevos.
- Míos: ninguna afirmación lleva medición; no define qué es una unidad coherente de trabajo ni cuándo un chat es demasiado largo; no tiene fecha y ha cambiado de dominio, así que no se sabe a qué versión del producto corresponde cada consejo.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares. Lo firma OpenAI, fabricante de Codex, con interés comercial en él: es fuente autorizada de lo que recomienda, no prueba de que mejore los resultados.
