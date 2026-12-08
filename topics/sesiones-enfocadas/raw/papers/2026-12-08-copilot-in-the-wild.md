---
title: "Agentic Coding in the Wild: Characterizing GitHub Copilot at Production Scale (Liu et al., 2026)"
source: "https://www.microsoft.com/en-us/research/wp-content/uploads/2026/08/ghcp_traces-6.pdf"
type: papers
ingested: 2026-12-08
tags: [session-size, coding-agents, context-length, context-compaction]
summary: "Describe 13,5 millones de sesiones del agente de GitHub Copilot en una semana de junio de 2026. La sesión mediana tiene 3 turnos de usuario y 15 llamadas al modelo (P90: 15 turnos y 100,5 llamadas) y el prompt mediano por llamada es de 68K tokens; el 7,8 % de las sesiones compacta. No contiene datos de resultado: los autores lo declaran como límite."
---

# Agentic Coding in the Wild: Characterizing GitHub Copilot at Production Scale

> Banruo Liu, Haoran Qiu, Íñigo Goiri et al. (UIUC; Microsoft Azure Research). PDF fechado el 30 de julio de 2026. Preprint: la página de Microsoft Research lo lista como «arXiv, July 2026» (arXiv:2608.00101); revisión por pares «no verificado». Leído el 2026-12-08 en https://www.microsoft.com/en-us/research/wp-content/uploads/2026/08/ghcp_traces-6.pdf.

## Qué se midió

- Telemetría anonimizada del agente de GitHub Copilot en Visual Studio y VS Code, primera semana de junio de 2026, en EE. UU.: 13,5 M de sesiones, 95,1 M de turnos, 3,2 M de usuarios y 760,5 M de llamadas al modelo.
- Más de 27 modelos, sin nombre («Model A», «Model B»…): no se pueden dar versiones.
- Un turno es un mensaje del usuario y toda la cadena autónoma que provoca.
- Solo metadatos, sin texto de prompts ni respuestas: no mide el éxito de las tareas.

## Resultados

Por sesión (Tabla 4):

| Métrica | Mediana | P75 | P90 | Media |
|---|---|---|---|---|
| Turnos de usuario | 3 | 7 | 15 | 6,1 |
| Llamadas al modelo | 15 | 42,8 | 100,5 | 40,6 |
| Llamadas a herramientas | 13 | 45,6 | 111,4 | 43,6 |
| Duración (min) | 4,2 | 39,5 | 177,8 | 62,6 |

- Por turno, mediana / P75 / P90: tokens de prompt sumados 227,6K / 654,0K / 1,50M.
- Por llamada: prompt mediano de 68K tokens. No da P90 ni P99.
- Compactación: 7,8 % de las sesiones (22,6 % de las que tienen prompts de más de 100K tokens). Se dispara con una mediana del 66 % del límite del modelo y elimina una mediana del 72,8 % de los tokens.
- Cita literal: «No quality signals. Without prompt/response content, we cannot correlate infrastructure efficiency with task completion quality.» (§11).

## Qué dice sobre la thesis

- **Mecanismo:** ninguno: solo da tamaños.
- **Dirección:** matiza. La sesión típica es corta (3 turnos) y una llamada típica ya lleva 68K tokens, con una cola de sesiones largas que llegan a compactar.
- **Relevancia:** directa (agentes de programación).
- Sin datos de resultado: registra el éxito o fallo de cada llamada a herramienta, no el de la tarea, así que no relaciona el tamaño de la sesión con el rendimiento.

## Límites

- De los autores (§11): sin señales de calidad; sin vista del servidor; carga cambiante.
- Míos: una semana y dos IDE; un turno no equivale a un objetivo. El texto de §4.2 da 160,2K tokens y 3 llamadas para el turno mediano, y la Tabla 4, 227,6K y 4,5. La v2 de arXiv (20 de noviembre de 2026) usa un conjunto mayor (103,7 M de sesiones) y da otras cifras: sesión mediana de 3 turnos, 20 llamadas y 3,8 min; prompt mediano de 61K. Esta nota recoge el PDF asignado.

## Credibilidad

- **Nivel:** media.
- Preprint. Firman autores de Microsoft y uno de UIUC en prácticas allí: acceso directo a la telemetría e interés comercial en el producto.
