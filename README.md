# NEXUS · caso de estudio de una colaboración humano–LLM

Este repositorio documenta cómo un responsable humano (el **CRO**) y un agente LLM (el **Sistema**) aprendieron a trabajar juntos en un proyecto de investigación cuantitativa en FX, de octubre a diciembre de 2026.

No trata de trading. Los resultados del proyecto fueron negativos, y están declarados en la cuenta del autor. Lo que se muestra acá es el **sistema** que se construyó para trabajar: instrucciones, contexto, comunicación, evidencia, registros y lecciones. También muestra cómo ese sistema fue cambiando cada vez que algo falló.

Los repositorios del proyecto son el testigo: cada regla de las instrucciones cita el error que la motivó, con su fecha y su commit.

## Cómo leerlo

| Carpeta | Contenido |
|---|---|
| `relatos/` | Relatos breves de lo que cambió entre una versión y la siguiente, y por qué |
| `versiones/` | Los textos de las instrucciones, tal como se usaron o se propusieron |

## Las versiones

| Versión | Fecha | En una línea |
|---|---|---|
| V4 | 2026-11-07 | Instrucciones de un solo proyecto: rol, núcleo, evidencia, autoridad, ramas y auditoría. El texto no se publica: vive en otro proyecto |
| [V4.1](versiones/V4.1.md) | noviembre de 2026 | Entran la puerta de consenso y el CRO como alguien que aprende mientras se trabaja |
| [V4.2](versiones/V4.2_propuesta_2026-11-25.md) | 2026-11-25 | Propuesta nunca ratificada: mandato delegado, presupuesto de miradas y artefactos del medio |
| [V5](versiones/V5_2026-12-04.md) y su [Ficha](versiones/Ficha_NEXUS_publica.md) | 2026-12-03, ratificada el 2026-12-04 | El sistema se vuelve genérico: gobierno, conversación y dominio, en piezas separadas. **Versión vigente** |
| V5 en uso | 2026-12-04 | Primer mandato delegado real, y el límite que apareció |

**Fuente única de verdad:** la versión vigente de las instrucciones es la de este repositorio. Las copias en otros lugares (instrucciones del proyecto, documentos de trabajo) se toman de acá.

## Vocabulario mínimo

- **CRO:** el responsable humano. Decide el diseño; su intención es la fuente de verdad del propósito.
- **Sistema:** el agente LLM. Propone, construye y verifica; los datos y el código son la fuente de verdad de los hechos.
- **Puerta:** el punto en que hace falta la palabra del humano antes de seguir.
- **Preregistro:** la prueba escrita y comiteada antes de mirar los datos.
- **Mirada:** cada vez que un conjunto de datos se usa para decidir algo. Los conjuntos se gastan.
- **Checkpoint:** lo necesario para que otra sesión, u otro agente, retome sin la memoria de la charla.
