---
title: "Understanding LLM Performance Degradation in Multi-Instance Processing: The Roles of Instance Count and Context Length (Chen et al., 2026)"
source: "https://aclanthology.org/2026.acl-long.1470/"
type: papers
ingested: 2026-12-08
tags: [interference, multi-task, context-length, distractors, long-context-benchmark]
summary: "Mide el acierto de 16 modelos al procesar de 2 a 2.000 instancias de una tarea sencilla en un solo prompt y dar una respuesta agregada exacta. Con 1.000 instancias o más ningún modelo supera el 40 %. A igual número de instancias, duplicar con creces los tokens con texto irrelevante apenas cambia el resultado: pesa más el número de elementos que la longitud, aunque ese control no incluye los modelos punteros."
---

# Understanding LLM Performance Degradation in Multi-Instance Processing: The Roles of Instance Count and Context Length

> Jingxuan Chen, Mohammad Taher Pilehvar y Jose Camacho-Collados. Julio de 2026. ACL 2026, artículos largos (pp. 31851–31884), con revisión por pares; comprobado en ACL Anthology. PDF leído: «revision 2», del 3 de diciembre de 2026. Leído el 2026-12-08 en https://aclanthology.org/2026.acl-long.1470/.

## Qué se midió

- Ocho tareas sencillas (aritmética, clasificación, recuento) con n instancias en un prompt y una respuesta agregada: suma o recuento. n de 2 a 2.000, en diez tamaños; cinco semillas. Métrica: tasa de éxito (respuesta agregada exacta).
- Solo instancias que todos los modelos resuelven por separado.
- 16 modelos vía OpenRouter (marzo de 2026), entre ellos GPT-5, GPT-5 Nano, Gemini 3.1 Pro (preview), Gemini 2.5 Flash, Claude Sonnet 4.6, Grok 4, DeepSeek R1 y Qwen3-Thinking.
- **Longitud del contexto: controlada.** Se añade texto irrelevante a cada instancia, que pasa de unos 136 a 326 tokens, sin cambiar n; además, correlaciones con n fijo. El control cubre 12 modelos: quedan fuera, por coste, GPT-5, Gemini 3.1 Pro, Grok 4 y Claude Sonnet 4.6 (nota 7; figuras 20 a 22).

## Resultados

- Cita literal: «when the instance count reaches 1,000 or higher, no LLM achieves a success rate above 40%» (sección 5.3).
- Éxito medio sobre todos los tamaños: GPT-5 81,8 %; Gemini 3.1 Pro 80,3 %; Claude Sonnet 4.6 60,3 %; Gemini 2.5 Flash 37,7 %.
- Control de longitud. Cita literal: «When the number of instances is held constant, the success rates of the two settings remain broadly similar, despite the average context length being more than twice as large in the augmented setting.» (sección 6.1).
- Correlación de Spearman con el éxito: −0,61 para el número de instancias y −0,37 para la longitud total (p < 0,001). Con n fijo, la de la longitud queda entre −0,053 y 0,117, con p > 0,1 (tabla 4).

## Qué dice sobre la thesis

- **Mecanismo:** ambos, separados: pesa más la carga por número de elementos (interferencia) que la longitud.
- **Dirección:** apoya, con reservas. La degradación sigue al número de elementos más que a los tokens, pero son instancias de una misma tarea, no objetivos distintos.
- **Relevancia:** indirecta (clasificación y recuento, sin código ni agentes).

## Límites

- De los autores: agregación exacta; una sola plantilla; instancias y longitud no son del todo independientes. Cita literal: «we did not stress-test LLMs with extremely large context inputs, which might have given different results and perhaps a stronger context length effect» (Limitations).
- Míos: el control de longitud excluye los modelos punteros; en la figura 6, con 200 instancias, el contexto alargado rinde menos (en torno al 18 % frente al 28 %, lectura aproximada).

## Credibilidad

- **Nivel:** alta.
- Revisado por pares. Autores de Cardiff University, con financiación pública (UKRI). Datos y código publicados.
