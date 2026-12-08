---
title: "Model configuration (Anthropic, 2026)"
source: "https://code.claude.com/docs/en/model-config"
type: articles
ingested: 2026-12-08
tags: [vendor-guidance, coding-agents, context-compaction, session-size, context-length]
summary: "Página de documentación de Claude Code, sin mediciones de calidad. Fija los umbrales de compactación automática: en los modelos con ventana nativa de 1M el valor «auto» es 400K y la compactación se ejecuta hacia los 367K tokens; Sonnet 4.6 y Opus 4.6 sin contexto ampliado compactan en 200K."
---

# Model configuration

> Anthropic (documentación de Claude Code, sin firma). Sin fecha de publicación; modificada el 2026-12-07 según sus metadatos. Sin revisión por pares. Leído el 2026-12-08 en https://code.claude.com/docs/en/model-config. El texto es el servido ese día: la página cambia.

## Qué se midió

- No se midió nada. Describe configuración: no hay ningún dato de calidad frente a tamaño de contexto.
- Modelos que nombra, entre otros: Fable 5.2; Opus 5.5, 4.7 y 4.6; Sonnet 5.5, 5 y 4.6; Haiku 5.5.
- Tamaños de contexto: 200K, 400K y 1M de tokens.

## Resultados

No hay resultados medidos. La página documenta:

- Ventana de 1M por defecto en los modelos Fable, Sonnet 5 y posteriores, Haiku 5.5 y Opus 4.7 y posteriores.
- Umbral por defecto en esos modelos. Cita literal: «On auto at 400K, compaction runs at about 367K tokens.» (sección «Compaction near 400K on a 1M model»). Con `/autocompact 1M`, hacia los 967K.
- Sonnet 4.6 y Opus 4.6 sin contexto ampliado compactan en el límite de 200K. Las sesiones en la nube pueden compactar antes.
- Motivo. Cita literal: «By default, your session uses auto, an auto-compact window that Anthropic tunes per model for the best cost and performance.» (misma sección). El aviso del producto solo menciona el coste de las sesiones largas; la parte de rendimiento, afirmado sin datos.
- Una sesión supera los 400K, entre otros casos, si cada petición lleva más de unos 180K tokens de prompt de sistema, herramientas e instrucciones, o si reanuda una conversación que ya los supera.
- Sobre Fable. Cita literal: «Size up larger tasks: give it work you would normally break into pieces. It holds long sessions without losing the thread.» (sección «Work with Fable»). Afirmado sin datos.

## Qué dice sobre la thesis

- **Mecanismo:** longitud, solo como umbral operativo. De interferencia no dice nada.
- **Dirección:** matiza. Da el tamaño al que el producto sustituye el historial por un resumen (200K o unos 367K tokens), que acota cuánto contexto acumula una sesión por defecto; y para Fable aconseja no trocear el trabajo, lo contrario de la thesis, sin datos.
- **Relevancia:** directa (agentes de programación).

## Límites

- De la página: Anthropic sigue evaluando `auto` y puede cambiarlo en modelos futuros; los umbrales dependen de la versión de Claude Code.
- Míos: ninguna medición de calidad según el llenado del contexto; el único motivo explicado es el coste; no dice qué rendimiento se optimiza.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares. Lo firma Anthropic, fabricante del producto, con interés comercial en él y en sus modelos: es fuente autorizada de los umbrales, no prueba de que sean los mejores para la calidad.
