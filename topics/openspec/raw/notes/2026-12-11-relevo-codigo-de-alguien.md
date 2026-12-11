---
title: "Relevo de sesión: diapositivas 6 a 9 corregidas por la thesis «código de alguien» (2026-12-11)"
type: notes
source: session
ingested: 2026-12-11
tags: [handoff, action-plan, thesis, intent, coding-agents, method]
summary: "Nota para retomar el trabajo en una sesión nueva; sustituye al relevo del 10 de diciembre. La thesis está en main del hub. Las diapositivas 6 a 9 de hiebra/viernes se corrigieron una a una con la persona y se fusionaron en main; el estado detallado está en el ESTADO.md de hiebra/viernes. Sigue la diapositiva 10 y después el apéndice. Recoge el plan de acción revisado, las ideas aplazadas, lo que la persona decidió sobre el argumento y lo que ha quedado anticuado del relevo anterior."
---

# Relevo de sesión: diapositivas 6 a 9 corregidas por la thesis «código de alguien»

> Escrita por el agente el 11 de diciembre de 2026, a petición de la persona, para seguir en una sesión nueva. Sustituye al [relevo del 10 de diciembre](2026-12-10-relevo-codigo-de-alguien.md), que se queda como estaba porque una fuente ingerida no se edita. No repite la [ficha de la thesis](../../wiki/theses/codigo-de-alguien.md). Marcas: [C] comprobado en la sesión, [S] decisión o supuesto.

## Para retomar

1. Leer esta nota y la sección «Corrección de las diapositivas por la thesis "código de alguien"» del `ESTADO.md` de `hiebra/viernes`, que tiene el detalle de cada diapositiva. [C]
2. Abrir `curso-openspec/presentacion.html` de `hiebra/viernes` en `main` y seguir por la diapositiva 10. [C]
3. Trabajar con la forma de abajo. [C]

## Forma de trabajar acordada

- **Diapositiva a diapositiva.** Se enseña la imagen de la diapositiva después de cada cambio; la persona corrige palabra a palabra y no se pasa a la siguiente sin cerrar la anterior. [C]
- **Proponer, no adelantarse.** Para un cambio de fondo, primero la propuesta (con una prueba en una copia aparte si ayuda a verla) y después aplicarlo. Los retoques que la persona dicta se aplican y se enseñan. [C]
- **Subir no es fusionar.** Se hace commit y push a la rama de la sesión sin pedir permiso; fusionar en `main` necesita el visto bueno de la persona. Está escrito en el `CLAUDE.md` de `hiebra/viernes`. [C]
- **Vocabulario llano** y una sola palabra para cada cosa (lista en el `ESTADO.md`). [C]
- Respuestas en castellano. [C]

## Plan de acción revisado

Estado a 11 de diciembre de 2026. El plan del relevo anterior iba por pasos (frases, matices, apéndice, subir); se cambió a ir diapositiva a diapositiva, porque cada cambio arrastraba a las diapositivas vecinas. [C]

1. **Hecho: diapositivas 6, 7, 8 y 9.** Reescritas con la persona, más allá de la redacción defendible de la ficha (títulos, tablas y destacados nuevos). Fusionadas en `main` de `hiebra/viernes` el 11 de diciembre. [C]
2. **Pendiente en la 9:** tres detalles preguntados y sin respuesta (están en el `ESTADO.md`). [C]
3. **Siguiente: la 10** («El peligro de la agéntica»). El aviso de las «otras 280» ya lleva la redacción de la ficha, sin revisar con la persona; el embudo debe decir en pantalla que los números son de ejemplo. [C]
4. **El apéndice** (`curso-openspec/apendice/apendice.html`): «casi nunca se puede saber, solo leyéndolo» y «lo que nadie dejó escrito no lo recupera ninguna herramienta». [S]
5. **Al final:** notas del orador de la 8 (la persona las deja para el final), regenerar PDF y PPTX y revisar las referencias por número de diapositiva. [C]
6. **Decidir si se avisa a quien vio la versión anterior.** [S]
7. **Ordenar el hub:** la redacción defendible de la ficha ha quedado por detrás de las diapositivas (la persona cambió el planteamiento de la 8 y la 9); decidir si la ficha recoge la versión final o enlaza a ella. Siguen sin corregir las dos imprecisiones de la ficha hermana y los apartados duplicados. [S]
8. **Estudio pequeño con compañeros**, con el diseño de la ficha. [S]

## Ideas aplazadas

- **Una diapositiva aparte con la sonda** «por qué está esta línea»: dos líneas del fichero de juguete, una que nadie decidió y otra decidida cuyo motivo no está en el código, con una respuesta real de qwen3.8-27b para cada una (están en los [datos en bruto](../data/2026-12-08-sonda-por-que-esta-esta-linea-datos.md)). Faltan unos tres minutos en el horario y renumerar. Cifra corregida en la sesión: para la línea decidida, qwen3.8-27b da un motivo en 30 de 30 respuestas y lo afirma sin aviso en 29. [C]
- **El peso del plan,** en la diapositiva de los requisitos del plan: frontera entre lo que pidió una persona y lo que la IA hizo por su cuenta (y el plan también lo puede rellenar la IA); referencia fija con la que comparar el código; fuente para la próxima IA ([pruebas](2026-12-08-pruebas-plan-como-referencia.md): con el camino al plan, los dos modelos respetan la decisión en 40 de 40). [S]

## Lo que decidió la persona sobre el argumento

- Lo que importa es **el porqué humano**, no quién escribe el código. El humano escribe por algo, aunque sea por un error de interpretación; la IA escribe una parte porque se lo pidieron y otra por rellenar huecos o por su cuenta, y solo el plan separa las dos. [C]
- Se descartó en pantalla que el código de la IA sea más difícil de mantener: no está medido, y Borg et al. no ve diferencia. Lo que se sostiene es que su porqué es igual de fácil de suponer e imposible de comprobar. [C]
- Se descartaron en pantalla el dato de Ko et al. (44 %) y las cifras de la sonda; las de las pruebas propias van en las notas del orador. [C]
- El objetivo del bloque es justificar que se trata de **trabajar con la IA sin perder el control que ya se tenía** sobre el código. [C]

## Lo que ha quedado anticuado del relevo anterior

- La thesis ya está en `main` del hub; el hub se actualiza con una rama y un pull request por sesión. [C]
- `hiebra/viernes` ya no es de solo lectura para este trabajo: la persona aprueba cada cambio en la conversación. [C]
- Las 240 respuestas de la sonda sí se guardaron (`raw/data/`). [C]
- El paso 1 del plan anterior está hecho, con otra redacción: la de las diapositivas 6 y 10. [C]
