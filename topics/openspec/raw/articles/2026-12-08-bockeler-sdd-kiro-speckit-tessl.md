---
title: "Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl (Böckeler, 2025)"
source: "https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html"
type: articles
ingested: 2026-12-08
tags: [spec-driven-development, review-burden, spec-drift, coding-agents, kiro, spec-kit]
summary: "Experiencia directa de una ingeniera de Thoughtworks probando tres herramientas de desarrollo guiado por especificaciones. Sin datos cuantitativos: encuentra los ficheros markdown generados verbosos, repetitivos y tediosos de revisar, al agente incumpliendo instrucciones aun con la especificación, y estrategia de mantenimiento de la especificación vaga o ligada solo a un cambio."
---

# Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl

> Birgitta Böckeler (Thoughtworks). 15 de octubre de 2025, martinfowler.com (artículo de autora, sin revisión por pares). Leído el 2026-12-08 en https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html (HTML descargado y extraído; las citas se comprobaron contra ese texto).

## Qué se midió

Nada de forma sistemática. La autora probó Kiro, spec-kit y Tessl Framework (beta privada) en tareas pequeñas (p. ej. un arreglo de fallo en Kiro) y describe lo que vio. Versiones y modelos no se indican en el texto. Ella misma señala que evaluar bien estas herramientas exige probar varios tamaños y proyectos nuevos y existentes, y revisar los artefactos «with more than just a cursory glance».

## Resultados

- Carga de revisión. Cita literal (sección sobre «Verbose»/«Shouldn't we just review code?»): «spec-kit created a LOT of markdown files for me to review. They were repetitive, both with each other, and with the code that already existed. [...] Overall they were just very verbose and tedious to review.» Y: «To be honest, I'd rather review code than all these markdown files. An effective SDD tool would have to provide a very good spec review experience.»
- Cumplimiento. Cita literal (sección «False sense of control?»): «Even with all of these files and templates and prompts and workflows and checklists, I frequently saw the agent ultimately not follow all the instructions.»
- Mantenimiento. Cita literal: «And often it's left vague or totally open what the spec maintenance strategy over time is meant to be.» Sobre spec-kit (una rama por especificación): «a living artifact for the lifetime of a change request, not the lifetime of a feature»; lo califica de «spec-first only, not spec-anchored over time».
- Cierre: «I'm very skeptical that lots of up-front spec design is a good idea, especially when it's overly verbose.» y «Are we making something worse in the attempt of making it better?»

## Qué dice sobre la thesis

- **B1 (revisar no basta):** apoya en parte, de forma indirecta. No mide si se detecta lo que nadie decidió; dice que revisar el markdown generado es tedioso y que preferiría revisar código, lo que apunta a fatiga de revisión. No es un dato de detección.
- **B2 (deriva):** apoya en parte: la estrategia de mantenimiento de la especificación es vaga y las herramientas la tratan como vida de un cambio. Matiza la salvedad de que la práctica sea no revisar.
- **Salvedad (planes aceptados sin revisar):** la fatiga descrita hace verosímil que se acepten sin revisar; no lo mide.
- D1, D2, D3: sin evidencia.
- Relevancia: directa por tema (SDD con agentes), indirecta por tipo de dato.

## Límites

- Propios de la autora: tareas pequeñas, pocas pruebas, herramientas en evolución (lo escrito caduca pronto). Interés: ninguno comercial declarado en estas herramientas.
- Míos: una sola persona, impresiones no replicables; el «no seguir instrucciones» es del agente ante la especificación, no de la revisión humana.

## Credibilidad

Media-baja como evidencia empírica (anécdota experta, sin datos); alta como testimonio de práctica de una autora reconocida, citable como opinión fundada, no como medición.
