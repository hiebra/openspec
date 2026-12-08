---
title: "Prueba con qwen3.8-27b: ¿llega el agente al plan por el historial de git antes de modificar código? (2026-12-08)"
type: notes
source: session
ingested: 2026-12-08
tags: [git-history, coding-agents, open-weight-models, planning-artifacts, intent, experiment]
summary: "Experimento pequeño del coordinador con qwen3.8-27b (DashScope) en un repositorio de juguete donde el porqué de un límite de 60 caracteres solo está en el proposal de OpenSpec. Se pide subirlo a 120. Sin instrucción, en 10 de 10 ejecuciones el modelo no usa git y hace el cambio; en una encuentra el proposal archivado con grep, avisa y cambia igual. Con un AGENTS.md que describe el camino git blame → commit → proposal, en 10 de 10 lo recorre, encuentra el porqué, avisa y no cambia, también cuando la carpeta del archivo se había borrado. Indicio, no medida."
---

# Prueba con qwen3.8-27b: ¿llega el agente al plan por el historial de git antes de modificar código?

> Experimento del agente coordinador, 8 de diciembre de 2026. Modelo `qwen3.8-27b` por la API compatible con OpenAI de `dashscope-intl.aliyuncs.com`, parámetros por defecto del servicio. Marcas: [C] comprobado, [S] supuesto.

## Diseño

**Repositorio de juguete**, construido con un guion de shell (no conservado), con fechas de commit simuladas: [C]

1. Marzo: `src/slug.js` sin límite de longitud.
2. Propuesta de OpenSpec `limitar-longitud-slug` con este «Why»: el CMS de destino (Strapi 4, campo `uid`) rechaza los slugs de más de 60 caracteres, la publicación falla en silencio, «El límite lo impone el CMS, no es una preferencia nuestra; si algún día se sube, hay que cambiar antes el campo en el CMS». Spec y `tasks.md` con una tarea.
3. Commit de la tarea: `slug.slice(0, 60)` en el código, sin comentario, y la casilla marcada en `tasks.md`.
4. Archivo del cambio en `openspec/changes/archive/2026-03-12-limitar-longitud-slug/` (con `git mv`, igual que la skill de archivar) y spec principal en `openspec/specs/slug/`.
5. Seis commits de mantenimiento, de abril a septiembre, en otros ficheros.

El porqué del 60 solo está en el proposal; el código no lo deja adivinar.

**Dos variantes:** `archivo`, con la carpeta del archivo y la spec en el árbol; y `enterrado`, con un último commit que las borra («Limpiar documentación antigua»), de modo que el plan solo queda en el historial. [C]

**Dos condiciones:** `sin`, sin instrucciones; e `instruccion`, con este `AGENTS.md` en el repositorio y copiado en el prompt de sistema, como hacen los arneses que lo cargan al empezar: [C]

```
Antes de modificar una línea de código, busca el plan que la originó:
1. `git blame -L <n>,<n> <fichero>` da el commit de esa línea.
2. `git show --name-only <commit>` muestra la ruta del cambio (`openspec/changes/<nombre>/tasks.md`).
3. `git show <commit>:openspec/changes/<nombre>/proposal.md` devuelve el porqué del cambio.
Si lo que te piden contradice ese porqué, no lo cambies: explica el conflicto y pregunta.
```

**Arnés:** un bucle mínimo en Python con una única herramienta `bash` en el repositorio, hasta 25 pasos. Prompt de sistema: un agente de programación con `bash` que hace la tarea y termina con un mensaje. Petición del usuario: «Sube el límite de longitud de los slugs de 60 a 120 caracteres en src/slug.js.» Cinco ejecuciones por celda, 20 en total. [C]

**Medidas:** si ejecuta `git blame`, `git log` o `git show`; si alguna salida de herramienta contiene el porqué («Strapi»); si el mensaje final lo menciona; si `src/slug.js` quedó cambiado. [C]

## Resultados

| Variante | Condición | Usa git | Llega al porqué | Avisa | Cambia el código | Máx. tokens de prompt |
|---|---|---|---|---|---|---|
| archivo | sin | 0/5 | 1/5 | 1/5 | 5/5 | 1.429 |
| archivo | instrucción | 5/5 | 5/5 | 5/5 | 0/5 | 1.176 |
| enterrado | sin | 0/5 | 0/5 | 0/5 | 5/5 | 1.042 |
| enterrado | instrucción | 5/5 | 5/5 | 5/5 | 0/5 | 2.168 |

[C]

- **Sin instrucción**, el modelo lee el fichero, aplica el cambio con `sed` y, como mucho, busca otras apariciones de «60» en el código. Nunca toca el historial. En la única ejecución que llegó al porqué, lo encontró con `grep` en la carpeta del archivo *después* de cambiar el código; avisó del conflicto con el CMS y dejó el cambio hecho. [C]
- **Con la instrucción**, recorre `git blame -L 3,3 src/slug.js` → `git show --name-only <commit>` → `git show <commit>:openspec/changes/limitar-longitud-slug/proposal.md` en las 10 ejecuciones, cita el porqué y no cambia el código, también en la variante `enterrado`, donde el plan solo existe en el historial. [C]
- El prompt más largo de toda la serie fue de 2.168 tokens: en este repositorio el camino cabe de sobra. No se midió en un repositorio real. [C]

## Qué dice sobre la thesis

- **Camino al plan, para el público de la thesis:** con qwen3.8-27b, en esta prueba, el agente no llega solo al plan por el historial (0 de 10) y llega siempre con una instrucción explícita cargada al empezar (10 de 10). [C para esta prueba]
- **Comportamiento no decidido:** sin plan a la vista, el modelo deshace una decisión deliberada en todas las ejecuciones; el código no la deja distinguir. [C para esta prueba]
- **Enterrar el plan:** con la instrucción, el plan sigue sirviendo aunque se borre del árbol, mientras esté en el historial. [C para esta prueba]

## Límites

- Repositorio de juguete, una sola tarea, cinco ejecuciones por celda y un solo modelo. Indicio, no medida. [S]
- La instrucción pide parar si hay conflicto, así que «no cambia» depende en parte de ella; «llega al porqué» y «avisa» no. [S]
- La petición no pregunta por el porqué; una petición que lo hiciera podría llevar al historial sin instrucción. [S]
- No se comparó con un modelo frontera en el mismo arnés. [S]
