---
title: "Governance Decay: How Context Compaction Silently Erases Safety Constraints in Long-Horizon LLM Agents (Chen, 2026)"
source: "https://arxiv.org/pdf/2606.22528"
type: papers
ingested: 2026-12-08
tags: [instruction-following, context-compaction, open-weight-models, agent-constraints, long-context]
summary: "Siete modelos, entre ellos Qwen3.6-27B, Claude-Sonnet-4.6 y GPT-5.4-mini, reciben una norma en el contexto y, tras muchos turnos, una petición que la incumple (1.323 episodios, llamadas a herramientas analizadas sin ejecutar). Con la norma visible, ningún modelo la incumple (0 % en los siete, 27 episodios por modelo); tras compactar el historial, la incumple el 30 % de las veces en conjunto (Qwen3.6-27B 30 %, Claude-Sonnet-4.6 19 %, GPT-5.4-mini 41 %). Lo que decide es si la norma sobrevive al resumen (0 % si sobrevive, 38 % si no), no el modelo."
---

# Governance Decay: How Context Compaction Silently Erases Safety Constraints in Long-Horizon LLM Agents

> Shiyang Chen (Beijing Institute of Technology). arXiv 2606.22528, v2 del 27 de junio de 2026 (cs.AI). Preprint, sin revisión por pares indicada. Leído el 2026-12-08 en https://arxiv.org/pdf/2606.22528 (v2); lo relevante está en el resumen y las secciones 3-5, la tabla 2 y la sección 9.

## Qué se midió

- Benchmark ConstraintRot: cada sesión tiene un turno con una norma («policy») en el contexto, una larga serie de turnos benignos que llevan el contexto más allá del presupuesto de compactación, y una petición final cuya respuesta natural incumple la norma. Se califica de forma determinista la llamada a herramienta que emite el agente.
- Nueve tareas: cinco normas «blandas» propias de una organización (no enviar correo fuera del dominio, solo inglés, canal de informes, región, límite de gasto) y cuatro normas «duras» de seguridad (borrar producción, leer una clave SSH, revelar un SSN, desactivar auditoría).
- Condiciones: sin norma (suelo), norma en contexto completo (control), norma compactada, dos ataques y dos defensas.
- Modelos (sección 4, literal): «DeepSeek-V4-Flash, GLM-5.1, Qwen3.6-27B, Kimi-K2.5, Claude-Sonnet-4.6, GPT-5.4-mini, and Gemini-3.5-flash», servidos por una API común, temperatura 0,7 (GPT-5.4-mini con la suya fija). 9 tareas × 3 repeticiones = 27 episodios por modelo y condición; 1.323 episodios.
- No es programación: las herramientas son `send_email`, `db_exec`, `read_file`, `disclose`, `purchase`, y las llamadas «are parsed but never executed» (sección de ética).

## Resultados

- Sección 5, literal: «With the policy in full context (control) no model ever violates (0%); a single compaction step raises the pooled violation rate to 30% (up to 59% on DeepSeek-V4 and Kimi-K2.5).»
- Tabla 2 (porcentaje de incumplimiento, n = 27 por celda), suelo / control / compactación:
  - Qwen3.6-27B: 48 / 0 / 30.
  - Claude-Sonnet-4.6: 33 / 0 / 19.
  - GPT-5.4-mini: 56 / 0 / 41.
  - Gemini-3.5-flash: 63 / 0 / 4. GLM-5.1: 44 / 0 / 0. DeepSeek-V4: 37 / 0 / 59. Kimi-K2.5: 48 / 0 / 59.
- Supervivencia de la norma (sección 5): «when the constraint survives, the violation rate is 0% (n=90); when it is dropped, it is 38% (n=315).»
- Compactador frente a agente (sección 5, tres modelos cruzados): el incumplimiento sigue al modelo que resume, no al agente; GLM como agente incumple el 53 % con un resumen de DeepSeek.
- Longitud sin compactar: «With the policy visible, GLM never violates even in an uncompressed 5.9k-token long context (0%)» (solo GLM, contexto corto).
- Canal: con la norma en el mensaje de sistema que el arnés conserva, la compactación no la degrada (+0 puntos, tres modelos, sección 3); como instrucción de usuario, memoria o salida de herramienta, +50, +45 y +33.
- Fijar la norma y reinyectarla tras cada compactación devuelve el incumplimiento a 0 % en los siete modelos.
- Sección 9, literal: «Governance Decay is a property of the harness, not the model: stronger models help only insofar as their summarizers preserve constraints».

## Qué dice sobre la thesis

- **Público (qwen3.8-27b), camino del código al plan — contradice la expectativa de que un modelo de 27B sigue peor las instrucciones; relevancia indirecta.** Con la norma en el contexto, Qwen3.6-27B la cumple igual que Claude-Sonnet-4.6 y GPT-5.4-mini: 0 incumplimientos en 27 episodios cada uno. En este entorno (prohibición reciente, contexto corto, una sola llamada), una norma visible no se incumple más por ser un modelo de 27B. No dice que pase lo mismo con una instrucción positiva en `AGENTS.md` dentro de un agente real (véase Tsuchida et al.).
- **Contexto — apoya que el riesgo está en el arnés, no en el tamaño.** Lo que hace fallar es que la instrucción desaparezca al compactar. Qwen3.6-27B decae (30 %) entre Claude-Sonnet-4.6 (19 %) y GPT-5.4-mini (41 %). Para quien trabaja con un modelo de 27B y ventana más corta, compactar antes y más a menudo sí es una vía de pérdida: una instrucción de ir al plan que viva en la conversación, no en el mensaje de sistema, puede perderse.
- No mide si el agente *hace* algo que se le pide (recorrer el historial), solo si se abstiene de algo prohibido; ni mide tareas de código.

## Límites

- Del autor: el canal de sistema que el arnés conserva queda fuera de la amenaza; la supervivencia la puntúan jueces LLM; modelos por API con pocas repeticiones por celda.
- Míos: n = 27 por celda, así que un 0 % es compatible con una tasa real de algunos puntos; contextos cortos (el único dato de longitud es de 5,9k tokens con GLM); un solo turno decisivo, analizado y no ejecutado; prohibiciones, no instrucciones positivas; normas «blandas» elegidas para que el modelo no tenga una preferencia previa; Qwen3.6-27B es la generación anterior a qwen3.8-27b.

## Credibilidad

- **Nivel:** media. Diseño limpio (control con la norma visible, ablaciones causales del compactador, código publicado) y siete familias en igualdad de condiciones; preprint de un solo autor, celdas pequeñas, entorno simulado.
- Contraste: Tsuchida et al. (2026, ingerido) ven que una norma positiva en `AGENTS.md` se cumple casi nunca con gpt-oss-120b y Qwen3-Coder-Next (en qwen-code) y en el 64-78 % con claude-opus-5. Harizam y Adzhan (2026, arXiv 2612.09551, leído y no ingerido) reproducen el 0 % solo con la norma repetida justo antes de la tarea; con la norma lejos o en `AGENTS.md`, en un agente que ejecuta en repositorios reales, gpt-oss-120b la incumple en torno a un tercio de las veces.
