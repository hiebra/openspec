---
title: "Spec-Driven Development as Prescribed and as Practiced (Agarwal et al., 2026)"
source: "https://arxiv.org/pdf/2608.25202"
type: papers
ingested: 2026-12-08
tags: [spec-driven-development, spec-review, practitioner-interviews, repository-mining, openspec]
summary: "Estudio mixto de SDD en la práctica: análisis temático de Reddit, 21 entrevistas (8 fabricantes de herramientas, 8 usuarios de OpenSpec) y 266 repositorios de un corpus de 470.795 ficheros de spec. Los agentes redactan casi todas las specs; de los entrevistados, 7 las revisan enteras, 7 las leen en parte o por encima y 5 delegan la revisión en agentes. En los repositorios, el 98,3 % de los ficheros de spec tiene un solo autor y el 68,5 % de los comentarios sobre specs los escriben bots. Algunos cuentan que leer el borrador del agente les mostró lo que aún no habían decidido."
---

# Spec-Driven Development as Prescribed and as Practiced

> Shyam Agarwal, Anmol Singhal, Andrew Macvean, Bogdan Vasilescu, Travis Breaux (Carnegie Mellon University; Google). arXiv 2608.25202 v5, 16 de noviembre de 2026 (cs.SE). Preprint: no figura venue ni revisión por pares. Leído el 2026-12-08 en https://arxiv.org/pdf/2608.25202 (31 páginas con apéndices).

## Qué se midió

- Cuatro preguntas sobre cómo se practica SDD: contenido de las specs, flujos de trabajo, beneficios y problemas (sección I).
- Tres fuentes (sección III): análisis temático de publicaciones de 23 comunidades de Reddit (entre ellas r/openspec, r/speckit, r/kiroIDE, r/ClaudeCode); 21 entrevistas semiestructuradas en 2026, 8 de ellas con fabricantes de herramientas; y SpecMine, 470.795 ficheros de spec de 73.030 repositorios públicos de GitHub, con una muestra de 266 repositorios activos y populares (OpenSpec es el 78,4 % de la muestra).
- Herramientas de los entrevistados (apéndice H): OpenSpec (8), Spec Kit (4), Superpowers (3), Kiro (2), BMAD (1), a menudo combinadas. Modelos y versiones no se fijan.

## Resultados

- **Quién redacta la spec.** Apéndice H (p. 29): «Agents drafted the specs of nearly all participants, while participants supplied the intent and reviewed the result. Humans wrote specs themselves mainly for the most uncertain work».
- **Cuánto se revisa (Finding 3, sección IV-B, p. 7).** Cita literal: «Most tool users read specs only partially or delegated their review to other agents, through adversarial review by other models, prompting an LLM to find gaps, or asking an AI to check whether concerns were addressed.» Quien revisa entera suele trabajar donde la revisión es una actividad de equipo (product managers, ingenieros sénior, tech leads).
- Recuento por participante (apéndice H, p. 29): «Participants reviewed specs in full (P2, P6, P11, P12, P13, P16, P19), read them partially or skimmed them (P4, P5, P7, P8, P14, P15, P20), or delegated review mainly to agents (P3, P9, P10, P17, P18)». Es decir, 7, 7 y 5 de 21. En el flujo con aprobación por fase, el participante «approved each phase, sometimes after only skimming it» (apéndice H).
- **Rastro en los repositorios (apéndice D, p. 25).** De 36.888 ficheros de spec con historial, el 98,3 % tiene un solo autor, y en el 63 % de los 266 repositorios solo una persona ha tocado alguna spec. De 1.731 comentarios en línea sobre specs, el 68,5 % son de bots, y 210 de los 266 repositorios no tienen ninguno: «the second reader of a spec, where there is one, is usually a bot». Los autores avisan de que la revisión puede ocurrir fuera de GitHub.
- **Coste de revisar (Finding 9, p. 10).** Varios usuarios cuentan más carga: «long agent-written specs were hard to read and human attention was the bottleneck (P3)». Algunos fabricantes cuentan menos, porque revisar una spec concisa sustituye a la revisión de código.
- **Lo que la lectura sí descubre (Finding 8, sección IV-C, p. 10).** Cita literal: «Reading the agent’s draft also showed how the agent had understood them and what they had not yet decided: P11 reads the spec asking “is that what I want?”». El código «agent-written spec exposes gaps in own intent» lo comparten 5 participantes (P7, P11, P14, P17, P20; libro de códigos, apéndice J).
- **Interpretación de los autores (sección V-C, p. 13).** Cita literal: «Delegating spec review to an agent removes the one point where a person decides what the system should do. Overreliance on AI falls when a person must act before accepting its output [44] and reading the spec is that act in SDD.» Proponen que las personas escriban o aprueben al menos los criterios de aceptación, y piden comparar criterios de aceptación escritos por personas, revisados por personas y generados sin revisar.
- También (Finding 10): el agente se aparta de la spec al implementar, «starts doing all kinds of stuff that I didn’t ask it to do» (P5), y la spec se queda vieja cuando cambia el código.

## Qué dice sobre la thesis

- **Salvedad de B (en la práctica los planes se aceptan sin revisar): la confirma con datos, no solo con un testimonio.** Los agentes redactan casi todas las specs; dos tercios de los entrevistados, aun siendo usuarios comprometidos, las leen en parte o delegan la revisión en otro agente, y el rastro público casi nunca muestra un segundo lector humano. Con la regla de B, buena parte de lo que hay en esas specs es texto plausible, no intención comprobable.
- **B1 (revisar no basta): matiza en contra, con autoinforme.** Cinco participantes cuentan que leer el borrador del agente les hizo ver lo que aún no habían decidido. Es justo lo contrario de «ni leyendo con atención se detecta lo que nadie decidió»: quien lee preguntándose «is that what I want?» encuentra huecos en su propia intención. No mide cuántos ni cuáles se le escapan.
- **Formato que puede facilitar la revisión:** los autores y algunos participantes proponen concentrar la revisión humana en lo que expresa intención (problema, decisiones clave, criterios de aceptación) y dejar el resto como contexto del agente. Es una propuesta, no una medición.
- **B (delegar la revisión):** la revisión por otro agente está extendida en la práctica; para la thesis no cuenta como intención de la persona, y los autores coinciden.
- Relevancia: directa en la población (usuarios reales de OpenSpec, Spec Kit y Kiro); débil como medida de detección (autoinforme).

## Límites

- De los autores: los entrevistados están más implicados con SDD que la media; sus relatos muestran qué prácticas existen, no su frecuencia; la revisión solo es visible como comentarios en GitHub; los periodos son cortos (menos de un año de adopción) y las herramientas cambiaron durante el estudio.
- Míos: preprint sin revisión por pares verificada; nadie mide tasas de detección ni siembra fallos; los recuentos de revisión son de 21 personas codificadas por los autores; un solo autor por fichero no prueba que nadie lo revisara (la revisión puede ir en el PR o fuera de git); el dato de que la lectura descubre huecos es autoinforme de quien ya cree en el método.

## Credibilidad

Media. Método mixto sólido (triangulación Reddit, entrevistas y minería, con corpus publicado) y autores con trayectoria en estudios empíricos de ingeniería del software, pero preprint y, para la detección, solo autoinforme.
