# Cosecha de la sesión del 8 de diciembre de 2026

> Lo decidido y lo comprobado en la sesión «Cargar hub con contenido útil de wiki-hub» que todavía no tiene sitio en el hub. Está en la bandeja de entrada para repartirlo a su tema cuando exista. Marcas: [C] comprobado, [S] decisión o supuesto.

## 1. Criterio para cargar este hub desde `hiebra/wiki-hub`

- El objetivo número uno es un hub limpio: lo que entre se puede editar, no se copia literal. [S]
- Una wiki limpia pide buenas investigaciones, no solo anotar qué está abierto. [S]
- No se ha cargado nada de `hiebra/wiki-hub` todavía. Sigue sin decidir qué pasa con ese hub.
- Los casos de uso de OpenSpec son independientes del bench: son la especificación del flujo. [S]
- Los casos y las theses del origen están escritos contra definiciones ya cambiadas (peticiones en lenguaje natural, «ahorrar contexto»): no conviene traerlos hasta que el flujo madure. [S]

## 2. Mapa de temas acordado

| Tema | Contenido |
|---|---|
| `sesiones-enfocadas` (existe) | El método, en general: una sesión, un objetivo, una cosecha. |
| `openspec` | Solo el producto: ciclo de vida, skills, versiones, lo comprobado de la CLI. |
| Integración wiki + OpenSpec | El flujo de la persona de punta a punta: incubadora, cambio, sesiones, cosecha. |
| `llm-wiki` | El plugin, con el comando `wiki:harvest`, que vive en una rama de `softalks/llm-wiki` sin PR. |

## 3. El flujo de la persona, tal como quedó

Destino: tema de integración.

- Pasos: nace el cambio (deseable: en la incubadora de la wiki, sin cerrar); crear el cambio y la propuesta; specs; design, si hace falta; tasks; apply, una sesión por tarea; update cuando haga falta; verify, sync y archive.
- Seis skills: `continue`, `update`, `sync`, `apply`, `archive`, `verify`. [S]
- Invocación directa de la skill, con `/` en Claude Code y `@` en OpenCode; sin lenguaje natural por ahora y sin `/opsx:*`. [S; lo del `@` en OpenCode está sin verificar]
- La 1.17 entra porque sigue en uso en un escenario. [S]
- Dos objetivos: enfocar el contexto (una sesión, un objetivo) y hacer posible la revisión gradual. [S]
- Regla: cada sesión empieza con el árbol de git limpio; su resultado se acepta con un commit o se descarta, fuera de la sesión. La revisión de ese cambio puede ser guiada por el modelo. [S]
- Enlace con `wiki:harvest`: el artefacto o el cambio en el repositorio es la cosecha de su sesión. Idea: añadir un `wiki:ll` en apply para no perder lo aprendido en el bucle; choca con la guía actual de apply («Add nothing on account of the session split»). [S]
- Abierto: si todo cambio nace en la incubadora, cómo llega la intención a la propuesta, quién hace la revisión guiada y el spec-driver, que sigue siendo una idea.

## 4. Pruebas con OpenSpec 1.17.0

Destino: tema `openspec`. Condiciones: OpenSpec 1.17.0 instalado sin scripts, perfil `custom` con las seis skills, entrega `skills`, Claude Code 2.1.339 con claude-sonnet-5-5, una ejecución por caso. Indicio, no medida.

- El texto de `openspec-continue-change` no tiene parámetro de intención ni paso que la pida; solo la regla «If context is unclear, ask the user before creating». [C]
- `openspec instructions proposal --json` no trae la intención: su campo `description` es la descripción del artefacto. [C]
- `openspec-new-change` sí la pide («If no clear input provided, ask what they want to build»), crea el cambio y se para sin escribir artefactos. [C]

| Invocación | `config.yaml` | Resultado |
|---|---|---|
| `/openspec-continue-change add-max-length` | solo el schema | No preguntó: dedujo la intención del nombre y del código, y añadió por su cuenta un `RangeError`. [C] |
| `/openspec-continue-change mejoras-slugify` | solo el schema | Preguntó qué mejoras y no escribió nada. [C] |
| `/openspec-continue-change add-max-length` | con la regla | Preguntó para qué es el cambio y no escribió nada. [C] |
| La misma, con la intención detrás del nombre | con la regla | Escribió la propuesta con esa intención, sin añadidos. [C] |

La regla probada, que solo llega a las instrucciones de la propuesta [C]:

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

Sin decidir: si se adopta la regla. Las tres vías para la primera sesión son `new`, `continue` con la intención detrás y `continue` con la regla; lo que decide es dónde está la intención cuando arranca la sesión.

## 5. Agenda de investigación del método

- Hecha: [un objetivo por sesión](../wiki/theses/un-objetivo-por-sesion.md), parcialmente apoyada. Falta compilar los artículos del tema a partir de las 53 fuentes.
- Pendiente: revisión gradual (tamaño del cambio y calidad de la revisión, coste de detectar tarde un error, revisión guiada por un modelo).
- Pendiente: cosecha y sesión desechable (qué se pierde al cerrar o compactar, qué conviene rescatar).
- Comprobación corta pendiente: cómo se invoca una skill en OpenCode.

## 6. Lección de coste de esta sesión

- La sesión acumuló varios objetivos y llegó a 655.000 tokens de contexto, que se releen en cada paso. Ese fue el gasto principal, por encima de los 28 agentes. [C]
- Los agentes de búsqueda y de ingesta corrieron con el mismo modelo y esfuerzo que la sesión; no lo necesitaban. [C]
- Para lo siguiente: una sesión nueva por objetivo, con un modelo y un esfuerzo ajustados a la tarea, y los agentes de búsqueda en un modelo más barato. [S]
