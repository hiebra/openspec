---
title: "On the spread and evolution of dead methods in Java desktop applications: an exploratory study (Caivano, Cassieri, Romano, Scanniello, 2023)"
source: "https://ricerca.uniba.it/retrieve/e55ccf00-be3c-41a3-929d-6f52c77a6d3c/s10664-023-10303-0.pdf"
type: papers
ingested: 2026-12-08
tags: [dead-code, human-code, java, commit-history, baseline]
summary: "Sigue en el historial de commits de 23 aplicaciones Java de escritorio de código abierto (1.587 commits) qué parte de los métodos está muerta. En todas hay métodos muertos (de media por aplicación entre el 0,5 % y el 36,7 %), la mayoría nace muerta (media 89,5 %) y solo se elimina en torno al 39 % de ellos. Es la línea base humana de código sin uso."
---

# On the spread and evolution of dead methods in Java desktop applications: an exploratory study

> Danilo Caivano, Pietro Cassieri, Simone Romano, Giuseppe Scanniello. Aceptado 6 feb 2023, publicado 14 abr 2023. Empirical Software Engineering 28:64 (revisado por pares). Leído el 2026-12-08 en https://ricerca.uniba.it/retrieve/e55ccf00-be3c-41a3-929d-6f52c77a6d3c/s10664-023-10303-0.pdf (texto extraído del PDF).

## Qué se midió

- 23 aplicaciones Java de escritorio de GitHub, 1.587 commits analizados. Métodos muertos (sin uso o inalcanzables) detectados en cada commit con una herramienta (DCF; en el estudio previo de los autores, precisión media 84 %, recall 87 %).
- Variables: %DeadMethods por commit, %RemovedDeadMethods, %RevivedDeadMethods, %DeadBornMethods (muertos desde su creación) y supervivencia.
- Proyectos pequeños, de autores humanos, sin asistentes de código en el periodo (histórico anterior a 2023). No hay comparación con código de agente.

## Resultados

- Sección 4.1 (RQ1): el máximo de la media por aplicación es bitbox (36,749 %) y el mínimo Calculator (0,454 %); en todas las aplicaciones salvo dos aparecen métodos muertos en todos los commits (mínimos de %DeadMethods de 1,198 % a 35,593 %). Cita literal: "This suggests the presence of dead methods in every commit of these software applications, so confirming that this code smell is widespread."
- Tabla 4: de los métodos muertos, se eliminan de media el 38,812 % (mediana 41,549 %), se reviven el 19,864 % (mediana 12,847 %) y quedan sin tocar al final el 41,324 % (mediana 35,501 %).
- Sección 4.4, tabla de %DeadBornMethods: media 89,535 %, mediana 96,296 %, rango 66,667 %-100 %. Cita literal: "dead methods were mostly born dead rather than becoming dead later."
- Resumen: los métodos muertos "generally survive for a long time", se reviven pocas veces.
- Sección 2 (trabajo previo citado, no medido aquí): en una aplicación comercial .NET, el 7,6 % de las modificaciones afectó a métodos muertos y el 48 % de ellas era innecesaria; se cita también un caso con el 25 % de métodos muertos.

## Qué dice sobre la thesis

- **A1: refuta en parte, relevancia directa para el lado humano.** En código humano real hay mucho código sin uso, nacido sin uso y que nadie quita. Eso contradice la lectura fuerte de "lo que hay en código humano está porque el autor quiso". Matiz: un método muerto no es lo mismo que "sin motivo" (puede haber sido deliberado: API futura, pruebas); el estudio no pregunta por la intención.
- No da cifras de agente, así que por sí sola no fija si la frecuencia es "igual".

## Límites

- De los autores: estudio exploratorio, solo Java de escritorio, 23 aplicaciones; la detección tiene falsos positivos y negativos (métodos por reflexión, etc.).
- Míos: proyectos pequeños y de aficionados o estudiantes, no representativos de código profesional; medida de método muerto, no de "código sin motivo". Solo métodos, no código copiado ni restos de otro tipo. Texto leído de la extracción del PDF.

## Credibilidad

- **Nivel:** alta para lo que mide (revista revisada por pares, datos y método detallados, paquete de replicación). Media como base para la comparación con agentes: población distinta.
