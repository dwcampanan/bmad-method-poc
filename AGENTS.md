<!-- bmad:context -->
<!-- Verified 2026-12-01 against 7fc4fbc. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## bmad-method-poc

Prueba de concepto para usar BMad Method desde el requerimiento hasta la implementación; el entregable es un manual para que otro desarrollador empiece a usar el framework. La aplicación de ejemplo agenda citas de un consultorio médico: backend .NET 10, frontend Angular (última versión), app móvil Blazor. La planificación y los tickets viven en `_bmad-output/`; los estándares de la organización, en `docs/estandares/`.

## Política

- Nunca hagas commit directo en `main` ni en `develop`. Trabaja en `feature/<tarea>` creada desde `develop` y abre un PR hacia `develop` (squash). `release/<x.y.z>` y `hotfix/<x.y.z>` van a `main` con merge sin fast-forward.
- Nombra las ramas de release y hotfix con la versión completa (`release/0.1.0`, nunca `release/0.1`): GitVersion no reconoce dos componentes y falla sin avisar.
- Nunca crees un tag de Git salvo en una liberación real sobre `main`, y nunca fijes la versión a mano: la calcula GitVersion desde la rama.
- Commits y títulos de PR con Conventional Commits, descripción en español e imperativo: `feat(api): agregar endpoint de agendamiento`. Marca con `!` una ruptura de contrato.
- Nunca subas secretos, cadenas de conexión ni claves. Usa user-secrets en desarrollo y variables de entorno o un vault en producción.
- Nunca edites a mano `.claude/skills/`, `.agents/skills/` ni `_bmad/scripts/`: los regeneran `npx skills update` y `bmad setup`. Personaliza una skill en `_bmad/custom/` con `bmad-customize`.
- Nunca edites `docs/estandares/`: es una copia exportada de Docmost y la fuente sigue allá.

## Dónde están las cosas

- Normas obligatorias: `docs/estandares/Migración .NET10/02-estandares/` y `docs/estandares/Arquitectura de referencia — Clean Architecture en .NET.md`. `03-propuestas/` no obliga, salvo Conventional Commits, adoptada aquí.
- Antes de crear un proyecto o una carpeta en el backend, lee la arquitectura de referencia: define la carpeta y el patrón de cada pieza.
- Al agregar logs, métricas o trazas en el backend, sigue `docs/estandares/Observabilidad en .NET — Logs, Métricas y Trazas.md`.
- Manual de uso de BMad: `docs/manual-bmad/`. Cuando un flujo de BMad deje un paso, un error o una recomendación útil, propón agregarlo; el lector es un desarrollador que empieza con BMad.

## Ejecutar y verificar

- TODO: comandos de build y pruebas de backend (.NET 10), frontend (Angular) y móvil (Blazor) cuando exista código; se verifican en el primer refresh.
- Antes de pedir revisión de un cambio del backend: `dotnet build` sin advertencias y `dotnet test` en verde, incluida la prueba de arquitectura.
- Para ver qué versión calcula GitVersion sin esperar al pipeline: `dotnet tool install --global GitVersion.Tool --version 6.3.*` y luego `dotnet-gitversion .`.

## Convenciones que difieren de lo habitual

- Documentación y comentarios en español; clases, métodos y variables en inglés.
- Todo texto visible para el usuario va en español con opción de inglés: nunca lo escribas fijo en el código, usa los recursos de localización del cliente (Angular, Blazor) y del backend.
- Backend: tres proyectos por servicio (`{Proyecto}.Core`, `.Infrastructure`, `.Api`), con Domain y Application juntos en Core. Core no referencia Infrastructure, Api, EF ni ASP.NET, y una prueba NetArchTest lo hace cumplir.
- Producto nuevo, no migración: la versión arranca en `0.1.0` (`next-version: 0.1.0` en `GitVersion.yml`, con `workflow: GitFlow/v1`) y pasa a `1.0.0` en la primera liberación estable. `AssemblyVersion` solo cambia con un MAJOR.
- Usa la sintaxis de GitVersion 6 (`label:`, no `tag:`), partiendo del preset `GitFlow/v1` y nunca de una configuración de ramas escrita desde cero.

## Problemas conocidos

- SonarAnalyzer S1135 trata la palabra «todo» de un comentario en español como un TODO y rompe el build con `TreatWarningsAsErrors`. Desactívala en `.editorconfig` (`dotnet_diagnostic.S1135.severity = none`).
- Un pipeline que calcule la versión necesita el historial completo (`fetch-depth: 0` en `actions/checkout`); con un clon superficial GitVersion calcula mal sin avisar.
- `npx skills update` e `install` (incluso con `--copy`) convierten cada carpeta de `.claude/skills/` en un enlace absoluto a `.agents/skills/`. Nunca borres `.agents/` sin antes reemplazar cada enlace por una copia real de su destino, y confirma con `git status` que no hay archivos borrados en `.claude/skills/` antes del commit. El procedimiento está en `docs/manual-bmad/README.md`.

<!-- /bmad:context -->
