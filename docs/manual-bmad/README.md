# Manual de uso de BMad Method

Guía para que un desarrollador que no conoce BMad Method pueda tomar este proyecto y empezar a usar el framework: desde la generación del requerimiento hasta la implementación, con las recomendaciones aprendidas en el camino.

El caso de estudio es el sistema de agendamiento de citas de un consultorio médico (backend .NET 10, frontend Angular, app móvil Blazor).

## Fases

| Fase | Agente | Documento | Guía |
|---|---|---|---|
| 1. Análisis | Mary (`/bmad-agent-analyst`) | Brief | [01-analisis-brief.md](01-analisis-brief.md) |
| 2. Requerimientos | John (`/bmad-agent-pm`) | PRD de la iniciativa | [02-planificacion-prd.md](02-planificacion-prd.md) |

## Guías transversales

- [Cuándo usar TEA (Test Architect)](tea-cuando-usar.md): en qué momento del recorrido entra cada skill de pruebas y por qué en este proyecto es obligatorio.

## Problemas conocidos

- **La iniciativa activa es local a cada máquina.** `core.active_initiative` vive en `_bmad/custom/config.user.toml`, que Git ignora. Al clonar el repositorio, pídele a `/bmad` que active la iniciativa; si no, Sofia y `tickets.py status` fallan con `no active initiative`.

- **TEA 4.10.1 aparece con alertas de seguridad en skills.sh.** *(TEA está desinstalado por ahora; esta nota aplica si se reinstala.)* Al actualizar, `npx skills update` muestra hallazgos de Snyk y Socket sobre `bmad-tea-test-design`, `bmad-tea-test-review` y `bmod-tea`. Bajar de versión no los quita: el contenido señalado ya estaba en la 4.7.1, solo que entonces no estaba auditado. Casi todos son patrones habituales en skills para agentes: leer contenido externo, ejecutar `npx skills add` o tocar la configuración de BMad. El único con impacto en el código es un ejemplo de la base de conocimiento (`run-by-component.ts`) que ejecuta `execSync` con texto interpolado. Como mitigación, `_bmad/custom/rules.toml` agrega a todas las skills `bmad-tea*` la regla `tea-shell-seguro`: nada de shell con texto interpolado, GitHub Actions fijadas por SHA y variables de shell entrecomilladas. Revisa igual el código que genere TEA. `resolve_customization.py --check` muestra un aviso `unmatched-rule-key` por skill: es lo esperado, porque `bmad-tea` solo expone la sección de agente y las demás solo la de flujo.

- **En Windows, el motor de facilitación falla sin avisar al calcular su carpeta temporal.** Las instrucciones de `bmad-facilitate` invocan `python3`, que en Windows suele ser un alias de Microsoft Store que no ejecuta nada. La ruta queda vacía y la plantilla combinada se escribe en la raíz de la unidad (`D:\template.md`). Si el agente se equivoca así, pídele que use `uv run python`, que siempre está disponible porque BMad depende de `uv`, y borra el archivo suelto.
