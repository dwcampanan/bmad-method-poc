# Personalizar BMad sin tocar lo instalado

BMad se actualiza con `npx skills update`, que reescribe `.claude/skills/` y los scripts de `_bmad/`. Por eso **nunca se editan las skills instaladas**: todo ajuste va en `_bmad/custom/`, y BMad lo combina con lo instalado cada vez que un agente arranca. Así las personalizaciones sobreviven a las actualizaciones.

La herramienta para hacerlo es `/bmad-customize`: describe en palabras lo que quieres y ella elige el archivo, te muestra el TOML, espera tu confirmación, lo escribe y lo valida.

## Qué archivo usar

| Quieres cambiar… | Archivo del equipo (se versiona) | Archivo personal (Git lo ignora) |
|---|---|---|
| Una regla que aplica a varias skills | `_bmad/custom/rules.toml` | `_bmad/custom/rules.user.toml` |
| El comportamiento de una skill o agente concreto | `_bmad/custom/<skill>.toml` | `_bmad/custom/<skill>.user.toml` |
| Una opción central o de módulo (`[core]`, `[modules.<código>]`) | `_bmad/custom/config.toml` | `_bmad/custom/config.user.toml` |
| Las secciones o el formato de un documento | `_bmad/custom/facilitate-templates/` | — |

**Del equipo o personal:** lo que debe aplicar a todos los que clonan el repositorio va en el archivo sin `.user`; tus preferencias (la iniciativa activa, por ejemplo) van en el `.user.toml`, que no se sube.

No edites `_bmad/config.toml`: lo crea y lo actualiza `bmad setup`.

## Cómo se combinan las capas

Cada valor se resuelve de la capa más baja a la más alta:

```mermaid
flowchart LR
    A["customize.toml<br/>de la skill instalada"] --> B["rules.toml<br/>reglas del equipo"]
    B --> C["&lt;skill&gt;.toml<br/>ajuste del equipo"]
    C --> D["rules.user.toml<br/>reglas personales"]
    D --> E["&lt;skill&gt;.user.toml<br/>ajuste personal"]
```

- **Un valor simple** (texto, número): gana la capa más alta. Ejemplo: `on_complete`.
- **Una lista** (`persistent_facts`, `activation_steps_append`, `principles`): se suman todas las capas, en ese orden.
- **Una tabla:** se combina clave por clave.
- **Una lista de tablas con `code` o `id`** (por ejemplo, las lentes de revisión): un elemento con el mismo `id` reemplaza al original; uno nuevo se agrega.

Escribe solo lo que cambias. Si copias el archivo completo, dejas de recibir los cambios que traigan las actualizaciones.

## Reglas para varias skills: `rules.toml`

Una regla elige las skills por el nombre de su carpeta, con comodines, y define valores para su superficie de agente (`[rules.agent]`) o de flujo de trabajo (`[rules.workflow]`). Solo puede usar claves que la skill expone en su `customize.toml`.

Este proyecto tiene dos reglas que piden a todos los agentes revisar este manual al terminar ([`_bmad/custom/rules.toml`](../../_bmad/custom/rules.toml)):

```toml
[[rules]]
id = "manual-agentes"
match = "bmad-agent-*"            # Mary, John, Sally, Winston, Sofia y Amelia

[rules.agent]
persistent_facts = [              # se cargan en cada sesión del agente
  "Manual del proyecto: docs/manual-bmad/ … lee 00-fundamentos.md y glosario.md …",
  "Al terminar cada tarea, compara lo que hiciste con docs/manual-bmad/ … propón el cambio …",
]

[[rules]]
id = "manual-al-cerrar"
match = ["bmad-facilitate", "bmad-agent-dev", "bmad-code-review",
         "bmad-retrospective", "bmad-walkthrough"]

[rules.workflow]
on_complete = "Revisión del manual: … propón al usuario el cambio concreto al manual …"
```

Por qué dos reglas y no una:

| Grupo | Enganche disponible | Cuándo actúa |
|---|---|---|
| Agentes (`bmad-agent-*`) | `agent.persistent_facts` | Durante toda la sesión. Amelia (`bmad-agent-dev`) también expone `workflow.on_complete` y por eso aparece en la segunda regla |
| Skills que cierran un trabajo | `workflow.on_complete` | Al terminar el documento, la construcción o la revisión |

`bmad-facilitate` cubre todos los documentos de Mary, John, Sally y Winston, porque ellos los producen a través de ese motor.

## Ganchos útiles que exponen las skills

| Clave | Superficie | Para qué sirve |
|---|---|---|
| `persistent_facts` | agente y flujo | Hechos o instrucciones que la skill tiene siempre presentes. Acepta `file:` con rutas para cargar archivos |
| `activation_steps_prepend` / `_append` | agente y flujo | Pasos al inicio de la sesión, antes o después de los propios |
| `on_complete` | flujo | Una instrucción al terminar |
| `*_before` / `*_after` | Sofia | Pasos antes o después de cada capacidad (`spec_after`, `tickets_after`, `validate_after`…). Amelia ya no los expone desde BMad 7.3.0 |
| `template_libraries` | agentes con plantillas | Carpetas o repositorios extra de plantillas |

Para ver qué expone cada skill, pídele a `/bmad-customize` que te muestre lo personalizable.

## Verificar

`bmad-customize` verifica al escribir, pero puedes repetirlo con el script de BMad:

```bash
# Sin errores ni advertencias de esquema
uv run _bmad/scripts/resolve_customization.py --skill .claude/skills/bmad-agent-dev --project-root . --check

# Valor final que verá la skill
uv run _bmad/scripts/resolve_customization.py --skill .claude/skills/bmad-agent-dev --project-root . --key workflow.on_complete
```

## Problemas conocidos

- **Una clave que la skill no expone se ignora en silencio** al ejecutarse; `--check` la reporta como advertencia. Si lo que necesitas no está en `customize.toml`, usa `activation_steps_append` o `persistent_facts`, o crea una skill propia con `/bmad-toolsmith`.
- **`on_complete` es un valor simple.** Si una skill recibe su propio `on_complete` en `_bmad/custom/<skill>.toml`, reemplaza al de `rules.toml`: hay que repetir allí el paso de revisión del manual.
- **Las reglas personales ganan a las del equipo.** Si un agente no se comporta como dice `rules.toml`, revisa si tienes un `rules.user.toml` o un `<skill>.user.toml`.
