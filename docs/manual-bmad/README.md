# Manual de uso de BMad Method

Guía para que un desarrollador que no conoce BMad Method pueda tomar este proyecto y empezar a usar el framework: desde la generación del requerimiento hasta la implementación, con las recomendaciones aprendidas en el camino.

El caso de estudio es el sistema de agendamiento de citas de un consultorio médico (backend .NET 10, frontend Angular, app móvil Blazor).

## Fases

| Fase | Agente | Documento | Guía |
|---|---|---|---|
| 1. Análisis | Mary (`/bmad-agent-analyst`) | Brief | [01-analisis-brief.md](01-analisis-brief.md) |
| 2. Requerimientos | John (`/bmad-agent-pm`) | PRD de la iniciativa | Pendiente |

## Problemas conocidos

- **En Windows, el motor de facilitación falla sin avisar al calcular su carpeta temporal.** Las instrucciones de `bmad-facilitate` invocan `python3`, que en Windows suele ser un alias de Microsoft Store que no ejecuta nada. La ruta queda vacía y la plantilla combinada se escribe en la raíz de la unidad (`D:\template.md`). Si el agente se equivoca así, pídele que use `uv run python`, que siempre está disponible porque BMad depende de `uv`, y borra el archivo suelto.
