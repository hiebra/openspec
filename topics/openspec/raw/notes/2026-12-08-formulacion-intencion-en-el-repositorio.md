---
title: "La intención del código de agente y el repositorio: formulación acordada (2026-12-08)"
type: notes
source: session
ingested: 2026-12-08
tags: [intent, planning-artifacts, coding-agents, openspec, hypothesis, method]
summary: "Cómo se formuló el 8 de diciembre de 2026 la thesis sobre la intención del código generado por un agente: la tesis original de la persona, su descomposición en cuatro afirmaciones (A–D) acordadas una a una con sus criterios de refutación, las decisiones que cambiaron cada redacción y el diseño reducido de la investigación (tres preguntas, tres agentes). Sin evidencia recogida todavía."
---

# La intención del código de agente y el repositorio: formulación acordada

> Sesión del 8 de diciembre de 2026 con la persona. Se acordó la formulación antes de buscar nada; la investigación se lanza en otra sesión. Marcas: [C] comprobado, [S] supuesto o decisión pendiente de evidencia.

## La tesis, en palabras de la persona

> «Una de las funcionalidades de OpenSpec es mantener los artefactos de planitifación en el mismo repositorio que el código generado a partir de ellos. Mi tesis sostiene que es es necesario para no perder la intención que hay detrás del código generado por un agente y que preservar esa intención es esencial porque, a diferencia del código creado por un humano, la intención que hay detrás del código creado por una IA no es "adivinable" a partir del código porque no la tiene. La única intención está en la planificación acordada con el usuario y por ello es mucho mas importante registrarla para código generado por un agente que para código generado por un humano»

La persona la presentó como una tesis «que hay que corroborar o rebatir necesariamente». [S]

OpenSpec es la herramienta que se pone como ejemplo, no el objeto de la tesis. [S: decisión de la persona]

## Descomposición

La tesis encadena cuatro afirmaciones que pueden tener veredictos distintos. Se revisaron una a una.

En las cuatro la persona eligió la **lectura práctica** frente a la fuerte: no se afirma que un agente no tenga intenciones en ningún sentido, ni que fuera del plan o del repositorio no pueda haber nada, sino con qué se puede contar. [S: decisión de la persona]

### A. El código de agente no permite suponer un motivo

> Quien lee código escrito por una persona puede suponer dos cosas: que todo lo que hay en él está ahí porque su autor quiso ponerlo, y que lo puso por un motivo. La suposición normalmente acierta, porque en una persona escribir código porque sí es una negligencia, y por tanto la excepción. Por eso tanto lo que se quería como su porqué se pueden reconstruir en parte a partir del código.
>
> Con código generado por un agente ninguna de las dos suposiciones vale. El agente genera lo plausible, no lo que responde a un propósito. Producir código que nadie pidió o decisiones sin motivo no es en él un fallo excepcional, sino un resultado normal de cómo funciona, y nadie responde de ello. La alucinación es el caso más claro: si las pruebas no pasan por ella, se queda en el código con el mismo aspecto que una decisión deliberada. El código por sí solo no permite distinguir lo deliberado de lo accidental.

La refutarían:

- Que el código sin motivo sea igual de frecuente en proyectos humanos (copiado, por costumbre, restos que nadie quitó).
- Que los lectores reconstruyan lo que se quería y su porqué igual de bien en los dos casos.
- Que en el código de agente lo que no responde a nada sea raro en el código que llega a quedarse, después de compilar, probar y revisar.

Lo que cambió la redacción:

- La persona pone en duda también el qué, no solo el porqué: «Un humano no mete código porque sí. No alucina (aunque hay que matizar con un "normalmente")». Por eso A habla de dos suposiciones. [S]
- La diferencia la marcan la frecuencia y la responsabilidad: «las IA lo hacen por diseño. En el caso humano sería una negligencia. Supongo que la frecuencia y la "irresponsabilidad" es lo que marca la diferencia». [S]
- «Por diseño» se escribió como «resultado normal de cómo funciona»: nadie lo diseñó para eso. Si es inherente o un defecto que se reduce con cada generación de modelos queda por comprobar. [S]
- El agente propuso tratar la alucinación como caso extremo porque se descubre al ejecutar el código. La persona lo corrigió: «Un bug puede aparecer tarde y en el momento mas inoportuno». Ejecutar solo descubre lo que está en el camino que se ejecuta. La alucinación quedó como el caso más claro, sin ser el centro de A: su frecuencia es lo que más cambia con el modelo, el lenguaje y la cobertura de pruebas. [S]
- La frecuencia se puede medir. La responsabilidad («nadie responde de ello») solo se puede argumentar. [S]

### B. La intención es de la persona y está en el plan revisado

> La intención que hay detrás del código de un agente no es del agente: es de la persona que lo encargó. Solo se puede contar con la que quedó escrita en la planificación que ambos acordaron. Escribirla no basta: el plan lo redacta normalmente el agente, y solo es intención de la persona en la medida en que esta lo revisó de verdad antes de aceptarlo. Lo aceptado sin revisar es texto plausible, igual que el código. Esa planificación incluye el porqué del cambio, las correcciones que se dan durante la implementación, que se llevan de vuelta al plan, y las reglas permanentes del proyecto. Se asume un esfuerzo razonable por mantenerla al día, no que sea completa. Lo que aun así no recoge queda sin intención comprobable: puede responder a algo o no, y no hay forma de saberlo.

La refutarían:

- Que revisar no baste: que ni leyendo con atención se detecte lo que nadie decidió, porque un texto plausible se acepta sin más.
- Que el esfuerzo razonable no baste: que buena parte de lo que se quería no llegue al plan, o que el plan deje de reflejar lo acordado cuando la implementación cambia de rumbo.
- Que las explicaciones del agente sobre sus propias decisiones sean fiables: habría otra fuente de intención además del plan.

Salvedad, no refutación: que en la práctica los planes se acepten sin revisar. B dice justo que un plan sin revisar no cuenta; si la revisión real resulta rara o insostenible por volumen, es un dato sobre la práctica que el veredicto debe recoger.

Lo que cambió la redacción:

- Las correcciones que se dan durante la implementación forman parte de lo acordado: según la persona, pasan normalmente por la actualización del cambio («un update-change»), y las reglas permanentes están en el repositorio. Se asume un «best effort». [S: decisión de la persona; el mecanismo de OpenSpec está sin comprobar en esta sesión]
- Con OpenSpec, el porqué queda en el proposal. [S: afirmación de la persona, por comprobar en el texto del producto]
- La revisión pasó de supuesto a parte de la afirmación. El agente señaló que el proposal lo redacta el agente y que, según A, ese texto es plausible y no deliberado; lo único que lo convierte en intención de la persona es que lo revisó. La persona lo confirmó: «Esa es la idea. Dejar claro que es necesario guardarlo pero también revisarlo». [S]
- Enlaza con la responsabilidad de A: del código del agente nadie responde; al revisar y aceptar el plan pasa a haber una persona que responde de lo que dice. [S]
- Las explicaciones que da el agente en la sesión no se cuentan como intención: se generan igual que el código. [S]

Ejemplo usado en la sesión: el agente escribe en el proposal «caché de 5 minutos para reducir carga»; nadie pidió 5 minutos; la persona aprueba sin fijarse; meses después alguien lo lee en el plan como una decisión acordada. Un plan sin revisar convierte una decisión accidental en una que parece deliberada.

### C. Por eso importa mucho más que con código humano

> Quien revisa o cambia un código después, sea persona o agente, necesita saber qué es deliberado en él. Con código humano, si la intención no está registrada, quedan dos recursos: las suposiciones de A, que permiten reconstruirla en parte, y preguntar a quien lo escribió, que responde de ello. Con código de agente ninguno de los dos es fiable: las suposiciones no valen, la sesión que lo generó se desecha, y otro agente daría una reconstrucción plausible, no el motivo original. La única intención con la que se puede contar es la registrada y revisada (B). Por eso registrarla y revisarla es mucho más importante con código de agente: con código humano completa lo que se puede reconstruir; con código de agente es lo único con lo que se puede contar.

La refutarían:

- Que los proyectos humanos sin intención registrada sufran lo mismo: que suponer y preguntar fallen tan a menudo que el registro sea igual de necesario.
- Que con código de agente haya otro recurso que funcione, por ejemplo que un agente reconstruya la intención de forma fiable a partir del código y su historial.
- Que no saber qué es deliberado cueste poco en la práctica: que las pruebas y la revisión del código basten para cambiar código con seguridad.

Lo que se decidió:

- Para quién importa: para quien toca el código después, sea persona o agente. [S: aprobado por la persona]
- «Preguntar al autor» entra como segundo recurso del código humano. No estaba en la tesis original; lo propuso el agente y la persona lo aceptó. Abre un flanco: las personas se van y olvidan. [S]
- C es sobre todo una deducción de A y B. «Mucho más» es una diferencia de clase, argumentada; no se espera poder cuantificarla. [S]
- «Preservar la intención es esencial», de la tesis original, queda absorbido aquí.

Ejemplo usado en la sesión: una línea `timeout = 37`. Escrita por una persona, se supone que es por algo y se le puede preguntar. Escrita por un agente, puede ser por algo o un número cualquiera; solo queda que el plan diga por qué y que alguien lo revisara.

### D. El mismo repositorio es el único sitio con el que se puede contar

> La intención registrada y revisada solo sirve si quien toca el código después la encuentra, y si corresponde a la versión del código que tiene delante. Guardarla en el mismo repositorio es la única forma con la que se puede contar para eso: va adonde va el código, cada versión del código tiene al lado la del plan que le corresponde, y los cambios de ambos pasan por la misma revisión. Además, el repositorio es lo único que un agente tiene seguro al empezar una sesión nueva. Fuera de él la intención puede existir, pero nada garantiza que siga ligada al código ni que el siguiente agente la lea.

La refutarían:

- Que otro sitio la conserve igual de bien y ligada a la versión del código (incidencias, descripciones de PR, mensajes de commit, transcripciones de sesión).
- Que estar en el mismo repositorio no ayude a mantenerla al día ni a revisarla.
- Que un agente en una sesión nueva use igual de bien la intención guardada fuera, por ejemplo a través de un conector.

Salvedad, no refutación: que esté en el repositorio no sirve si nadie lo consulta. En OpenSpec los proposals se archivan al terminar el cambio; hay que comprobar si alguien, persona o agente, vuelve a leerlos.

Lo que se decidió:

- «Necesario», de la tesis original, se lee como «el único sitio con el que se puede contar», no como «el único sitio posible». [S: aprobado por la persona]
- Las razones: va con el código, misma versión, misma revisión, y el agente lo tiene seguro. [S: aprobadas por la persona]
- Un agente no ve solo el repositorio: puede tener conectores a otras herramientas. Por eso D dice que el repositorio es lo único que tiene seguro. [S]
- Que los artefactos se queden obsoletos es asunto de B. En D solo se compara guardar dentro con guardar fuera.

## Enunciado global

Redactado por el agente a partir de las cuatro letras; la persona no lo ha visto todavía. [S: pendiente de visto bueno]

> La intención que hay detrás del código generado por un agente no se puede reconstruir a partir del código. Solo se puede contar con la que quedó escrita en la planificación acordada con la persona, revisada por ella y guardada en el mismo repositorio que el código. Por eso registrarla, revisarla y guardarla ahí es mucho más importante con código de agente que con código humano.

## Premisa por comprobar

Qué guarda exactamente OpenSpec en el repositorio, en cuál de sus artefactos queda el porqué, cómo vuelven al plan las correcciones y qué pasa con los proposals al archivar. Se comprueba en el texto del propio producto, anotando la versión.

## Fuera de alcance

- Si OpenSpec es mejor que otras herramientas.
- Si planificar así mejora la calidad o la productividad.
- El coste.
- Si un agente tiene intenciones en sentido filosófico: se eligió la lectura práctica.

## Lo que el agente dijo de memoria

Dicho en la sesión sin verificar. Son pistas para la búsqueda, no evidencia. [S]

- Naur, «Programming as Theory Building» (1985), sostendría que la intención del código humano tampoco está en el código, sino en la cabeza de quien lo escribió. Afecta a la mitad humana de A y al segundo recurso de C.
- Estaría muy documentado que las personas revisan poco lo que produce un sistema automático en el que confían. Afecta a B.
- Habría críticas a las herramientas de desarrollo guiado por especificaciones que señalan el cansancio de revisar tanto texto. Afecta a B.
- La evidencia iría más bien en contra de que las explicaciones de un modelo sobre sus propias decisiones sean fiables. Afecta al tercer criterio de B.
- El flanco que el agente ve más débil en A es el humano: «negligencia, y por tanto la excepción» hay que contrastarlo con datos de código copiado o muerto en proyectos reales.

## Diseño de la investigación

La persona temió que la investigación fuera «demasiado gordo» y pidió «sacar factor común para obtener resultados mas útils y evitar un consumo excesivo». El agente propuso el diseño que sigue; la persona no lo objetó y pidió lanzarlo en otra sesión. [S]

Los doce criterios de refutación se reducen a tres preguntas. C no tiene pregunta propia.

| | Pregunta | Criterios que cubre |
|---|---|---|
| 1 | ¿Cuánto código que nadie decidió deja un agente, y cuánto una persona? | A: primero y tercero |
| 2 | ¿Se recupera la intención sin tenerla registrada, leyendo el código, preguntando al autor o pidiéndosela a un agente? | A: segundo. B: tercero. C: los tres |
| 3 | ¿Un plan revisado y guardado en el repositorio la conserva de verdad: la revisión funciona, se mantiene al día, se consulta, importa el sitio? | B: primero y segundo. D: los tres. Las dos salvedades y la premisa de OpenSpec |

Cómo se limita el consumo:

- Tres agentes, uno por pregunta. Cada uno busca a favor y en contra.
- Tres o cuatro fuentes primarias por pregunta. Una misma fuente suele servir para varios criterios.
- Una sola ronda. Después se cierran solo los huecos que cambien el veredicto.
- Compilación mínima: la ficha de la thesis, con la evidencia ordenada por criterio. Sin artículos aparte, salvo que una fuente lo merezca.
- No se busca lo que no se puede medir: la responsabilidad de A y el «mucho más» de C se argumentan en la ficha.

Lo que se pierde: cobertura. Algún criterio puede quedar con confianza baja o sin evidencia.

## Criterios de la investigación

Los mismos que la persona acordó para el método de sesiones enfocadas:

- Pregunta precisa y refutable, acordada antes de buscar.
- Fuentes primarias leídas; cada afirmación con su fuente.
- Evidencia en contra buscada a propósito.
- Lo comprobable se comprueba.
- Veredicto honesto: «no concluyente» es un resultado válido, y lo que no se sostiene no entra en la wiki.

Se dará un veredicto por afirmación y uno global.
