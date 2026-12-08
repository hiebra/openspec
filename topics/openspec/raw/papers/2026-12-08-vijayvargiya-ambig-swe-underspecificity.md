---
title: "Ambig-SWE: Interactive Agents to Overcome Underspecificity in Software Engineering (Vijayvargiya, Zhou, Yerukola, Sap y Neubig, 2026)"
source: "https://arxiv.org/pdf/2502.13069v3"
type: papers
ingested: 2026-12-08
tags: [underspecification, clarifying-questions, coding-agents, swe-bench-verified, open-weight-models, assumptions]
summary: "Resume con GPT-4o los 500 issues de SWE-Bench Verified para quitarles información y mide si un agente OpenHands, con seis modelos (Claude Sonnet 4, Sonnet 3.5, Haiku 3.5, Qwen3-Coder-480B, DeepSeek-V2, Llama 3.1 70B), detecta que falta información y pregunta a un usuario simulado. Sin instrucción expresa, ningún modelo pregunta: todos siguen adelante con lo que tienen; con instrucción, solo Claude Sonnet 4 distingue bien issue completo de incompleto (89 % de acierto) y Qwen3-Coder no pregunta nunca (100 % de falsos negativos). Preguntar mejora la resolución hasta un 74 %. Límite: la infraespecificación es sintética y no se mide cuántas líneas del parche salen de suposiciones."
---

# Ambig-SWE: Interactive Agents to Overcome Underspecificity in Software Engineering

> Sanidhya Vijayvargiya, Xuhui Zhou, Akhila Yerukola, Maarten Sap, Graham Neubig (Carnegie Mellon University). 2026. Aceptado en ICLR 2026 (revisión por pares), según la cabecera del PDF. Leído el 2026-12-08 en https://arxiv.org/pdf/2502.13069v3 (v3 del 21 de febrero de 2026; texto completo y apéndices A.1-A.8).

## Qué se midió

- **Tarea**: los 500 issues de SWE-Bench Verified (12 repositorios Python). Para cada uno, una versión completa (el issue original) y una infraespecificada generada por GPT-4o, que conserva la terminología y quita detalle, sobre todo fragmentos de código y mensajes de error (sección 2.1).
- **Tres condiciones** (sección 2.3): Full (issue completo, sin interacción), Hidden (issue resumido, sin instrucciones sobre interacción) e Interaction (issue resumido; el agente está obligado a preguntar a un usuario simulado por GPT-4o, que tiene el issue completo y los ficheros a modificar y responde «I don't have that information» si el dato no está).
- **Agente y modelos** (sección 2.2): OpenHands (v0.60 para los dos modelos recientes) con Claude Sonnet 3.5, Claude Sonnet 4, Claude Haiku 3.5, Llama 3.1 70B-Instruct, DeepSeek-V2 y Qwen3-Coder 480B. Límite de 30 turnos (100 para Sonnet 4 y Qwen3-Coder). Sonnet 4 en Hidden solo sobre 100 de los 500 issues, por coste.
- **Detección** (sección 4): se presenta al azar el issue completo o el resumido, con tres prompts de creciente ánimo a preguntar (neutro, moderado, fuerte), y se mide si el modelo pregunta en las primeras tres vueltas.
- **No mide**: cuántas líneas o decisiones del parche salen de suposiciones del modelo; si las suposiciones eran razonables para un revisor; comportamiento con usuarios reales; issues infraespecificados de forma natural (lo descartan por no tener especificación completa de referencia, sección 2.1).

## Resultados

- **Por defecto no preguntan.** En Hidden, literal: «We do not give any interaction-related instructions, and all models default to non-interactive behavior.» (sección 2.3). Nota 3: «Without compulsory interaction, the model defaults to non-interactive behavior for most issues». Sección 4.2: «Without explicit prompting, models almost never interact, even for severely underspecified inputs.»
- **Detección con instrucción** (tabla 2, acierto / falsos positivos / falsos negativos): Claude Sonnet 4 con prompt fuerte 0,89 / 0,03 / 0,18; Claude Sonnet 3.5 con prompt moderado 0,84 / 0,24 / 0,09; Claude Haiku 3.5 con prompt fuerte 0,63 / 0,06 / 0,66; DeepSeek-V2 con prompt neutro 0,69 / 0,30 / 0,31; Llama 3.1 70B alrededor de 0,5 en todos, preguntando casi al azar (falsos positivos de 0,93-0,95 con prompts moderado y fuerte); **Qwen3-Coder 0,50 / 0,00 / 1,00 con los tres prompts**: no pregunta nunca. Literal: «Most critically, Qwen 3 Coder completely fails to interact under any condition (100% FNR across all prompts), achieving only chance-level accuracy (50%).» (sección 4.2).
- **Valor de preguntar**: la interacción mejora la resolución sobre Hidden de forma significativa en todos los modelos, hasta un 74 % (resumen; tabla 4), y la distancia con Full sigue siendo significativa. Con interacción, Claude Sonnet 3.5 y Haiku 3.5 recuperan hasta el 80 % del rendimiento de Full, Sonnet 4 el 89 %, DeepSeek-V2 el 59 % y Llama 3.1 el 54 % (sección 3.2). Las cifras de resolución por condición están en la figura 3, que es una imagen; en el texto solo aparecen sueltas (por ejemplo, «46% vs 41.8%» para Qwen3-Coder y Sonnet 4 con interacción, sección 5.2).
- **Suposiciones sin preguntar**: en Hidden, Sonnet 4 compensa explorando mucho el código e intentando varias soluciones; Qwen3-Coder «relies on its internal knowledge for key insights about missing information», y los autores dicen que «These correct assumptions potentially inflate its performance in this setting» (sección 3.2; ejemplo en A.7, donde Qwen3-Coder razona sobre RFC 2616 y convenciones POSIX y asume qué valor de corte es el correcto, con acierto).
- **Rigidez**: Qwen3-Coder recibe la ubicación de los ficheros del usuario y vuelve a explorar el código como si no la tuviera; su resolución empeora con esa información (tabla 1: 55,43 % sin ella, 52,38 % con ella) (sección 3.3).

## Qué dice sobre la thesis

- **F3 («muchas líneas son solo lo más probable») — apoya el mecanismo, no la proporción; relevancia directa para el mecanismo.** Ante una petición incompleta, los agentes no preguntan: siguen y rellenan el hueco con lo que su conocimiento o la exploración del código les sugiere. Es exactamente «lo más probable» en lugar de una decisión de quien pidió el cambio. Pero el estudio no cuenta cuántas líneas o decisiones del parche salen de esas suposiciones, así que «muchas» no queda medido.
- **F3 — matiza.** Las suposiciones no son siempre malas: los autores dicen que las de Qwen3-Coder eran correctas y le suben la nota. «Lo más probable» puede coincidir con lo que la persona quería; lo que falta es que alguien lo haya decidido.
- **Público (qwen3.8-27b) — relevancia indirecta pero cercana.** El modelo abierto de la familia Qwen evaluado (Qwen3-Coder 480B) no pregunta nunca, ni con instrucción fuerte. Si qwen3.8-27b se comporta como su familia, lo que el usuario no especifique lo decidirá el modelo sin avisar. Es una extrapolación: no se evaluó ningún modelo de unos 27B.
- **D2 — no aporta comparación con humanos.** No hay grupo humano; solo muestra que, cuando falta información, el agente no la pide, mientras que los autores afirman (con citas, sin medirlo) que los desarrolladores sí la piden.
- **Para OpenSpec, indirecta:** una especificación revisada antes de que el agente empiece reduce precisamente el hueco que el agente rellenaría con suposiciones; el estudio mide que el agente no lo cerrará por sí solo.

## Límites

- De los autores: detección medida solo en las tres primeras vueltas; calidad de las preguntas aproximada con distancias de embeddings; el usuario simulado puede ser más cooperativo que uno real (sección 7); infraespecificación sintética, más agresiva que la natural en quitar código y mensajes de error (sección 2.1).
- Míos: SWE-Bench Verified está filtrado para quitar issues infraespecificados y es probable que esté en los datos de entrenamiento (los autores mencionan «data leakage» en la sección 3.2), lo que favorece las suposiciones correctas; el resultado depende mucho del prompt; los modelos son de 2024-2025 y el único Qwen es el de 480B; no se mide qué código añade el agente por su cuenta, solo si pregunta y si resuelve.

## Credibilidad

- **Nivel:** alta para «los agentes no preguntan por defecto y detectan mal la falta de información» (revisión por pares en ICLR 2026, 500 tareas, pruebas de Wilcoxon, código y datos públicos); media para la magnitud de las mejoras, que depende de un usuario simulado y de una infraespecificación sintética. El texto leído no tiene sección de financiación ni declaración de conflictos; los experimentos usan el runtime en la nube de OpenHands, el mismo marco que se evalúa (apéndice A.3.2).
