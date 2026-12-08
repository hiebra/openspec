---
title: "The Range Shrinks, the Threat Remains: Re-evaluating LLM Package Hallucinations on the 2026 Frontier-Model Cohort (Churilov, 2026)"
source: "https://arxiv.org/pdf/2605.17062v4"
type: papers
ingested: 2026-12-08
tags: [package-hallucination, slopsquatting, supply-chain, replication, frontier-models, open-weight-models]
summary: "Réplica de Spracklen et al. con cinco modelos frontera de 2026 (Claude Sonnet 4.6, Claude Haiku 4.5, GPT-5.4-mini, Gemini 2.5 Pro, DeepSeek V3.2) y 199.840 generaciones. La v4 (nov. 2026), validada contra los registros en vivo, da 3,63-5,02 % de menciones de paquetes alucinadas y sustituye el 4,62-6,10 % de las v1-v3, que no es reproducible. La brecha de los modelos abiertos desaparece en la frontera; los modelos abiertos más pequeños quedan fuera."
---

# The Range Shrinks, the Threat Remains: Re-evaluating LLM Package Hallucinations on the 2026 Frontier-Model Cohort

> Aleksandr Churilov (investigador independiente). arXiv 2605.17062 v4, 9 nov 2026 (v1: 16 may 2026; hubo también una versión en el taller SCORED '26). Leído el 2026-12-08 en https://arxiv.org/pdf/2605.17062v4; cotejado con la v1 (https://arxiv.org/pdf/2605.17062v1) para las cifras antiguas. Preprint sin revisión por pares.

## Qué se midió

- Cinco modelos publicados entre octubre de 2025 y marzo de 2026 (§4.1, Tabla 1): Claude Sonnet 4.6 (`claude-sonnet-4-6`), Claude Haiku 4.5 (`claude-haiku-4-5-20251001`), GPT-5.4-mini (`gpt-5.4-mini-2026-03-17`, esfuerzo de razonamiento mínimo), Gemini 2.5 Pro y DeepSeek V3.2 (alias `deepseek-chat`). Uno solo de pesos abiertos. Generaciones del 22 al 28 de abril de 2026.
- Los mismos prompts de Spracklen et al., sin cambios: 39.969 por modelo, 199.840 en total (§4.2). Extracción de `pip install`, `npm install` e imports (§4.4).
- v4: cada nombre se comprueba contra PyPI y npm en vivo, con dos métodos por registro y dos rondas (7-8 nov 2026); se excluyen los nombres de import de paquetes reales y los nombres que el registro rechazaría (§4.5-4.6). Plan prerregistrado (§4.9).
- Además (§8): si los nombres alucinados acaban registrados en seis meses, aprovechando una publicación accidental de la lista.

## Resultados

- Tasas (§5.1, Tabla 2, porcentaje de menciones): Claude Haiku 4.5 3,63; Claude Sonnet 4.6 4,09; Gemini 2.5 Pro 4,77; DeepSeek V3.2 4,80; GPT-5.4-mini 5,02. Por generación: 2,15 (GPT-5.4-mini) a 3,39 (Gemini 2.5 Pro). Resumen: «Hallucination rates are 3.6–5.0% of package mentions (2.2–3.4% of generations): the 2026 frontier sits at the level of 2024’s commercial models, and the open-weight gap seen in 2024 has disappeared.»
- **La cifra 4,62-6,10 % es de las v1-v3 y está retirada.** v1, resumen: «we measure overall hallucination rates between 4.62% (Claude Haiku 4.5) and 6.10% (GPT-5.4-mini)». v4, §7: «The exact rates of earlier versions (4.62–6.10%) are not reproducible even with the earlier method, which gives 4.61–6.08% on the stored data.» La v4 «supersedes all numbers in versions 1–3» (nota bajo el resumen). Las tasas bajan alrededor de una quinta parte, sobre todo por quitar nombres de import correctos.
- Python supera a JavaScript en todos los modelos (al revés que en 2024); los prompts sintéticos dan más alucinaciones que los de Stack Overflow (§5.2).
- 104 nombres (88 PyPI, 16 npm) los inventan los cinco modelos (antes, 127); 54 están a una edición de un paquete registrado (§5.6, Tabla 5).
- Registro (§8.2): «25 of the 2,282 names that were hallucinations at generation were registered within about six months», al mismo ritmo publicados o no; uno se registró con malware (§8.3). Al menos 23 nombres que sugieren los modelos ya habían alojado malware retirado (§8.4).
- Discusión (§9.1): DeepSeek V3.2 (4,80 %) queda dentro del grupo comercial: «the gap between open and closed models that drove the upper end of the 2024 range has closed at the frontier».

## Qué dice sobre la thesis

- **Afirmación de fiabilidad: apoyo indirecto.** Aun en la frontera de 2026, entre el 3,6 % y el 5,0 % de las menciones de paquetes son de paquetes inexistentes, con nombres verosímiles: la mitad de los nombres universales está a una edición de uno real, y los autores explican la inversión Python/JavaScript porque «a model more often produces a plausible but wrong name» (§9.3). Es comportamiento sin intención detrás que no se distingue a simple vista de una dependencia elegida. El estudio no observa a nadie que mantenga código; mide la fuente del problema, no los dos errores de quien mantiene.
- **Para el público (qwen3.8-27b): no lo cubre, y los autores lo dicen.** El único abierto es DeepSeek V3.2, un modelo frontera servido por API. §9.5: «Models from the next tier down, such as smaller Qwen, Mistral or older Llama checkpoints still in production, may still show 2024-like rates. The finding applies to the frontier; we do not claim that the attack surface has narrowed at every capability tier.» Y §10: «smaller open models, fine-tuned variants and quantized local checkpoints are out of scope». Para un modelo abierto de unos 27B, la cifra aplicable sigue sin medirse; la de 2024 para abiertos de 7B a 34B era 21,7 % (Spracklen et al.).
- Cita a evitar: «4,62-6,10 %». Si se cita, «3,6-5,0 % de las menciones (v4, nov. 2026)».

## Límites

- De los autores (§10): solo cinco modelos frontera; un momento concreto; posible fuga de los prompts de 2025 al preentrenamiento (sesgaría a la baja); GPT-5.4-mini con razonamiento mínimo y 31,51 % de rechazos; el alias de DeepSeek devolvió `deepseek-v4-flash` en los metadatos, así que el modelo pudo cambiar; la extracción omite `requirements.txt`, `uv`, `poetry`, etc. (subestima); prerregistro con fechas autoatestiguadas.
- Míos: autor único e independiente, sin revisión por pares; cuatro versiones con cifras corregidas (la propia v4 lo documenta con transparencia, pero obliga a citar la versión). Generación de una vuelta, sin agente ni RAG, que los autores citan como posible eliminador del problema.

## Credibilidad

- **Nivel:** media. Método cuidadoso y abierto (validación doble en vivo, prerregistro, registro de desviaciones), pero preprint de un solo autor con correcciones sustanciales entre versiones. Alta para la dirección (la frontera de 2026 alucina paquetes a niveles de los mejores comerciales de 2024); nula para modelos abiertos de unos 27B.
