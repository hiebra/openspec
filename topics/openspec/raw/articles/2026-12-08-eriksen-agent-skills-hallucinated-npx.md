---
title: "Agent Skills Are Spreading Hallucinated npx Commands (Eriksen, Aikido Security, 2026)"
source: "https://www.aikido.dev/blog/agent-skills-spreading-hallucinated-npx-commands"
type: articles
ingested: 2026-12-08
tags: [package-hallucination, slopsquatting, agent-skills, propagation, case-study, supply-chain]
summary: "Caso documentado de un paquete alucinado que se propaga sin que nadie lo compruebe: react-codeshift, una conflación de jscodeshift y react-codemod, entró en un commit de 47 skills de agente generadas por LLM (octubre de 2025) y en enero de 2026 lo referenciaban 237 repositorios, casi todos forks y copias. Tras registrar el nombre, el autor vio descargas diarias que atribuye a agentes que siguen esas skills. Entrada de blog de una empresa de seguridad, no un estudio."
---

# Agent Skills Are Spreading Hallucinated npx Commands

> Charlie Eriksen (investigador de seguridad, Aikido Security). Entrada de blog, 21 ene 2026. Leída el 2026-12-08 en https://www.aikido.dev/blog/agent-skills-spreading-hallucinated-npx-commands. Es una entrada de blog, no un artículo: por su tipo encajaría en `raw/articles/`; se archiva aquí porque el encargo lo pedía en `raw/papers/`.

## Qué se midió

- Rastreo de comandos `npx <paquete>` en `package.json`, READMEs de npm y, desde diciembre de 2025, en GitHub, buscando nombres que nunca se publicaron («npx confusion»). Un caso: `react-codeshift`.
- El autor registró el nombre el 14 de enero de 2026 con un paquete vacío y observó las descargas. Comprobado aquí en el registro de npm: `react-codeshift` creado el 2026-01-14T21:02:51Z, versión 1.0.0, descripción «Placeholder to prevent dependency confusion», mantenedor con correo de `ceriksen.com`; 360 descargas entre el 14 de enero y el 7 de diciembre de 2026 (API de descargas de npm).

## Resultados

- Origen: «I traced it back to a single commit: 65e5cb0 in the wshobson/agents repository, dated October 17th, 2025. That commit dumped 47 LLM-generated "Agent Skills" across 14 plugins. No apparent human review.» Al menos dos skills (`react-modernization`, `dependency-upgrade`) traían `npx react-codeshift --transform=react-codeshift/transforms/rename-unsafe-lifecycles.js ./src`.
- Parecía legítimo: «Looks legitimate. Sounds legitimate. The transform paths mirror the structure of real codemods. Except it didn't exist.» El nombre combina dos paquetes reales, `jscodeshift` y `react-codemod`.
- Propagación: «237 GitHub repositories were already referencing it, instructing AI agents to install it.» «All 237 repositories trace back to the same source»: unos 100 forks con la ruta original, un usuario que lo copió en más de 30 repositorios propios, reorganizaciones, una traducción al japonés y un repositorio que cambió `npx` por `bunx` («Same hallucinated package, different runner»). Resumen del autor: «Copy-pasted, forked, translated into Japanese, never once verified.»
- Alcance: «It's viral, but shallow. No major repositories. No high-star projects.»
- Ejecución: tras el registro, 1-4 descargas diarias persistentes, frente a las 60-100 del primer día y cero después de un paquete fantasma normal; el autor las atribuye a «AI agents following skill instructions and triggering npx downloads». No hubo ataque: el nombre quedó como marcador seguro.

## Qué dice sobre la thesis

- **Afirmación de fiabilidad: el único caso encontrado de lo alucinado conservado y extendido por quien mantiene, y es un caso, no una medición.** Un comportamiento sin intención (invocar una herramienta inexistente) con apariencia de deliberado (nombre y rutas verosímiles) se trata como deliberado: se copia, se adapta (`npx` → `bunx`), se traduce y se reparte en más de 30 repositorios propios sin comprobarlo. Es el segundo error simétrico de la afirmación, observado en la práctica. Lo que no muestra: que nadie lo leyera y lo diera por bueno de forma consciente; buena parte de la propagación son forks mecánicos.
- Relación con el plan revisado [interpretación]: las skills son texto que dirige a un agente, como un plan. El caso muestra que un texto generado y no revisado se vuelve fuente de autoridad para otros agentes. Es el argumento contrario a guardar un plan sin revisar: guardar solo vale si lo que se guarda pasó por una revisión.
- **Para el público (qwen3.8-27b):** sin datos del modelo que generó las skills. Lo relevante es el otro extremo: un agente local que carga una skill la ejecuta tal cual; el caso no distingue modelos.

## Límites

- De la fuente: análisis de una sola empresa de seguridad, con interés comercial en el tema; un solo nombre; las descargas posteriores se atribuyen a agentes por su patrón, sin identificarlos.
- Míos: que las 47 skills fueran generadas por LLM y no revisadas es inferencia del autor («No apparent human review»); no pude comprobar el commit `65e5cb0` ni el recuento de 237 repositorios desde esta sesión (GitHub no estaba habilitado). Sí se comprobó el registro del paquete en npm. Mide difusión por copia, no decisiones de mantenimiento sobre código.

## Credibilidad

- **Nivel:** media para el hecho (detalles verificables: commit, ruta del fichero, registro de npm comprobado); baja como evidencia general: es una anécdota bien documentada, sin muestra ni comparación.
