# Manual de uso de BMad Method

Guía para que un desarrollador que no conoce BMad Method pueda tomar este proyecto y empezar a usar el framework: desde la generación del requerimiento hasta la implementación, con las recomendaciones aprendidas en el camino.

El caso de estudio es el sistema de agendamiento de citas de un consultorio médico (backend .NET 10, frontend Angular, app móvil Blazor).

## Fases

| Fase | Agente | Documento | Guía |
|---|---|---|---|
| 1. Análisis | Mary (`/bmad-agent-analyst`) | Brief | [01-analisis-brief.md](01-analisis-brief.md) |
| 2. Requerimientos | John (`/bmad-agent-pm`) | PRD de la iniciativa | [02-planificacion-prd.md](02-planificacion-prd.md) |

## Problemas conocidos

- **La iniciativa activa es local a cada máquina.** `core.active_initiative` vive en `_bmad/custom/config.user.toml`, que Git ignora. Al clonar el repositorio, pídele a `/bmad` que active la iniciativa; si no, Sofia y `tickets.py status` fallan con `no active initiative`.

- **En Windows, el motor de facilitación falla sin avisar al calcular su carpeta temporal.** Las instrucciones de `bmad-facilitate` invocan `python3`, que en Windows suele ser un alias de Microsoft Store que no ejecuta nada. La ruta queda vacía y la plantilla combinada se escribe en la raíz de la unidad (`D:\template.md`). Si el agente se equivoca así, pídele que use `uv run python`, que siempre está disponible porque BMad depende de `uv`, y borra el archivo suelto.
