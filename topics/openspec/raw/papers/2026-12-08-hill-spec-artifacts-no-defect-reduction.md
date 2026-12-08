---
title: "Specification Artifacts in Open-Source Pull Request Workflows Do Not Reduce Defects: An Empirical Test of Spec-Driven Development Claims (Hill, 2026)"
source: "https://drops.dagstuhl.de/storage/00lipics/lipics-vol394-esem2026/LIPIcs.ESEM.2026.84/LIPIcs.ESEM.2026.84.pdf"
type: papers
ingested: 2026-12-08
tags: [spec-driven-development, specification-artifacts, scope-creep, null-result, ai-assisted-development, pull-requests]
summary: "88.052 PR de 119 repositorios de código abierto (abril de 2025 a abril de 2026). Con emparejamiento por riesgo, las PR con artefacto de especificación (en un 97,5 % una referencia a una issue o ticket) no introducen menos defectos (−0,6 pp, p = 0,133) ni tienen menos retrabajo, la calidad de la especificación no predice nada, y la especificación no limita el tamaño de los cambios etiquetados como de IA (interacción +0,000, p = 0,997). No mide SDD con herramientas ni specs revisadas."
---

# Specification Artifacts in Open-Source Pull Request Workflows Do Not Reduce Defects: An Empirical Test of Spec-Driven Development Claims

> Brenn Hill (investigador independiente, Alemania). ESEM 2026, Software Engineering in Practice Track, LIPIcs vol. 394, artículo 84 (revisado por pares; DOI 10.4230/LIPIcs.ESEM.2026.84; versión completa en Zenodo 19432099). Leído el 2026-12-08 en https://drops.dagstuhl.de/storage/00lipics/lipics-vol394-esem2026/LIPIcs.ESEM.2026.84/LIPIcs.ESEM.2026.84.pdf (texto extraído del PDF).

## Qué se midió

- 88.052 PR fusionadas (sin bots) de 119 repositorios en 17 lenguajes, ventana de un año hasta abril de 2026; muestra intencionada, enriquecida en repositorios con mucha práctica de especificación y con uso de IA (§4.1).
- "Especificación" = artefacto ligado a la PR; el 97,5 % son referencias a issues o tickets (§7.1). 25.209 artefactos puntuados por un LLM en las dimensiones que prescriben las herramientas SDD (comportamiento, límites de alcance, criterios de aceptación…), con validación humana limitada.
- Cinco hipótesis tomadas de las promesas de los fabricantes (Spec Kit, Kiro). La que toca a esta thesis es **H5**: "Specifications reduce code churn (additions + deletions) for AI-tagged pull requests more than for human-authored pull requests, controlling for author" (§3), derivada de la promesa de que la spec es "a North Star to guide the work of the agent".
- Defectos por SZZ, retrabajo por actividad posterior, comparación de cada autor consigo mismo, emparejamiento por propensión y doce comprobaciones de robustez. PR de IA detectadas por etiquetas y declaraciones: 5.989 (precisión 98,8 %, recall 24,2 %, §7.2).

## Resultados

- Ninguna de las cinco hipótesis se sostiene (resumen, §8). Defectos con emparejamiento: −0,6 pp, p = 0,133. Retrabajo: +1,2 pp (intra-autor) y +0,5 pp, p = 0,146 (emparejado). La calidad de la especificación no predice defectos (p = 0,164) ni retrabajo (p = 0,860).
- H5 (§5.5): las especificaciones acompañan a PR más grandes tanto de IA (+12,0 %) como humanas (+14,0 %); "The spec × AI interaction is +0.000 (95% CI [−0.101, +0.102], p = 0.997, identified from 366 authors)". Resumen: "specifications do not constrain the scope of AI-tagged changes (p = 0.997)". Los autores insisten en que no es falta de potencia: el intervalo es estrecho alrededor de cero (§7.4).
- Explicación: confusión por indicación; se especifica lo difícil (las PR con spec añaden 1,8× más líneas y tocan ficheros más viejos, §6.1).
- §6.2, por qué una spec no evita defectos: "an agent faithfully executing a spec will reproduce every gap, ambiguity, and wrong assumption in that spec. Direction is not quality."
- Ningún repositorio de la muestra versiona salida de herramientas SDD; tres la excluyen a propósito en `.gitignore` (grafana: "Spec-kit files shouldn't be committed without a major design process", §6.3).
- §8: "Specifications may still have value – as auditable records of intent, as task-batching mechanisms for AI agents, and as accountability artifacts that invite review scrutiny."

## Qué dice sobre la thesis

- **B-what, criterio "el código hace de más igual con un qué que sin él": apoya la refutación en lo que mide, relevancia indirecta.** Tener especificación no reduce el tamaño de los cambios de IA respecto a los humanos. Pero el tamaño (churn) no es "comportamiento que nadie decidió", el artefacto es casi siempre un ticket, no una spec con escenarios, y no se sabe si alguien lo revisó ni si el agente lo leyó. Lo que deja en pie: la mera presencia de un qué no acota lo que el agente produce; si B-what se cumple, es por la revisión humana que compara código y qué, no por la existencia del documento. Coincide con la formulación de B-what (el qué acota lo no decidido solo si se usa para comparar), no con la promesa de los fabricantes.
- **B-what, criterio "en la práctica no se da la revisión": salvedad.** El qué que existe en la práctica de código abierto es un ticket; las specs de herramientas SDD ni siquiera se versionan en esos repositorios, así que no hay qué revisado al que volver meses después. Toca también D (el camino por el historial): si la spec no se commitea, no hay camino.
- **B-why:** indirecto. El autor concede que la especificación vale como "auditable records of intent", que es lo que la thesis le pide; no lo mide.

## Límites

- Del autor (§7): mide artefactos (tickets), no adopción de SDD; no observa si el agente consumió la spec; rúbrica de calidad aplicada por LLM; SZZ con 46–71 % de atribuciones erróneas; detección de IA con 24,2 % de recall; muestra intencionada de código abierto; la mayoría de PR son anteriores al uso extendido de agentes; análisis post hoc sin prerregistro.
- Míos: el churn mezcla lo pedido y lo no pedido; un cambio grande puede ser todo deliberado. No hay revisión humana del qué en el diseño, así que no prueba nada sobre lo que un qué *revisado* permite reconocer.

## Credibilidad

- **Nivel:** media-alta para la afirmación negativa estrecha (la presencia de un artefacto de especificación no cambia defectos, retrabajo ni tamaño de cambios de IA en PR de código abierto): muestra grande, controles serios, revisado por pares (ESEM 2026), datos abiertos. Baja para B-what tal como lo formula la thesis: autor único e independiente, constructo lejano (ticket ≠ spec revisada; churn ≠ comportamiento no decidido).
