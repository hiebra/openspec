---
title: "Can LLMs Extract Architectural Design Decisions from Source Code Commits? A Preliminary Exploratory Study (Karan, Dhar, Soliman y Vaidhyanathan, 2026)"
source: "https://arxiv.org/pdf/2609.03721"
type: papers
ingested: 2026-12-08
tags: [design-rationale, architectural-decisions, commit-history, llm, qwen3]
summary: "Cuatro LLM (Gemini 3 Pro, DeepSeek R1, Kimi K2 Thinking y Qwen3 32B) reciben el diff y el mensaje de 30 commits de Cassandra, Hadoop y Tajo y deben redactar la decisión de diseño; se compara con la que escribieron los desarrolladores. Todos superan BERT-F1 0,81, pero la revisión manual de Gemini muestra que muchas salidas dicen qué cambió y no por qué, y el few-shot no lo corrige. Estudio preliminar de taller: 30 casos y un solo revisor."
---

# Can LLMs Extract Architectural Design Decisions from Source Code Commits? – A Preliminary Exploratory Study

> Amey Karan, Rudra Dhar, Mohamed Soliman, Karthik Vaidhyanathan (IIIT Hyderabad y Universidad de Paderborn). 2026. arXiv:2609.03721v1, 3 de septiembre de 2026; aceptado en el taller IdeaArch de ECSA 2026 (según la página de arXiv). Leído el 2026-12-08 en https://arxiv.org/pdf/2609.03721 (v1).

## Qué se midió

- Datos: 30 pares (commit, decisión de diseño arquitectónico, ADD) escritos por desarrolladores, de Apache Cassandra, Hadoop y Tajo (Java), sacados del conjunto Maestro (6.416 tickets de Jira etiquetados). Criterios: ADD clara, ligada a un solo commit y de 60 a 100 palabras (sección 3.2).
- Entrada al modelo: el diff y el mensaje del commit, sin el ticket de Jira ni la discusión. Zero-shot y few-shot con ejemplos recuperados por similitud (sección 3.2).
- Modelos (tabla 1): Gemini 3 Pro (propietario), DeepSeek R1 (685B), Kimi K2 Thinking (1T, 32B activos) y Qwen3 (32B, «the smallest model we can run locally»). Selección según el Arena Leaderboard consultado el 2026-01-03.
- Medidas: ROUGE-L, BLEU, METEOR y BERTScore contra la ADD escrita por el desarrollador; revisión manual, por un solo autor y con rúbrica fijada antes, de las 60 salidas de Gemini 3 Pro en tres dimensiones: abstracción, extensión y rationale («whether it explains why the change was made, not just what changed») (sección 3.2).
- Qué NO mide: no hay porcentaje de salidas sin porqué ni de porqués inventados; la revisión manual solo cubre Gemini. No se evalúa a personas que usen las salidas.

## Resultados

- Métricas automáticas (tabla 2): zero-shot, BERT-F1 de 0,813 (DeepSeek) a 0,828 (Gemini); Qwen3 32B, 0,823, segundo. Few-shot: Gemini 0,847 y Qwen3 0,829; Qwen3 obtiene el METEOR más alto (0,191). Solapamiento léxico bajo (ROUGE-L 0,09-0,15; BLEU ≤ 0,014).
- Revisión manual (sección 4, RQ1): en «about two thirds» de las salidas la ADD generada es de 2 a 10 veces más larga que la documentada; la mayoría incluye detalles de código; «Many of the outputs also said what changed but not why». Ejemplo: en CASSANDRA-3411 enumera reciclaje de segmentos, preasignación y E/S mmap «without saying these are done for commitlog performance».
- Few-shot (sección 4, RQ2): acorta las salidas, pero «the missing-rationale problem was not addressed».
- Conclusión de los autores (sección 5): «Commits show what changed, not why». Y: «The diff shows the change, but the reason for it usually lives in artifacts outside the commit, such as issue discussions, design documents, or code reviews». En la sección 7 añaden que estas limitaciones «stem from the commit input itself and will likely persist as models evolve».
- Ejemplo (sección 5): en YARN-5889 la salida enumera las clases del refactor, pero no menciona el problema del bloqueo de escritura en el heartbeat que lo motivó.

## Qué dice sobre la thesis

- **F2 (la IA ayuda a adivinar qué quería hacer quien escribió el código):** matiza en contra para la parte (b), relevancia directa. Con el código y el mensaje del commit, modelos frontera y Qwen3 32B describen bien qué cambió, pero a menudo no recuperan el porqué que el desarrollador sí había escrito en otro sitio. Es la distinción que pide la frase: explicar el qué no equivale a recuperar el para qué.
- **Sub-pregunta «¿depende de que el porqué esté escrito?»:** apoya que sí. Los autores atribuyen el fallo a que el porqué no está en el commit, sino en tickets, documentos o revisiones. Junto con Sun et al. 2026 (Argus, ya en la wiki), que recupera el porqué cuando sí se le dan esos artefactos, delimita F2: la IA ayuda a encontrar y resumir intención escrita; desde el código solo, recupera poco.
- **Apéndice del curso («Eso no lo recupera ninguna herramienta»):** apoyo parcial e indirecto. El estudio muestra fallos frecuentes, no imposibilidad: es preliminar y no cuantifica cuántas salidas aciertan el porqué.
- **D3:** indirecta. BERT-F1 por encima de 0,81 aparenta buen acuerdo aunque falte el porqué; los autores avisan de que estas métricas «cannot reliably distinguish architectural reasoning from implementation-level paraphrasing» (sección 5).
- Para el público: incluye un modelo abierto de la misma familia y tamaño parecido a qwen3.8-27b (Qwen3 32B), con métricas automáticas iguales o mejores que las de modelos mucho mayores; la revisión manual del porqué no incluye a Qwen3.

## Límites

- De los autores (sección 6): métricas automáticas que no capturan el significado arquitectónico; revisión manual de un solo autor con notas libres; posible contaminación (proyectos Apache públicos en el preentrenamiento); 30 ADD de tres proyectos Java, elegidas por estar bien escritas y ligadas a un commit (sesgo de selección); revisión manual solo de Gemini.
- Míos: «Many of the outputs» no es una cifra; no se sabe la proporción. El estudio no distingue entre omitir el porqué e inventar uno falso. Es un trabajo de taller de cuatro páginas. La versión exacta de «Qwen3 32B» y las fechas de ejecución no constan.

## Credibilidad

- **Nivel:** baja-media. Diseño claro, verdad de referencia escrita por los desarrolladores y paquete de replicación, pero muestra muy pequeña, revisión cualitativa de una sola persona y publicación en taller. Sirve como indicio cualitativo, no como estimación.
