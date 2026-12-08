---
title: "Sesiones enfocadas"
description: "El método de trabajar con agentes por sesiones: cada sesión con un único objetivo y solo el contexto que ese objetivo necesita, revisión gradual de lo que deja cada una y cosecha de su conocimiento para poder desecharla."
created: 2026-12-08
freshness_threshold: 70
---

# Wiki Configuration

## Scope

El método, en general, sin atarlo a una herramienta. Tres afirmaciones y la evidencia de cada una:

- **Contexto enfocado.** Una sesión, un objetivo. Si un agente rinde mejor así que con una sesión larga que acumula varios objetivos, y por qué: degradación por longitud del contexto (context rot, context cliff) e interferencia entre objetivos.
- **Revisión gradual.** Cada sesión empieza con el árbol de git limpio y deja un único cambio que revisar. Efecto del tamaño del cambio en la calidad de la revisión, coste de detectar tarde un error y revisión guiada por un modelo.
- **Cosecha y sesión desechable.** Qué se pierde al cerrar o compactar una sesión y qué conviene rescatar antes de desecharla.

Fuera de alcance:

- OpenSpec como producto.
- El flujo concreto de la persona con la wiki y OpenSpec, que es este método aplicado a su caso.
- El plugin llm-wiki y sus comandos.

Cada uno tendrá su propio tema en este hub.

## Conventions

- Fuentes primarias: artículos científicos, documentación oficial y el texto del propio producto. Las secundarias sirven para localizar las primarias, no para apoyar afirmaciones.
- Cada afirmación de un artículo lleva su fuente.
- Marcar lo comprobado ([C]) y lo supuesto ([S]).
- Separar lo que la evidencia dice en general de lo que está medido en el flujo de la persona.
- Anotar la fecha, los modelos y las versiones de cada resultado: en este campo caducan pronto.
- La evidencia en contra se busca a propósito y se recoge igual que la favorable. «No concluyente» es un veredicto válido.
- Pruebas y decisiones propias en `raw/notes/` con `source: session`.
- Artículos en castellano; las citas literales, en su idioma.
