# bmad-method-poc

Prueba de concepto para usar **[BMad Method](https://docs.bmad-method.org/)** desde el requerimiento hasta la implementación, con agentes de IA en [Claude Code](https://claude.com/claude-code).

Este README explica cómo descargar el proyecto, dejarlo funcionando en tu estación de trabajo y seguir desde donde quedó el equipo.

## Contenido

- [Objetivo](#objetivo)
- [Estado actual](#estado-actual)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Requisitos previos](#requisitos-previos)
- [Instalación paso a paso](#instalación-paso-a-paso)
- [Cómo continuar el trabajo](#cómo-continuar-el-trabajo)
- [Flujo de Git](#flujo-de-git)
- [Actualizar BMad](#actualizar-bmad)
- [Problemas frecuentes](#problemas-frecuentes)
- [Referencias](#referencias)

## Objetivo

El proyecto tiene dos entregables:

1. **Un manual de uso de BMad Method** ([`docs/manual-bmad/`](docs/manual-bmad/README.md)) para que cualquier desarrollador del equipo pueda empezar a usar el framework sin ayuda. Es el entregable principal: cuando el realismo de la aplicación choca con lo que conviene al manual, manda el manual.
2. **Una aplicación de ejemplo** que se construye siguiendo el método: un sistema de agendamiento de citas para un consultorio médico.

| Componente | Tecnología |
|---|---|
| Backend | .NET 10, Clean Architecture (tres proyectos por servicio) |
| Frontend web | Angular (última versión) |
| App móvil | Blazor |
| Identidad | Keycloak con segundo factor |
| Idiomas | Español, con opción de inglés |

La planificación y los tickets que producen los agentes viven en [`_bmad-output/`](_bmad-output/). Los estándares de la organización están en [`docs/estandares/`](docs/estandares/).

## Estado actual

| Fase | Agente | Estado | Resultado |
|---|---|---|---|
| Instalación de BMad 7.3.0 | BMad Agent (`/bmad`) | Hecho | `.claude/skills/`, `_bmad/` |
| 1. Análisis | Mary (`/bmad-agent-analyst`) | Hecho | [Brief](_bmad-output/brief-agendamiento-citas/brief-agendamiento-citas.md) |
| 2. Requerimientos | John (`/bmad-agent-pm`) | Hecho | [PRD de la iniciativa](_bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md) |
| 3. Arquitectura base | Winston (`/bmad-agent-architect`) | Hecho | [Arquitectura base](_bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md) (AD-1 a AD-17) |
| 4. Ticket de la iniciativa | Sofia (`/bmad-agent-po`) | Hecho | [Ticket de la iniciativa](_bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md) |
| 4. División en épicas | Sofia (`/bmad-agent-po`) | Hecho | [Épicas E01–E07](_bmad-output/initiative-agendamiento-citas/tickets/) |
| 5. Preparación de ambientes | Winston, Sofia | **Siguiente paso** | [Primera entrada de E01](_bmad-output/initiative-agendamiento-citas/tickets/epic-personal-del-consultorio/tickets/tickets.toml) |
| 5. Épica E01 | Sofia, John, Winston | Pendiente | Epic Inception e historias |
| 6. Construcción | Amelia (`/bmad-agent-dev`) | Pendiente | Código del backend, web y móvil |

Todavía no hay código de la aplicación. Las pruebas se cubren solo con skills de BMad, sin el módulo TEA ([motivo](docs/manual-bmad/pruebas.md)).

## Estructura del repositorio

```text
bmad-method-poc/
├── AGENTS.md                # Reglas del repositorio para cualquier agente (lo mantiene bmad-project-context)
├── CLAUDE.md                # Importa AGENTS.md para Claude Code
├── README.md                # Este archivo
├── skills-lock.json         # Versión exacta de cada skill instalada (lo escribe npx skills)
├── .claude/skills/          # Skills de BMad instaladas (no se editan a mano)
├── _bmad/
│   ├── config.toml          # Configuración del equipo (la escribe bmad setup)
│   ├── scripts/, method/    # Scripts de BMad (no se editan a mano)
│   └── custom/
│       ├── rules.toml       # Reglas del equipo para todas las skills (se versiona)
│       └── *.user.toml      # Preferencias personales (Git las ignora)
├── _bmad-output/            # Planificación: brief, PRD, tickets
│   ├── brief-agendamiento-citas/
│   └── initiative-agendamiento-citas/
└── docs/
    ├── manual-bmad/         # El manual: el entregable del proyecto
    └── estandares/          # Copia exportada de Docmost (no se edita aquí)
```

## Requisitos previos

| Herramienta | Para qué | Versión usada | Cómo comprobarla |
|---|---|---|---|
| [Git](https://git-scm.com/) | Clonar y versionar | 2.56 | `git --version` |
| [Claude Code](https://claude.com/claude-code) | Ejecutar los agentes de BMad | 2.1.x | `claude --version` |
| [uv](https://docs.astral.sh/uv/) | **Obligatorio.** Ejecuta los scripts Python de BMad y descarga el intérprete por su cuenta | 0.13 | `uv --version` |
| [Node.js](https://nodejs.org/) con `npx` | Solo para actualizar BMad (`npx skills`) | 26 | `node --version` |
| [.NET SDK 10](https://dotnet.microsoft.com/download) | Backend, cuando haya código | 10.0 | `dotnet --version` |
| [Angular CLI](https://angular.dev/tools/cli) | Frontend web, cuando haya código | última | `ng version` |

Además necesitas:

- Acceso de lectura y escritura al repositorio en GitHub.
- Una cuenta de Claude con acceso a Claude Code.
- No hace falta instalar Python: `uv` lo provee.

Instalar `uv` si no lo tienes:

```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

```bash
# macOS o Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Instalación paso a paso

Las skills de BMad y sus scripts **están versionados en el repositorio**. No hace falta instalar BMad de nuevo: al clonar ya tienes la misma versión que el resto del equipo.

### 1. Clonar el repositorio

```bash
git clone https://github.com/dwcampanan/bmad-method-poc.git
cd bmad-method-poc
```

### 2. Cambiar a la rama de trabajo

El trabajo integrado está en `develop`; `main` todavía tiene solo el commit inicial, porque no ha habido una liberación. Parte de `develop` y crea tu rama `feature/<tarea>` (ver [Flujo de Git](#flujo-de-git)):

```bash
git fetch origin
git switch develop
```

Si hay un PR abierto que todavía no se integra (hoy, `feature/arquitectura-base`), cámbiate a su rama para ver el trabajo más reciente.

### 3. Abrir Claude Code en la carpeta del proyecto

```bash
claude
```

Claude Code carga `CLAUDE.md`, que importa `AGENTS.md`, y detecta las skills de `.claude/skills/`. Comprueba que aparezcan escribiendo `/bmad` en el prompt.

### 4. Verificar la instalación de BMad

En Claude Code:

```text
/bmad status
```

El BMad Agent debe responder que los módulos `core-tools`, `method` y `toolsmith` están en 7.3.0 y que la instalación está al día. Si ofrece actualizar o refrescar scripts, ver [Actualizar BMad](#actualizar-bmad) antes de aceptar.

### 5. Activar la iniciativa (paso obligatorio por máquina)

La iniciativa activa es una preferencia personal: se guarda en `_bmad/custom/config.user.toml`, que Git ignora. **Al clonar no viene configurada**, y sin ella Sofia y `tickets.py` fallan con `no active initiative`.

En Claude Code:

```text
/bmad activa la iniciativa initiative-agendamiento-citas
```

Compruébalo desde una terminal:

```bash
uv run _bmad/method/scripts/tickets.py --project-root . status
```

### 6. Configurar tus preferencias (opcional)

También son personales y quedan en tu `config.user.toml`:

- **Niveles de modelo** (`quick`, `standard`, `deep`) y capacidades de tu entorno: pídeselo a `/bmad` («configura los modelos»).
- **Personalizaciones propias** de una skill: con `/bmad-customize`, en archivos `*.user.toml`. Las del equipo ya vienen en `_bmad/custom/rules.toml`; ver [Personalizar BMad](docs/manual-bmad/personalizacion.md).

### 7. Herramientas del backend (cuando haya código)

Para ver qué versión calcula GitVersion sin esperar al pipeline:

```bash
dotnet tool install --global GitVersion.Tool --version 6.3.*
dotnet-gitversion .
```

Los comandos de build y pruebas del backend, el frontend y la app móvil se agregarán a `AGENTS.md` y a este README cuando exista código.

## Cómo continuar el trabajo

1. **Lee el manual en orden:**
   1. [Fundamentos](docs/manual-bmad/00-fundamentos.md): los patrones que siguen todos los agentes.
   2. [Glosario](docs/manual-bmad/glosario.md): EARS, OKR, INV, CAP, OQ y demás.
   3. [Fase 1 — Análisis](docs/manual-bmad/01-analisis-brief.md), [Fase 2 — Requerimientos](docs/manual-bmad/02-planificacion-prd.md), [Fase 3 — Arquitectura base](docs/manual-bmad/03-arquitectura-spine.md) y [Fase 4 — Ticket de la iniciativa](docs/manual-bmad/04-ticket-iniciativa.md).
2. **Pregunta qué sigue.** En cualquier momento, `/bmad ¿qué sigue?` revisa el estado de los tickets y recomienda el próximo paso.
3. **Siguiente paso concreto:** preparar los ambientes de desarrollo y QA, la primera entrada de E01. Sofia ya la detalló, pero dos huecos de la arquitectura la bloquean. Resuélvelos con Winston, en un chat nuevo:

   ```text
   /bmad-agent-architect resuelve en la arquitectura base dos huecos: dónde viven los secretos de arranque de los contenedores, anteriores a Infisical (AD-9), y cómo llega el navegador a Keycloak en QA si solo el Gateway publica un puerto (AD-15)
   ```

   Después, aprueba la historia con Sofia (`/bmad-agent-po`), y el desarrollador prepara los ambientes con la lista de AD-17.
4. **Antes de la primera historia, actualiza `AGENTS.md`.** La arquitectura (AD-9) deja user-secrets solo para la credencial de Infisical, y `AGENTS.md` todavía dice «user-secrets en desarrollo». Pídelo en un chat nuevo con `/bmad-agent-analyst actualiza AGENTS.md con bmad-project-context según la arquitectura base`.

Reglas de trabajo con los agentes:

- **Un chat nuevo por agente.** Cada especialista trabaja mejor con el contexto limpio. Usa `/clear` o abre otra sesión entre agentes.
- **Las decisiones de producto son tuyas.** Los agentes preguntan y proponen; lo que infieren sin confirmación queda marcado `[ASSUMPTION: …]`.
- **No edites a mano los documentos generados** (PRD, tickets): pide el cambio al agente dueño para que la trazabilidad se mantenga.
- **Al terminar, revisa el manual.** Las reglas del equipo hacen que cada agente proponga actualizar `docs/manual-bmad/` cuando su trabajo deja algo nuevo; revisa y acepta lo que sirva.

## Flujo de Git

El proyecto usa GitFlow con GitVersion. Las reglas completas están en [`AGENTS.md`](AGENTS.md); las principales:

| Rama | Sale de | Se integra en | Cómo |
|---|---|---|---|
| `feature/<tarea>` | `develop` | `develop` | PR con squash |
| `release/<x.y.z>` | `develop` | `main` | Merge sin fast-forward |
| `hotfix/<x.y.z>` | `main` | `main` | Merge sin fast-forward |

- Nunca hagas commit directo en `main` ni en `develop`.
- Las ramas de release y hotfix llevan la versión completa (`release/0.1.0`, nunca `release/0.1`).
- No crees tags a mano ni fijes la versión: la calcula GitVersion. El producto arranca en `0.1.0`.
- Commits y títulos de PR con [Conventional Commits](https://www.conventionalcommits.org/es/), en español e imperativo: `feat(api): agregar endpoint de agendamiento`. Usa `!` para una ruptura de contrato.
- Nunca subas secretos ni cadenas de conexión: usa user-secrets en desarrollo.
- No subas archivos personales: `.claude/settings.local.json` y los `*.user.toml` ya están en `.gitignore`.

## Actualizar BMad

Hazlo en una rama `feature/` propia y con cuidado: `npx skills update` **convierte las skills de `.claude/skills/` en enlaces a una carpeta `.agents/skills/`**, con rutas absolutas de tu máquina que no funcionan en otra estación.

1. Pide la actualización al BMad Agent: `/bmad actualiza BMad`. Ejecuta `npx skills update -p -y` y luego `bmad setup` para refrescar los scripts.
2. Reemplaza los enlaces por copias reales y borra `.agents/` (desde Git Bash):

   ```bash
   cd .claude/skills
   for l in $(find . -maxdepth 1 -type l); do n=${l#./}; t=$(readlink "$n"); rm "$n"; cp -r "$t" "$n"; done
   cd ../.. && rm -rf .agents
   ```

3. Confirma con `git status` que no aparece ningún archivo borrado (`D`) en `.claude/skills/`.
4. Verifica con `/bmad status` y revisa las alertas de seguridad que muestre `npx skills`.
5. Haz commit (`chore(bmad): actualizar BMad a <versión>`) y abre el PR.

Detalle en los [problemas conocidos del manual](docs/manual-bmad/README.md#problemas-conocidos).

## Problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| `no active initiative: set core.active_initiative...` | La iniciativa activa es personal y no viene al clonar | [Paso 5](#5-activar-la-iniciativa-paso-obligatorio-por-máquina) |
| Las skills de BMad no aparecen en Claude Code | Claude Code no se abrió en la raíz del proyecto, o las skills quedaron como enlaces rotos tras una actualización | Abre `claude` en la carpeta del repositorio; si son enlaces, sigue [Actualizar BMad](#actualizar-bmad) |
| Un script de BMad falla con «Python no se encontró» | En Windows, `python3` es un alias de Microsoft Store que no ejecuta nada | Pide al agente que use `uv run python` |
| Aparece un archivo suelto como `D:\template.md` | El motor de facilitación calculó mal su carpeta temporal en Windows | Bórralo y pide al agente que use `uv run python` |
| El agente no puede leer `%TEMP%\bmad-facilitate-…` | Claude Code bloquea lecturas fuera del proyecto | Agrega la carpeta con `/add-dir` o deja que el agente lea la plantilla original de `.claude/skills/` |
| Un cambio en `.claude/skills/` desaparece al actualizar | Las skills instaladas se regeneran | Personaliza en `_bmad/custom/` con `/bmad-customize` |
| El build falla por S1135 con un comentario que dice «todo» | SonarAnalyzer confunde «todo» con un TODO | Ya está documentado en `AGENTS.md`: `dotnet_diagnostic.S1135.severity = none` |

## Referencias

- [Manual de BMad del proyecto](docs/manual-bmad/README.md)
- [Documentación oficial de BMad Method](https://docs.bmad-method.org/)
- [Repositorio de BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) y [notas de versión](https://github.com/bmad-code-org/BMAD-METHOD/releases)
- [Documentación de Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- [Arquitectura de referencia de la organización](<docs/estandares/Arquitectura de referencia — Clean Architecture en .NET.md>)
- [Reglas para agentes y equipo](AGENTS.md)
