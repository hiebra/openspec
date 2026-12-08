---
title: "Deep Learning-based Code Reviews: A Paradigm Shift or a Double-Edged Sword? (Tufano et al., 2024)"
source: "https://arxiv.org/pdf/2411.11401v3"
type: papers
ingested: 2026-12-08
tags: [code-review, anchoring, automation-bias, llm-review, controlled-experiment]
summary: "Experimento controlado con 29 desarrolladores profesionales y 72 revisiones de código con fallos inyectados, con o sin revisión previa generada por ChatGPT Plus (GPT-4). Quien parte de la revisión automática se concentra en lo que ella señala y apenas encuentra fallos adicionales: no detecta más fallos graves que la revisión manual, y conserva ca. 89 % de lo que la IA propone."
---

# Deep Learning-based Code Reviews: A Paradigm Shift or a Double-Edged Sword?

> Rosalia Tufano, Alberto Martin-Lopez, Ahmad Tayeb, Ozren Dabić, Sonia Haiduc, Gabriele Bavota. 29 de noviembre de 2024 (arXiv v3, cs.SE). Revisión por pares no verificada por mí (sin venue en el PDF). Leído el 2026-12-08 en https://arxiv.org/pdf/2411.11401v3.

## Qué se midió

- 29 desarrolladores profesionales, 72 revisiones, seis proyectos (Python y Java) con problemas de calidad inyectados. Tres tratamientos: revisión manual (MCR), con revisión generada por ChatGPT Plus (ACR) y con una revisión «comprehensive» que añade fallos graves (CCR).
- Mide calidad (fallos encontrados), coste (tiempo) y confianza. Modelo: ChatGPT Plus (GPT-4), consultado hacia febrero de 2024.
- Es revisión de código con ayuda de IA, no de planes.

## Resultados

- Cita literal (resumen): «Reviewers tend to focus on the code locations indicated by the LLM rather than searching for additional issues in other parts of the code.»
- Cita literal (resumen): «The reviewers who started from an automated review identified a higher number of low-severity issues while, however, not identifying more high-severity issues as compared to a completely manual process.»
- Hallazgo 1 (introducción): «On average, 89% of the issues automatically identified by the LLM have been kept by the reviewers in their final review.»
- El tratamiento ACR ya traía de media el 42 % de los fallos inyectados, y los revisores apenas añadieron más (sección de discusión de RQ1). La ayuda automática no ahorró tiempo ni aumentó la confianza (resumen).

## Qué dice sobre la thesis

- **B1 (revisar no basta):** apoya en parte, por analogía. Cuando hay un texto plausible por delante, la revisión humana se ancla en él y busca menos lo que falta. Lo que falta, no lo señalado, es justo lo que la thesis llama «lo que nadie decidió». Aviso: el sujeto es código y revisiones generadas, no planes; no hay prueba directa de que un plan se acepte igual.
- Matiz a favor de la revisión: los revisores sí descartaron ca. 11 % de lo propuesto y añadieron fallos de baja gravedad.
- Relevancia: indirecta.

## Límites

- De los autores: un solo LLM, tareas pequeñas y programas controlados, fallos inyectados (no reales).
- Míos: GPT-4 de 2024; mide anclaje a una lista de hallazgos, no complacencia ante un texto largo de intención; la thesis habla de revisar un plan, y aquí no hay planes.

## Credibilidad

Media-alta como experimento controlado; indirecta para B1.
