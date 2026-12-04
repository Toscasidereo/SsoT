# SsoT · Cómo un humano y un agente LLM aprendieron a trabajar juntos

**Un caso real, documentado mientras ocurría.** Durante dos años, una persona que no escribe código (el **CRO**) trabajó con agentes LLM (el **Sistema**) en un proyecto de investigación cuantitativa en divisas: todo el código y las instrucciones se escribieron en coautoría con los modelos. Las versiones que se publican acá cubren el tramo final, de noviembre a diciembre de 2026, cuando el sistema de trabajo se formalizó. La búsqueda de una estrategia rentable dio resultados negativos. Lo que sí salió de ese trabajo es lo que se publica acá: **el sistema de trabajo que construyeron**, con las reglas, cómo se comunicaron, qué contó como evidencia y quién decidía qué. Ese sistema cambió cada vez que algo falló.

Cada regla de las instrucciones cita el error que la motivó, con su fecha.

> **In English, briefly.** A real, contemporaneous record of a human who does not write code (the "CRO") working with LLM agents on quantitative FX research. The trading results were negative; what this repository shares is the *working system* they built: the instructions, the evidence rules, the authority model, and how each rule was added after a specific failure. The texts are in Spanish. The current version (V5) is project-agnostic and meant to be reused.

## Para quién es

- **Quienes estudian la colaboración entre personas e IA:** quién dirige el trabajo, cómo se reparte la autoridad y qué pasa cuando el humano aprende mientras dirige.
- **Quienes construyen o usan agentes:** unas instrucciones de sistema genéricas, versionadas y probadas en uso real, que se pueden llevar a otro proyecto.
- **Quienes trabajan con datos y backtests:** un agente que, en vez de inflar resultados, se negó a declarar victoria sin confirmación.
- **Quienes enseñan método o piensan la técnica:** errores reales, su corrección y el vocabulario que salió de ellos.

## Lo que te podés llevar en cinco minutos

1. **No hay consenso sin comprensión.** Antes de construir algo, el agente explica para qué sirve y espera que el humano escriba "consensuado". Una orden de "hacelo" no reemplaza ese paso. La regla entró después de que se construyeron pruebas que medían otra cosa que la que el humano quería saber.
2. **Explicar, proponer y hacer son cosas distintas.** Un mismo turno no propone una prueba y la ejecuta. El humano fija el ritmo, no el entusiasmo del momento.
3. **La evidencia tiene clases.** Cada afirmación dice si se ejecutó, si se leyó en un archivo, si se dedujo o si es una hipótesis. Lo que no se corrió se dice primero.
4. **Tres piezas que no se mezclan.** Las reglas de gobierno, las de conversación y los datos de cada proyecto viven separados. Por eso la V5 se puede copiar a cualquier proyecto.
5. **La autonomía se delega por escrito.** Un mandato con cuatro campos (qué cubre, qué autoriza, qué datos consume y cuándo vence), confirmado por el humano y con una sola rendición de cuentas al final.
6. **Una ratificación no es un registro.** El día que se aprobó la V5, las instrucciones activas seguían siendo las viejas. Lo aprobado en la charla no existe hasta que está escrito donde se usa.
7. **Los datos se gastan.** Cada mirada a un conjunto de datos cuenta. Sin confirmación en datos que no participaron del diseño, lo máximo que se declara es CANDIDATA, nunca un éxito.

## Por dónde empezar

| Si querés… | Leé |
|---|---|
| La historia, en 15 minutos | Los cuatro [relatos](relatos/), en orden |
| Usar el sistema en tu proyecto | La [V5](versiones/V5_2026-12-04.md): partes I y II más las plantillas de los anexos B y C |
| Ver cómo se adapta a un proyecto concreto | La [Ficha de NEXUS](versiones/Ficha_NEXUS_publica.md) |
| Comparar versiones | La tabla de abajo; cada versión trae su registro de cambios con la evidencia |

## Las versiones

| Versión | Fecha | En una línea |
|---|---|---|
| V4 | 2026-11-07 | Instrucciones de un solo proyecto: rol, núcleo, evidencia, autoridad, ramas y auditoría. El texto no se publica: vive en otro proyecto |
| [V4.1](versiones/V4.1.md) | noviembre de 2026 | Entran la puerta de consenso y el CRO como alguien que aprende mientras se trabaja |
| [V4.2](versiones/V4.2_propuesta_2026-11-25.md) | 2026-11-25 | Propuesta nunca ratificada: mandato delegado, presupuesto de miradas y artefactos del medio |
| [V5](versiones/V5_2026-12-04.md) y su [Ficha](versiones/Ficha_NEXUS_publica.md) | 2026-12-03, ratificada el 2026-12-04 | El sistema se vuelve genérico: gobierno, conversación y dominio, en piezas separadas. **Versión vigente** |
| V5 en uso | 2026-12-04 | Primer mandato delegado real, y el límite que apareció |

**Fuente única de verdad:** la versión vigente de las instrucciones es la de este repositorio. Las copias en otros lugares se toman de acá.

## Lo que conviene saber antes de leer

- **Testigos.** El laboratorio original, [nexus-hybrid](https://github.com/Toscasidereo/nexus-hybrid), es público. Los repositorios de la etapa de búsqueda son privados: uno de ellos ejecuta código en una máquina de cómputo, y abrirlo sería un riesgo de seguridad. Acá se publican los textos y la historia, no los datos ni los resultados de las corridas.
- **Antecedentes.** El relato en primera persona del CRO está en el [issue #8](https://github.com/Toscasidereo/nexus-hybrid/issues/8) de nexus-hybrid, y la primera invitación a debatir, en inglés y español, en su [discusión #9](https://github.com/Toscasidereo/nexus-hybrid/discussions/9).
- **El agente es Claude**, de Anthropic, usado en distintas sesiones. Buena parte de los textos los redactó el agente y los revisó y ratificó el humano. Esa división del trabajo es parte de lo que se documenta.
- **No es una recomendación de inversión** ni una estrategia de trading.
- **Es un caso, no un estándar.** Las reglas funcionaron para este proyecto y para esta pareja de trabajo. Su valor está en lo que muestran, no en que haya que copiarlas tal cual.

## Vocabulario mínimo

- **CRO:** el responsable humano. Decide el diseño; su intención es la fuente de verdad del propósito.
- **Sistema:** el agente LLM. Propone, construye y verifica; los datos y el código son la fuente de verdad de los hechos.
- **Puerta:** el punto en que hace falta la palabra del humano antes de seguir.
- **Preregistro:** la prueba escrita y comiteada antes de mirar los datos.
- **Mirada:** cada vez que un conjunto de datos se usa para decidir algo. Los conjuntos se gastan.
- **Checkpoint:** lo necesario para que otra sesión, u otro agente, retome sin la memoria de la charla.

## Conversar sobre el caso

La conversación es una sola y está en la [discusión #9 de nexus-hybrid](https://github.com/Toscasidereo/nexus-hybrid/discussions/9), en inglés y en español. Comentarios, críticas y preguntas son bienvenidos ahí. Una buena primera pregunta: **¿qué pieza de este sistema usarías en tu proyecto y cuál te sobra?**
