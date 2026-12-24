# Manual de uso de BMad Method

Guía para que un desarrollador que no conoce BMad Method pueda tomar este proyecto y empezar a usar el framework: desde la generación del requerimiento hasta la implementación, con las recomendaciones aprendidas en el camino.

El caso de estudio es el sistema de agendamiento de citas de un consultorio médico (backend .NET 10, frontend Angular, app móvil Blazor).

## Empieza aquí

Antes de la primera fase, lee estos dos documentos. Explican los patrones que siguen todos los agentes y el vocabulario de lo que van produciendo:

- [Fundamentos: los patrones de BMad Method](00-fundamentos.md): documentación como especificación, árbol de altitudes, prueba de acoplamiento, Epic Inception, EARS y claridad, OKR e invariantes, IDs y trazabilidad, facilitación con plantillas, agentes por disciplina, y los patrones de diseño, arquitectura, desarrollo y validación.
- [Glosario](glosario.md): qué significan EARS, OKR, INV, CAP, OQ, UJ, SOT, Epic Inception y los demás términos, prefijos, archivos y estados.

## Fases

| Fase | Agente | Documento | Guía |
|---|---|---|---|
| 1. Análisis | Mary (`/bmad-agent-analyst`) | Brief | [01-analisis-brief.md](01-analisis-brief.md) |
| 2. Requerimientos | John (`/bmad-agent-pm`) | PRD de la iniciativa | [02-planificacion-prd.md](02-planificacion-prd.md) |
| 3. Arquitectura | Winston (`/bmad-agent-architect`) | Arquitectura base de la iniciativa | [03-arquitectura-spine.md](03-arquitectura-spine.md) |
| 4. Tickets | Sofia (`/bmad-agent-po`) | Ticket de la iniciativa y épicas | [04-ticket-iniciativa.md](04-ticket-iniciativa.md) |

## Guías transversales

- [Personalizar BMad sin tocar lo instalado](personalizacion.md): qué archivo de `_bmad/custom/` usar, cómo se combinan las capas y las reglas del equipo que piden a cada agente revisar este manual.
- [Pruebas en el proyecto: solo skills de BMad](pruebas.md): por qué no se usa TEA y qué skill de BMad cubre las pruebas en cada momento del recorrido.

## Problemas conocidos

- **La iniciativa activa es local a cada máquina.** `core.active_initiative` vive en `_bmad/custom/config.user.toml`, que Git ignora. Al clonar el repositorio, pídele a `/bmad` que active la iniciativa; si no, Sofia y `tickets.py status` fallan con `no active initiative`.

- **Revisa las alertas de seguridad de skills.sh antes de adoptar un módulo.** `npx skills update` y `npx skills add` muestran los hallazgos de Snyk y Socket de cada skill. Con TEA 4.10.1 aparecieron varios. Bajar de versión no los quitaba, porque el contenido señalado ya existía en la 4.7.1, solo que entonces no estaba auditado. Por eso el proyecto descartó TEA y usa solo las skills de BMad (ver [Pruebas en el proyecto](pruebas.md)). Lee el informe de cada alerta: muchas señalan patrones habituales en skills para agentes, como leer contenido externo o ejecutar `npx skills add`.

- **Desinstalar un módulo deja sus respuestas en `_bmad/config.toml`.** Después de quitar TEA, la sección `[modules.tea]` siguió en el archivo. Ninguna herramienta de BMad la limpia: `modules.py remove tea` responde `unknown-module` porque el módulo ya no está, y el limpiador de restos de v6 no la marca. Pídele a `/bmad` que borre la sección (editar `modules.<code>.<key>` en ese archivo es la vía que admite su guía de setup) y que luego corra el chequeo de estado para confirmar que la instalación queda sana.

- **`npx skills update` y `npx skills add` convierten las skills en enlaces a `.agents/skills/`.** Al actualizar a BMad 7.2.0, cada carpeta de `.claude/skills/` pasó a ser un enlace con ruta absoluta a una copia en `.agents/skills/`, aunque Git las guardaba como archivos reales. `npx skills install --copy` deja igual los enlaces. Borrar `.agents/` sin más vacía las skills, y un commit las registra como borradas. Después de cada `update` o `install`, reemplaza cada enlace por una copia real y recién entonces borra `.agents/`:

  ```bash
  cd .claude/skills
  for l in $(find . -maxdepth 1 -type l); do n=${l#./}; t=$(readlink "$n"); rm "$n"; cp -r "$t" "$n"; done
  cd ../.. && rm -rf .agents
  ```

  Antes del commit, confirma con `git status` que no aparece ningún archivo borrado (`D`) en `.claude/skills/`. Pídele a `/bmad` el chequeo de estado para verificar la instalación.

  El comportamiento cambia entre versiones: al pasar a 7.3.0, `update` ya no creó enlaces, pero `add` de una skill nueva (`bmad-distill`) sí. Revisa los enlaces después de **cada** `update` o `add`, aunque el anterior no los haya creado. Desde 7.3.0, una actualización también puede borrar archivos de las skills: un `D` es correcto solo si el archivo ya no existe en la versión nueva.

- **Las skills retiradas se quedan en disco después de actualizar.** `npx skills update` no borra las skills que una versión retira (en 7.3.0, `bmad-ingest` y `bmad-qa-generate-e2e-tests`), y el chequeo de estado de `/bmad` las reporta como problema. Pídele a `/bmad` que las quite: también limpia `skills-lock.json`. Luego busca en el manual y en `_bmad/custom/` las referencias a las skills retiradas u obsoletas y reemplázalas. En 7.3.0, `bmad-build` y `bmad-qa-generate-e2e-tests` pasan a Amelia (`bmad-agent-dev`) y `bmad-ingest` a `bmad-distill`.

- **En Windows, el motor de facilitación falla sin avisar al calcular su carpeta temporal.** Las instrucciones de `bmad-facilitate` invocan `python3`, que en Windows suele ser un alias de Microsoft Store que no ejecuta nada. La ruta queda vacía y la plantilla combinada se escribe en la raíz de la unidad (`D:\template.md`). Si el agente se equivoca así, pídele que use `uv run python`, que siempre está disponible porque BMad depende de `uv`, y borra el archivo suelto.

- **Reutilizar una rama ya integrada con squash provoca conflictos.** El squash crea un commit nuevo en `develop`, y Git no reconoce los commits originales de la rama. Aquí, `feature/arquitectura-ambientes` se integró en el PR #5, recibió otro commit y chocó en `README.md` en el PR #6. Después de cada squash, crea una rama nueva desde `develop` actualizado.
