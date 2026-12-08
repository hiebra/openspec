---
title: "Will It Survive? Deciphering the Fate of AI Agent-Authored Code in Open Source (Rahman, Begoug y Shihab, 2026)"
source: "https://arxiv.org/pdf/2601.16809"
type: papers
ingested: 2026-12-08
tags: [agentic-code, survival-analysis, code-churn, aidev, human-vs-agent, maintenance-intent]
summary: "Análisis de supervivencia de 648.959 líneas de 2.794 PR fusionados en 215 repositorios de AIDev, seguidas hasta el 31 de diciembre de 2025 (al menos 150 días). El código de agente no se modifica antes que el humano en ningún diseño; con cada PR con el mismo peso se modifica más tarde (HR = 0,83), sobre todo el de Copilot y Codex (0,76), y la diferencia crece con el tiempo (HR 1,01 en los primeros 14 días, 0,65 después de 90). Devin no difiere del humano. Los commits que lo modifican tienen la misma intención que los que modifican código humano (V de Cramér 0,080; correctivo 35,6 % frente a 32,5 %)."
---

# Will It Survive? Deciphering the Fate of AI Agent-Authored Code in Open Source

> Musfiqur Rahman, Mahi Begoug y Emad Shihab (Concordia University). arXiv 2601.16809 v3, 14 nov 2026. Preprint: la cabecera ACM conserva los datos de plantilla, sin venue confirmado en el texto. Leído el 2026-12-08 en https://arxiv.org/pdf/2601.16809. Las versiones anteriores del preprint tenían otras cifras (201 proyectos); aquí se usa solo la v3.

## Qué se midió

- **Muestra** (Sección 2.1, Tabla 1): repositorios de AIDev con PR de agente y humanos, filtrados como «proyectos de ingeniería» (licencia, no archivados, con releases, ≥2 contribuidores, sin cuartil inferior por lenguaje). Cohorte: 215 repositorios, 2.794 PR fusionados (1.470 de agente: 489-492 de Copilot, 491 de Codex, 412 de Devin, 44 de Cursor, 31 de Claude Code; 1.332 humanos). PR de agente hasta el 1 de agosto de 2025.
- **Agentes, no modelos:** separan «asistentes supervisados» (Copilot, Codex, Cursor, Claude Code: tarea que inicia y revisa una persona) de Devin (ingeniero autónomo). No se identifican modelos ni versiones.
- **Atribución auditada:** 325 PR revisados a mano (kappa 0,85 con un segundo evaluador); el agente hizo cambios sustantivos en el 87,3 % de los PR de la cohorte auditados.
- **Supervivencia:** 648.959 líneas añadidas fuera de rutas vendidas o generadas, seguidas con `git blame --reverse` hasta el 31 de diciembre de 2025; cualquier cambio cuenta como modificación. Cox estratificado por repositorio; diseño principal con cada PR con el mismo peso; nueve análisis de sensibilidad (sin peso, por hunk y fichero, modificación sustancial, por periodo, por tipo de tarea, etc.). RQ2: intención de los commits que modifican, por palabras clave (Swanson + preventivo).

## Resultados

- **RQ1, diseño principal** (Tabla 3): HR agente 0,83 [0,75; 0,93], p = 0,001; supervisados 0,76 [0,65; 0,87]; Devin 0,95 [0,82; 1,11]. Líneas modificadas al final: 28,0 % de agente frente a 34,5 % humanas (−6,5 pp [−10,7; −1,7]).
- **Sin peso por PR**, ninguna diferencia es significativa (agente 0,91 [0,69; 1,20]). Por fichero, ningún grupo difiere.
- **En el tiempo** (Sección 3.3): "When we split the follow-up, the agent HR is 1.01 [0.83, 1.23] in the first 14 days, 0.85 [0.72, 1.01] from day 14 to day 90 and 0.65 [0.53, 0.80] afterwards." La diferencia la causa el periodo tardío; el tiempo medio restringido sin modificar no difiere de forma significativa a 90 ni a 150 días.
- **A 14 días** (ventana del «churn» de GitClear): 8,3 % de las líneas de asistentes supervisados, 12,0 % de Devin y 9,6 % humanas modificadas.
- **Por periodo:** con PR fusionados desde el 16 de mayo de 2025, HR 0,70 [0,57; 0,84], Devin incluido (0,61); pero estratificando por repositorio y mes de fusión el HR de los supervisados es 0,96 [0,74; 1,24], impreciso.
- **Por agente** (Tabla 4): Copilot 0,75, Codex 0,69 (significativos); Cursor 1,81 y Claude Code 1,66, no significativos y con muy pocos PR (44 y 31).
- **RQ2:** perfil de intención casi igual (V de Cramér 0,080): perfectivo 38,3 % frente a 35,4 %, correctivo 35,6 % frente a 32,5 %, adaptativo 11,7 % frente a 12,7 %, preventivo 3,9 % frente a 3,5 %. Resumen RQ2: "Within our observation window, we see no sign that agent-attributed code survives because its defects surface later."
- **RQ3:** el tamaño y la historia reciente del fichero predicen si se modificará (AUC 0,78) mejor que los tokens del código (0,70); el cuándo apenas se predice (F1 macro 0,31 frente a 0,25 al azar).

## Qué dice sobre la thesis

- **Mecanismo 4: refuta la versión «el código de agente se rehace antes», relevancia directa.** En 5-9 meses, el código de agente no se toca antes que el humano de los mismos repositorios, y lo que lo toca tiene la misma mezcla de intenciones, sin más correctivo significativo. Esto contradice en parte a [Xia y Miller](2026-12-08-xia-post-merge-fate-agentic-code.md), que sí encuentran más correctivo; los autores lo atribuyen a diferencias de unidad, evento, ventana, periodo y clasificador (Sección 6.3), sin probarlo.
- **No mide lo que la thesis necesita:** que una línea sobreviva no dice si quien la toca la entiende. Los propios autores: "Survival also does not imply quality, since stable code may lie in rarely changed parts of the system." Código que nadie modifica puede ser código que nadie se atreve a tocar; no se puede distinguir aquí.
- **Matiz útil para «guardar bien el plan»:** la diferencia viene de los agentes en que una persona del repositorio inicia y revisa la tarea (Copilot, Codex), no del autónomo (Devin). Los autores conjeturan que influye quién asume la responsabilidad del código, sin medirlo.
- **Sin comparación con código humano olvidado:** el humano es contemporáneo y de los mismos repositorios; ni plan ni documentación se observan.

## Límites

- De los autores (Sección 7): atribución por señales de PR (auditada); los PR humanos pueden llevar IA no declarada; cualquier edición cuenta como modificación; `git blame --reverse` sin detección de movimientos; el clasificador de intención por palabras clave no se validó contra etiquetas manuales, "its corrective shares should not be read as defect rates"; tareas de distinta dificultad no controladas.
- Míos: ventana de 5 a 9 meses (la línea de asistente más larga, 281 días); el resultado depende del peso (por PR sí, por línea no); Claude Code y Cursor con muy pocos PR; sin modelos ni versiones; ningún modelo abierto de unos 27B identificado.

## Credibilidad

- **Nivel:** media-alta para lo que mide (auditoría de atribución con dos evaluadores, comparación dentro del repositorio, muchas sensibilidades, transparencia sobre dónde cambia el resultado); media por preprint sin venue confirmado. Es la fuente que más claramente empuja hacia «no se distingue» en el plazo medido.
