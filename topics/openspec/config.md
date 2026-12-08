---
title: "OpenSpec"
description: "OpenSpec como producto: el ciclo de vida de un cambio, sus skills, sus versiones y lo comprobado de su CLI, más las razones de su diseño formuladas como theses que se pueden corroborar o refutar."
created: 2026-12-08
freshness_threshold: 70
---

# Wiki Configuration

## Scope

El producto OpenSpec:

- **El producto.** Ciclo de vida de un cambio, skills, versiones y lo comprobado de la CLI.
- **Las razones de su diseño.** Afirmaciones sobre por qué OpenSpec hace lo que hace, formuladas como theses con criterios de refutación. La primera: guardar los artefactos de planificación en el mismo repositorio que el código es lo que conserva la intención del código generado por un agente. Esa thesis usa OpenSpec como ejemplo; lo que afirma vale para cualquier herramienta que guarde la planificación junto al código.

Fuera de alcance:

- El método de sesiones enfocadas, que tiene su tema: `sesiones-enfocadas`.
- El flujo concreto de la persona con la wiki y OpenSpec.
- El plugin llm-wiki y sus comandos.

## Conventions

- Fuentes primarias: el texto del propio producto, documentación oficial y artículos científicos. Las secundarias sirven para localizar las primarias, no para apoyar afirmaciones.
- Cada afirmación de un artículo lleva su fuente.
- Marcar lo comprobado ([C]) y lo supuesto ([S]).
- Anotar la versión de OpenSpec de cada comprobación, y la fecha, los modelos y las versiones de cada resultado: en este campo caducan pronto.
- Separar lo que el producto hace, comprobado en su texto o con pruebas, de las afirmaciones sobre por qué está diseñado así.
- La evidencia en contra se busca a propósito y se recoge igual que la favorable. «No concluyente» es un veredicto válido.
- Pruebas y decisiones propias en `raw/notes/` con `source: session`.
- Artículos en castellano; las citas literales, en su idioma.
