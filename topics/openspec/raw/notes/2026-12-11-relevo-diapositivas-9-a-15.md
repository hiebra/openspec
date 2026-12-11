---
title: "Relevo de sesión: diapositivas 9 a 15, apéndice y entregables del curso corregidos (2026-12-11)"
type: notes
source: session
ingested: 2026-12-11
tags: [handoff, action-plan, thesis, intent, coding-agents, method]
summary: "Nota para retomar el trabajo en una sesión nueva; sustituye al primer relevo del 11 de diciembre. En hiebra/viernes se cerraron con la persona las diapositivas 9 y 10, se reescribieron las notas de la 8, se corrigió el apéndice, se cambió el cuarto requisito del plan en las 13 a 15 («Dice qué se pidió y por qué») y se regeneraron los entregables; todo está en un pull request sin fusionar. Recoge lo que la persona decidió sobre el argumento, lo que queda por hacer, las ideas aplazadas y en qué ha quedado la ficha de la thesis por detrás de las diapositivas."
---

# Relevo de sesión: diapositivas 9 a 15, apéndice y entregables del curso corregidos

> Escrita por el agente el 11 de diciembre de 2026, a petición de la persona, para seguir en una sesión nueva. Sustituye al [primer relevo del 11 de diciembre](2026-12-11-relevo-codigo-de-alguien.md), que se queda como estaba porque una fuente ingerida no se edita. No repite la [ficha de la thesis](../../wiki/theses/codigo-de-alguien.md). Marcas: [C] comprobado en la sesión, [S] decisión o supuesto.

## Para retomar

1. Leer esta nota y la sección «Corrección de las diapositivas por la thesis "código de alguien"» del `ESTADO.md` de `hiebra/viernes`, que tiene el texto final de cada diapositiva. [C]
2. Comprobar si está fusionado el pull request 3 de `hiebra/viernes` (rama `claude/laughing-carson-6nl3nw` contra `main`). Si no lo está, el trabajo de esta sesión solo está en esa rama. Fusionar es decisión de la persona. [C]
3. Trabajar con la forma de abajo. [C]

## Forma de trabajar acordada

- **Diapositiva a diapositiva.** Se enseña la imagen después de cada cambio; la persona corrige palabra a palabra. [C]
- **Proponer, no adelantarse.** Un cambio de fondo se enseña antes en una copia aparte; los retoques que la persona dicta se aplican y se enseñan. [C]
- **La persona pide a menudo «valora la N».** Espera una valoración franca: lo que funciona, lo que se retocaría y lo que conviene saber, con una recomendación. [C]
- **Redacción propia.** Cuando da una idea y dice «con tus palabras», quiere la idea, no su frase literal. [C]
- **Subir no es fusionar.** Commit y push a la rama de la sesión sin pedir permiso; fusionar en `main` necesita su visto bueno. [C]
- **Después de cada cambio en `presentacion.html`** se ejecuta `curso-openspec/montar.js`, que regenera el PDF, el PPTX y `notas-orador.md`. Necesita pptxgenjs, que se instala en una carpeta temporal. [C]
- Vocabulario llano y respuestas en castellano. [C]

## Hecho en esta sesión

Todo en la rama `claude/laughing-carson-6nl3nw` de `hiebra/viernes`. [C]

1. **Diapositiva 9.** Cerrados los tres detalles pendientes de «Antes». Las dos columnas dicen ahora «la intención humana», no «el porqué». Destacado nuevo: trabajar con la IA tiene muchas ventajas, pero si no guardamos la intención humana podemos acabar con menos control sobre nuestro código del que teníamos antes de la IA. [C]
2. **Diapositiva 10.** Tarjetas «La IA de 2023» y «La nueva IA agéntica»; embudo de ejemplo con 300 líneas, «Lees 150» y «Entiendes 75», bajo el rótulo «Ejemplo de un escenario tentador para un cambio medianamente grande»; destacado «¿Y las otras 225? Unas hacen lo que pediste; otras las puso la IA por su cuenta. Solo se puede saber cuál es cuál si se guardó lo que pediste.» [C]
3. **Notas del orador de la 8.** Reescritas para la tabla actual, con las cifras de la sonda y de las pruebas comprobadas en la ficha. [C]
4. **Apéndice.** Las notas de su diapositiva 6 llevan la redacción de la ficha («Casi nunca se puede saber, solo leyéndolo…»; «Lo que nadie dejó escrito no lo recupera ninguna herramienta»). PDF y PPTX del apéndice regenerados. [C]
5. **Diapositivas 13, 14 y 15.** El cuarto requisito imprescindible del plan pasa de «Dice qué debe hacer el código» a «Dice qué se pidió y por qué». Los requisitos con escenarios pasan a la 15, entre lo que no es imprescindible. La 14 cierra con un destacado: OpenSpec cumple los cuatro; con OpenCode habría que completar cada plan y montar lo demás a mano. [C]
6. **Entregables.** `presentacion.pdf` y `presentacion.pptx` regenerados; nuevo `notas-orador.md`; nuevo `montar.js`, que sustituye en ese repositorio a las herramientas de `hiebra/jueves`. [C]

## Lo que decidió la persona sobre el argumento

- **Lo que hay que guardar es lo que se pidió y por qué.** Lo que el código hace se deriva del código; lo que se pidió, no. Por eso «dice qué debe hacer el código, con ejemplos comprobables» deja de ser un requisito imprescindible del plan y pasa a ser un añadido de OpenSpec. [C]
- **La realidad de su departamento:** antes de la IA no se documenta y el trabajo sigue saliendo. El «Antes» de la 9 describe eso y no se rebaja. El argumento no es «documentad lo que nunca documentasteis», sino que lo que permitía no documentar ya no está. [C]
- **«La intención humana»** es la expresión de la 9 en adelante; «el porqué» se queda en la 6 y la 7, y la 8 presenta las dos como lo mismo. [C]
- **El embudo de la 10 es un ejemplo de una tentación,** no una medida: 300 líneas es un cambio grande (LinearB, sin comprobar en la fuente) y 150 y 75 son inventados. [C]
- **No merece la pena completar los planes de OpenCode** y montar a mano lo que OpenSpec ya trae. [C]

## Lo que queda por hacer

1. **Preguntar por el destacado de la 14.** La persona dijo que no le gustaba «el destacado en negrita»; se cambió el de la 13, que iba entero en negrita. El de la 14 lleva en negrita solo «OpenSpec cumple los cuatro.» y no se confirmó si le vale. [S]
2. **Diapositivas 16 en adelante.** No se han repasado con el argumento nuevo. La 40, «Para llevarte», se leyó y sigue valiendo. [C]
3. **Decidir si se avisa a quien vio la versión presentada** (`e073f46` de `hiebra/viernes`). [S]
4. **Ordenar el hub.** Ver el apartado siguiente. [S]
5. **Estudio pequeño con compañeros,** con el diseño de la ficha. [S]

## En qué ha quedado la ficha por detrás de las diapositivas

La redacción defendible de la [ficha](../../wiki/theses/codigo-de-alguien.md) se escribió antes de estas sesiones. Falta decidir si la ficha recoge la versión final o enlaza al `ESTADO.md` de `hiebra/viernes`. [S]

- **F6.** La ficha propone «¿Y las otras 280? Nadie las decidió una a una. Unas hacen lo que pediste; otras deciden cosas que no pediste. Sin leerlas, no sabes cuáles.» La diapositiva dice otra cosa (punto 2 de «Hecho en esta sesión»). [C]
- **El embudo.** La ficha pedía decir en pantalla que los números son de ejemplo. Se resolvió con el rótulo «Ejemplo de un escenario tentador…», y los números cambiaron. [C]
- **Las diapositivas 13 a 15** no estaban entre las frases contrastadas; el cambio del cuarto requisito es una consecuencia del argumento que la ficha no recoge. [C]
- Siguen sin corregir las dos imprecisiones de la ficha hermana y los apartados duplicados que ya señalaba el relevo anterior. [S]

## Ideas aplazadas

- **Una diapositiva aparte con la sonda** «por qué está esta línea», con respuestas reales de qwen3.8-27b ([datos en bruto](../data/2026-12-08-sonda-por-que-esta-esta-linea-datos.md)). Faltan unos tres minutos en el horario y renumerar. [S]
- **El peso del plan:** referencia fija con la que comparar el código y fuente para la próxima IA ([pruebas](2026-12-08-pruebas-plan-como-referencia.md)). Parte ha entrado ya en las notas de la 8 y en el destacado de la 10. [S]
- **El plan también lo puede rellenar la IA.** En OpenSpec, «What Changes» lo redacta la IA y la persona lo aprueba: es lo pedido solo si se lee antes de aceptarlo. No está en pantalla. [S]

## Lo que ha quedado anticuado del relevo anterior

- Los tres detalles pendientes de la 9, la 10 y el apéndice están hechos. [C]
- Las notas del orador de la 8 ya no esperan al final. [C]
- Regenerar el PDF y el PPTX ya no depende de `hiebra/jueves`. [C]
