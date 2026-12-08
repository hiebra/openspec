---
title: "LongBench Pro: A More Realistic and Comprehensive Bilingual Long-Context Evaluation Benchmark (Chen et al., 2026)"
source: "https://arxiv.org/abs/2601.02872"
type: papers
ingested: 2026-12-08
tags: [context-length, context-rot, long-context-benchmark]
summary: "Banco de 1.500 muestras naturales en inglés y chino, de 8k a 256k tokens, aplicado a 46 modelos. La mayoría empeora al crecer la muestra, pero Gemini-2.5-Pro apenas cambia (74,50 a 8k y 71,77 a 256k). Las tareas que exigen integrar todo el documento puntúan entre 7,32 y 10,84 puntos menos que las que dependen de un fragmento."
---

# LongBench Pro: A More Realistic and Comprehensive Bilingual Long-Context Evaluation Benchmark

> Ziyang Chen, Xing Wu, Junlong Jia et al. (Academia China de Ciencias, Universidad de Beihang y Xiaohongshu). 6 de enero de 2026 (v1). Preprint de arXiv, sin campo «Comments» ni referencia de publicación: revisión por pares «no verificado». Leído el 2026-12-08 en https://arxiv.org/abs/2601.02872 (PDF v1).

## Qué se midió

- Tarea: 11 tareas primarias y 25 secundarias sobre documentos reales en inglés y chino, cada una marcada como dependiente de todo el documento (Full) o de un fragmento (Partial).
- Modelos: 46, entre ellos Gemini-2.5-Pro, GPT-5, Claude-4-Sonnet, DeepSeek-V3.2, Qwen3-235B-A22B-Thinking-2507 y GLM-4.6.
- Contexto: 8k, 16k, 32k, 64k, 128k y 256k tokens (tokenizador de Qwen, margen de ±20 %).
- Métrica: la de cada tarea (NDCG@k, exactitud, F1, SubEM), media por 100; tres ejecuciones.
- Muestra: 1.500 muestras, 250 por tramo.

## Resultados

- Global: Gemini-2.5-Pro 73,42; GPT-5 72,61; Claude-4-Sonnet 69,87.
- Por longitud solo hay una figura. Según el texto, «most models exhibit a declining trend in performance as sample length increases» (§5.4).
- Excepción. Cita literal: «Gemini-2.5-Pro breaks this pattern, demonstrating remarkable length insensitivity: its score at 256k (71.77) is very close to its score at 8k (74.50).» (§5.4).
- Conclusión de los autores. Cita literal: «The current bottleneck in long-context performance does not lie in the model’s ability to “read” 256k tokens, but in its capacity to handle long-range dependencies and complex logical relationships.» (§5.4).
- Única serie numérica por tramo: GLM-4.6 sin razonamiento, truncado a 120k: 53,98 (8k), 49,88, 52,26, 46,18, 38,68 y 34,14 (256k) (apéndice E).
- Los modelos puntúan entre 7,32 y 10,84 puntos menos en las tareas Full que en las Partial (§5.6).

## Qué dice sobre la thesis

- **Mecanismo:** longitud.
- **Dirección:** matiza: la longitud sigue penalizando a la mayoría entre 8k y 256k, pero el mejor modelo evaluado solo pierde 2,73 puntos; pesa más cuánta información dispersa hay que integrar que cuánto texto hay.
- **Relevancia:** indirecta (otras tareas: comprensión de documentos en una sola llamada).

## Límites

- De los autores: no hay sección de límites. Indican que las muestras que superan la ventana del modelo se truncan por el centro.
- Míos: cada tramo usa documentos distintos, así que la longitud se mezcla con el tipo de documento; casi ningún resultado por tramo se publica en cifras; los modelos con ventana de 128k reciben truncadas las muestras de 256k; las preguntas las redactan cinco de los modelos evaluados (entre ellos Gemini-2.5-Pro, GPT-5 y Claude-4-Sonnet), con revisión humana.

## Credibilidad

- **Nivel:** media.
- Revisión por pares no verificada. Firman investigadores de la Academia China de Ciencias, Beihang y Xiaohongshu; ninguno de los 46 modelos es suyo. Datos publicados en Hugging Face.
