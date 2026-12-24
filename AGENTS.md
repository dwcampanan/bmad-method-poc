<!-- Verified 2026-12-24 against df6f36c. -->

## bmad-method-poc

Prueba de concepto para usar BMad Method desde el requerimiento hasta la implementación; el entregable es un manual para que otro desarrollador empiece a usar el framework. La aplicación de ejemplo agenda citas de un consultorio médico: backend .NET 10 con MongoDB, frontend Angular (última versión), app móvil Blazor WebAssembly instalable como PWA. La planificación y los tickets viven en `_bmad-output/`; los estándares de la organización, en `docs/estandares/`.

## Política

- Nunca hagas commit directo en `main` ni en `develop`. Trabaja en `feature/<tarea>` creada desde `develop` y abre un PR hacia `develop` (squash). `release/<x.y.z>` y `hotfix/<x.y.z>` van a `main` con merge sin fast-forward.
- Nombra las ramas de release y hotfix con la versión completa (`release/0.1.0`, nunca `release/0.1`): GitVersion no reconoce dos componentes y falla sin avisar.
- Nunca crees un tag de Git salvo en una liberación real sobre `main`, y nunca fijes la versión a mano: la calcula GitVersion desde la rama.
- Commits y títulos de PR con Conventional Commits, descripción en español e imperativo: `feat(api): agregar endpoint de agendamiento`. Marca con `!` una ruptura de contrato.
- Nunca subas secretos, cadenas de conexión, claves, certificados ni la CA. El Api y el Gateway leen sus secretos de Infisical en todos los ambientes, desarrollo incluido (AD-9).
- Usa user-secrets (desarrollo) o variables de entorno del Compose (QA) solo para la credencial de la identidad de máquina de Infisical. En CI, cada job genera secretos efímeros; nunca uses los de `dev` ni `qa`.
- Los secretos de arranque de los contenedores los genera el script de `deploy/compose/` en archivos que Git ignora. Nunca reemplaces uno existente: sin la clave de cifrado de Infisical, los datos cifrados quedan ilegibles.
- Nunca desactives TLS ni la verificación de certificados para que algo conecte, tampoco dentro de Docker: corrige el certificado o la CA del ambiente. La única excepción es el tramo entre `infisical-proxy` e Infisical (AD-15).
- Nunca configures un ambiente solo a mano: todo cambio queda como código en `deploy/compose/` (AD-17).
- Nunca edites a mano `.claude/skills/`, `.agents/skills/` ni `_bmad/scripts/`: los regeneran `npx skills update` y `bmad setup`. Personaliza una skill en `_bmad/custom/` con `bmad-customize`.
- Nunca edites `docs/estandares/`: es una copia exportada de Docmost y la fuente sigue allá.

## Dónde están las cosas

- Al diseñar, construir o revisar una historia, lee en la arquitectura base (`_bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md`) las decisiones AD que cita el ticket y la sección Convenciones. Si una decisión estorba, no la rodees: propón el cambio a Winston (`bmad-agent-architect`).
- Normas obligatorias: `docs/estandares/Migración .NET10/02-estandares/` y `docs/estandares/Arquitectura de referencia — Clean Architecture en .NET.md`. `03-propuestas/` no obliga, salvo Conventional Commits, adoptada aquí.
- Antes de crear un proyecto o una carpeta en el backend, lee la arquitectura de referencia: define la carpeta y el patrón de cada pieza. La estructura del repositorio (`src/`, `tests/`, `deploy/compose/`) está en la arquitectura base.
- Al agregar logs, métricas o trazas en el backend, sigue `docs/estandares/Observabilidad en .NET — Logs, Métricas y Trazas.md`.
- Manual de uso de BMad: `docs/manual-bmad/`. Cuando un flujo de BMad deje un paso, un error o una recomendación útil, propón agregarlo; el lector es un desarrollador que empieza con BMad.

## Ejecutar y verificar

- TODO: comandos de build y pruebas de backend (`src/backend/`, .NET 10), frontend (`src/web/`, Angular) y PWA (`src/pwa/Agendamiento.Pwa/`, Blazor), y de arranque de los ambientes (`deploy/compose/`), cuando existan; se verifican en el primer refresh.
- Antes de pedir revisión de un cambio del backend: `dotnet build` sin advertencias y `dotnet test` en verde, incluida la prueba de arquitectura. Cada endpoint nuevo lleva las pruebas negativas de OKR-1 (PRD).
- Para ver qué versión calcula GitVersion sin esperar al pipeline: `dotnet tool install --global GitVersion.Tool --version 6.3.*` y luego `dotnet-gitversion .`.

## Convenciones que difieren de lo habitual

- Documentación y comentarios en español; clases, métodos y variables en inglés.
- Todo texto visible para el usuario va en español con opción de inglés: nunca lo escribas fijo en el código, usa `@angular/localize` en Angular, `IStringLocalizer` con `.resx` en Blazor y `.resx` en el backend solo para correos.
- Los errores del backend y del Gateway salen como ProblemDetails con un `code` estable en inglés (`slot.unavailable`), nunca con texto para el usuario; el cliente muestra el mensaje localizado (AD-14).
- Backend: un único servicio con tres proyectos (`Agendamiento.Core`, `.Infrastructure`, `.Api`), con Domain y Application juntos en Core. Cada capacidad es un módulo (carpeta) dentro de ellos, nunca otro servicio, y lee otro módulo solo por un puerto de su `Abstractions/` (AD-1).
- Core no referencia Infrastructure, Api, EF, ASP.NET ni `MongoDB.*`, y una prueba NetArchTest lo hace cumplir. Solo `Agendamiento.Infrastructure/Data/` usa el driver de MongoDB.
- `Agendamiento.Gateway` es un host aparte sin dominio: sesión, cookie, JWE y cabeceras van ahí; roles, reglas y datos van en el Api. El Gateway no referencia Core ni Infrastructure, y el Api no acepta cookies (AD-2, AD-4, AD-15).
- Cada mutación graba su registro de auditoría en la misma transacción (AD-7). Los datos sensibles de AD-8 se cifran por campo antes de escribirse y nunca aparecen en logs, auditoría ni trazas.
- Identificadores con `Guid.CreateVersion7()`, no `Guid.NewGuid()`. Instantes en UTC; la fecha y hora de citas y bloques, en la hora local de `America/Guayaquil`.
- Producto nuevo, no migración: la versión arranca en `0.1.0` (`next-version: 0.1.0` con `workflow: GitFlow/v1` en `GitVersion.yml`, que aún no existe) y pasa a `1.0.0` en la primera liberación estable. `AssemblyVersion` solo cambia con un MAJOR.
- Usa la sintaxis de GitVersion 6 (`label:`, no `tag:`), partiendo del preset `GitFlow/v1` y nunca de una configuración de ramas escrita desde cero.

## Problemas conocidos

- SonarAnalyzer S1135 trata la palabra «todo» de un comentario en español como un TODO y rompe el build con `TreatWarningsAsErrors`. Desactívala en `.editorconfig` (`dotnet_diagnostic.S1135.severity = none`).
- Un archivo montado desde Windows llega al contenedor con permisos abiertos, y PostgreSQL rechaza así su clave privada. Al arrancar el contenedor, copia la clave (y el `keyFile` de MongoDB) a una ruta interna con permisos 0600 y el usuario del servicio como dueño.
- Un pipeline que calcule la versión necesita el historial completo (`fetch-depth: 0` en `actions/checkout`); con un clon superficial GitVersion calcula mal sin avisar.
- `npx skills update` e `install` (incluso con `--copy`) convierten cada carpeta de `.claude/skills/` en un enlace absoluto a `.agents/skills/`. Nunca borres `.agents/` sin antes reemplazar cada enlace por una copia real de su destino, y confirma con `git status` que no hay archivos borrados en `.claude/skills/` antes del commit. El procedimiento está en `docs/manual-bmad/README.md`.
