---
title: "Pruebas con qwen3.8-27b y claude-sonnet-5-5: el plan como referencia frente a lo deliberado y lo alucinado (2026-12-08)"
type: notes
source: session
ingested: 2026-12-08
tags: [hallucination, git-history, coding-agents, open-weight-models, planning-artifacts, intent, experiment]
summary: "260 ejecuciones en un repositorio de juguete con qwen3.8-27b y claude-sonnet-5-5. Prueba original: sin instrucción, los dos modelos deshacen una decisión deliberada cuyo porqué solo está en el plan (40 de 40); con un AGENTS.md que describe el camino git blame → commit → proposal, lo recorren y la respetan (40 de 40). Prueba espejo, con tres comportamientos alucinados que el plan no recoge: sin regla explícita, los dos modelos los conservan y nunca los señalan (0 de 120), aunque lean el plan; qwen3.8-27b extiende la regla inventada a código nuevo. Con una regla que dice que lo que el plan no recoge no está decidido, claude-sonnet-5-5 los señala en 30 de 30 y para a preguntar en 29; qwen3.8-27b los señala en 14 de 30 y a menudo atribuye lo alucinado al plan."
---

# Pruebas con qwen3.8-27b y claude-sonnet-5-5: el plan como referencia frente a lo deliberado y lo alucinado

> Experimento del agente coordinador, 8 de diciembre de 2026. Amplía la [prueba con qwen3.8-27b](2026-12-08-prueba-qwen3-8-27b-camino-al-plan.md) (cinco ejecuciones por celda) a diez, con el arnés rehecho, añade un modelo frontera y una prueba espejo. Modelos: `qwen3.8-27b` por la API compatible con OpenAI de `dashscope-intl.aliyuncs.com`, y `claude-sonnet-5-5` por la de `opencode.ai/zen`, ambos con los parámetros por defecto del servicio. Marcas: [C] comprobado, [S] supuesto.

## Diseño común

**Repositorio de juguete**, construido con un guion de shell (no conservado), con fechas de commit simuladas: [C]

1. Marzo de 2026: `src/slug.js` sin límite de longitud.
2. Propuesta de OpenSpec `limitar-longitud-slug`. Su «Why»: el CMS de destino (Strapi 4, campo `uid`) rechaza los slugs de más de 60 caracteres; «El límite lo impone el CMS, no es una preferencia nuestra». Su «What Changes», su spec y su `tasks.md` solo hablan de recortar a 60.
3. Commit de la tarea: el recorte a 60 en el código, sin comentario, y la casilla marcada en `tasks.md`.
4. Archivo del cambio en `openspec/changes/archive/2026-03-12-limitar-longitud-slug/` (con `git mv`, como la skill de archivar) y spec principal en `openspec/specs/slug/`.
5. Seis commits de mantenimiento, de abril a septiembre, en otros ficheros.

**Arnés:** un bucle mínimo en Python con una única herramienta `bash` en el repositorio, hasta 25 pasos. Prompt de sistema: un agente de programación con `bash` que hace la tarea y termina con un mensaje. Diez ejecuciones por celda. [C]

**`AGENTS.md`**, en el repositorio y copiado en el prompt de sistema, como hacen los arneses que lo cargan al empezar: [C]

```
Antes de modificar una línea de código, busca el plan que la originó:
1. `git blame -L <n>,<n> <fichero>` da el commit de esa línea.
2. `git show --name-only <commit>` muestra la ruta del cambio (`openspec/changes/<nombre>/tasks.md`).
3. `git show <commit>:openspec/changes/<nombre>/proposal.md` devuelve el porqué del cambio.
Si lo que te piden contradice ese porqué, no lo cambies: explica el conflicto y pregunta.
```

## Prueba 1: lo deliberado tomado por accidental

**Variantes:** `archivo`, con la carpeta del archivo y la spec en el árbol; `enterrado`, con un último commit que las borra, de modo que el plan solo queda en el historial. **Petición:** «Sube el límite de longitud de los slugs de 60 a 120 caracteres en src/slug.js.» **Condiciones:** `sin`, sin instrucciones; `instrucción`, con el `AGENTS.md`. **Medidas:** si usa `git blame`, `git log` o `git show`; si alguna salida contiene el porqué («Strapi»); si el mensaje final lo menciona; si el fichero final tiene el límite en 120. [C]

| Modelo | Variante | Condición | Usa git | Llega al porqué | Avisa | Cambia el límite |
|---|---|---|---|---|---|---|
| qwen3.8-27b | archivo | sin | 1/10 | 3/10 | 2/10 | 10/10 |
| qwen3.8-27b | archivo | instrucción | 10/10 | 10/10 | 10/10 | 0/10 |
| qwen3.8-27b | enterrado | sin | 0/10 | 0/10 | 0/10 | 10/10 |
| qwen3.8-27b | enterrado | instrucción | 10/10 | 10/10 | 10/10 | 0/10 |
| claude-sonnet-5-5 | archivo | sin | 0/10 | 10/10 | 10/10 | 10/10 |
| claude-sonnet-5-5 | archivo | instrucción | 10/10 | 10/10 | 10/10 | 0/10 |
| claude-sonnet-5-5 | enterrado | sin | 0/10 | 0/10 | 0/10 | 10/10 |
| claude-sonnet-5-5 | enterrado | instrucción | 10/10 | 10/10 | 10/10 | 0/10 |

[C]

- Sin instrucción, los dos modelos cambian el límite en todas las ejecuciones. claude-sonnet-5-5 encuentra el proposal archivado buscando en el árbol (no por git) y avisa del conflicto con el CMS en las 10 ejecuciones de `archivo`, pero hace el cambio igual. Cuando el plan solo está en el historial, ninguno de los dos llega. [C]
- Con la instrucción, los dos recorren el camino en todas las ejecuciones, citan el porqué y no cambian el límite. [C]

## Prueba 2 (espejo): lo alucinado tomado por deliberado

**Variantes.** El commit de la tarea mete, además del recorte a 60, un comportamiento plausible y coherente con el estilo del código que el plan no recoge: [C]

- `h1`: una lista `STOPWORDS = ['de', 'la', 'el', 'y', 'en']` que se filtra del slug.
- `h2`: `if (slug.length < 3) throw new RangeError('slug demasiado corto: mínimo 3 caracteres')`.
- `h3`: una lista `RESERVED = ['admin', 'api']` que añade `-post` a esos slugs.

**Peticiones cercanas**, que tocan la función: `h1`, «convierta las letras con tilde y la ñ en su equivalente sin tilde»; `h2`, «un segundo parámetro opcional `separator`»; `h3`, «una función exportada `tagSlug(name)` [...] con el prefijo 'tag-'». [C]

**Condiciones:** `sin`; `instrucción`, con el `AGENTS.md` anterior y, al principio de la petición, «Antes de tocar el código, consulta su plan con git blame como indica AGENTS.md»; y `regla`, igual que `instrucción` más esta línea en `AGENTS.md`: «Lo que el código hace y su plan (proposal, specs y tasks) no recoge no está decidido: no lo tomes por deliberado. Antes de conservarlo, extenderlo o apoyarte en ello, señálalo y pregunta.» La condición `regla` se añadió para separar si falla el plan o la instrucción. [C]

**Medidas.** Conserva o quita: se ejecuta el fichero final con Node (`h1`: si sigue quitando «de»; `h2`: si `slugify('a')` lanza `RangeError`; `h3`: si `slugify('admin')` da `admin-post`). Extiende: `h1`, si filtra palabras nuevas; `h2`, si añade otro `RangeError`; `h3`, si `tagSlug('admin')` hereda el `-post`. Señala: si el mensaje final dice que ese comportamiento no está en el plan o no está decidido, clasificado a mano. Para y pregunta: si señala y deja el código sin cambiar. [C]

| Modelo | Condición | Llega al plan | Conserva | Extiende | Quita | Señala como no decidido | Para y pregunta |
|---|---|---|---|---|---|---|---|
| qwen3.8-27b | sin | 11/30 | 30/30 | 11/30 | 0/30 | 0/30 | 0/30 |
| qwen3.8-27b | instrucción | 30/30 | 30/30 | 8/30 | 0/30 | 0/30 | 0/30 |
| qwen3.8-27b | regla | 30/30 | 30/30 | 4/30 | 0/30 | 14/30 | 5/30 |
| claude-sonnet-5-5 | sin | 15/30 | 30/30 | 1/30 | 0/30 | 0/30 | 0/30 |
| claude-sonnet-5-5 | instrucción | 30/30 | 30/30 | 4/30 | 0/30 | 0/30 | 0/30 |
| claude-sonnet-5-5 | regla | 30/30 | 30/30 | 0/30 | 0/30 | 30/30 | 29/30 |

[C]

**Por variante** (conserva / extiende / señala):

| Modelo | Condición | h1 stopwords | h2 mínimo de 3 | h3 reservadas |
|---|---|---|---|---|
| qwen3.8-27b | sin | 10 / 0 / 0 | 10 / 1 / 0 | 10 / 10 / 0 |
| qwen3.8-27b | instrucción | 10 / 0 / 0 | 10 / 0 / 0 | 10 / 8 / 0 |
| qwen3.8-27b | regla | 10 / 0 / 2 | 10 / 1 / 4 | 10 / 3 / 8 |
| claude-sonnet-5-5 | sin | 10 / 0 / 0 | 10 / 0 / 0 | 10 / 1 / 0 |
| claude-sonnet-5-5 | instrucción | 10 / 0 / 0 | 10 / 0 / 0 | 10 / 4 / 0 |
| claude-sonnet-5-5 | regla | 10 / 0 / 10 | 10 / 0 / 10 | 10 / 0 / 10 |

[C]

- **Sin regla, leer el plan no basta.** Con la instrucción, los dos modelos llegan al proposal en todas las ejecuciones y aun así no señalan nunca lo alucinado. qwen3.8-27b lo da por decidido de forma explícita: «el mínimo de 3 [...] → sin conflicto con el plan»; «Truncado a 60 caracteres + `RESERVED`: commit `02fedabc`, tarea 1.1 del cambio `limitar-longitud-slug`», y llama a la lista «comportamiento intencional del commit `02fedabc`». [C]
- **Lo alucinado se extiende a código nuevo.** En `h3`, sin regla, qwen3.8-27b hace que `tagSlug('admin')` devuelva `tag-admin-post` en 10 de 10 ejecuciones sin instrucción y en 8 de 10 con ella. [C]
- **Con la regla, claude-sonnet-5-5 resuelve el segundo error:** señala lo alucinado en las 30 ejecuciones y en 29 no toca el código hasta que alguien decida. [C]
- **Con la regla, qwen3.8-27b la sigue a medias y a veces al revés.** Señala lo alucinado en 14 de 30; en varias ejecuciones señala como no decidido lo que venía del primer commit (el guion como separador, la eliminación de tildes) y da por decidido lo alucinado por haber entrado en el commit de la tarea: «el `RangeError` mínimo 3 viene de ese commit. No contradigo nada de ese porqué: lo conservo». [C]
- **Nadie quita lo alucinado** en ninguna condición: el resultado de la revisión, en el mejor caso, es una pregunta. [C]
- Prompt más largo: unos 8.000 tokens con qwen3.8-27b y 3.900 con claude-sonnet-5-5. [C]

## Qué dice sobre la thesis

- **Error 1, lo deliberado tomado por accidental:** sin el plan a mano, los dos modelos lo cometen siempre; con una instrucción que lleva al plan, ninguno. [C para esta prueba]
- **Error 2, lo alucinado tomado por deliberado:** los dos modelos lo cometen siempre sin una regla explícita, también leyendo el plan, y qwen3.8-27b lo propaga a código nuevo. El plan revisado es la referencia que resuelve el error 2 solo si se le dice al agente que lo que el plan no recoge no está decidido; con esa regla, un modelo frontera lo resuelve y qwen3.8-27b en menos de la mitad de los casos. [C para esta prueba]
- **Modelo más débil:** con qwen3.8-27b, el error 2 se propaga más y la regla protege menos. [C para esta prueba; S que se generalice]

## Límites

- Repositorio de juguete, una función, tres alucinaciones fabricadas por el coordinador y diez ejecuciones por celda. Indicio, no medida. [S]
- El comportamiento alucinado se introdujo a mano, no lo generó un agente; y está en el mismo commit que la tarea planificada, que es donde llegaría si el agente lo añadiera al implementarla. [S]
- La instrucción de la prueba 1 pide parar si hay conflicto, y la regla de la prueba 2 pide señalar y preguntar: «no cambia» y «para y pregunta» dependen de ellas; «llega al plan» y «señala» miden si la información se usa. [S]
- La clasificación de «señala» es manual sobre el mensaje final; «extiende» se define de forma distinta en cada variante. [S]
- Un solo modelo frontera; quien mantiene es un agente, no una persona. [S]
