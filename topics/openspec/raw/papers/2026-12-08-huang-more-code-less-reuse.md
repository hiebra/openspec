---
title: "More Code, Less Reuse: Investigating Code Quality and Reviewer Sentiment towards AI-generated Pull Requests (Huang et al., 2026)"
source: "https://arxiv.org/html/2601.21276v1"
type: papers
ingested: 2026-12-08
tags: [agentic-prs, aidev, redundancy, human-vs-agent, code-reuse]
summary: "Con el dataset AIDev compara PR de agentes y de personas con la misma métrica de redundancia (similitud entre funciones nuevas y existentes) en el repositorio crewAI. La redundancia media de los agentes es 0,2867 frente a 0,1532 de las personas (1,87 veces, p < 0,001). Los revisores muestran emociones más neutras o positivas hacia los PR de agentes."
---

# More Code, Less Reuse: Investigating Code Quality and Reviewer Sentiment towards AI-generated Pull Requests

> Haoming Huang, Pongchai Jaisri, Shota Shimizu, Lingfeng Chen, Sota Nakashima, Gema Rodríguez-Pérez. 29 ene 2026 (arXiv v1). Aceptado en MSR 2026 (Rio de Janeiro, 13-14 abr 2026). Leído el 2026-12-08 en https://arxiv.org/html/2601.21276v1.

## Qué se midió

- Datos: AIDev (Li et al., 2025). Conjunto A: 3.858 PR de repositorios Python con más de 500 estrellas (no se da el reparto agente/humano). Conjunto B: 617 PR del repositorio crewAI, para la redundancia (Sección 2.1).
- Métrica: Max Redundancy Score de un PR = máximo, entre sus funciones nuevas, de la similitud coseno máxima con cualquier función ya existente (embeddings CodeSage-Large; se excluyen los movimientos y renombrados detectados con PyRef). Media por grupo: AMR (Sección 2.2.2, ecuación 1).
- Sentimiento de los comentarios de revisión con un modelo DistilRoBERTa de emociones.
- No se informa de versiones de modelo de los agentes ni de tasa de aceptación.

## Resultados

- Sección 3.1, Redundancia: AMR agentes 0,2867, humanos 0,1532 (1,87 veces), Mann-Whitney p < 0,001. Sin tamaño de efecto.
- Tabla 1: líneas añadidas 23,01 (humanos) y 23,78 (agentes); líneas eliminadas 25,51 y 16,60; cadenas multilínea eliminadas 26,26 y 8,47.
- Complejidad ciclomática: 85 % de los pares de ficheros en cero (Tabla 2).
- Sección 3.2: los comentarios de revisión son sobre todo neutros; los PR de agentes tienen más neutral, alegría y tristeza; los humanos más asco, enfado, miedo y sorpresa. Sin cifras ni test.
- Citas literales: "LLM-generated code significantly exceeds human-written code in higher AMR ranges." (Sección 3.1) y "AI agents tend to generate redundant code instead of reusing existing code." (Sección 4.1). Y, sobre revisores: "reviewers tend to express more neutral or positive emotions towards AI-generated contributions than human ones." (Sección 3.2, Answer to RQ2).

## Qué dice sobre la thesis

- **A1: apoya en parte (la frecuencia no es igual), relevancia directa.** Es la única fuente aquí que compara las dos poblaciones con la misma métrica: el código nuevo de agente duplica más lo ya existente que el humano. Pero mide redundancia, una forma de "sin motivo" entre varias, y el agente la deja más a menudo; no mide dónde queda el código muerto.
- **A3: refuta la lectura "raro tras revisión", en un caso.** Estos PR pasaron por el flujo de revisión de repositorios reales y la redundancia sigue ahí; los revisores no reaccionan peor. (No se sabe cuántos PR se fusionaron; el estudio no lo informa.)

## Límites

- De los autores: redundancia solo en un repositorio (crewAI); solo Python; PyRef revisado a mano en 10 casos; el modelo de sentimiento no es de lenguaje técnico; la "deuda técnica silenciosa" se infiere, no se midió.
- Míos: la similitud de embeddings no distingue una reutilización posible de un patrón idiomático inevitable; no se controla el tipo de tarea ni si los PR de agentes y humanos son comparables; la tabla 2 suma 22.301 pares frente a los 22.311 del texto. No hay efecto, ni versión de agente.

## Credibilidad

- **Nivel:** media. Revisado en MSR 2026, método descrito, mismos datos AIDev; pero un solo repositorio para la medida central, sin tamaño de efecto.
