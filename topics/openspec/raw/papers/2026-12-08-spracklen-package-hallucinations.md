---
title: "We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs (Spracklen et al., USENIX Security 2025)"
source: "https://arxiv.org/abs/2406.10279v3"
type: papers
ingested: 2026-12-08
tags: [package-hallucination, slopsquatting, supply-chain, open-weight-models, hallucination-persistence]
summary: "Con 16 modelos de la cohorte 2023-24 y 576.000 muestras de código en Python y JavaScript, el 19,7 % de los paquetes recomendados no existe: 5,2 % de media en los comerciales (GPT) y 21,7 % en los abiertos (1,3B a 34B, cuantizados). Las alucinaciones se repiten: el 43 % reaparece en las 10 repeticiones del mismo prompt y el 58 % más de una vez. Solo el 13,4 % está a 1-2 ediciones de un nombre real: no son erratas."
---

# We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs

> Joseph Spracklen, Raveen Wijewickrama, A H M Nazmus Sakib, Anindya Maiti, Bimal Viswanath, Murtuza Jadliwala. arXiv 2406.10279 v3, 2 mar 2025; USENIX Security 2025. Leído el 2026-12-08 en el PDF de arXiv v3 (https://arxiv.org/pdf/2406.10279v3) y cotejado con el PDF de USENIX (https://www.usenix.org/system/files/usenixsecurity25-spracklen.pdf): las cifras citadas aquí coinciden en los dos.

## Qué se midió

- 16 modelos (Tabla 1): tres comerciales (ChatGPT 4.0, ChatGPT 4.0 Turbo, ChatGPT 3.5 Turbo) y trece abiertos: CodeLlama 7B/13B/34B, DeepSeek 1.3B/6.7B/33B, Magicoder 6.7B, WizardCoder 34B, Mistral 7B, Mixtral 8x7B, OpenChat 7B, WizardCoder-Python 7B, CodeLlama-Python 33B. Elegidos por el ranking de EvalPlus «as of January 20, 2024» (§4.2). Los abiertos se ejecutaron cuantizados con GPTQ (§4.2). Churilov (2026) resume la cohorte como «16 LLMs released between mid-2023 and mid-2024».
- Dos conjuntos de prompts (preguntas de Stack Overflow y preguntas generadas por LLM), Python y JavaScript: 576.000 muestras de código y 1.152.000 consultas de paquetes (§5.1).
- Un paquete es alucinado si no está en la lista maestra de PyPI o npm (PyPI a 10 de enero de 2024). Los nombres salen de tres heurísticas (§4.3): `pip install`/`npm install` en el código (solo el 7 % de las salidas), y dos en las que se pregunta al propio modelo qué paquetes necesita el código o la tarea.
- RQ2-RQ4 solo en Python y con cuatro modelos (GPT-4 Turbo, GPT-3.5, CodeLlama 7B, DeepSeek 6.7B); RQ5, mitigaciones (RAG, autorrevisión, ajuste fino).

## Resultados

- Prevalencia (§5.1): de 2,23 millones de paquetes, 440.445 (19,7 %) son alucinaciones, con 205.474 nombres únicos. Comerciales frente a abiertos: «GPT series models were found to be 4 times less likely to generate hallucinated packages compared to open-source models, with a hallucination rate of 5.2% compared to 21.7%.» El mejor abierto, DeepSeek 1B, 13,63 %; el mejor global, GPT-4 Turbo, 3,59 %. Python 15,8 % frente a JavaScript 21,3 %.
- Persistencia dentro del modelo (§5.3, «Frequency of Repeated Hallucinations»; 500 prompts que habían alucinado, repetidos 10 veces): «43% of hallucinated packages were repeated in all 10 queries, while 39% did not repeat at all across the 10 queries.» Y: «58% of the time, a hallucinated package is repeated more than once in 10 iterations, which shows that a majority of hallucinations are not simply random errors, but a repeatable phenomenon that persists across multiple iterations.» Bajar la temperatura reduce la tasa, pero cambiar el muestreo no (§5.2): «greedy decoding strategies [...] would still generate fictitious packages».
- Entre modelos (§5.4): el 81 % de los nombres alucinados únicos sale de un solo modelo.
- Parecido con nombres reales (§5.4, Figura 9): solo el 13,4 % (10.263 de 76.489) está a distancia de Levenshtein 1 o 2 del paquete real más cercano; el 48,6 %, a 6 o más. Los autores concluyen que «the majority of hallucinations are not merely trivial typographical errors but are substantively different from existing package names». El artículo no mide si los nombres parecen creíbles a una persona; su modelo de amenaza lo da por supuesto: «Unsuspecting users, who trust the LLM output, may not scrutinize the validity of these hallucinated packages in the generated code» (§2.1) y «the target users fully trust the LLMs to include only valid package names» (§3).
- Autodetección (§5.3): varios modelos reconocen sus propias alucinaciones con más del 75 % de acierto; CodeLlama tiende a dar casi todo por válido.
- Mitigación (RQ5): el ajuste fino baja la tasa de DeepSeek un 83 % (a 2,66 %), a costa de −26,1 % en HumanEval; el conjunto de las tres estrategias, −85 % y −64 % en DeepSeek y CodeLlama.

## Qué dice sobre la thesis

- **Afirmación de fiabilidad: apoyo indirecto, en lo que ocurre dentro del modelo.** Un paquete alucinado es el caso más limpio de «comportamiento sin intención detrás»: nadie decidió depender de un paquete que no existe. Que se repita (43 % en las 10 repeticiones) hace que la alucinación no se vea como ruido: el modelo la propone igual cada vez, con la misma seguridad que un paquete real, y no es una errata que delate el fallo (solo 13,4 % a 1-2 ediciones). Eso es lo que la afirmación llama apariencia de deliberado. El artículo no mide qué hace con ello quien mantiene el código: la confianza del usuario es una hipótesis del modelo de amenaza, no un dato.
- **Para el público (qwen3.8-27b): la única cifra con modelos abiertos de tamaño parecido, pero de otra generación.** Los abiertos de 2023-24, de 1,3B a 34B y cuantizados, alucinan 21,7 % de media, unas cuatro veces más que los comerciales de su época. No vale como estimación para qwen3.8-27b: la réplica de 2026 (Churilov) encuentra que la brecha ha desaparecido en la frontera abierta, pero no midió modelos de unos 27B. Lo que sí apoya es la dirección: con modelos abiertos pequeños, la tasa puede ser mayor, y la persistencia (alucinación que se repite) es una propiedad de todos los modelos estudiados.
- Matiz: el plan revisado no protege de esto por sí solo. Un nombre de paquete inventado puede figurar en el propio plan; lo que ayuda es la verificación (RAG o comprobar el registro), que es lo que reduce la tasa en RQ5.

## Límites

- De los autores (Discusión): modelos ya superados por otros más nuevos y pocos comerciales por presupuesto. La lista maestra puede omitir paquetes reales y contarlos como alucinados (§4.3).
- Míos: la tasa es por paquete «recomendado», y dos de las tres heurísticas preguntan expresamente al modelo por paquetes; solo el 7 % de las salidas traía un `pip install`/`npm install`. No es la tasa de dependencias inventadas que acaban en código de agente. Generaciones de una sola vuelta, sin agente ni ejecución. Abiertos cuantizados con GPTQ. Modelos de 2023-24: caducados para cualquier cifra absoluta.
- Una cifra que circula atribuida a este estudio (38 % conflaciones, 13 % erratas, 51 % invenciones puras, citada por Aikido) no aparece en el texto de arXiv v3 ni en el PDF de USENIX.

## Credibilidad

- **Nivel:** alta para lo que mide (USENIX Security 2025, 576.000 muestras, método y datos publicados, replicado en 2026 por Churilov con prompts y listas de este artículo); baja para estimar tasas actuales o el comportamiento de quien mantiene el código.
