---
title: "Recovering Fine-Grained Code Change Rationale from Multiple Software Artifacts (Sun et al., 2026)"
source: "https://arxiv.org/abs/2604.10345"
type: papers
ingested: 2026-12-08
tags: [design-rationale, commit-history, llm, mining-software-repositories, gpt-o4-mini]
summary: "Estudio de 63 commits de cinco proyectos Java: el objetivo de un cambio consta casi siempre (61 de 63) pero la necesidad solo en 34 y las alternativas en 9; ningún tipo de artefacto lo recoge todo. Argus (GPT-o4-mini) extrae esa intención ya escrita de issues, PR y commits con 51,4 % de precisión y 93,2 % de recall. Recupera lo registrado, no lo que no se escribió."
---

# Recovering Fine-Grained Code Change Rationale from Multiple Software Artifacts

> Mehedi Sun, Antu Saha, Nadeeshan De Silva, Antonio Mastropaolo, Oscar Chaparro (William & Mary). arXiv:2604.10345v2, 29 de julio de 2026. Manuscrito enviado a ACM; sin constancia de aceptación. Leído el 2026-12-08 en https://arxiv.org/pdf/2604.10345 (texto extraído del PDF).

## Qué se midió

- Estudio empírico (RQ1, RQ2): 63 commits de JUnit4, Dubbo, Retrofit, OkHttp y Spring Boot; 291 artefactos (issues, PR, revisiones, Javadocs, comentarios, mensajes de commit). Nueve componentes de rationale de una taxonomía previa (objetivo, necesidad, alternativas, etc.), anotados a mano.
- Argus: un LLM identifica las frases de rationale en los artefactos del commit y las resume. Modelo principal: GPT-o4-mini; además GPT-5.2 y Gemini 3 Flash (sección 5.4). Evaluación en 50 commits y estudio con 12 programadores Java.
- Argus recibe como entrada los artefactos *escritos* además del diff; no se prueba reconstruir el porqué solo desde el código.

## Resultados

- Frecuencia (3.4.1): objetivo en 61 de 63 commits, necesidad en 34, alternativas en 9; el resto (alternativa elegida, validación, efectos secundarios, madurez) en 1 a 4 commits; restricciones y dependencias, en ninguno. Texto: «nearly half of the commits lack an explicit statement of motivation in the analyzed artifacts».
- Dónde (3.4.2): el objetivo está en la mayoría de los mensajes de commit (60 de 63); la necesidad se documenta más fuera del commit (24 commits) que dentro (10).
- Cita literal (resumen): «no single artifact type consistently captures all components, underscoring the need for cross-document reasoning and synthesis». Y: «fine-grained rationale components are distributed across heterogeneous software artifacts and cannot be recovered from commit messages alone».
- Argus mejor versión: 51,4 % de precisión global y 93,2 % de recall en la identificación (resumen); con GPT-5.2: 42,3 % y 93,2 % (tabla de la sección 5.4). Resúmenes «rated as accurate» según dos revisores con escalas Likert de 5 puntos; el usuario de 12 programadores los valoró útiles (exploratorio).
- El único commit sin rationale identificable fue uno de JUnit4 con mensaje vacío y sin discusión (3.4.1).

## Qué dice sobre la thesis

- **C2 (otro agente reconstruye la intención de forma fiable a partir del código y su historial):** matiza, más a favor de la thesis que en contra. El LLM funciona *sobre intención que alguien escribió* (issues, PR, mensajes); no se probó a inferir el porqué desde el código solo. Y la mitad de los commits no tienen necesidad escrita. Lo que muestra es un recurso real para recuperar intención *registrada y dispersa*, que cuenta para D (otros artefactos, ligados a commits, sirven) y para C2 solo si el historial contiene la intención. Relevancia directa para D, indirecta para C2.
- **C1:** apoya que los proyectos humanos sin registro también pierden intención: faltan necesidad y alternativas en muchos commits de proyectos humanos muy cuidados.
- **D:** afecta a D (a «otro sitio la conserva»): issues y PR conservan rationale ligado al commit, pero fragmentado; no hay un artefacto que lo reúna.
- Las muestras son de código humano; no hay comparación con agentes.

## Límites

- De los autores (sección 7): 63 commits de cinco proyectos Java de código abierto muy maduros; usuarios de estudio 12 y por conveniencia; la utilidad es percibida, no medida; posible sesgo de novedad.
- Míos: la precisión del 51,4 % significa que cerca de la mitad de lo que marca como rationale no lo es. Preprint; modelos de 2025-2026 (GPT-o4-mini, GPT-5.2, Gemini 3 Flash) con resultados que caducan. Solo código humano. Las «referencias» de rationale son las anotadas por los propios autores.

## Credibilidad

- **Nivel:** media.
- Metodología abierta con anotación manual y tablas, y estudio de usuarios, pero preprint, muestra pequeña y un solo grupo evaluando su propia herramienta.
