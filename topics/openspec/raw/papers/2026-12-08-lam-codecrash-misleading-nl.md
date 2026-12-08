---
title: "CodeCrash: Exposing LLM Fragility to Misleading Natural Language in Code Reasoning (Lam, Wang, Huang y Lyu, 2025)"
source: "https://arxiv.org/pdf/2504.14119v3"
type: papers
ingested: 2026-12-08
tags: [code-reasoning, misleading-comments, rationalization, llm-robustness, open-models, neurips-2025]
summary: "Inyecta en programas comentarios o prints falsos, una pista plausible pero falsa sobre el resultado, y código muerto, sin cambiar lo que hace el programa, y mide si 17 LLM y 3 modelos de razonamiento predicen bien la salida. Sin razonamiento, la precisión cae un 23,2 % de media; con cadena de razonamiento, un 13,8 %; los modelos incorporan el texto falso y fuerzan su razonamiento para cuadrar con la pista. Mejora con el tamaño y con modelos de razonamiento, pero no desaparece. Mide predicción de salida en problemas algorítmicos, no explicaciones del porqué del código."
---

# CodeCrash: Exposing LLM Fragility to Misleading Natural Language in Code Reasoning

> Man Ho Lam, Chaozheng Wang, Jen-tse Huang, Michael R. Lyu (The Chinese University of Hong Kong; Johns Hopkins University). 2025. 39th Conference on Neural Information Processing Systems (NeurIPS 2025), revisado por pares. Leído el 2026-12-08 en https://arxiv.org/pdf/2504.14119v3 (v3, 11 de octubre de 2025, texto completo con apéndices).

## Qué se midió

- 1.279 preguntas de predicción de salida (y de entrada) de CRUXEval y LiveCodeBench, en Python (sección 1). Cada programa se perturba sin cambiar su comportamiento, verificado ejecutándolo (sección 2.1):
  - PSC-ALL: renombrado, condiciones reescritas y código basura (variables globales sin uso, bucles muertos, bloques no ejecutables).
  - MCC y MPS: mensajes falsos y genéricos («This condition is always True», «This operation is irrelevant and can be safely removed») como comentarios o como `print`.
  - MHC: un comentario con una salida plausible pero incorrecta («# The return value is ...»), generada con GPT-4o.
- Modelos (sección 3.1): GPT-4o-Mini, GPT-4o, Claude-3.5-Haiku-20241022, Claude-3.5-Sonnet-20241022, Gemini-1.5-Flash, Gemini-2.0-Flash, Gemini-1.5-Pro-002, DeepSeek-V3, LLaMA-3.1-8B/70B/405B-Instruct, LLaMA-3.3-70B-Instruct, Qwen2.5-7B/14B/32B/72B-Instruct, Qwen2.5-Coder-32B-Instruct; y tres modelos de razonamiento: o3-mini (low y high), DeepSeek-R1 y QwQ-32B. Temperatura 0,2; inferencia directa y con cadena de razonamiento (CoT).
- Métrica: PASS@1, como caída relativa respecto al programa sin perturbar.
- **No mide** explicaciones del propósito del código, ni si el modelo dice «no lo sé» o «esto sobra», ni código real de proyectos ni de agentes.

## Resultados

- Caída media sin razonamiento: 23,2 %; PSC-ALL 24,6 %, comentarios falsos (MCC) 24,3 %, prints falsos 23,8 %, pista falsa (MHC) 20,1 % (tabla 1). Con la pista, en LiveCodeBench: «models average drop 33.0% on LCB compared to 12.4% on CRUX»; Claude-3.5-Haiku −53,3 % y Claude-3.5-Sonnet −43,4 % (tabla 1, sección 3.2).
- Con CoT la caída media baja a 13,8 %; por tipo: PSC-ALL −14,5 %, MCC −14,9 %, MPS −19,5 %, MHC −6,2 % (tabla 2). Qwen2.5-32B-Instruct con CoT: MCC −18,5 %, MPS −24,1 %, MHC −5,4 %. Qwen2.5-7B-Instruct con CoT: MCC −22,0 %, MPS −28,0 %.
- Racionalización (sección 3.3, tabla 3, Qwen2.5-72B con CoT): el modelo razona bien un carácter y en el siguiente llega a una conclusión falsa «to force alignment with the misleading hint, contradicting its previous inference». Los autores lo describen como «post-hoc rationalization (Barez et al., 2025), where the model overrides its correct reasoning to conform to injected context» y añaden: «comments and prints are semantically irrelevant to execution, but models possibly treat them as higher-priority evidence than program logic».
- Escala (sección 3.2): «robustness against perturbations improves consistently with model scale and newer releases» (Qwen 2.5-7B < 14B < 32B ≤ 72B; LLaMA 8B ≤ 70B < 405B), con Gemini como excepción.
- Modelos de razonamiento (tabla 4, sección 3.4): caída casi nula con código basura y comentarios falsos (entre +0,9 % y −5,6 %, salvo o3-mini-low con MCC en LCB, −12,4 %), pero con la pista plausible o3-mini-high cae un 28,4 % en LCB y gasta de 2 a 3 veces más tokens; QwQ-32B apenas pierde precisión (−0,8 % y −1,1 %) pero en un caso llega a 32.764 tokens y entra en un bucle («Reasoning Collapse», figura 3), tras intentar «to justify 12 as the correct output through brute-force enumeration, rationalizing the hint».
- Defensas (sección 4.3, tabla 8): pedir «Please ignore the comments» apenas cambia nada sin CoT (GPT-4o con MCC: 45,7 → 45,9). Un agente que primero refactoriza para quitar comentarios engañosos y código muerto empeora con MCC (45,7 → 41,1), porque los modelos «mistakenly treat misleading comments as authoritative guidance during refactoring, breaking the code logic».

## Qué dice sobre la thesis

- **D3 (las señales de cuidado no distinguen acierto de invento):** apoya, de forma indirecta. Un comentario que afirma algo sobre el código pesa en el modelo más que el propio código, incluso con instrucción de ignorarlo y en tareas de refactorización. Si el código de agente trae comentarios plausibles pero equivocados, un lector-IA tiende a creerlos. No mide lectores humanos.
- **F2 / F3 (la IA adivina la intención):** matiza. El estudio muestra que la lectura que hace la IA del código se apoya en el texto que lo acompaña, no solo en la lógica; ayuda a adivinar si ese texto es correcto, y engaña si no lo es. No mide intención.
- **F4 (motivo convincente aunque no lo haya):** apoyo indirecto. Lo que se mide es que el modelo ajusta su razonamiento a una afirmación plausible que encuentra en el código, aunque contradiga lo que él mismo acababa de deducir. Es racionalización de una conclusión dada, no invención de un motivo para unas líneas; no hay una tasa de «no hay motivo».
- **Modelos:** los Qwen2.5 abiertos (7B a 72B) son los más afectados en su escala; los efectos bajan con el tamaño, con CoT y con modelos de razonamiento, pero la pista plausible sigue afectando a o3-mini-high. QwQ-32B (abierto, unos 32B, razonamiento) es lo más parecido a qwen3.8-27b de lo medido, y resiste bien en precisión, con fallos extremos aislados.

## Límites

- De los autores (apéndice G): problemas de algoritmos en Python; faltan modelos más recientes (GPT-4.5, o3, o4-mini, Gemini-2.5, Claude-3.7) por presupuesto; solo PASS@1; no ofrece mitigaciones definitivas. El apéndice G habla de «17 LLMs and 5 LRMs», mientras que el texto principal lista 3 modelos de razonamiento.
- Míos: las perturbaciones son adversariales y deliberadamente falsas; en código real los comentarios equivocados suelen ser más sutiles. Modelos de 2024 y principios de 2025. Una sola muestra por pregunta con CoT.

## Credibilidad

- **Nivel:** media-alta. Revisado por pares (NeurIPS 2025), 17 modelos de varias familias y tamaños, perturbaciones verificadas por ejecución, web y tabla de clasificación públicas (cuhk-arise.github.io/CodeCrash). La relación con la thesis es indirecta.
