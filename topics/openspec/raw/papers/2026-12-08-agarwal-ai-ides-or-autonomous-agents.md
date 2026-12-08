---
title: "AI IDEs or Autonomous Agents? Measuring the Impact of Coding Agents on Software Development (Agarwal, He y Vasilescu, 2026)"
source: "https://arxiv.org/pdf/2601.13597"
type: papers
ingested: 2026-12-08
tags: [coding-agents, difference-in-differences, development-velocity, code-complexity, technical-debt, aidev]
summary: "Diferencias en diferencias escalonadas con controles emparejados: 401 repositorios que adoptan agentes sin IA previa y 117 que ya usaban IDE con IA, seguidos seis meses. En los primeros, los commits suben un 36 % y las líneas añadidas un 77 % de media (pico de +216 % de líneas el mes de adopción); en los que ya usaban IA la velocidad apenas sube y a los seis meses cae. En ambos grupos la complejidad cognitiva sube un 35-43 %, y en los primeros los avisos de análisis estático un 18 %, de forma persistente; la duplicación no cambia de forma significativa."
---

# AI IDEs or Autonomous Agents? Measuring the Impact of Coding Agents on Software Development

> Shyam Agarwal, Hao He y Bogdan Vasilescu (Carnegie Mellon University). arXiv 2601.13597 v2, 27 ene 2026. MSR '26 (23rd International Conference on Mining Software Repositories, Rio de Janeiro, 13-14 abr 2026), artículo corto de 5 páginas, DOI 10.1145/3793302.3793589. Leído el 2026-12-08 en https://arxiv.org/pdf/2601.13597.

## Qué se midió

- **Tratamiento:** adopción de un agente, definida como el mes del primer PR atribuido a un agente en AIDev v3 (Codex, Devin, Jules, Cursor, Claude, Copilot, OpenHands, Codegen, Cosine, Tembo), rastreando PR de enero de 2024 a noviembre de 2025. La mayoría de las adopciones, entre abril y julio de 2025 (Figura 1). **No se identifican modelos ni versiones.**
- **Grupos** (Sección 3.1): «agent-first» (AF), sin rastro de IDE con IA, 401 repositorios frente a 606 controles; «IDE-first» (IF), con configuración de Copilot, Cursor o Windsurf antes del primer PR de agente, 117 frente a 73 controles. Requisitos: ≥10 estrellas y ≥10 PR de agente.
- **Diseño:** emparejamiento por puntuación de propensión (actividad y trayectoria, mismo lenguaje) y estimador de imputación de Borusyak et al.; ventana de −6 a +6 meses; errores agrupados por repositorio. Resultados mensuales: commits y líneas añadidas (velocidad); avisos de análisis estático, complejidad cognitiva, densidad de líneas duplicadas y de comentarios (SonarQube). Controla líneas de código, edad, contribuidores y actividad.

## Resultados

- **Efecto medio** (Tabla 2, % de cambio AF / IF): commits +36,25*** / +3,06; líneas añadidas +76,59*** / −6,34; densidad de duplicados +7,92 / −0,94 (ninguno significativo); densidad de comentarios +4,34 / +22,30***; avisos de análisis estático +17,73*** / +19,00 (IF no significativo); complejidad +34,85*** / +42,87**.
- **Dinámica de la velocidad** (Sección 4): AF, pico en t = 0 de "about +111% commits; +216% lines added" y líneas añadidas "remaining roughly +49–+109% through t=6". IF: un repunte breve (commits +16-28 % en t = 0-2) y después "lines ∼ − 61%, commits ∼ − 35% by t=6".
- **Dinámica de la calidad:** complejidad AF +20,7 % en t = 0 hasta "∼ + 49% by t=5"; IF elevada ya desde t = −2 y "∼ + 15–+62% through t=6". Avisos "somewhat noisier but similarly persistent".
- Resumen: "quality risks are persistent across settings, with static-analysis warnings and cognitive complexity rising by roughly 18% and 39%, indicating sustained agent-induced technical debt even when velocity advantages fade." (El 39 % del resumen no aparece tal cual en la tabla, que da 34,85 % y 42,87 %; y el aumento de avisos en IF no es significativo.)
- "Duplication effects are small and inconsistent, suggesting quality risks stem from structural complexity rather than copy–paste proliferation."
- Los autores señalan coeficientes previos a la adopción significativos aislados en avisos y complejidad: no ven una tendencia previa sostenida, pero lo llaman "concerning".

## Qué dice sobre la thesis

- **Mecanismo 3 (volumen y velocidad): apoya en parte, relevancia directa a nivel de repositorio.** Adoptar un agente multiplica la producción solo donde no había IA antes (+77 % de líneas de media, que sigue alta a los seis meses); donde ya había IDE con IA, el volumen no sube y luego baja. El volumen sí se queda en los AF durante la ventana; no es universal.
- **Mecanismo 4: apoya en parte, indirecta.** La complejidad y los avisos suben y no vuelven atrás en seis meses, incluso donde la velocidad no aumenta: el código que se queda es más difícil de leer. No mide coste de mantenimiento, comprensión ni defectos; seis meses no son «años».
- **Matiza a [Huang et al.](2026-12-08-huang-more-code-less-reuse.md):** a nivel de repositorio la duplicación no cambia de forma significativa, mientras que Huang encuentra 1,87 veces más redundancia en un solo repositorio.
- **Sin comparación con código humano sin documentar:** el contrafactual son repositorios parecidos sin adopción, no código humano olvidado; no se observa si hay plan.

## Límites

- De los autores: efecto de intención de tratar (adopción observable, no intensidad de uso); errores de atribución que atenúan hacia cero; coeficientes previos significativos aislados; piden seguir trayectorias "over longer horizons".
- Míos: seis meses tras la adopción; repositorio entero, sin separar qué líneas escribió el agente; complejidad y avisos de SonarQube como sustitutos de mantenibilidad; artículo corto con pocos detalles de robustez; sin modelos ni versiones; ningún modelo abierto de unos 27B identificado.

## Credibilidad

- **Nivel:** media-alta (MSR 2026 revisado por pares, diseño causal cuasiexperimental, paquete de replicación público), con la reserva de las tendencias previas y de un formato de 5 páginas. Replica el diseño del estudio de Cursor de He et al. (MSR 2026), que no se ha leído aquí.
