---
title: "System Card: Claude Fable 5 & Claude Mythos 5 (Anthropic, 2026)"
source: "https://www-cdn.anthropic.com/2f9323abbcc4abe219577539efe19a623c9ca2bd/Claude%20Fable%205%20%26%20Claude%20Mythos%205%20System%20Card.pdf"
type: articles
ingested: 2026-12-08
tags: [context-length, context-rot, long-context-benchmark]
summary: "Informe del fabricante cuya única evaluación desglosada por tamaño de contexto es GraphWalks, hecha por Anthropic. Claude Mythos 5 baja del 91,1 % (256K) al 79,4 % (1M) en BFS y del 99,96 % al 97,5 % en parents; Claude Opus 4.8 baja del 85,9 % al 68,1 % y del 99,3 % al 83,3 %. No hay datos por debajo de 256K."
---

# System Card: Claude Fable 5 & Claude Mythos 5

> Anthropic (sin autores individuales). 9 de junio de 2026 (revisado el 11 de junio). Informe técnico del fabricante (317 páginas), sin revisión por pares. Leído el 2026-12-08 en https://www-cdn.anthropic.com/2f9323abbcc4abe219577539efe19a623c9ca2bd/Claude%20Fable%205%20%26%20Claude%20Mythos%205%20System%20Card.pdf.

Esta nota recoge solo la evaluación de contexto largo (§8.13, «Long context: GraphWalks»), la única del informe desglosada por tamaño de contexto. La hizo Anthropic, fabricante de los modelos.

## Qué se midió

- Tarea: GraphWalks: la ventana se llena con un grafo dirigido y el modelo debe hacer una búsqueda en anchura (BFS) o identificar los nodos padre (parents).
- Modelos: Claude Mythos 5, Claude Mythos Preview y Claude Opus 4.8, evaluados por Anthropic; GPT-5.5 con razonamiento xhigh, con las cifras del anuncio de OpenAI. Claude Fable 5 no tiene resultado (guion en la tabla 8.1.A).
- Contexto: dos subconjuntos, de 256K y de 1M tokens; ninguno menor.
- Métrica: F1, media de 5 ejecuciones en los modelos Claude; no se indica el número de problemas.

## Resultados

Tabla 8.13.A (F1), de 256K a 1M:

- BFS: Claude Mythos 5 91,1 → 79,4; Claude Mythos Preview 85,7 → 74,3; Claude Opus 4.8 85,9 → 68,1; GPT-5.5 73,7 → 45,4.
- Parents: Claude Mythos 5 99,96 → 97,5; Claude Mythos Preview 99,9 → 95,5; Claude Opus 4.8 99,3 → 83,3; GPT-5.5 90,1 → 58,5.
- Pérdida de 256K a 1M (cálculo mío): en BFS, 11,7 puntos Mythos 5, 17,8 Opus 4.8 y 28,3 GPT-5.5; en parents, 2,46, 16,0 y 31,6.
- Cita literal: «Claude Mythos 5 scored 79.4% on the BFS 1M subset and 97.5% on the parents 1M subset, averaged over 5 trials.» (§8.13).
- Cita literal: «1M context subset results are not reproducible via the public API, as the problems exceed its 1M token limit.» (§8.13).

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** matiza: incluso el mejor modelo pierde al pasar de 256K a 1M, aunque menos que Opus 4.8 y GPT-5.5, y en parents casi nada. No dice nada por debajo de 256K, donde se mueve una sesión normal.
- **Relevancia:** indirecta (otras tareas: recorrido de grafos sintéticos).

## Límites

- Del autor: los resultados de 1M no se pueden reproducir con la API pública. Anthropic corrige la métrica F1 publicada y cambia la instrucción de BFS (nodos a profundidad exactamente N); remite a la system card de Claude Opus 4.6.
- Míos: el fabricante evalúa sus propios modelos; solo dos tamaños; tarea sintética, ajena a la programación; sin intervalos de confianza. La tabla mezcla la puntuación corregida de Anthropic con las cifras de GPT-5.5 del anuncio de OpenAI (cotejadas: coinciden las cuatro), así que la comparación puede no ser homogénea.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares. Lo firma Anthropic, que vende los modelos evaluados y elige qué pruebas mostrar. Es un dato del fabricante, no una medida independiente.
