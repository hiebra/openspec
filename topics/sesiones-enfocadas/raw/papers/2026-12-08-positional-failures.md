---
title: "Positional Failures in Long-Context LLMs: A Blind Spot in Reasoning Benchmarks (Zhang et al., 2026)"
source: "https://arxiv.org/abs/2605.23170"
type: papers
ingested: 2026-12-08
tags: [position-bias, distractors, interference, context-length, context-rot]
summary: "Experimento factorial que cruza posición de la tarea, tipo de relleno y longitud (8K, 32K y 64K tokens) en nueve modelos. Con la tarea al final la exactitud se mantiene entre el 86 % y el 100 %; con la tarea en medio de otros problemas parecidos cae hasta 94 puntos, y el 76 % de esos errores coincide con la respuesta de un problema del relleno."
---

# Positional Failures in Long-Context LLMs: A Blind Spot in Reasoning Benchmarks

> Chuyifei Zhang, Hongyu Cui, Xiaowen Huang et al. (Beijing Jiaotong University y Central South University of Forestry and Technology). 22 de mayo de 2026 (v1). Preprint de arXiv, sin revisión por pares (el campo «Comments» no cita congreso). Leído el 2026-12-08 en https://arxiv.org/abs/2605.23170 (PDF v1).

## Qué se midió

- Tarea: un problema de GSM8K (aritmética) o ARC-Challenge (opción múltiple) incrustado en relleno. Tres factores: posición (al final o en medio), relleno (problemas de GSM8K resueltos, ws; los mismos sin resolver, qo_v2; prosa neutra) y longitud.
- Modelos: Qwen 2.5-7B-Instruct, MiMo-v2-Flash, GLM-4.7-FlashX, DeepSeek-V3.2 (razonamiento) y Kimi k2.5; después, DeepSeek-V4-Pro, MiMo-V2.5-Pro, Kimi-K2.6 y GLM-5.1.
- Contexto: 8K, 32K y 64K tokens.
- Métrica: exactitud; caída = exactitud en medio menos exactitud al final. Muestra: N = 50 por celda.

## Resultados

- Tarea al final. Cita literal: «End-position accuracy stays high across all models and tiers (86%–100%), and end-position filler penalties fall within ±6pp across ws and qo_v2 conditions (Appendix A).» (§4.1).
- Tarea en medio de problemas resueltos (ws), caída a 8K / 32K / 64K: MiMo-v2-Flash −12 / −24 / −88 puntos; GLM-4.7-FlashX −12 / −20 / −34; Qwen −86 / −84 / −94; DeepSeek-V3.2 0 / 0 / 0.
- Relleno neutro: tres de los cinco modelos iniciales quedan dentro de ±4 puntos en los tres tamaños; Qwen pierde 4, 29 y 30 (§4.3).
- Preguntas sin resolver (qo_v2) a 64K: de −22 (DeepSeek-V3.2) a −94 (MiMo-v2-Flash).
- Modelos nuevos: con ws a 64K, tres de cuatro quedan dentro de ±6 puntos; con qo_v2 la caída persiste, de −16 a −56 (tabla 16).
- Cita literal: «76% of middle-position errors match a filler question’s gold answer, compared with 22% at the end position» (§4.3).
- Cita literal: «Neither filler type nor context length alone predicts middle-position failures.» (§5.3).

## Qué dice sobre la thesis

- **Mecanismo:** ambos.
- **Dirección:** matiza: la longitud sola (relleno neutro, o tarea al final) apenas daña hasta 64K a la mayoría de los modelos; el daño aparece cuando otras tareas parecidas rodean a la tarea, y crece con la longitud. Apoya la interferencia y debilita la longitud pura.
- **Relevancia:** indirecta (otras tareas: aritmética y opción múltiple).

## Límites

- De los autores (enumeran trece): N = 50 da un intervalo de unos ±14 puntos; no distinguen la sensibilidad a la posición de la interferencia de distractores con forma de pregunta; las caídas no siempre crecen con la longitud.
- Míos: sin modelos de Anthropic, OpenAI ni Google; máximo de 64K; el relleno son problemas ajenos, no objetivos que el modelo deba cumplir, así que mide contaminación por contenido parecido y no varias tareas activas; nada de programación.

## Credibilidad

- **Nivel:** media.
- Sin revisión por pares. Firman cuatro autores universitarios, que declaran haber usado asistentes de IA para programar la evaluación, analizar y redactar.
