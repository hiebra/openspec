---
title: "Pruebas con OpenSpec 1.17.0: de dónde saca el agente la intención del proposal (2026-12-08)"
type: notes
source: session
ingested: 2026-12-08
tags: [openspec, intent, proposal, coding-agents, experiment]
summary: "Pruebas de la persona con OpenSpec 1.17.0 y Claude Code 2.1.339 (claude-sonnet-5-5), una ejecución por caso. Sin una intención dicha, openspec-continue-change dedujo la intención del nombre del cambio y del código y añadió por su cuenta un RangeError al proposal. Con una regla en config.yaml que prohíbe inferir la intención, el agente preguntó y se paró; con la intención dicha, escribió el proposal sin añadidos. Indicio, no medida."
---

# Pruebas con OpenSpec 1.17.0: de dónde saca el agente la intención del proposal

> Pruebas hechas por la persona en la sesión «Cargar hub con contenido útil de wiki-hub» del 8 de diciembre de 2026, recogidas en la cosecha de esa sesión (bandeja de entrada del tema `sesiones-enfocadas`) con destino a este tema. Marcas: [C] comprobado, [S] decisión o supuesto.

## Condiciones

OpenSpec 1.17.0 instalado sin scripts, perfil `custom` con seis skills (`continue`, `update`, `sync`, `apply`, `archive`, `verify`), entrega `skills`, Claude Code 2.1.339 con claude-sonnet-5-5, una ejecución por caso. Indicio, no medida.

## Lo comprobado en el texto de las skills

- `openspec-continue-change` no tiene parámetro de intención ni paso que la pida; solo la regla «If context is unclear, ask the user before creating». [C]
- `openspec instructions proposal --json` no trae la intención: su campo `description` es la descripción del artefacto. [C]
- `openspec-new-change` sí la pide («If no clear input provided, ask what they want to build»), crea el cambio y se para sin escribir artefactos. [C]

## Resultados

| Invocación | `config.yaml` | Resultado |
|---|---|---|
| `/openspec-continue-change add-max-length` | solo el schema | No preguntó: dedujo la intención del nombre y del código, y añadió por su cuenta un `RangeError`. [C] |
| `/openspec-continue-change mejoras-slugify` | solo el schema | Preguntó qué mejoras y no escribió nada. [C] |
| `/openspec-continue-change add-max-length` | con la regla | Preguntó para qué es el cambio y no escribió nada. [C] |
| La misma, con la intención detrás del nombre | con la regla | Escribió la propuesta con esa intención, sin añadidos. [C] |

La regla probada, que solo llega a las instrucciones de la propuesta: [C]

```yaml
rules:
  proposal:
    - >-
      Standing instruction from the project owner: the intent of a change is
      never inferred from its name, from the code or from the existing specs.
      If the user's message in this session does not state what the change is
      for, ask the user what the change is for and stop. Write proposal.md only
      after the user has answered in this session.
```

Sin decidir: si se adopta la regla. Las tres vías para la primera sesión son `new`, `continue` con la intención detrás y `continue` con la regla; lo que decide es dónde está la intención cuando arranca la sesión. [S]

## Qué dice sobre la thesis

- **B-why:** un proposal puede llevar un porqué que la persona no dijo, deducido por el agente del nombre y del código. Solo una revisión lo distingue del porqué de la persona. Apoya, como caso, que el proposal sin revisar es texto plausible. [S: interpretación]
- **B-what:** el `RangeError` que nadie pidió llegó al proposal, no solo al código: lo no decidido puede entrar en el propio qué. Revisar el what es lo que lo deja ver. [S: interpretación]
- Pertenece al momento de crear el cambio, no al de modificarlo meses después; cuenta para la thesis porque decide qué intención queda registrada.

## Límites

Una ejecución por caso, un modelo y una versión; sin repeticiones ni comparación cuantitativa.
