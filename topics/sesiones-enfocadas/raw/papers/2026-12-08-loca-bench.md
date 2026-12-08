---
title: "LOCA-bench: Benchmarking Language Agents Under Controllable and Extreme Context Growth (Zeng et al., 2026)"
source: "https://arxiv.org/abs/2602.07962"
type: papers
ingested: 2026-12-08
tags: [context-length, context-rot, long-context-benchmark, context-compaction, failure-analysis, instruction-following]
summary: "Agentes con herramientas resuelven 15 tareas de oficina y datos mientras el entorno que deben leer crece de 8K a 256K tokens y la tarea no cambia. El éxito de Claude-4.5-Opus baja de 96,0 % con 8K a 65,3 % con 64K y 14,7 % con 256K; caen los siete modelos."
---

# LOCA-bench: Benchmarking Language Agents Under Controllable and Extreme Context Growth

> Weihao Zeng, Yuzhen Huang y Junxian He. 8 de febrero de 2026 (arXiv v1). Publicado después en ICML 2026 (PMLR 306), con revisión por pares: comprobado en proceedings.mlr.press/v306/zeng26g.html; las tablas 1 a 3 coinciden en ambas versiones. Leído el 2026-12-08 en https://arxiv.org/abs/2602.07962.

## Qué se midió

- Tarea: 15 tareas de agente sobre servidores simulados (Canvas, correo, BigQuery, WooCommerce), con andamiaje ReAct. No son de programación.
- Variable: los tokens de salidas de herramientas que el agente debe leer: 8K, 16K, 32K, 64K, 96K, 128K y 256K. El enunciado no cambia.
- Modelos: Claude-4.5-Opus (ventana de 200K), GPT-5.2-Medium (400K), Gemini-3-Flash, DeepSeek-V3.2-Thinking, MiniMax-M2.1, GLM-4.7 y Kimi-K2-Thinking. Lo que excede la ventana se trunca por el principio.
- Métrica: éxito binario, comprobado por script; 75 ejecuciones por longitud.

## Resultados

- Claude-4.5-Opus, de 8K a 256K: 96,0; 84,0; 84,0; 65,3; 45,3; 34,0; 14,7.
- GPT-5.2-Medium: 72,0; 70,7; 60,0; 52,0; 44,0; 38,7; 21,3.
- Gemini-3-Flash: 64,0 con 8K y 17,3 con 256K. DeepSeek-V3.2-Thinking: 78,7 y 6,7.
- Cita literal: «As the context grows, performance drops sharply even though the underlying task does not change, and the gap between frontier models and open-source models becomes increasingly pronounced.» (§1).
- La trayectoria real es más larga que el entorno: la de Claude-4.5-Opus mide de media 33K tokens con 8K, 68K con 32K y 114K con 64K (tabla 4).
- Con más contexto aumentan las restricciones olvidadas, la exploración que se detiene pronto y los valores alterados (§3.3).
- Mitigación con 128K: la llamada programática a herramientas sube a GPT-5.2-Medium de 38,7 a 49,3; la compactación lo deja en 36,0. Con el andamiaje Claude Agent, Claude-4.5-Opus baja de 34,0 a 26,7, atribuido por los autores al mal uso de subagentes.

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** apoya. Con la tarea fija, modelos de 2025 pierden éxito desde 16K-32K de entorno, con trayectorias medias de 30K a 70K tokens.
- **Relevancia:** indirecta (herramientas de oficina y datos), aunque el contexto crece como en una sesión de agente.

## Límites

- De los autores: no hay sección de limitaciones.
- Míos: un entorno mayor trae más datos que procesar, así que la longitud no queda aislada de la carga de trabajo; hay truncado en Claude-4.5-Opus (su trayectoria media con 128K es de 433K); sin intervalos de confianza; la media de Claude-4.5-Opus en la tabla 1 (68,1) no coincide con la de sus siete celdas (60,5).

## Credibilidad

- **Nivel:** alta. La subo desde «media» porque he comprobado la publicación en ICML 2026 con revisión por pares.
- Firman tres investigadores de HKUST, sin vínculo declarado con los fabricantes de los modelos.
