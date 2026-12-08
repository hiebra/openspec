---
title: "Plan-Then-Execute: An Empirical Study of User Trust and Team Performance When Using LLM Agents As A Daily Assistant (He et al., 2025)"
source: "https://arxiv.org/pdf/2502.01390"
type: papers
ingested: 2026-12-08
tags: [plan-review, llm-agents, overreliance, trust-calibration, user-study]
summary: "Experimento con 248 personas (Prolific) que trabajan con un agente plan-then-execute (GPT-3.5-turbo) en seis tareas cotidianas, tres con plan generado defectuoso; la mitad puede editar el plan. En las tareas con plan defectuoso, la confianza calibrada en el plan queda entre 0,03 y 0,27: casi todos lo dan por bueno, también quienes pueden editarlo. Editar arregla un poco el plan con un fallo estructural (calidad 2,0 → 2,3–2,4 sobre 5), no el que ejecuta una acción equivocada, y empeora los planes que ya eran buenos (5,0 → 4,3–4,8)."
---

# Plan-Then-Execute: An Empirical Study of User Trust and Team Performance When Using LLM Agents As A Daily Assistant

> Gaole He, Gianluca Demartini, Ujwal Gadiraju (TU Delft, University of Queensland). CHI '25, Yokohama, abril de 2025 (revisado por pares; DOI 10.1145/3706598.3713218). Leído el 2026-12-08 en https://arxiv.org/pdf/2502.01390 (arXiv v1, 3 de febrero de 2025, versión de cámara de CHI, 22 páginas).

## Qué se midió

- Diseño 2 × 2 entre sujetos: planificación automática o con la persona (puede editar, añadir, borrar o dividir pasos del plan que genera el LLM) × ejecución automática o con la persona. 248 participantes válidos de Prolific (de 347), unos 60 por condición; no son desarrolladores.
- Seis tareas cotidianas del conjunto UltraTool (finanzas, reparación, alarma, vuelo, viaje), tres de riesgo alto y tres de riesgo bajo. Las tres de riesgo alto traen un plan inicial **imperfecto**; las tres de riesgo bajo, un plan correcto (Tabla 1).
- Calidad del plan en escala 1–5 puntuada por los autores (sección 4.3): 2 = cubre los requisitos pero con un «grammar error» (un paso que contiene dos acciones); 3 = al menos una acción no corresponde a la secuencia correcta; 5 = cubre todo con todos los detalles.
- «Calibrated trust in the planning» (CTp): proporción de casos en que la persona confía en un plan de calidad 5 o desconfía de uno de calidad menor (ecuación 1).
- Modelo: GPT-3.5-turbo con el agente plan-and-execute de LangChain, en un entorno simulado (sección 3). Sesión de unos 30 minutos, con bonificación de 0,05 £ por plan de calidad y ejecución correcta.

## Resultados

- **Los planes defectuosos se aceptan.** En las tareas 1–3 (plan inicial imperfecto) la CTp va de 0,03 a 0,27 en las cuatro condiciones, también en las dos en que la persona puede editar el plan (0,13 y 0,27; 0,20 y 0,17; 0,10 y 0,07) (Tabla 3, p. 11). Cita literal (sección 5.2.1, p. 11): «We noticed that the calibrated trust in planning is quite low in the high-risk tasks where all initial plans are imperfect. This indicates that many users across all conditions consider the generated plan trustworthy.»
- **Poder editar no calibra la confianza.** H1 (planificar con la persona calibra mejor la confianza en el plan) no se sostiene: solo hay diferencia significativa en la tarea 4, y en contra (sección 5.2.1). Media de CTp: 0,51, 0,50, 0,50 y 0,50 en las cuatro condiciones (Tabla 3).
- **Editar arregla poco y estropea lo bueno.** Calidad media del plan (Tabla 3): en la tarea 1 (paso con dos acciones) sube de 2,0 a 2,3–2,4 (AP < UP, significativo); en las tareas 2 y 3 (acciones equivocadas) queda igual o baja (3,0 → 2,9; 3,0 → 2,7–2,9); en las tareas con plan correcto baja de 5,0 a 4,3–4,8. Cita literal (sección 6.1, p. 14): «user involvement in planning can harm plan quality in tasks with a high-quality initial plan».
- **La causa que proponen es la plausibilidad.** Cita literal (resumen, p. 1): «users can easily mistrust the LLM agents with plans that seem plausible». Y (sección 6.1, p. 14): «all initial plans are formulated with a clear, logical structure, which covers most of the task requirements. At first glance, such high-quality text pieces seem quite plausible and trustworthy.» Comentarios abiertos citados ahí mismo: «The plans look nice, I do not find any space for improvement» y (sección 5.4, p. 14) «The planning was really challenging, and I mostly left the default plans (they looked fine). This worked in the main, but a couple clearly needed revisiting.»
- **Revisar cuesta.** Participar en la planificación sube significativamente la demanda mental, la temporal y la frustración (NASA-TLX, sección 5.1) y baja la confianza de la persona en sus propias decisiones (sección 5.3.4). Algunos participantes encontraron el plan «far, far too detailed» (Tabla 9).
- Uso real de la edición: 104 de 121 participantes que podían editar editaron al menos un plan (sección 5.1).
- Límites declarados (sección 6.3, p. 16): «not everyone in conditions UP-AE and UP-UE noticed such grammar errors and split the plan in task-1».

## Qué dice sobre la thesis

- **B1 (revisar no basta: un texto plausible se acepta sin más): apoya, de forma directa en el objeto y débil en el contexto.** Es la primera medición encontrada de personas revisando un **plan generado por un LLM** con fallos conocidos: con la posibilidad y el incentivo de corregirlo, la gran mayoría lo da por bueno, y la edición apenas mejora los planes defectuosos. Los fallos sembrados son pasos que no corresponden a lo pedido, cerca de lo que la thesis llama «lo que nadie decidió», aunque no son decisiones no pedidas en sentido estricto.
- **Matiz en contra de una lectura fuerte de B1:** cuando el fallo es estructural y visible (un paso con dos acciones), una parte sí lo corrige (2,0 → 2,3–2,4). Revisar detecta algo; no detecta la mayoría.
- **Salvedad de la revisión real:** la carga cognitiva sube y la confianza baja al revisar; un participante dice que dejó los planes por defecto porque «they looked fine». Apoya que en la práctica el plan se acepte sin revisar de verdad.
- **Matiz nuevo:** revisar también puede **introducir** errores en planes correctos. B no lo contempla: la revisión de la persona no es neutra.
- Relevancia: directa en el objeto (plan generado por LLM, revisado por quien lo encarga); indirecta en la población y el dominio (no son desarrolladores ni planes de software).

## Límites

- De los autores: tareas cotidianas y simuladas; un paso del plan equivale a una acción; no todos los casos de asistencia diaria; la persona no puede volver a revisar el plan tras empezar la ejecución.
- Míos: participantes de crowdsourcing sin formación ni responsabilidad real sobre el resultado (30 minutos, bonificación mínima); GPT-3.5-turbo (2023–2024), planes cortos (2–4 acciones), muy lejos de un proposal o un design.md; solo tres planes defectuosos, cada uno con un tipo de fallo; la calidad del plan la puntúan los propios autores; la CTp mezcla confiar en el plan con juzgar su calidad, no mide qué fallos concretos se vieron. No compara formatos de plan ni efecto de la formación.

## Credibilidad

Media-alta como experimento: revisado por pares (CHI), muestra grande con análisis de potencia, condiciones equilibradas, código y datos publicados. Baja transferencia directa a planes de software revisados por desarrolladores.
