---
title: "Introducing GPT-5.5 (OpenAI, 2026)"
source: "https://openai.com/index/introducing-gpt-5-5/"
type: articles
ingested: 2026-12-08
tags: [context-length, context-rot, long-context-benchmark]
summary: "Anuncio de producto de OpenAI con una tabla de evaluaciones de contexto largo hechas por la propia empresa. En MRCR v2 de 8 agujas, GPT-5.5 baja del 98,1 % con 4K-8K tokens al 83,1 % con 64K-128K y al 74,0 % con 512K-1M; GPT-5.4 cae al 36,6 % en ese último tramo."
---

# Introducing GPT-5.5

> OpenAI (sin autores individuales). 23 de abril de 2026. Anuncio de producto en la web del fabricante, sin revisión por pares. Leído el 2026-12-08 en https://openai.com/index/introducing-gpt-5-5/.

Esta nota recoge solo el bloque «Long context» de la tabla de evaluaciones. Las pruebas las hizo OpenAI, fabricante del modelo; la página no describe el método.

## Qué se midió

- Tarea: OpenAI MRCR v2 con 8 agujas y Graphwalks (BFS y parents); la página solo las nombra.
- Modelos: GPT-5.5 y GPT-5.4, con razonamiento xhigh. Para comparar, Claude Opus 4.7 y, en las filas de 1M de Graphwalks, Claude Opus 4.6.
- Contexto: MRCR en ocho tramos, de 4K-8K a 512K-1M tokens; Graphwalks en 256k y 1M.
- Métrica: porcentaje en MRCR y F1 en Graphwalks. No se indican tamaño de muestra ni repeticiones.

## Resultados

MRCR v2 de 8 agujas, en porcentaje, GPT-5.5 / GPT-5.4:

- 4K-8K: 98,1 / 97,3.
- 8K-16K: 93,0 / 91,4.
- 16K-32K: 96,5 / 97,2.
- 32K-64K: 90,0 / 90,5.
- 64K-128K: 83,1 / 86,0.
- 128K-256K: 87,5 / 79,3 (Claude Opus 4.7: 59,2).
- 256K-512K: 81,5 / 57,5.
- 512K-1M: 74,0 / 36,6 (Claude Opus 4.7: 32,2).

Graphwalks, F1 en porcentaje, GPT-5.5 / GPT-5.4 / Claude:

- BFS 256k: 73,7 / 62,5 / 76,9 (Opus 4.7). BFS 1M: 45,4 / 9,4 / 41,2 (Opus 4.6).
- Parents 256k: 90,1 / 82,8 / 93,6 (Opus 4.7). Parents 1M: 58,5 / 44,4 / 72,0 (Opus 4.6).

Cálculo mío sobre la tabla: de 4K-8K a 64K-128K GPT-5.5 pierde 15,0 puntos y GPT-5.4, 11,3; la ventaja de GPT-5.5 aparece solo por encima de 128K (37,4 puntos en 512K-1M); la serie de GPT-5.5 no es monótona.

Cita literal: «Evals of GPT were run with reasoning effort set to xhigh and were conducted in a research environment, which may provide slightly different output from production ChatGPT in some cases.» (nota al pie de las tablas).

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** matiza: según el propio fabricante, la recuperación con varias agujas pierde entre 8 y 15 puntos a partir de 32K, dentro del tamaño de una sesión normal; en cambio, la pérdida a tamaños muy grandes se reduce mucho de una versión a la siguiente.
- **Relevancia:** indirecta (otras tareas: recuperación y recorrido de grafos).

## Límites

- Del autor: solo la nota sobre el entorno de investigación.
- Míos: el fabricante evalúa su propio modelo, sin método, tamaño de muestra ni intervalos; no dice de dónde salen las cifras de Claude, y Anthropic declara en su system card que puntúa GraphWalks con una métrica corregida, así que no son comparables sin más. A fecha de lectura la página remite a un modelo posterior, GPT-6.2.

## Credibilidad

- **Nivel:** baja.
- Sin revisión por pares ni método publicado. Lo firma OpenAI, que vende el modelo evaluado y elige qué pruebas y qué competidores mostrar. Es un dato del fabricante, no una medida independiente.
