---
title: "Calibration and Correctness of Language Models for Code (Spiess, Gros, Pai, Pradel, Rabin, Alipour, Jha, Devanbu, Ahmed, 2025)"
source: "https://arxiv.org/pdf/2402.02047v4"
type: papers
ingested: 2026-12-08
tags: [calibration, model-confidence, code-correctness, llm-code-generation, uncertainty]
summary: "Mide si la confianza de tres modelos de código (GPT-3.5 instruct, Codex y CodeGen2-16B, abierto) predice si su código pasa los tests, en completado de línea, síntesis de funciones y reparación. Sin ajuste, la confianza está mal calibrada (Skill Score negativo o cercano a 0) y la confianza que el modelo declara en palabras discrimina casi al azar (AUC 0,43-0,60); la probabilidad de la secuencia discrimina algo (AUC hasta 0,77) y, reajustada con datos etiquetados o con ejemplos similares, llega a un Skill Score de 0,15. No hay personas: mide señales del modelo, no lo que ve quien lee el código."
---

# Calibration and Correctness of Language Models for Code

> Claudio Spiess, David Gros, Kunal Suresh Pai, Michael Pradel, Md Rafiqul Islam Rabin, Amin Alipour, Susmit Jha, Prem Devanbu, Toufique Ahmed (UC Davis, Universidad de Stuttgart, Universidad de Houston, SRI). 2025. ICSE 2025 (comentario de arXiv: «Published in ICSE'25»), revisado por pares. Leído el 2026-12-08 en https://arxiv.org/pdf/2402.02047v4 (arXiv v4, 21 de agosto de 2024).

## Qué se midió

- Tres tareas y cinco conjuntos de datos (sección III-E, tabla I): síntesis de funciones (HumanEval, 164; MBPP, 880), completado de una línea en 50 proyectos Python reales (DyPyBench, 1988 funciones) y reparación de una línea (Defects4J, 120; ManySStubs4J, 3000).
- Modelos (sección III-F): «OpenAI GPT-3.5» (nota 9: `gpt-3.5-turbo-instruct`), OpenAI Codex y CodeGen2-16B (abierto, 16B, sin ajuste por instrucciones). Temperatura 0. Experimentos de 2023-2024 (v1 de febrero de 2024).
- Corrección: pasar todos los tests o coincidencia exacta (sección III-A).
- Señales de confianza (sección III-B): probabilidad media por token, probabilidad total de la secuencia, confianza verbalizada por el modelo («Verbalize»), preguntar al modelo si su código es correcto y leer la probabilidad de «True» («Ask T/F»), y como línea base la longitud del código.
- Medidas: Brier, Skill Score (SS, mejora frente a dar siempre la tasa base; positivo es mejor) y ECE; en el apéndice, AUC-ROC (tabla A2).
- Qué NO mide: no hay personas; no mide si las señales que ve un lector (estilo, comentarios, explicación en prosa) separan acierto de error. La confianza verbalizada es lo más parecido a «lo que el modelo dice de sí mismo».

## Resultados

- Sin ajuste (sección I): «We observe generally high ECE (Expected Calibration Error, described in Section III-C) across all settings, ranging from 0.09 to 0.73, suggesting intrinsic LLM confidences are poor predictors of code correctness.» Y (sección IV-A4): «the raw baseline rate (using the average fraction correct without considering the individual generation) is hard to beat; the best skill-score is around 0.05.»
- Ejemplo de exceso de confianza (sección I): en completado de línea, «in cases where the average probability was greater than 90%, only 52% actually passed test cases».
- Capacidad de separar correcto de incorrecto, AUC-ROC (tabla A2; 0,50 es azar): probabilidad total de GPT-3.5, 0,67 (DyPyBench), 0,77 (HumanEval), 0,70 (MBPP), 0,54 (Defects4J), 0,61 (SStubs). Confianza verbalizada de GPT-3.5: 0,53, 0,54, 0,60, 0,43, 0,51; de Codex: 0,52, 0,46, 0,50, 0,45, 0,49. Longitud del código: entre 0,39 y 0,64. CodeGen2-16B, probabilidad total: 0,68 en DyPyBench pero 0,44 en HumanEval y 0,52 en MBPP.
- Con reajuste (sección IV-B): Platt scaling baja el ECE medio de 0,32 a 0,03, pero puede dar un ECE engañosamente bajo («bucket collapse»), necesita «over 64 data points» etiquetados y no se transfiere bien entre tareas (SS de 0,12 a -1,28 al aplicar el ajuste de completado a síntesis). «For program repair, rescaling doesn’t improve skill score, for any measure.»
- Reflexión con ejemplos similares (sección IV-D, tabla V): con GPT-3.5 en completado de línea y 5 ejemplos elegidos por BM25, SS de 0,15 tras reajuste. Conclusión (sección VIII): «most models, both out-of-the-box and with simple reflection, don’t provide reliable confidence measures».

## Qué dice sobre la thesis

- **D3 (las señales de cuidado no distinguen acierto de invento), en su versión «señales medibles»:** matiza. La señal que más se parece a una explicación, la confianza que el modelo declara en palabras, discrimina casi al azar (AUC 0,43-0,60): apoya D3. Pero la probabilidad interna del modelo sí separa algo por encima del azar en síntesis y completado (AUC 0,67-0,77 con GPT-3.5) y, con datos etiquetados del propio proyecto, se puede convertir en una confianza útil (SS 0,15). Es decir, existe una señal parcial, pero no está en la superficie del código ni en la prosa del modelo, y no sirve en reparación de errores (AUC 0,52-0,54 en Defects4J).
- **F4, segunda parte («dará un motivo convincente, aunque no lo haya»):** apoya, indirecta. Si se pregunta al modelo cuánta confianza tiene, su respuesta verbal apenas informa de si el código es correcto. No mide explicaciones del porqué, solo confianza declarada.
- **Para el público (qwen3.8-27b, mantenimiento a mano):** un modelo abierto local sí da acceso a las probabilidades por token, cosa que no ofrecen las interfaces cerradas. Pero el resultado con el único modelo abierto estudiado (CodeGen2-16B, de 2023) es inconsistente, y quien mantiene el código después no ve esas probabilidades, solo el código.
- **Comparación con código humano (pregunta 3):** no aplica.

## Límites

- De los autores (sección VI): HumanEval y Defects4J son pequeños (164 y 120); los conjuntos de síntesis son artificiales; «Results might not generalize to all models»; los prompts influyen.
- Míos: no hay personas, así que no dice nada directo sobre cómo juzga un lector; modelos de 2023 (GPT-3.5, Codex, CodeGen2-16B), lejos de qwen3.8-27b; tareas de una línea o una función, no cambios de un agente sobre un repositorio; «pasar los tests» como corrección deja fuera los fallos que los tests no cubren.

## Credibilidad

- **Nivel:** media-alta para lo que mide (ICSE 2025, varios modelos y conjuntos, métricas estándar y cuidado con los artefactos de ECE). Baja como prueba sobre juicio humano, porque no lo mide. Sin conflicto de interés aparente (financiación IARPA y NSF).
