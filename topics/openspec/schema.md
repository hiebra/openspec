---
title: "OpenSpec Topic Guide"
schema_state: advisory
created: 2026-12-08
updated: 2026-12-08
summary: "Guía del tema, propiedad de la persona: vocabulario local, fronteras de las fuentes y reglas de compilación."
---

# OpenSpec Topic Guide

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

- Una fuente por documento primario. De una prueba se anota la versión de OpenSpec, el agente, el modelo y las condiciones.
- Una fuente secundaria solo entra si aporta algo propio; si solo resume, se cita la primaria.
- Una fuente ingerida no se edita.

## Compile Guidance

- Lo que el producto hace va aparte de las razones de su diseño: lo primero se comprueba en su texto o con pruebas; lo segundo se formula como thesis.
- Una thesis que use OpenSpec como ejemplo dice qué afirma en general y qué depende del producto.
- No se generaliza un resultado más allá de la versión, el agente y el modelo con que se comprobó.
- Lo que no se sostiene con fuentes no entra.
