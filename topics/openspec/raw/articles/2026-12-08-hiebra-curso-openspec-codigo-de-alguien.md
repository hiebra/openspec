---
title: "Curso de OpenSpec, bloque «El problema»: las diapositivas del código de alguien y el código de «algo» (hiebra/viernes, 2026)"
source: "https://github.com/hiebra/viernes/blob/e073f46fd3222c21913739b216f892e32104763f/curso-openspec/presentacion.html"
type: articles
ingested: 2026-12-08
tags: [intent, coding-agents, orphaned-code, slides, claims-under-test, openspec]
summary: "Texto literal de las cinco diapositivas del curso de OpenSpec que sostienen que el código humano siempre tiene una intención que otro profesional adivina casi siempre y que el código de un agente puede no tenerla, con sus notas de orador, más la diapositiva del apéndice que dice lo contrario del código humano («No se puede saber por qué se hizo así»). Es el argumento presentado en público que la thesis codigo-de-alguien contrasta; no es evidencia de nada más."
---

# Curso de OpenSpec, bloque «El problema»: las diapositivas del código de alguien y el código de «algo»

> Repositorio público `hiebra/viernes`, rama `claude/loving-mendel-guzujc`, commit `e073f46fd3222c21913739b216f892e32104763f` (4 de diciembre de 2026). Ficheros `curso-openspec/presentacion.html` y `curso-openspec/apendice/apendice.html`, leídos enteros el 2026-12-08 en un clon de solo lectura. Aquí solo se copia el texto de las diapositivas contrastadas, con sus notas de orador. Es la afirmación que se pone a prueba, no una fuente que la apoye.

## Diapositiva «Para los que nunca han hecho planes»

- «Muchos equipos no documentan, **y funciona**.»
- «El código es la documentación, porque **se puede saber por qué** está así.»
- «Cuando el que lo hizo se va, otros terminan **haciéndose con** ese código.»
- Destacado: «El coste es alto, pero se puede: una persona no inventa. Siempre hay una intención detrás, y otro profesional bien preparado **la adivina casi siempre**.»
- Notas: «No es una crítica a nadie. Es como trabaja la mayoría, y le funciona.» «Lo importante es el último punto: cuando heredamos código de una persona, con tiempo y oficio somos capaces de reconstruir qué quería hacer.»

## Diapositiva «Con la IA, ya da menos miedo»

- «La IA te ayuda a **adivinar qué quería hacer** la persona que escribió un código.»
- «Hacerse con un código ajeno cuesta menos que antes.»
- «Parece que ya importa menos **de quién sea el código**.»
- Notas: «Y es verdad. Esto hay que concederlo: con código escrito por personas, la IA ayuda mucho a entenderlo.» «Dejad que la sala piense "entonces, ¿para qué documentar?". La siguiente diapositiva le da la vuelta.»

## Diapositiva «Código de alguien y código de «algo» (la IA)»

| Código de alguien | Código de «algo» |
|---|---|
| «Detrás siempre hay una intención.» | «Puede no haber ninguna: muchas líneas son solo **lo más probable**.» |
| «Otra persona, o una IA, puede adivinarla.» | «**No la adivina ni una persona ni una IA**, porque no la hay.» |

- Destacado: «Lo que importa no es de quién es el código, sino **si es de alguien**.»
- Notas: «Esta es la idea más importante de la mañana. Despacio.» «La IA no escribe pensando en vuestro negocio: pone lo que suele ponerse en miles de proyectos parecidos. Por eso hay líneas detrás de las que no hay ningún porqué.» «Y la trampa es que no se nota: esas líneas parecen tan pensadas como las demás. Si se le pregunta a la IA por qué están, dará un motivo convincente, aunque no lo haya.»

## Diapositiva «Lo que de verdad ha cambiado»

- Tarjeta «Antes»: «El autor se iba **de vez en cuando**. Con esfuerzo, se recuperaba el porqué.»
- Tarjeta «Ahora»: «El autor se va **en cada cambio, el mismo día**. Y después no hay forma de adivinar.»
- Aviso: «La intención que sí hubo, la tuya, se quedó en la conversación con la IA.»
- Notas: «Enlazad con la diapositiva del plan: lo poco que sí se decidió vive en una conversación, y las conversaciones se pierden.» «Frase para cerrar: no os pido que documentéis lo que nunca documentasteis; os digo que lo que os permitía no documentar ya no está.»

## Diapositiva «El peligro de la agéntica»

- Tarjeta «Antes: la IA te ayudaba a trozos»: «Completaba la línea que escribías, te daba un fragmento para pegar o cambiaba el trozo que señalabas. Lo veías al aceptarlo: **todo era más revisable.**»
- Tarjeta «Ahora: los agentes»: «La IA hace el cambio entero por ti: abre archivos, escribe en varios a la vez y prueba. **Te llega hecho**, y en más cantidad de la que da tiempo a leer.»
- Flujo: «**Pides algo** Le explicas a la IA lo que quieres.» → «**300 líneas** Las escribe la IA.» → «**Lees 100** Las que te parecen importantes.» → «**Validas 20** Las demás, las das por buenas porque funciona.»
- Aviso: «**¿Y las otras 280? No hay una decisión detrás.**»
- Notas: «Los números son de ejemplo, pero que cada uno piense en su último cambio hecho con la IA: ¿cuántas líneas leyó de verdad?» «No es pereza: si la IA escribe más deprisa de lo que leemos, es lo normal.» «Los números son de ejemplo. Las 300 líneas son realistas: según LinearB (2026, más de 8 millones de cambios), uno de cada cuatro cambios hechos por agentes pasa de 293 líneas. Nadie ha medido cuántas lee de verdad quien revisa; lo más parecido: en un estudio de 2026 sobre unos 33.600 cambios de agentes, el 61 % no tuvo ninguna revisión humana registrada.»

## Apéndice, diapositiva «Lo que sigue sin respuesta»

Sobre el código anterior a las specs, que es código humano:

- «El código dice **qué hace**. No dice **por qué**.»
- «Ese porqué está en la cabeza de las personas y en documentos sueltos.»
- «A partir de ahora queda escrito. Lo de antes hay que preguntarlo, y apuntarlo cuando se averigüe.»
- Notas: «Leyendo el código se puede saber qué hace. No se puede saber por qué se hizo así: qué norma lo pedía o qué problema se quiso evitar. Eso no lo recupera ninguna herramienta.»

## Lo que se observa al leerlas juntas

- La diapositiva «Para los que nunca han hecho planes» dice del código humano que «se puede saber por qué está así»; el apéndice dice del mismo código que «No se puede saber por qué se hizo así». Las dos frases están en el mismo curso.
- La diapositiva «Con la IA, ya da menos miedo» dice que la IA ayuda a adivinar la intención del código humano; el apéndice, que el porqué «no lo recupera ninguna herramienta».
- La frase «No hay una decisión detrás» se aplica a 280 líneas que, según el propio flujo, la persona no validó; las notas dicen dos veces que los números son de ejemplo y que nadie ha medido cuántas líneas lee quien revisa.

## Límites

- Es material de formación, sin fuentes para las frases contrastadas. Las únicas cifras con fuente de estas diapositivas (LinearB y el estudio de unos 33.600 cambios) están en las notas de la última y no se han comprobado aquí.
- La rama es de trabajo: el texto puede cambiar. Lo copiado corresponde al commit indicado.
