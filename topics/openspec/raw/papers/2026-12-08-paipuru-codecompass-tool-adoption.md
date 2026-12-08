---
title: "The Navigation Paradox in Large-Context Agentic Coding: Graph-Structured Dependency Navigation Outperforms Retrieval in Architecture-Heavy Tasks (Paipuru, 2026)"
source: "https://arxiv.org/pdf/2602.20048"
type: papers
ingested: 2026-12-08
tags: [mcp, tool-adoption, coding-agents, claude-code, context-retrieval]
summary: "Da a Claude Code (claude-sonnet-4-5) un servidor MCP con el grafo de dependencias de una aplicación y le ordena en el prompt consultarlo antes de editar. En 88 ejecuciones, el 58 % no lo llama ni una vez; cuando lo llama, cubre el 99,5 % de los ficheros necesarios, y cuando no, el 80,2 %, igual que sin la herramienta. En las tareas para las que se diseñó (dependencias estructurales) la adopción es 0 de 30."
---

# The Navigation Paradox in Large-Context Agentic Coding

> Tarakanath Paipuru, investigador independiente. arXiv 2602.20048 v1, 23 de febrero de 2026 (cs.AI). Preprint sin revisión por pares conocida. En el cuerpo se titula también «CodeCompass». Leído el 2026-12-08 en https://arxiv.org/pdf/2602.20048.

## Qué se midió

- 30 tareas sobre una sola aplicación (FastAPI RealWorld), en tres grupos según cómo se descubren los ficheros necesarios: G1 por palabras clave, G2 por cadenas de imports, G3 por dependencias que no aparecen en el texto.
- Tres condiciones con Claude Code y claude-sonnet-4-5: A sin ayuda; B con los 10 ficheros mejor puntuados por BM25 pegados en el prompt; C con un servidor MCP (CodeCompass) que devuelve los vecinos de un fichero en el grafo de dependencias, y la instrucción en el prompt de llamarlo sobre el fichero principal y leer todos los vecinos antes de editar.
- 258 ejecuciones completadas de 270 previstas. Métrica: ACS, proporción de los ficheros necesarios que el agente lee o edita, sacada de las transcripciones. No mide si el cambio es correcto.

## Resultados

- Adopción de la herramienta (sección 5.3): de 88 ejecuciones de la condición C, 51 (58,0 %) no la llaman ni una vez, con ACS media del 80,2 %; 37 (42,0 %) la llaman, con ACS del 99,5 %. Cita literal: «Despite an explicit system prompt instruction to call get_architectural_context before editing any file, 58.0% of Condition C trials made zero MCP calls.»
- Por grupo: G1 22,2 % (6/27), G2 0,0 % (0/30), G3 100 % (31/31) tras rehacer el prompt con una lista de comprobación al final; con el prompt inicial, G3 tenía un 85,7 % (30/35).
- Cita literal (resumen): «the bottleneck is not graph quality but agent tool-adoption behavior — models appear to invoke the tool only when “sensing” difficulty».
- Cita literal (sección 6.3): «even strongly-worded prompts are insufficient; structural workflow enforcement is required.» El autor propone forzar la primera llamada (`tool_choice`) o que un agente de planificación la haga siempre.
- En G2, la condición C rinde menos que las dos de referencia (76,4 % frente a 79,7 % y 85,1 %): paga el prompt más largo sin usar la herramienta.

## Qué dice sobre la thesis

- **D3 (un agente en sesión nueva usa igual de bien lo guardado fuera, por ejemplo a través de un conector): no se cumple en este caso, con evidencia débil y directa.** Lo que el agente tiene que pedir a una herramienta MCP no se consulta de forma fiable, ni con instrucción explícita: lo hace cuando «nota» dificultad, y cuando no lo hace, la información no cuenta. En la condición B, lo pegado en el prompt sí llega siempre.
- **Precisión importante:** lo que separa los resultados no es dentro o fuera del repositorio, sino si la información se entrega sola (prompt, fichero cargado por el arnés) o hay que pedirla. Un plan dentro del repositorio que el agente tiene que ir a buscar tiene, en principio, el mismo problema; uno fuera que se inyecta al empezar, no.
- No trata de intención: el grafo describe dependencias del código, se genera desde el propio repositorio y nunca se desliga de la versión.

## Límites

- Del autor: una sola base de código; ACS no es corrección; el resultado depende del prompt; un solo modelo.
- Míos: autor único sin afiliación; 88 ejecuciones en la condición clave; cifras inconsistentes en el texto (58 % de ejecuciones sin la herramienta en la sección 5.3, «61% tool-ignore rate» y «38% adoption rate» en la 6.3); el 42 % global mezcla el prompt inicial y el mejorado; 12 ejecuciones perdidas por falta de crédito de API.

## Credibilidad

- **Nivel:** baja.
- Preprint de un investigador independiente, una aplicación, un modelo, cifras que no cuadran entre secciones. Sirve como indicio del mecanismo (la herramienta opcional no se usa), no como medida. Código y datos publicados según el autor.
