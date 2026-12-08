---
title: "Not All Agents Are Equal: Code Quality and Post-Merge Maintenance Across Five Autonomous Coding Agents in the Wild (Kraishan, 2026)"
source: "https://arxiv.org/html/2609.17598v1"
type: papers
ingested: 2026-12-08
tags: [aidev, agentic-prs, reverts, post-merge-churn, human-vs-agent]
summary: "Compara 33.596 PR de cinco agentes y 4.027 PR humanos de los mismos repositorios (AIDev): olores de seguridad, mantenibilidad, reversiones y churn a 90 días. Codex se revierte la mitad que las personas (6,1 % frente a 11,5 %), Devin más (14,5 %), y ningún agente supone una carga de mantenimiento por línea mayor que la humana. No mide duplicación ni código muerto."
---

# Not All Agents Are Equal: Code Quality and Post-Merge Maintenance Across Five Autonomous Coding Agents in the Wild

> Obada Kraishan (Texas Tech University). arXiv 2609.17598 v1, 12 sep 2026. Preprint, sin revisión por pares conocida. Leído el 2026-12-08 en https://arxiv.org/html/2609.17598v1.

## Qué se midió

- Sobre AIDev: PR de Codex (21.799), Devin (4.827), Copilot (4.970), Cursor (1.541) y Claude Code (459), frente a 4.027 PR humanos de los mismos 810 repositorios y periodo (24 dic 2024 a 30 jul 2025) (Sección 3.1, Tabla 1).
- Análisis estático en 8.933 PR (Python, JavaScript, TypeScript; 1.348.822 líneas añadidas); post-fusión en 26.283 PR fusionados con ventana de 90 días.
- Medidas: olores de seguridad, TODO, líneas largas, comentarios, credenciales, churn por línea, reversiones y revisión humana. **No** mide duplicación, código muerto ni cambios no pedidos. Versiones de agente no informadas.

## Resultados

- Reversiones a 90 días (Sección 4.3, Tabla 2): humanos 11,5 %; Codex 6,1 % (OR 0,50); Devin 14,5 % (OR 1,31); Copilot 12,5 %; Cursor 11,4 %; Claude Code 10,5 %.
- Churn por línea: Claude Code, Copilot y Cursor por debajo del humano; Codex y Devin al nivel humano.
- Cita literal (Sección 4.3): "none of the five agents imposes a measurably higher per-line maintenance burden than human contributors in the same reposit[ories]" (la frase continúa en el texto original).
- Resumen: "Codex-authored PRs were reverted about half as often as human PRs (6.1% vs. 11.5%, odds ratio 0.50), while Devin PRs were reverted more often (14.5%, odds ratio 1.31)."
- Sección 4.2: Codex añade menos TODO y líneas largas que las personas (efecto pequeño); Claude Code tiene la mayor densidad de ramas.

## Qué dice sobre la thesis

- **A3: matiza a favor de la refutación, relevancia indirecta.** Tras la fusión, el código de agente no se revierte ni rehace más que el humano (salvo Devin), y en algunos casos menos. Es lo más cercano a "lo que se queda funciona al menos igual", pero mide mantenimiento por línea y reversiones, no si hay código sin motivo. Un parche accidental que no da problemas no aparece aquí.
- **A1:** sin evidencia directa (no se midió duplicación ni restos).

## Límites

- Míos: revert y churn son indicadores de fallo visible, no de intención; los PR humanos y los de agentes en los mismos repositorios pueden ser tareas distintas (los agentes reciben tareas más fáciles o acotadas); preprint de un solo autor; no hay versiones de modelo. Sesgo de supervivencia: solo se mira lo fusionado.
- Los autores no alegan que el churn mida calidad en general.

## Credibilidad

- **Nivel:** media-baja. Muestra grande y diseño razonable, pero preprint de un autor sin revisión conocida, métricas indirectas.
