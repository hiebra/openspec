---
title: "Do These Violent Delights Have Violent Ends? Measuring the Post-Merge Fate of Agentic Code (Xia y Miller, 2026)"
source: "https://arxiv.org/pdf/2607.09902"
type: papers
ingested: 2026-12-08
tags: [agentic-code, post-merge-maintenance, survival-analysis, corrective-maintenance, longitudinal-study, human-vs-agent]
summary: "Estudio longitudinal de 182 repositorios con contribuciones sostenidas de agentes, de mayo de 2025 a mayo de 2026, línea a línea. En conjunto, el código de agente no se mantiene más que el humano (HR = 1,11, no significativo), pero recibe un 46-49 % más de mantenimiento correctivo (4,0 % frente a 2,7 % de líneas tocadas por un arreglo de bug a 180 días) y la brecha se abre en las primeras semanas y luego queda paralela: ni se cierra ni crece. A nivel de repositorio, 10 puntos más de código de agente se asocian con un 8 % más de probabilidad de commits correctivos el mes siguiente, también de los humanos."
---

# Do These Violent Delights Have Violent Ends? Measuring the Post-Merge Fate of Agentic Code

> Chunqiu Steven Xia (University of Illinois Urbana-Champaign) y Courtney Miller (George Washington University). arXiv 2607.09902 v1, 10 jul 2026. Preprint sin revisión por pares conocida (una figura conserva una nota «TODO» del borrador). Leído el 2026-12-08 en https://arxiv.org/pdf/2607.09902.

## Qué se midió

- **Muestra:** 182 repositorios públicos de GitHub sacados del dataset Agents in the Wild, con al menos 10 estrellas, al menos 10 PR de agente y 10 humanos, al menos tres meses con PR de agente y al menos 10 commits al mes en los últimos seis meses. Ventana: commits fusionados del 1 de mayo de 2025 al 31 de mayo de 2026 (Sección III).
- **Agentes** (Tabla II): Claude Code, Codex, GitHub Copilot, Cursor, Devin, Aider, OpenHands, Cline, Roo Code, Windsurf, Sweep, Replit Agent, Jules, Gemini, Amazon Q. **No se identifican modelos ni versiones**: la autoría se asigna por nombre, correo o firma del commit (p. ej. `Co-authored-by: Claude <noreply@anthropic.com>`).
- **Volumen** (Tabla I, medias por repositorio): 2.273,5 commits, de ellos 169,8 coescritos por IA y 1.860,7 humanos.
- **Método:** cada línea añadida se sigue hasta que un commit posterior la modifica o borra («terminada») o hasta el fin de la ventana (censurada), con seguimiento de diffs y verificación con `git blame`. La intención de cada commit se clasifica (Swanson ampliado: correctivo, adaptativo, perfectivo, preventivo, gestión) con reglas y MiniMax-M2.7 para los ambiguos (kappa 0,94 frente a 100 etiquetas manuales). Semgrep y OSV-Scanner por commit; SonarQube semanal. Cox estratificado por repositorio, Fine-Gray de riesgos competitivos, GLMM de Poisson y binomial, metarregresión.

## Resultados

- **Mantenimiento total, sin diferencia** (RQ1a, Sección IV-B): "Agentic lines are not significantly more or less likely to be terminated than human lines (HR = 1.11, 95% CI: 0.85–1.45, p = 0.45)." En bruto sobreviven más las de agente: "75.8% vs. 65.6%". La heterogeneidad entre repositorios es grande. Casi la mitad de las terminaciones de líneas de agente las hacen commits de agente.
- **Más correctivo** (RQ1b-c, Tablas IV y V): Fine-Gray, correctivo sHR 1,46 [1,02; 2,08], bug fix 1,45 [1,02; 2,07]; Cox, correctivo HR 1,49 [1,05; 2,12], bug fix 1,51 [1,06; 2,16]; arreglo de seguridad 1,20 y reversión 1,42, no significativos. Menos riesgo de terminación por estilo (0,48) y gestión (0,39). El resumen dice «46 %» (Fine-Gray) y el cuerpo «49 %» (Cox): son dos modelos.
- Texto, RQ1b: "4.0% of agentic lines changed by a bug-fixing commit by 180 days compared with 2.7% of human lines".
- **Forma en el tiempo** (RQ1c): "both groups accumulate fixes fastest in the first few weeks, the agentic curve rises above the human curve early, and the two stay roughly parallel thereafter (cf. Figure 1)". Un corte a 21 días no encontró diferencia entre el efecto temprano y el tardío; la sensibilidad por calendario compara la brecha a 90, 180 y 270 días y "The gaps match in sign and magnitude" (Sección IV-A).
- Más de la mitad de los arreglos de bug sobre líneas de agente los hacen personas (Figura 6b).
- **Defectos al fusionar** (Tabla V, por línea cambiada): Semgrep 1,14 veces; Semgrep de severidad alta 1,51; OSV 1,10; OSV alta o crítica 1,15 (todos p < 0,001).
- **Acumulación por repositorio** (RQ2, Sección V-B): con la cuota de código de agente del mes anterior, OR 1,08 [1,05; 1,12] para la tasa de commits correctivos y 1,09 [1,05; 1,13] para la de commits correctivos humanos. "A 10 percentage-point increase in lagged agentic code share is associated with ∼8.0% and ∼8.6% higher odds of corrective commit overall and" de los commits correctivos humanos el mes siguiente.
- **Qué lo modera** (RQ3, Tabla VI, 177 proyectos): tasa de PR fusionados sin revisión, multiplicador del HR 1,75 [1,01; 3,04]; "each 10 percentage-point increase in a project’s no-review rate is associated with roughly a 6% increase in agentic maintenance burden". Deuda técnica inicial (1,47) y cuota de cambios en pruebas (1,90) apuntan en el mismo sentido sin significación; I² = 100 %, R² = 6,0 %.

## Qué dice sobre la thesis

- **Mecanismo 4 (no converge): apoya en parte, relevancia directa pero sin plan ni documentación observados.** En el horizonte que cubre (hasta unos 13 meses desde la fusión, menos para las líneas recientes), la brecha correctiva aparece en las primeras semanas y no se cierra: las curvas quedan paralelas. Tampoco crece por línea: no hay señal de defectos de agente que aparezcan tarde. Lo que sí se acumula es a nivel de proyecto: más cuota de código de agente, más trabajo correctivo después, también para las personas.
- **Refuta la lectura fuerte del mecanismo 4 en lo agregado:** el mantenimiento total no difiere (HR 1,11 no significativo) y el código de agente sobrevive más en bruto. «Más nocivo» solo se sostiene en lo correctivo y en seguridad, no en el volumen total de mantenimiento.
- **Comparación que hace:** código de agente frente a código humano contemporáneo en los mismos repositorios, no frente a código humano «olvidado» de la misma antigüedad. No sabe si hubo plan, spec o documentación en ninguno de los dos lados, así que no mide el efecto de enterrar el plan; mide el coste de mantenimiento del código de agente tal como se fusiona hoy.
- **Guardar bien el plan (revisión):** la revisión importa: más PR sin revisar, más carga de mantenimiento del código de agente. Es revisión de código, no del plan; indirecto.
- **Mecanismo 3:** en estos repositorios el agente es minoría de los commits (169,8 de 2.273,5 de media, en torno al 7,5 %); el volumen por sí solo no se mide aquí.

## Límites

- De los autores (Sección IV-A): autoría por heurística de commit; los commits «humanos» pueden llevar IA no declarada, lo que sesga hacia cero; clasificación de intención por reglas y LLM, con errores en la frontera correctivo/perfectivo; terminar una línea no es siempre un defecto; análisis estático con falsos positivos; "longer-horizon maintenance beyond our observation window is unobserved"; solo código abierto activo con adopción sostenida.
- Del panel (Sección V-A): un retardo de un mes; la tasa de commits correctivos no mide tamaño ni esfuerzo de los arreglos.
- Míos: un año como máximo, no «años»; las líneas de agente son más jóvenes (los autores lo comprueban con la ventana común); la metarregresión explica poco (R² 6 %); sin modelos ni versiones; ningún modelo abierto de unos 27B identificado.

## Credibilidad

- **Nivel:** media-alta para el método (seguimiento por línea, estratificación por repositorio, sensibilidad por calendario, intervalos de confianza explícitos); media por ser preprint v1 sin revisión conocida. Es el estudio más largo y directo encontrado sobre código de agentes en repositorios reales con comparación humana.
