---
title: "Sesiones enfocadas Topic Guide"
schema_state: advisory
created: 2026-12-08
updated: 2026-12-08
summary: "Guía del tema, propiedad de la persona: vocabulario local, fronteras de las fuentes y reglas de compilación."
---

# Sesiones enfocadas Topic Guide

> This is not a database schema and it does not make existing wiki content invalid.
> Es una guía de la persona para el vocabulario local, las fronteras de las fuentes y las convenciones.
> Los agentes no reescriben este fichero sin aprobación explícita.

## State

- `schema_state`: `advisory`

## Entity Types

| Type | Meaning |
|------|---------|
| `concept` | Mecanismo o idea acotada, en `wiki/concepts/`. |
| `topic` | Visión de conjunto, en `wiki/topics/`. |
| `reference` | Procedimiento, lista o tabla de consulta, en `wiki/references/`. |
| `thesis` | Afirmación con criterios de refutación y veredicto, en `wiki/theses/`. |
| `source` | Evidencia en bruto en `raw/`; las afirmaciones se apoyan aquí. |

## Relationship Verbs

- `cites`
- `supports`
- `contradicts`
- `supersedes`
- `depends-on`
- `relates-to`

## Source Conventions

- Una fuente por documento primario. Se anota qué se midió, con qué modelos, en qué tarea y con qué tamaños de contexto.
- Una fuente secundaria solo entra si aporta algo propio; si solo resume, se cita la primaria.
- Una fuente ingerida no se edita.

## Compile Guidance

- Las tres patas del método (contexto enfocado, revisión gradual, cosecha) no se mezclan: cada una tiene su thesis y sus conceptos.
- Un artículo por mecanismo. La degradación por longitud del contexto y la interferencia entre objetivos son mecanismos distintos y van separados.
- En cada artículo, lo que la evidencia muestra en general va aparte de lo que se sabe del flujo de la persona.
- No se generaliza un resultado más allá de la tarea, los modelos y los tamaños en que se midió.
- Lo que no se sostiene con fuentes no entra.
