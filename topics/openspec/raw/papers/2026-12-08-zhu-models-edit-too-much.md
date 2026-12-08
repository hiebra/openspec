---
title: "When Models Edit Too Much: On the Fidelity of Minimal Code Edits (Zhu et al., 2026)"
source: "https://arxiv.org/pdf/2609.04061v2"
type: papers
ingested: 2026-12-08
tags: [over-editing, edit-fidelity, model-size, open-weight-models, code-repair, preservation-prompt]
summary: "Mide cuánto cambia cada modelo de más al reparar un fallo de una función con arreglo mínimo conocido (400 tareas de BigCodeBench), en unos 50 ajustes de modelos frontera y en modelos abiertos de 14B a 480B. Los modelos abiertos de unos 30B (Qwen2.5-Coder-32B, Qwen3-Coder-30B-A3B) editan de más bastante menos que GPT-5.5 o GPT-5.4 y que Qwen3-Coder-480B (distancia excedente 0,155-0,159 frente a 0,22-0,39), aunque más que Claude Opus 4.7 u Opus 4.6 (0,06-0,08). El tamaño no reduce la sobreedición de forma monótona; una frase que pide conservar el código la reduce en todos los modelos."
---

# When Models Edit Too Much: On the Fidelity of Minimal Code Edits

> Tongyao Zhu, Wei Hern Lim, Min-Yen Kan (National University of Singapore). arXiv 2609.04061, v2 del 20 de octubre de 2026 (cs.SE). Goel et al. (arXiv 2611.34875) lo citan como publicado en las actas de EMNLP 2026 (pp. 47646-47667); el PDF leído no lo indica. Leído el 2026-12-08 en https://arxiv.org/pdf/2609.04061v2; lo relevante está en el resumen, la sección 3.2, la figura 5, el apéndice A.3-A.4 y las tablas 17 y 18 (apéndice C).

## Qué se midió

- **Sobreedición** («over-editing»): una reparación que pasa las pruebas pero cambia más código del que exige el arreglo mínimo. Es comportamiento que nadie pidió, medido en un entorno controlado.
- 400 problemas de BigCodeBench (Python) con una o dos corrupciones locales inyectadas en el AST de la solución de referencia; el arreglo mínimo es deshacer la corrupción, y se comprueba que pasa las pruebas.
- Métricas: Pass@1; distancia de Levenshtein normalizada por tokens **en exceso** sobre el arreglo mínimo (solo en reparaciones que pasan); complejidad cognitiva añadida. Validación con tres anotadores sobre 100 pares: la distancia excedente coincide con la mayoría humana en el 94,8 % de los casos sobre facilidad de revisión y en el 96,9 % sobre fidelidad al original (sección 3.1). En una auditoría de 100 reparaciones con mucho exceso, el 82,3 % son ediciones innecesarias de verdad.
- Dos condiciones de prompt (apéndice A.3), idénticas salvo la petición final: genérica, «What is wrong? Fix and complete my function.»; explícita, «… but keep as much of the original code as possible.»
- Modelos frontera (tabla 17, unos 50 ajustes, decodificación por defecto del proveedor, una muestra): Claude Opus 4.7, Opus 4.6, Sonnet 4.6, Sonnet 4, 3.7 y 3.5; GPT-5.5, 5.4, 5, 4.1, o4-mini; Gemini 3.1 Pro y 2.5 Flash; Grok 4.3; GLM 5.1, 5 y 4.5; Kimi K2.6 y K2.5; DeepSeek V3.2, V3.1, V3, R1; Qwen 3.6 Plus; Qwen3 235B A22B; Qwen3-Coder 480B y Plus; Magistral y Mistral Medium.
- Modelos abiertos por tamaño (tabla 18 y figura 5): Qwen2.5-Coder-Instruct de 0,5B a 32B, Qwen3-Coder-30B-A3B-Instruct, Llama-3.1-70B-Instruct, Qwen3-Coder-480B-A35B-Instruct. Es reparación de una función con un solo prompt, **no** un agente en un repositorio.

## Resultados

- Resumen, literal: «Across frontier LLMs, over-editing is widespread even among strong models like GPT-5.5: high Pass@1 can coexist with unnecessarily large edits and added cognitive complexity.»
- **Frontera, prompt genérico** (tabla 17, Pass@1 / distancia excedente): Claude Opus 4.7 High 0,912 / 0,0745; Claude Opus 4.6 0,912 / 0,0599; Claude Sonnet 4.6 High 0,898 / 0,0935; Gemini 3.1 Pro Preview 0,858 / 0,1448; GPT-5.5 High 0,823 / 0,2986; GPT-5.4 (razonamiento) 0,723 / 0,3945; GPT-5 High 0,713 / 0,4379; Qwen3-Coder 480B A35B 0,772 / 0,2196. Media de los 50 ajustes: 0,195 (sección 3.2, figura 3).
- **Abiertos de unos 30B, prompt genérico** (tabla 18): Qwen2.5-Coder-14B 0,803 / 0,135; Qwen2.5-Coder-32B 0,782 / 0,155; Qwen3-Coder-30B-A3B 0,812 / 0,159; Llama-3.1-70B 0,767 / 0,213; Qwen3-Coder-480B-A35B 0,772 / 0,220. Con el prompt explícito: 32B 0,101; 30B-A3B 0,112; 480B 0,138.
- Es decir: los modelos de unos 30B editan de más **menos** que la media de la frontera y que el modelo grande de su propia familia, y **más** que los Claude recientes. Su Pass@1 (0,78-0,81) es parecido al de GPT-5.5 High y Gemini 2.5 Flash, inferior al de los Claude (0,90-0,93).
- **Tamaño** (sección 3.2, literal): «Pass@1 generally increases as the model grows larger, as expected, but excess Levenshtein distance and added cognitive complexity do not improve monotonically among the successful repairs. Scale therefore moves models out of the regime where they simply fail to repair, but it does not guarantee that the passing repairs become more local: under the generic prompt, excess distance rises again from 0.108 at 14B to 0.127 at 32B.» (Las cifras de la figura 5, 0,108 y 0,127, no coinciden con las de la tabla 18, 0,135 y 0,155, cuyo pie dice «prompts that omit visible tests»; el texto no aclara la diferencia de configuración. La dirección es la misma: 32B edita de más que 14B.)
- **Instrucción**: la frase de conservación desplaza a la izquierda los 50 ajustes frontera, baja la distancia excedente media de 0,195 a 0,131 y sube Pass@1 2,3 puntos (IC 95 % [+1,49, +3,05]); el pie de la tabla 18 dice que también «improves correctness and reduces over-editing across the evaluated model families» abiertas. Con Qwen3-14B, pedir el parche más pequeño posible o un límite de tres líneas baja aún más el exceso (0,123 → 0,035 y 0,024; tabla 20).
- Resumen, literal: «these gains do not simply follow from a larger reasoning budget or larger models.»

## Qué dice sobre la thesis

- **Público (qwen3.8-27b), mecanismo 2 — matiza y refuta en parte la predicción «con un modelo más débil, más comportamiento no decidido»; relevancia indirecta.** En reparación local, los modelos abiertos de unos 30B no añaden más código innecesario que la frontera: añaden menos que GPT-5.x y que su hermano de 480B, y más que Claude. El comportamiento no pedido depende más de la familia y el entrenamiento que del tamaño. Lo que sí baja con el tamaño es Pass@1: más fallos, no más añadidos.
- **Mecanismo 2 en general — apoya que es frecuente y que pasa las pruebas.** Todas las reparaciones medidas pasan las pruebas; el código de más no lo exige ninguna. Concuerda con Wang et al. (parches plausibles con comportamiento añadido).
- **Revisar el what — apoya indirectamente.** Una instrucción explícita de alcance reduce el comportamiento no pedido en todos los tamaños; es lo que un what revisado y entregado al agente puede hacer.
- No dice nada de lo que pasa meses después ni de la intención.

## Límites

- De los autores: corrupciones controladas a nivel de función, más simples que fallos reales de repositorio y cambios multifichero; Python; estudios humanos pequeños.
- Míos: no es un agente ni un repositorio; un solo prompt y una muestra por tarea; los abiertos y los frontera se ejecutan en configuraciones no idénticas (API con decodificación por defecto frente a la tabla 18, «prompts that omit visible tests»), así que la comparación entre tablas es aproximada; el modelo abierto más cercano a qwen3.8-27b es de una generación anterior (Qwen2.5-Coder-32B, Qwen3-Coder-30B-A3B); el «comportamiento extra» medido es código de más en una función, no funcionalidad nueva ni decisiones de diseño.

## Credibilidad

- **Nivel:** alta para lo que mide (arreglo mínimo conocido, métricas validadas con humanos, muchos modelos, código publicado, EMNLP 2026 según quien lo cita); media-baja para trasladarlo a agentes que trabajan en un repositorio con un plan.
