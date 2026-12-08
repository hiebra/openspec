---
title: "When Instructions Multiply: Measuring and Estimating LLM Capabilities of Multiple Instructions Following (Harada et al., 2025)"
source: "https://arxiv.org/abs/2509.21051"
type: papers
ingested: 2026-12-08
tags: [instruction-following, interference, multi-task]
summary: "Mide cuántas instrucciones simultáneas cumple un modelo en un solo prompt: de 1 a 10 en redacción (ManyIFEval) y de 1 a 6 de estilo en código Python (StyleMBPP), con diez modelos. Cumplirlas todas cae de 0,94 a 0,21 en GPT-4o y de 0,95 a 0,48 en Claude 3.5 Sonnet al pasar de 1 a 10; el código sigue pasando los tests. La longitud del prompt no se controló."
---

# When Instructions Multiply: Measuring and Estimating LLM Capabilities of Multiple Instructions Following

> Keno Harada, Yudai Yamazaki, Masachika Taniguchi et al. 25 de septiembre de 2025 (arXiv v1, leída). Findings of EMNLP 2025, con revisión por pares (comprobado en ACL Anthology). Leído el 2026-12-08 en https://arxiv.org/abs/2509.21051.

## Qué se midió

- Una misma tarea con un número creciente de instrucciones añadidas, compatibles entre sí y verificables por programa, en un solo prompt. Métricas: proporción de respuestas que cumplen todas las instrucciones y proporción de instrucciones cumplidas.
- ManyIFEval: 216 tareas de redacción con 1 a 10 instrucciones (2.160 muestras). StyleMBPP: 500 problemas de Python con 1 a 6 reglas de estilo (3.000 muestras), como la sangría o un máximo de 79 caracteres por línea.
- Modelos: gpt-4o-2024-05-13, claude-3-5-sonnet-20240620, gemini-1.5-pro-002, o3-mini, gemma-2-9b-it, gemma-2-2b-it, Llama-3.1-8B-Instruct, Qwen2.5-72B-Instruct, DeepSeek-V3-0324 y DeepSeek-R1.
- **Longitud del contexto: no controlada ni medida.** Los prompts son cortos y cada instrucción añade una línea; no hay condición de igual longitud.

## Resultados

- Redacción, de 1 a 10 instrucciones: todas cumplidas y, entre paréntesis, por instrucción con el máximo (tablas 8 y 9). GPT-4o 0,94 → 0,21 (0,85); Claude 3.5 Sonnet 0,95 → 0,48 (0,93); Gemini 1.5 Pro 0,96 → 0,39 (0,92); o3-mini (high) 1,00 → 0,78 (0,98).
- Código, de 1 a 6 (tablas 11 y 12): GPT-4o 0,93 → 0,68 (0,94); Claude 3.5 Sonnet 0,96 → 0,01 (0,80); Gemini 1.5 Pro 0,97 → 0,13 (0,82); o3-mini (high) 0,95 → 0,37 (0,87).
- El límite de caracteres por línea se cumple el 99 % (Gemini 1.5 Pro) y el 97 % (Claude 3.5) cuando va solo. Cita literal: «their performance drops dramatically to 20% and 2% respectively when this instruction is combined with five other instructions» (sección 4.3).
- La tarea principal aguanta. Cita literal: «the functional correctness of the generated code measured by passing all test cases remains relatively stable even as more style instructions are added» (sección 4.3).
- Multiplicar las tasas de cada instrucción medida sola predice mal el cumplimiento conjunto (error absoluto medio 0,34 con 10 instrucciones de redacción y 0,31 con 6 de código); con las tasas medidas en compañía, 0,02 y 0,01 (tabla 3).

## Qué dice sobre la thesis

- **Mecanismo:** interferencia entre instrucciones, con contexto corto.
- **Dirección:** matiza. Cada instrucción se cumple peor en compañía y el efecto se multiplica; la tarea de programación no empeora y en los mejores modelos la pérdida por instrucción es pequeña.
- **Relevancia:** indirecta, aunque cercana: código con reglas de estilo, sin agente ni sesión.

## Límites

- De los autores: instrucciones simples, sin condicionales ni pasos encadenados; describen el patrón, no explican su causa.
- Míos: modelos de 2024 y principios de 2025; un único turno, no una sesión que acumula.

## Credibilidad

- **Nivel:** alta.
- Revisado por pares. Autores de las universidades de Tokio, Kioto y Ryukyus. Datos y código publicados.
