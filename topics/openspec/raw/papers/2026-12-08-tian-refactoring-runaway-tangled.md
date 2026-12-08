---
title: "\"Refactoring Runaway\": Understanding and Mitigating Tangled Refactorings in Coding Agents for Issue Resolution (Tian, Zhang, Xiao, Wang, Kondo, Chen y Kamei, 2026)"
source: "https://arxiv.org/pdf/2605.22526v1"
type: papers
ingested: 2026-12-08
tags: [tangled-refactoring, unrequested-changes, agent-vs-human, issue-resolution, multi-swe-bench, refactoringminer]
summary: "Compara con la misma medida (refactorizaciones mezcladas con el arreglo, detectadas con RefactoringMiner 3.0) 3.691 parches de agente (SWE-agent, OpenHands y Agentless con 12 LLM de 2024-2025) y los 128 parches humanos de referencia de las 128 tareas Java de Multi-SWE-bench. Los humanos mezclan refactorizaciones con más frecuencia (36,72 % de los parches frente a 21,43 %) y más intensidad (1,75 frente a 0,66 por parche); los agentes, con más variedad de tipos (73 frente a 46). Un juez LLM, no validado con personas, marca como innecesaria el 46-58 % de las refactorizaciones de agente; esa evaluación no se aplica a los parches humanos. Límite principal: 128 parches humanos frente a miles de agente, solo Java y modelos de generación anterior."
---

# "Refactoring Runaway": Understanding and Mitigating Tangled Refactorings in Coding Agents for Issue Resolution

> Zhao Tian, Zifan Zhang, Tao Xiao, Dong Wang, Masanari Kondo, Junjie Chen, Yasutaka Kamei (Tianjin University, Kyushu University). 2026. Preprint en arXiv 2605.22526 v1 del 21 de mayo de 2026 (cs.SE), con plantilla de revista ACM y sin indicación de aceptación: no consta revisión por pares. Leído el 2026-12-08 en https://arxiv.org/pdf/2605.22526v1 (v1, texto completo: secciones 1-7 y apéndice A con los prompts).

## Qué se midió

- **Medida**: «tangled refactoring», refactorización mezclada con un cambio funcional (arreglo o funcionalidad) en el mismo parche. Los autores revisaron a mano los 128 enunciados para confirmar que ninguno pide refactorizar, así que en un parche de agente toda refactorización detectada es, en sus palabras, «likely unintentional» (sección 3.2.1). La misma medida se aplica a los parches humanos: es una de las pocas comparaciones humano-agente con medida idéntica.
- **Muestra**: las 128 tareas Java de Multi-SWE-bench (issues reales de GitHub). Humanos: los 128 parches de referencia («golden patches») del benchmark. Agentes: los 4.608 parches públicos del benchmark (3 marcos × 12 modelos × 128 tareas), de los que 3.691 se aplican y analizan (sección 3.2.2; se excluyen dos regresiones de versión de OpenHands con Gemini 2.5 Pro que tocaban 476 y 111 ficheros).
- **Agentes y modelos** (sección 3.1): SWE-agent, OpenHands y Agentless (adaptados a Java por los autores del benchmark) con Claude 3.7 Sonnet, Claude 3.5 Sonnet, DeepSeek-R1, DeepSeek-V3, Doubao-1.5-pro, Doubao-1.5-thinking, GPT-4o, OpenAI o1, o3-mini-high, Llama 4 Maverick, Qwen2.5-72B-Instruct y Gemini 2.5 Pro. Son modelos de 2024 y primera mitad de 2025; el único abierto mediano es Qwen2.5-72B.
- **Detección**: RefactoringMiner 3.0 (más de 100 tipos). Métricas: proporción de parches con al menos una refactorización mezclada, densidad (refactorizaciones por parche) y número de tipos (sección 4.1.1).
- **RQ3**: un LLM (DeepSeek-V3.2 o Gemini 2.5 Pro) juzga cada refactorización de agente como necesaria o innecesaria y segura o insegura. **Solo se aplica a los parches de agente**, y no se valida con anotación humana (sección 6, «Internal Validity»).
- **No mide**: si una persona habría aceptado esas refactorizaciones en revisión; si las refactorizaciones humanas eran necesarias; otro código no pedido que no sea refactorización (validaciones, funcionalidad añadida); ni intención.

## Resultados

- **Proporción y densidad** (tabla 2, sección 4.1.2): humanos 36,72 % (47 de 128 parches) y 1,75 refactorizaciones por parche; agentes 21,43 % (791 de 3.691) y 0,66. Literal: «human developers perform refactoring more frequently than coding agents during issue resolution» (sección 4.1.2, métrica I).
- **Por marco**: SWE-agent 25,85 % y 1,19; Agentless 22,04 % y 0,38; OpenHands 14,68 % y 0,26. **Por modelo**: del 11,46 % (Doubao-1.5-pro) al 28,78 % (Gemini 2.5 Pro) y 28,48 % (Claude 3.5 Sonnet); Qwen2.5-72B-Instruct 15,20 % y 0,77. Literal: «even these advanced LLMs still perform fewer tangled refactorings than human developers (36.72%)» (sección 4.1.2).
- **Variedad**: 73 tipos en agentes frente a 46 en humanos, sobre todo por SWE-agent; los agentes usan más Extract Variable, los humanos más Extract Method (sección 4.1.2, métrica III; resumen RQ1).
- **Emparejado por tarea** (tabla 1): en el 10,65 % de los pares solo refactoriza el agente; en el 25,52 %, solo el humano; en el 10,78 %, los dos; en el 53,05 %, ninguno.
- **Efecto**: la presencia de refactorizaciones mezcladas se asocia a menos parches que compilan y no a más issues resueltos; las de nivel de método, a menos compilación (OR 0,24) y menos resolución (OR 0,22) (resumen RQ2 y sección 5.1).
- **Juicio de necesidad (solo agentes)** (tabla 5): con DeepSeek-V3.2, necesarias y seguras 32,17 %, necesarias e inseguras 21,85 %, innecesarias y seguras 11,53 %, innecesarias e inseguras 34,44 % (innecesarias en total: 45,97 %); con Gemini 2.5 Pro, 35,29 %, 6,51 %, 17,24 % y 40,96 % (innecesarias: 58,20 %). Por parche, 71,28 % (DeepSeek) o 50,44 % (Gemini) de los parches con refactorización tienen al menos una innecesaria o insegura (sección 4.3.2).
- **Casos de la introducción** (no son la muestra): un issue que pedía quitar tres líneas de código muerto acabó en un PR de agente de 16.881 líneas en 89 ficheros; en otro, el revisor pide «defensive coding is not required in test code. Please limit the changes to absolute minimum.» (sección 1, figura 1).
- Interpretación de los autores sobre el agente, literal: «Unlike intentional human-driven refactorings, these implicit structural modifications are often introduced without explicit design rationale» (sección 6, implicaciones para usuarios). La frase es una interpretación: el estudio no mide la intención ni de unos ni de otros.

## Qué dice sobre la thesis

- **D2 y F1 («una persona no inventa») — contradice en parte, relevancia directa.** Con la misma medida, los parches humanos contienen **más** cambios no pedidos por el enunciado (refactorizaciones mezcladas) que los de agente, en frecuencia y en cantidad. Lo «extra» no es un rasgo propio del agente. Pero el estudio no dice que lo extra humano no estuviera decidido: los autores lo tratan como limpieza oportunista y deliberada, y lo del agente como no intencionado, sin medir ninguna de las dos cosas. La asimetría que sostiene D2 está en la interpretación, no en los datos.
- **F3 y F6 («muchas líneas», «las otras 280») — matiza a la baja, relevancia indirecta.** En el 78,6 % de los parches de agente no hay ninguna refactorización mezclada, y la media es 0,66 por parche. Para este tipo de cambio no pedido, el volumen es una fracción pequeña, no la mayoría de las líneas. El estudio no cuenta líneas, así que no da la proporción de líneas no pedidas.
- **F3 — apoya en un punto, relevancia indirecta.** Cuando el agente refactoriza, el juez LLM considera innecesaria entre el 46 % y el 58 % de esas refactorizaciones, y se asocian a peores resultados de compilación. Es comportamiento no pedido que tampoco aporta al arreglo. No hay juicio equivalente para las humanas, así que no se puede comparar «necesidad».
- **Público (qwen3.8-27b) — sin dato directo.** El modelo abierto más parecido es Qwen2.5-72B-Instruct: 15,20 % de parches con refactorización mezclada, por debajo de la media de agentes. El marco (SWE-agent frente a OpenHands) pesa tanto como el modelo.

## Límites

- De los autores: solo Java y un benchmark (sección 6, «External Validity»); RefactoringMiner puede dar falsos positivos y negativos (sección 6, «Construct Validity»); 17 de los 128 parches de referencia fallan las propias pruebas del benchmark; el juicio de necesidad lo hace un LLM sin validación humana (sección 6, «Internal Validity»).
- Míos: la muestra humana es pequeña (128 parches) frente a 3.691 de agente, y no hay intervalos de confianza para la comparación. Los parches humanos son los de referencia del benchmark, ya seleccionados y sin las pruebas, y pueden incluir cambios que formaban parte del PR original. Herbold et al. (2022) encontraron que el 21,6 % de las líneas que RefactoringMiner 1.0 marcaba como refactorización eran, por consenso humano, parte del arreglo; la versión 3.0 puede haberlo corregido, pero la detección automática puede contar como «extra» código que forma parte de la solución en los dos grupos. Los modelos (2024-2025) son anteriores a los agentes actuales; los agentes de la introducción con cambios enormes son casos elegidos, no la muestra.

## Credibilidad

- **Nivel:** media. A favor: medida idéntica para las dos poblaciones, herramienta de detección establecida, muchos modelos y marcos, paquete de replicación publicado. En contra: preprint sin revisión por pares, muestra humana pequeña, juicio de necesidad solo con LLM y solo sobre los agentes. Sin conflicto de interés declarado; financiación pública japonesa (JSPS, JST).
