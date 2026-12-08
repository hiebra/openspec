---
title: "What Makes a Good Commit Message? (Tian et al., 2022)"
source: "https://arxiv.org/pdf/2202.02974"
type: papers
ingested: 2026-12-08
tags: [commit-messages, rationale, why-information, repository-history, empirical-study]
summary: "Clasifica a mano 1.597 commits de cinco proyectos Java de código abierto: solo ca. 56 % de los mensajes (42-82 % según proyecto) contienen a la vez qué y porqué; ca. 28 % dan solo el qué y ca. 12 % solo el porqué. Es la mejor medida disponible de cuánto porqué hay en el historial de commits, escrito por personas, antes de los agentes."
---

# What Makes a Good Commit Message?

> Yingchen Tian, Yuxia Zhang, Klaas-Jan Stol, Lin Jiang, Hui Liu. ICSE 2022 (44th International Conference on Software Engineering), Pittsburgh. Revisado por pares. Leído el 2026-12-08 en https://arxiv.org/pdf/2202.02974 (PDF, texto extraído).

## Qué se midió

- Muestra de 1.597 commits de cinco proyectos de GitHub en Java (Dubbo, JUnit4, OkHttp, Retrofit, Spring Boot), tras filtrar mensajes de bots y commits no atómicos.
- Cada mensaje se clasifica en cuatro tipos según tenga «Why» (motivo del cambio) y «What» (qué se cambió): ambos, sin Why, sin What, ninguno. Si el porqué es de sentido común no se cuenta como falta.
- Código humano, previo a los agentes: no hay modelos.

## Resultados

- Cita literal (sección 4.1): «The ratio of this message type in the five projects varies from ca. 42% to ca. 82%, with an average ratio of ca. 56%, suggesting that around 44% of commit messages have quality issues.»
- «No Why» (solo qué): media ca. 28 %, «approximately twice the ratio (12% on average) of the messages containing only Why information». Ninguno de los dos: entre ca. 1 % y ca. 8 %.
- Resumen: «around 44% of commit messages lack 'why' or 'what' information».
- Sumando «ambos» y «solo Why», cerca de 68 % de los mensajes llevan algún porqué (cálculo mío con las medias citadas).
- Los autores indican que escribir el porqué «is more challenging than describing what was changed».

## Qué dice sobre la thesis

- **D1 (otro sitio lo conserva igual de bien):** matiza. El mensaje de commit va ligado a la versión del código y a la vez al repositorio; en cinco proyectos maduros, algo más de la mitad lleva el porqué completo. Pero es el porqué de un cambio ya hecho, escrito tras el hecho, no la intención acordada antes; no habla de agentes ni de incidencias/PR. No mide el porqué en incidencias o descripciones de PR, así que no resuelve D1 para esos sitios.
- **B2:** indirecta: incluso con un hábito establecido de documentar, ca. 44 % se queda corto en el porqué.
- Relevancia: indirecta (código humano, repositorio).

## Límites

- De los autores: cinco proyectos Java populares; puede no generalizarse.
- Míos: mide calidad del texto (existe el porqué), no si es cierto ni si lo consulta alguien; los mensajes de un agente (sus commits) no se analizan y sus explicaciones no cuentan como intención según la thesis.

## Credibilidad

Alta: ICSE, muestra anotada a mano con acuerdo entre anotadores alto (0,91 según el texto), aunque de 2022 y con alcance limitado.
