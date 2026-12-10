---
title: "Relevo de sesión: thesis «código de alguien» investigada y plan de acción en curso (2026-12-10)"
type: notes
source: session
ingested: 2026-12-10
tags: [handoff, action-plan, thesis, intent, coding-agents, method]
summary: "Nota para retomar el trabajo en una sesión nueva. La thesis «código de alguien y código de "algo"» está investigada (parcialmente apoyada, confianza baja) en la rama thesis/codigo-de-alguien, sin integrar en main. Está en curso un plan de acción de siete pasos para corregir las diapositivas y ordenar el hub; la persona lo aprueba o rechaza paso a paso y solo quiere ver un paso cada vez. El paso 1 (cambiar las dos frases que se retiran) está propuesto y sin respuesta. Recoge además las restricciones vigentes, los pendientes menores y lo que se pierde con el contenedor."
---

# Relevo de sesión: thesis «código de alguien» investigada y plan de acción en curso

> Escrita por el agente el 10 de diciembre de 2026, a petición de la persona, para poder seguir en una sesión nueva. No sustituye a la [ficha de la thesis](../../wiki/theses/codigo-de-alguien.md): no repite veredictos ni evidencia. Marcas: [C] comprobado en la sesión, [S] decisión o supuesto.

## Para retomar

1. Esta nota y la ficha están en la rama `thesis/codigo-de-alguien` del hub, no en `main`. Una sesión nueva clona `main`: hay que traer la rama (`git fetch origin thesis/codigo-de-alguien`) y trabajar en ella. [C]
2. Leer, por este orden: esta nota, el veredicto de la [ficha](../../wiki/theses/codigo-de-alguien.md) (secciones «Por frase» y «Redacción defendible, diapositiva a diapositiva») y el [encargo original](2026-12-08-formulacion-codigo-de-alguien.md).
3. Seguir el plan de acción desde el paso que esté pendiente, con la forma de trabajar de abajo.

## Dónde está cada cosa

- **Ficha:** `wiki/theses/codigo-de-alguien.md`. Veredicto: parcialmente apoyada, confianza baja. F4 se mantiene con matiz; F1, F2, F3 y F5 se matizan; de F1 se retira «el código es la documentación, porque se puede saber por qué»; F6 se retira como está escrita. D1 y D3, parcialmente apoyadas; D2, no demostrada. [C]
- **Rama del hub:** `thesis/codigo-de-alguien`, creada desde `main` (`35b1ebc`). Primer commit: `81c52f9` (ficha, 19 fuentes, formulación, diapositivas, sonda, índices y registros). Esta nota va en un segundo commit. Sin pull request. [C]
- **Diapositivas:** repositorio público `hiebra/viernes`, rama `claude/loving-mendel-guzujc`, ficheros `curso-openspec/presentacion.html` y `curso-openspec/apendice/apendice.html`. Leídas en el commit `e073f46`. Los textos literales están en [la copia ingerida](../articles/2026-12-08-hiebra-curso-openspec-codigo-de-alguien.md). Si esa rama ha avanzado, hay que volver a leer las diapositivas antes de cambiar nada. [C]
- **Pruebas propias:** [sonda «por qué está esta línea»](2026-12-08-sonda-por-que-esta-esta-linea.md) y [pruebas del plan como referencia](2026-12-08-pruebas-plan-como-referencia.md). [C]

## Forma de trabajar acordada

- **Plan de acción paso a paso.** La persona aprueba o rechaza cada paso. Tras cada respuesta, el agente revisa el plan y pasa al siguiente paso, ya actualizado. [C]
- **Un solo paso a la vista.** En la conversación no se muestra más de un paso cada vez. Esta nota contiene el plan entero porque la sesión siguiente lo necesita; no es para enseñarlo de golpe. [C]
- **Tras una compactación,** no redactar de memoria ni desde el resumen: releer de disco y tener delante cada cita que decida un veredicto. Lo que no se localice se dice («no localizada tras compactar»), no se da por bueno. [C]
- **Sin pasarse comprobando.** Cuando la persona dice que lo ya localizado se da por bueno, se sigue adelante. [C]
- **Guardar sección a sección** en el fichero definitivo, para no depender del contexto. [C]
- Respuestas en castellano. [C]

## Plan de acción

Estado a 10 de diciembre de 2026: **paso 1 propuesto, sin respuesta.** Ningún paso aprobado ni rechazado todavía. [C]

1. **Corregir las dos frases que se retiran**, solo esas, en `curso-openspec/presentacion.html`:
   - «El código es la documentación, porque se puede saber por qué está así.» → «El código dice qué hace. El porqué se reconstruye: preguntando, con el historial y con oficio.»
   - «¿Y las otras 280? No hay una decisión detrás.» → «¿Y las otras 280? Nadie las decidió una a una. Unas hacen lo que pediste; otras deciden cosas que no pediste. Sin leerlas, no sabes cuáles.»
   - Propuesto así: cambio en la copia local, enseñar el diff, no subir nada.
2. **Aplicar los matices** de F1 (destacado y notas), F2, F3 (tabla y notas), F4 (notas) y F5, con la redacción de la ficha, y hacer visible en la diapositiva del embudo que los números son de ejemplo.
3. **Alinear el apéndice** (`apendice/apendice.html`): «casi nunca se puede saber, solo leyéndolo» y «lo que nadie dejó escrito no lo recupera ninguna herramienta».
4. **Subir los cambios de las diapositivas:** decidir en qué rama de `hiebra/viernes` y si con pull request. Necesita acceso de escritura a ese repositorio y el visto bueno expreso de la persona. Si el repositorio guarda PDF o PPTX generados, ver si hay que regenerarlos.
5. **Decidir si se avisa a quien vio la versión anterior** y, si se avisa, redactar una nota breve de qué cambia y por qué.
6. **Ordenar el hub:** integrar `thesis/codigo-de-alguien` en `main` cuando la persona dé la ficha por buena; corregir las dos imprecisiones de la ficha hermana; decidir qué se hace con los apartados duplicados (enlazar en lugar de repetir).
7. **Estudio pequeño con compañeros:** preparar el material del diseño de la ficha (dos módulos, líneas diana etiquetadas antes, hoja de respuestas, predicciones escritas antes).

El orden y el contenido de los pasos 2 a 7 son una propuesta del agente: se revisan tras cada respuesta de la persona. [S]

## Restricciones vigentes

- **`hiebra/viernes` es de solo lectura** por instrucción del encargo. No se modifica ni se sube nada sin que la persona lo apruebe de forma expresa. [C]
- **No escribir en `main` del hub** para esta thesis hasta que la persona decida integrarla. [C]
- **No modificar `wiki/theses/intencion-en-el-repositorio.md`** hasta que la persona lo pida. [C]
- **No usar como argumento** el coste de mantenimiento medido ni el olvido humano. [C]
- **La formulación de la thesis está acordada:** no se cambia ni se pide confirmarla. [C]

## Pendientes menores

- **Tres citas «no localizada tras compactar»,** listadas en la ficha. Ningún veredicto depende de ellas. Una mirada posterior encontró fragmentos partidos entre líneas; no se localizaron enteras. [C]
- **Dos imprecisiones en la ficha hermana,** sin tocar: la «causa más frecuente» de Wang, Pradel y Liu (es el 46,8 % de implementaciones divergentes, no el 27,3 %) y una cita de Patel, Hou et al. dada como literal que no lo es. [C]
- **Duplicados** entre las dos fichas: la tabla está al final de la ficha nueva. [C]

## Cómo repetir las pruebas con modelos

- `qwen3.8-27b`: API compatible con OpenAI de `dashscope-intl.aliyuncs.com`. `claude-sonnet-5-5`: `opencode.ai/zen`, que en la sesión del 8 de diciembre exigía la cabecera `User-Agent: curl/8.5.0`. En el entorno de la sesión, el proxy pone las credenciales: basta una clave de relleno. [C el 8 de diciembre; no vuelto a probar]
- El diseño completo de la sonda (fichero, variantes, preguntas, rúbrica) está en su nota y basta para repetirla. [C]

## Lo que no se guarda

Vive solo en el espacio temporal de la sesión y se pierde con el contenedor: [C]

- Los PDF y textos descargados de las fuentes. Se pueden volver a bajar: cada ficha de `raw/papers/` lleva su URL.
- Las 240 respuestas en bruto de la sonda, su clasificación y los guiones que las generaron. No se pueden recuperar; la nota de la sonda guarda el diseño, los recuentos y las citas usadas.
- El guion de búsqueda de citas y la lista de las 130 citas comprobadas.

En pruebas anteriores de este tema tampoco se guardaron los datos en bruto (`raw/data/` está vacío). [C]
