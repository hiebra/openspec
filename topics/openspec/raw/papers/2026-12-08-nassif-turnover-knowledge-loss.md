---
title: "Revisiting Turnover-Induced Knowledge Loss in Software Projects (Nassif y Robillard, 2017)"
source: "https://www.cs.mcgill.ca/~martin/papers/icsme2017.pdf"
type: papers
ingested: 2026-12-08
tags: [developer-turnover, knowledge-loss, abandoned-code, mining-software-repositories, replication]
summary: "Replicación del estudio de Rigby et al. (ICSE 2016) en ocho proyectos de código abierto grandes y medianos (Chromium, Linux, GIMP, Kodi y otros), con git blame: un fichero queda «abandonado» cuando el 90 % de sus líneas las tocó por última vez alguien que ya no hace commits. Todos los trimestres se abandonan ficheros (mediana en Chromium: 194 por trimestre) y en 7 de 8 proyectos al menos el 25 % de los ficheros abandonados sigue así dos años o más. Mide autoría con un proxy grueso (último que tocó la línea), no conocimiento ni si alguien recupera el porqué."
---

# Revisiting Turnover-Induced Knowledge Loss in Software Projects

> Mathieu Nassif y Martin P. Robillard. 2017. IEEE International Conference on Software Maintenance and Evolution (ICSME 2017), revisado por pares. Leído el 2026-12-08 en https://www.cs.mcgill.ca/~martin/papers/icsme2017.pdf (versión de autor, texto completo).

## Qué se midió

- Replicación independiente, reimplementada desde cero, del modelo de Rigby et al. (ICSE 2016) sobre Chromium y un proyecto de Avaya (sección I y III-A). No leí el artículo de Rigby et al.: sus cifras aquí son las que citan Nassif y Robillard.
- Ocho proyectos de **código abierto**, maduros (creados entre 1997 y 2011): GIMP, Assimp, TrinityCore, Gitlab CE, Linux (repositorio de Raspberry Pi), Chromium, Kodi y Apereo CAS (tabla I). Se excluyen los dos primeros años y el último año de historia de cada uno; datos de commits hasta un año antes del clonado (2017 o poco antes).
- Definiciones (sección II-A): un desarrollador es «leaver» desde su último commit; una línea está abandonada si `git blame` la atribuye a un leaver; un fichero está **abandonado** si el 90 % o más de sus líneas lo están. Un fichero abandonado puede recuperarse (alguien activo lo modifica), borrarse o seguir abandonado. «Knowledge loss» = número de ficheros abandonados en un periodo (trimestres y quincenas).
- Supuesto declarado: «we rely on the assumption that only the last developer who modified a line understands the line» (sección II).
- Mide: cuántos ficheros quedan sin autor activo por periodo, la forma de esa distribución, dónde están y cuánto tiempo siguen abandonados. **No mide**: proporción del código total abandonada, si quien hereda el fichero lo entiende, cuánto le cuesta, ni si recupera el porqué.

## Resultados

- Pérdida por trimestre, mediana y media de ficheros abandonados (tabla II): Chromium 194 y 268; Linux 233 y 297; Kodi 76 y 134; TrinityCore 23 y 66; GIMP 0 y 6; Apereo CAS 0 y 9. Rigby et al. habían medido en Chromium 132 y 194 (sección IV-A).
- Las pérdidas extremas: el percentil 95 («knowledge at risk») está entre 1,8 y 4,6 veces la media, y la media del 5 % peor («expected shortfall») entre 1,9 y 11,4 veces (sección IV-A). En quincenas, el percentil 95 llega a 15 veces la media (sección IV-C).
- Las simulaciones con salidas al azar sobrestiman la pérdida real, lo que sugiere que quienes más contribuyen se van menos (sección IV-B).
- Persistencia (sección IV-E, figura 7): «For all the other projects, at least 25% of the abandoned files persist for two years or more. For five of them, more than one half of the abandoned files persisted at least two years.» Solo Apereo CAS se deshace pronto de ellos.
- Conclusión (sección VII): «When the developer leaves the project, this knowledge is lost, as even proper documentation cannot fully capture the rationale of every single decision made by the developer.» Es una afirmación de los autores, no algo que midan.

## Qué dice sobre la thesis

- **F5 («el autor se iba de vez en cuando»):** matiza en contra, relevancia directa pero solo en proyectos grandes de código abierto. En Chromium, Linux o Kodi no es «de vez en cuando»: cada trimestre quedan sin autor activo decenas o cientos de ficheros, y en proyectos pequeños o tranquilos (GIMP, Apereo CAS) la mediana es 0. La frecuencia depende mucho del proyecto.
- **D1 («el humano, solo con el tiempo»):** apoya la parte temporal y matiza la de volumen. El abandono humano llega por goteo, con la salida de cada persona, no el mismo día en que se escribe el código; pero no es raro ni se corrige solo: en 7 de 8 proyectos al menos un cuarto de los ficheros abandonados sigue así dos años o más, y en 5 más de la mitad. El código humano huérfano es, por tanto, una situación corriente y duradera del mantenimiento, no una excepción.
- **F5 («con esfuerzo, se recuperaba el porqué»):** no lo mide. Que muchos ficheros sigan abandonados años sin que nadie los toque no dice si alguien sabría reconstruir su porqué; solo que nadie activo los ha reescrito.
- No dice nada sobre código de agente.

## Límites

- De los autores (sección V-A y V-B): el último que tocó una línea es una aproximación «rough» del conocimiento; ignora a revisores y documentadores; todas las líneas pesan igual; considerar «leaver» al que deja de hacer commits falla con quien cambia de rol o vuelve; pocos periodos por proyecto (menos de 30 trimestres salvo GIMP); solo proyectos de código abierto populares y maduros; no afirman que la muestra sea representativa.
- Míos: cuenta ficheros por periodo, no porcentaje del código; no hay cifra de qué fracción del sistema está huérfana en un momento dado, salvo los mapas de la figura 6, sin números. Datos de antes de 2017, sin IA. El umbral del 90 % hace que un fichero con un 10 % de líneas de alguien activo cuente como «no abandonado» aunque nadie conozca el resto.

## Credibilidad

- **Nivel:** media-alta. Revisado por pares, replicación independiente con datos publicados y resultados coherentes con el estudio original en ocho proyectos. La medida de «conocimiento» es un proxy grueso y la muestra es solo de código abierto.
