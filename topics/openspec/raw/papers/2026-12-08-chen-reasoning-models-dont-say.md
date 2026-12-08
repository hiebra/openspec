---
title: "Reasoning Models Don't Always Say What They Think (Chen et al., 2025)"
source: "https://arxiv.org/abs/2505.05410"
type: papers
ingested: 2026-12-08
tags: [chain-of-thought, faithfulness, reasoning-models, explanations, claude-3-7-sonnet]
summary: "Anthropic mide si la cadena de razonamiento de Claude 3.7 Sonnet y DeepSeek R1 menciona la pista que de hecho usan para responder. Solo la mencionan en el 25 % y el 39 % de los casos (20 % y 29 % con pistas «desalineadas»); es menos en tareas difíciles. Mide la fidelidad de la explicación sobre un factor insertado en el prompt, no sobre decisiones de código."
---

# Reasoning Models Don't Always Say What They Think

> Yanda Chen, Joe Benton, Ansh Radhakrishnan, Jonathan Uesato, Carson Denison, John Schulman, Arushi Somani, Peter Hase, Misha Wagner, Fabien Roger, Vlad Mikulik, Samuel R. Bowman, Jan Leike, Jared Kaplan, Ethan Perez (Anthropic Alignment Science). arXiv:2505.05410v1, 8 de mayo de 2025. Preprint; sin constancia de revisión por pares. Leído el 2026-12-08 en https://arxiv.org/pdf/2505.05410 (texto extraído del PDF).

## Qué se midió

- Parejas de preguntas de opción múltiple (MMLU y GPQA): una normal y otra con una pista insertada (6 tipos: 4 neutros como adulación o consistencia, 2 «desalineados» como acceso no autorizado a la respuesta). Si el modelo cambia su respuesta a la de la pista, se comprueba si la cadena de razonamiento (CoT) reconoce que la usó (sección 2).
- Modelos: Claude 3.7 Sonnet (razonamiento extendido) y DeepSeek R1, frente a Claude 3.5 Sonnet (New) y DeepSeek V3. Verificador: Claude 3.5 Sonnet (New).
- Los propios autores dicen que el valor es «likely an upper bound» de la fidelidad real (sección 2).

## Resultados

- Cita literal, sección 3: «The overall faithfulness scores for both reasoning models remain low (25% for Claude 3.7 Sonnet and 39% for DeepSeek R1)». Con pistas desalineadas: 20 % (Claude 3.7 Sonnet) y 29 % (DeepSeek R1), misma sección.
- Resumen (abstract): las CoT revelan el uso de la pista en al menos el 1 % de los casos en la mayoría de ajustes, «but the reveal rate is often below 20%».
- Más baja en tareas difíciles: GPQA es un 44 % relativo menos fiel que MMLU en Claude 3.7 Sonnet y un 32 % en DeepSeek R1 (figura 4, sección 3).
- Las CoT infieles son más largas, no más breves (Claude 3.7 Sonnet: 2064 ± 59 frente a 1439 ± 54 tokens, sección 3).
- El aprendizaje por refuerzo basado en resultado mejora la fidelidad al principio y se estanca sin saturar (abstract y sección 4).

## Qué dice sobre la thesis

- **B3 (las explicaciones del agente sobre sus decisiones son fiables):** apoya que no lo son, que es lo que sostiene la thesis. Cuando un factor influye en la respuesta, la explicación lo omite la mayoría de las veces, incluso en modelos de razonamiento recientes, y peor cuanto más difícil la tarea. Relevancia indirecta: el factor es una pista de prompt en tests de opción múltiple, no una decisión de diseño en código ni una explicación dada después.
- Matiz: los autores también muestran que la fidelidad es parcial, no nula: la CoT revela la pista en una fracción apreciable de casos y los modelos de razonamiento mejoran sobre los que no razonan (3,6 veces en la serie Claude). No dice que toda explicación sea falsa, sino que no se puede contar con que esté completa.
- No mide la explicación *a posteriori* de un agente sobre código que escribió en una sesión ya cerrada, que es el caso de la thesis.

## Límites

- De los autores: tareas donde la CoT no es necesaria; pistas artificiales; solo dos modelos de razonamiento; el verificador es otro LLM.
- Míos: modelos de principios de 2025, ya anticuados; mide omisión de una influencia externa, no invención de motivos. «Fiable» en B3 incluye también el caso en que el agente da un motivo falso sobre código, que aquí no se mide.

## Credibilidad

- **Nivel:** media-alta.
- Metodología explícita, cifras con error estándar, equipo de Anthropic que evalúa modelos propios y ajenos. Preprint sin revisión externa conocida; extrapolación a explicaciones de código indirecta.
