---
title: "18 Million Links in Commit Messages: Purpose, Evolution, and Decay (Xiao et al., 2023)"
source: "https://arxiv.org/pdf/2305.16591"
type: papers
ingested: 2026-12-08
tags: [link-decay, commit-messages, traceability, issue-trackers, knowledge-loss]
summary: "Analiza 18.201.165 enlaces en mensajes de commit de 23.110 repositorios de GitHub. El 70 % de los enlaces distintos ya no es accesible, sobre todo por servidores Subversion retirados tras migrar a Git; en una muestra codificada a mano, entre el 34 % y el 43 % apunta a algo que ya no existe, frente al 7 % de los enlaces de dominios frecuentes en comentarios de código. De los enlaces a incidencias, solo el 41 % sigue disponible en las tres capturas anuales, y de los enlaces a PR, el 25 %."
---

# 18 Million Links in Commit Messages: Purpose, Evolution, and Decay

> Tao Xiao, Sebastian Baltes, Hideaki Hata, Christoph Treude, Raula Gaikovina Kula, Takashi Ishio, Kenichi Matsumoto. Empirical Software Engineering, 2023 (Springer, doi 10.1007/s10664-023-10325-8), revisado por pares. Leído el 2026-12-08 en el preprint de autor https://arxiv.org/pdf/2305.16591 (v1, 26 de mayo de 2023).

## Qué se midió

- 18.201.165 enlaces (6.667.207 distintos) en mensajes de commit de 23.110 repositorios de GitHub en siete lenguajes; datos obtenidos en marzo de 2020.
- RQ2 y RQ3: a qué apuntan y para qué sirven, codificando a mano una muestra estratificada de 1.145 enlaces (dominios frecuentes, ocasionales y raros), comparada con el estudio anterior de 9,6 millones de enlaces en comentarios de código (Hata et al., 2019).
- RQ5: si el destino sigue disponible en las capturas de Wayback Machine más cercanas a marzo de 2020, 2021 y 2022.
- RQ6: acceso a los 6,7 millones de enlaces distintos y su código HTTP (solo 2xx cuenta como accesible).
- Commits de personas (2020 y antes); no hay código de agente.

## Resultados

- Decaimiento global (RQ6): «We observe that 70% of links are not available, considering all unique links» (resumen de RQ6, sección 5.6). Los dominios con más enlaces caídos son servidores Subversion (svn.apache.org: 96 % caídos); github.com, solo el 8 %.
- En la muestra codificada (tabla 5), el destino ya no existe en el 42 %, 34 % y 43 % de los enlaces según el estrato; en comentarios de código, el 7 % para los dominios frecuentes (32 % y 37 % en los otros estratos).
- Evolución (sección 5.5): los destinos «oficiales» o de documentación suelen seguir (85 % de los tutoriales, 88 % de la documentación de API); los artefactos del proceso no: «only 9% of patch links, 25% of pull request links, 38% of research paper links, 41% of bug report links, and 41% of forum thread links» siguen disponibles. El 14 % de los enlaces pasa de disponible a no disponible en esos dos años.
- Cita literal (sección 5.5): «These results indicate that links in commit messages are fragile, unstable, and easily inaccessible; these links could cause knowledge loss from this communication channel between commit authors and developers.»
- Migración de herramienta (sección 5.3 y 5.6): la mayoría de los enlaces caídos llevan `git-svn-id`, que aparece al migrar de Subversion a Git; los autores precisan que esos casos no implican que falte información importante, pero los enlaces `svnmerge` sí pueden dificultar entender una fusión. code.google.com es el tercer dominio más enlazado por repositorio (RQ1); que el servicio ya esté cerrado es dato mío, no del artículo.
- Recomendación (sección 6.2): «Pay special attention to maintaining commit related links. [...] these short-lived software artifacts can cause knowledge loss in the community.»

## Qué dice sobre la thesis

- **D1 (otro sitio conserva la intención igual de bien y ligada a la versión): no se cumple para incidencias y PR enlazados desde el commit.** El commit queda en el repositorio, pero lo que enlaza fuera (incidencias, PR, parches, foros) se pierde mucho más a menudo que lo enlazado desde el propio código. Es la parte de D que la ficha echaba en falta: pérdida de enlaces a incidencias y efecto de migrar de herramienta. Relevancia directa para D1, indirecta para agentes.
- **Matiz que limita el peso:** el 70 % global está inflado por espejos de Subversion cuya caída no pierde información. Lo que más decide es la tabla 5 y la sección 5.5 (enlaces a incidencias y PR), con muestras de cientos, no de millones.
- No mide si la intención guardada dentro del repositorio se conserva mejor en el mismo periodo: la comparación es con enlaces en comentarios de código, que también son texto dentro del repositorio pero apuntan a otro tipo de destino.

## Límites

- De los autores: un enlace inaccesible se codifica «unknown (404)» sin adivinar su destino; Wayback Machine no archiva todo de forma consistente; muestras estratificadas definidas a ojo.
- Míos: RQ5 confunde «no disponible» con «no archivado» en Wayback; datos de 2020 a 2022, previos a los agentes; GitHub Issues no se cuenta aparte de github.com. No mide incidencias que sigan existiendo pero hayan cambiado de contenido, salvo en el caso de Stack Overflow (más de la mitad de los hilos enlazados cambió después).

## Credibilidad

- **Nivel:** alta para el fenómeno, media para la cifra concreta que importa aquí.
- Revista revisada por pares (EMSE), autores con trayectoria en el tema (réplica de Hata et al., ICSE 2019), datos a gran escala. Las cifras sobre incidencias y PR salen de una muestra de 1.145 enlaces y de Wayback Machine.
