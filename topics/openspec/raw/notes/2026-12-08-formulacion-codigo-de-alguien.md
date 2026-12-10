---
title: "Código de alguien y código de «algo»: encargo y formulación acordada (2026-12-08)"
type: notes
source: session
ingested: 2026-12-08
tags: [intent, coding-agents, orphaned-code, hypothesis, method, claims-under-test]
summary: "Encargo de la persona del 8 de diciembre de 2026: contrastar un argumento que ya presentó en público, para saber si se sostiene, hay que matizarlo o hay que rectificarlo. Seis frases literales de las diapositivas (F1–F6), la contradicción con el apéndice, la pregunta de fondo (en qué se diferencia, para quien lo mantiene, el código de agente del código humano huérfano) y tres diferencias que hay que intentar tumbar (D1–D3). Fija la evidencia en contra que hay que afrontar, los dos argumentos que no se usan, el método y la entrega."
---

# Código de alguien y código de «algo»: encargo y formulación acordada

> Sesión del 8 de diciembre de 2026. La formulación la trae la persona ya acordada: no se cambia ni se pide confirmarla. Marcas: [C] comprobado, [S] decisión o supuesto.

## Objetivo

La persona presentó en público un argumento y necesita saber si se sostiene, hay que matizarlo o tiene que rectificarlo. No es un alegato: la investigación tiene que poder salir en contra. [S: decisión de la persona]

El argumento está en el repositorio público `hiebra/viernes`, rama `claude/loving-mendel-guzujc`, fichero `curso-openspec/presentacion.html`, en las diapositivas «Para los que nunca han hecho planes», «Con la IA, ya da menos miedo», «Código de alguien y código de «algo»», «Lo que de verdad ha cambiado» y «El peligro de la agéntica», con sus notas. Texto literal en [la ficha de las diapositivas](../articles/2026-12-08-hiebra-curso-openspec-codigo-de-alguien.md). [C]

## Frases a contrastar, literales

- **F1.** «una persona no inventa. Siempre hay una intención detrás, y otro profesional bien preparado la adivina casi siempre» y «el código es la documentación, porque se puede saber por qué está así».
- **F2.** «La IA te ayuda a adivinar qué quería hacer la persona que escribió un código».
- **F3.** Código de «algo»: «Puede no haber ninguna [intención]: muchas líneas son solo lo más probable» y «No la adivina ni una persona ni una IA, porque no la hay».
- **F4.** Notas: «esas líneas parecen tan pensadas como las demás. Si se le pregunta a la IA por qué están, dará un motivo convincente, aunque no lo haya».
- **F5.** «Antes: el autor se iba de vez en cuando. Con esfuerzo, se recuperaba el porqué. Ahora: el autor se va en cada cambio, el mismo día. Y después no hay forma de adivinar».
- **F6.** «¿Y las otras 280? No hay una decisión detrás».

Se revisa también la contradicción con el apéndice (`curso-openspec/apendice/apendice.html`): «Leyendo el código se puede saber qué hace. No se puede saber por qué se hizo así». [S]

## La pregunta de fondo

Para quien lo mantiene (una persona, sobre todo ante un bug crítico), ¿en qué se diferencia el código de agente del código humano huérfano, cuyo autor ya no está? [S]

Hipótesis de tres diferencias, que hay que intentar tumbar: [S]

- **D1.** El código de agente es huérfano desde el primer día y en todo su volumen; el humano, solo con el tiempo.
- **D2.** Suponer que «está ahí por algo» acierta menos, porque parte no lo decidió nadie, aunque el código humano también tiene restos accidentales.
- **D3.** Las señales de cuidado (pulido, comentarios, mensajes de commit, explicaciones) no distinguen acierto de invento.

## Evidencia en contra que hay que afrontar, no apartar

- Borg et al.: personas que mantienen código hecho con IA, sin diferencia. Hay que delimitar su alcance.
- La literatura que dice que el porqué es lo más difícil de recuperar también en código humano (LaToza y Myers 2010, Ko et al. 2007, Al Safwan et al.), que choca con «la adivina casi siempre».

## Lo que no se usa como argumento

- El coste de mantenimiento medido, que es mixto.
- El olvido humano: Krüger et al. mide memoria, no intención; que un autor olvide no implica que no hubiera intención.

## Método

- Antes de buscar, escribir en la ficha qué evidencia refutaría cada frase y cada diferencia.
- Leer primero la ficha `intencion-en-el-repositorio` y sus notas, incluida la de las pruebas del plan como referencia con qwen3.8-27b, y reutilizar las fuentes del tema sin volver a ingerirlas.
- Buscar solo lo nuevo, a favor y en contra: código huérfano y rotación; recuperación del razonamiento de diseño por mantenedores; comportamiento no decidido en código de agente frente a restos accidentales en código humano; si las personas juzgan el código por su apariencia; fidelidad de las explicaciones que da la IA sobre código.
- Agentes de búsqueda con Opus y esfuerzo alto; dos o tres fuentes primarias por línea de búsqueda.
- El coordinador comprueba contra el texto las citas que decidan cada veredicto.
- El público trabaja con qwen3.8-27b y mantiene el código a mano: decir qué se extrapola de modelos frontera.

## Entrega

- Una tabla con veredicto por frase F1–F6 (se mantiene, se matiza o se retira), con la evidencia, su alcance, la confianza y, si se matiza, la redacción exacta que se puede defender en la diapositiva.
- Veredicto por diferencia D1–D3 y global.
- Lo que no está medido, dicho explícitamente.
- Si falta evidencia con personas, el diseño de un estudio pequeño que la persona pueda hacer con compañeros.
- Dos listas finales: argumentos que se sostienen y argumentos que no deben usarse.
- Qué partes de `intencion-en-el-repositorio` quedarían duplicadas, sin tocarlas.

## Condiciones

- Rama `thesis/codigo-de-alguien`, creada desde `main`. No se escribe en `main` ni se modifica la ficha `intencion-en-el-repositorio`.
- Wiki limpia: sin ficheros de trabajo, índices y registros coherentes, sin commits intermedios mientras haya agentes escribiendo, un único commit final en la rama, sin integrarla en `main`.
- El repositorio `hiebra/viernes` se clona en solo lectura y no se modifica.
