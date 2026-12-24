# Glosario de BMad Method

Términos, siglas y prefijos de ID que usan los agentes de BMad. Úsalo para leer lo que produce cada agente sin tener que preguntar. Los patrones detrás de estos términos se explican en [Fundamentos](00-fundamentos.md).

## Contenido

- [Prefijos de ID](#prefijos-de-id)
- [Siglas y estándares](#siglas-y-estándares)
- [El árbol de trabajo](#el-árbol-de-trabajo)
- [Documentos y plantillas](#documentos-y-plantillas)
- [Archivos y campos](#archivos-y-campos)
- [Estados y marcas](#estados-y-marcas)
- [Agentes y skills](#agentes-y-skills)

## Prefijos de ID

Todo ID se escribe con prefijo, guion y número, y va acompañado de un nombre corto en negrita donde se define. Los agentes los copian al pie de la letra entre documentos.

| Prefijo | Significa | Dónde nace | Quién lo usa después | Ejemplo en este proyecto |
|---|---|---|---|---|
| `OKR-N` | Resultado clave graduable, con bandas *Passable*, *Good* y *Excellent* | PRD de programa, iniciativa o épica (John) | Sofia lo asigna a una épica; Winston verifica sus decisiones contra él; la retrospectiva comprueba la medición | OKR-5: tiempo de entrega del correo de confirmación |
| `INV-N` | Invariante: regla binaria (se cumple o no) que heredan todos los hijos | PRD (John) | Sofia la asigna a historias; Amelia la verifica al construir; la revisión la verifica | INV-2: una cita por franja |
| `CAP-N` | Capacidad duradera del producto, asignada a las épicas que la construyen | Matriz de capacidades del PRD de iniciativa (John) | Sofia la cubre con épicas; Amelia la traza | CAP-6: ciclo de vida de la cita (E05 y E06) |
| `E01`, `E02`… | Épica: unidad de entrega de una capacidad | Mapa de épicas del PRD (John) | Sofia crea `epic-<slug>/` con ese ID | E01: Personal del consultorio |
| `E0X-REQ-xx` | Requisito EARS atómico de una épica | PRD de épica (John) o la épica refinada (Sofia) | Historias, plan, revisión y retrospectiva | Aparecerá en la Epic Inception de E01 (`E01-REQ-01`…) |
| `REQ-NN` | Forma alternativa de numerar los requisitos EARS de una épica, sin el número de la épica | PRD de épica | Igual que `E0X-REQ-xx` | — (este proyecto usará `E0X-REQ-xx`) |
| `INIT-01`… | Iniciativa dentro de un programa | PRD de programa (John) | Sofia crea `initiative-<slug>/` | — (no hay programa) |
| `UJ-N` | Recorrido de usuario de punta a punta (*user journey*) | PRD (John) | Épicas e historias lo usan como guía | UJ-1: el paciente agenda solo |
| `OQ-N` | Pregunta abierta o decisión diferida, con responsable y plazo | Cualquier documento facilitado | El responsable la resuelve en su momento | OQ-6: diseño de la auditoría, para Winston |
| `AD-n` | Decisión de arquitectura dentro de un documento de Winston | `arch-spine` o `arch-epic` (Winston) | Se verifica contra OKR e INV; los `arch-epic` y las historias la citan | AD-6: integridad de la agenda por índices únicos |
| `BR-N`, `RULE-N` | Requisito y regla de negocio de un BRD | `brd` (Mary) | Se conservan al pasar al PRD | — |
| `R-N` | Riesgo para la iniciativa (convención de este PRD, no de BMad) | Sección de riesgos del PRD | Responsable de la medida prevista | R-1: la base de seguridad retrasa E01 |
| `SC-N` | Criterio de éxito del brief | `brief` (Mary) | John lo convierte en OKR | SC-5: confirmación en menos de 5 minutos |
| `R<n>`, `FR`, `E0X-FR-xx` | Prefijos de requisito de versiones anteriores (7.0 y 7.1), aún legibles | Árboles antiguos | Se conservan sin renombrar | — |

Atención: el PRD de iniciativa **prohíbe** `FR` y `REQ`, porque los requisitos detallados pertenecen a la épica.

## Siglas y estándares

| Término | Significado |
|---|---|
| **SDD** | *Spec-Driven Development*: escribir la intención antes del código para que el agente trabaje contra restricciones acordadas. |
| **AI SDLC** | Ciclo de vida iterativo de BMad: aclarar solo lo necesario en el nivel más bajo, verificar supuestos y diferir el detalle. |
| ***AI waterfall*** | Cascada con IA: generar de entrada specs gigantes de todo el producto. Es el antipatrón que BMad evita. |
| **Spec** | El artefacto estructurado más pequeño que contiene el alcance de un cambio en su altitud (historia, épica o iniciativa). No es un único `spec.md`. |
| **EARS** | *Easy Approach to Requirements Syntax*: seis patrones de frase para requisitos (ubicuo, por evento, por estado, no deseado, opcional y complejo). En español: «El <actor> deberá…», «CUANDO…», «MIENTRAS…», «SI…, ENTONCES…», «DONDE…». |
| **ASD-STE100** | *Simplified Technical English*. BMad aplica sus reglas de claridad de forma pragmática: voz activa con actor, una obligación por frase, frases de 25 palabras como máximo, sin calificativos vagos ni sinónimos. |
| **OKR** | *Objectives and Key Results*: objetivo en una frase más resultados clave medibles. En BMad, escalonados en tres bandas. |
| ***Passable* / *Good* / *Excellent*** | Bandas de un OKR: mínimo para salir (por debajo se detiene o revierte), meta de la entrega y aspiración de largo plazo. |
| **Métrica de contrapeso** | Métrica que impide cumplir un OKR de forma tramposa (*counter-metric*). |
| **GWT** | *Given/When/Then*: formato anterior de criterios de aceptación; sigue siendo válido en historias antiguas. |
| **ADR** | *Architecture Decision Record*: registro breve de una decisión de arquitectura (`adr-<slug>.md`). |
| **RFC** | Diseño de solución propuesto para discusión (plantilla `solution-design`). |
| **PRD** | *Product Requirements Document*: contrato de producto de un nivel del árbol (`prd-program`, `prd`, `prd-epic`). |
| **PRFAQ** | Comunicado de prensa y preguntas frecuentes al estilo *Working Backwards*, para probar si una idea merece construirse. |
| **BRD** | *Business Requirements Document*: requisitos de negocio cuando la aprobación del negocio va separada de la entrega. |
| **SRS** | *Software Requirements Specification*: línea base regulada o contratada. |
| **SOT** | *Source of Truth*: el archivo contenedor de cada nivel (`initiative-*.md`, `epic-*.md`) que mantiene Sofia como fuente de verdad. |
| **MVP** | Producto mínimo viable. |
| **BFF** | *Backend for Frontend*: servidor que hace el login en nombre del navegador, guarda los tokens y solo le entrega una cookie de sesión. Aquí vive en `Agendamiento.Gateway` (AD-2). |
| **JWE** | *JSON Web Encryption*: cifrado de la carga útil de una solicitud o respuesta, además de TLS. Aquí, entre las aplicaciones y el Gateway (AD-4). |
| **CSFLE** | *Client-Side Field Level Encryption*: el backend cifra cada campo sensible antes de escribirlo en MongoDB, y la base nunca ve el valor (AD-8). |
| **Secreto de arranque** | Secreto que un contenedor de terceros necesita antes de que funcione el servicio de secretos, como la clave de cifrado de Infisical. Vive en archivos locales que Git ignora (AD-9). |
| **Outbox** (bandeja de salida) | Patrón que guarda el mensaje por enviar en la misma transacción que el cambio, y un proceso aparte lo envía después. Evita citas sin correo y correos sin cita (AD-11). |

## El árbol de trabajo

| Término | Significado |
|---|---|
| **Árbol de intención y especificación** (*Intent-Spec Tree*) | Estructura única y fractal donde vive todo el trabajo planificado: programa → iniciativa → épica → historia. |
| **Altitud** | Nivel del árbol. 0 programa (opcional), 1 iniciativa, 2 épica, 3 historia. |
| **Programa** | Varias iniciativas bajo un mismo objetivo. Carpeta `program-<slug>/`. |
| **Iniciativa** | Dos o más capacidades acopladas que comparten resultados, invariantes o sustantivos. Carpeta `initiative-<slug>/`. |
| **Épica** | Una capacidad cohesiva y entregable, del tamaño de una persona o pareja por una semana aproximadamente. Carpeta `epic-<slug>/`. |
| **Historia** | Unidad de verificación: un recorrido de punta a punta que una persona revisa en una sesión. |
| **Historia gruesa** (*chunky story*) | Historia vertical por recorrido, en lugar de tickets horizontales por capa (esquema, API, botón). |
| **Historia refinada** (*Refined Story*) | `story-<slug>.md`: requisitos EARS atómicos, invariantes que aplican y cómo se verifica. |
| **Entrada** (*entry*) | Línea de `tickets.toml`: una o dos frases de resultado más sus campos de trazabilidad. |
| **Columna** (*spine*) | Documento delgado del nivel padre que fija solo las costuras entre hijos. |
| **Costura** (*seam*) | Punto donde dos épicas o sistemas se tocan y podrían construirse de forma incompatible. |
| **Radio de impacto** (*blast radius*) | Alcance de lo que se rompe si algo cambia. Decide en qué nivel se documenta cada detalle. |
| **Prueba de acoplamiento** | Regla para ubicar un detalle: si afecta a varios hijos, va en el padre; si afecta a uno, baja al hijo. |
| **Reservado para esta épica** (*Saved for this epic*, *Seed Lot*) | Detalles de una sola épica que diste mientras se escribía el nivel padre, guardados en tus palabras para su Epic Inception. |
| **Epic Inception** | Ceremonia de traspaso de producto a ingeniería: se refinan los requisitos, el `Done when` y las historias de una épica justo antes de construirla. |
| ***Mini-Spine*** | Encabezado automático que genera una épica independiente (sin iniciativa) para fijar lo que normalmente heredaría del padre. |
| **Spec rápida** | `spec-<slug>.md` breve que redacta Amelia cuando recibe texto libre sin ticket, antes de escribir código. Reemplaza al «preámbulo de 60 segundos» de `bmad-build`. |
| **Promoción** | Mover una épica dentro de una iniciativa (o una iniciativa dentro de un programa) cuando aparece acoplamiento, sin rehacer trabajo. |
| **Iniciativa activa** (`active_initiative`) | La iniciativa sobre la que trabajan los agentes. Se guarda por máquina en `_bmad/custom/config.user.toml`. |
| **Backlog** | `_bmad-output/backlog/`: historias sueltas que no pertenecen a ninguna épica. |
| **Greenfield / brownfield** | Producto nuevo (este proyecto) frente a uno con código existente; cambia por dónde se empieza. |

## Documentos y plantillas

| Término | Significado |
|---|---|
| **Plantilla** (*template*) | Estructura de un documento con secciones, guía, criterio de terminado y rúbrica. La usa `bmad-facilitate`. |
| **Rúbrica** | Lista de criterios con la que se revisa un documento al cerrarlo. |
| **`Done when`** | Criterio de terminado: de una sección de plantilla, de una épica o de una historia. |
| **Exclusiones** (*non-goals*) | Lo que el trabajo no hará, para que ninguna épica lo agregue por cercanía. |
| **Sustantivos compartidos** (*shared nouns*) | Términos del dominio que tocan varias épicas (paciente, franja, cita), con sus estados y su sistema de registro. |
| **Matriz de capacidades** (*Capabilities Matrix*) | Tabla del PRD de iniciativa que asigna cada `CAP-N` a sus épicas y a los OKR que mueve. |
| **Mapa de épicas** | Sección del PRD con las épicas esbozadas en 3 a 5 líneas, que Sofia adopta tal cual. |
| **`DESIGN.md`** | Contrato visual de Sally: tokens, componentes compartidos, marca. |
| **`EXPERIENCE.md`** | Contrato de experiencia de Sally: arquitectura de la información, flujos y estados de pantalla. |
| **`BRAND.md`** | Identidad de marca (plantilla `brand-identity`). |
| ***arch-spine*** (columna de arquitectura) | Arquitectura base de una iniciativa (Winston): stack, límites, decisiones `AD-n`, ambientes, índice de contratos y mapa de capacidades. Solo fija las costuras entre épicas. |
| **`Binds` / `Prevents` / `Rule` / `Why`** | Etiquetas de cada decisión `AD-n`: a qué épicas obliga, qué incompatibilidad evita, sus reglas verificables y su porqué. Quedan en inglés porque la plantilla y la revisión las buscan por ese nombre. |
| **Radar de acoplamiento** | Sección del *arch-spine* que revisa las notas «Reservado para esta épica» del PRD y sube a la columna las que afectan a varias épicas. |
| **`contract.yaml`** | Contrato técnico de una épica (cargas útiles, esquemas) que produce `arch-epic`. |
| **Índice de contratos** (*Contract Index*) | Lista de contratos técnicos compartidos en `arch-spine`. |
| **Vista HTML** | Versión para lectores de un documento final, generada al cerrar. El `.md` sigue siendo la fuente. |

## Archivos y campos

| Término | Significado |
|---|---|
| `_bmad-output/` | Carpeta de salida: planificación, tickets y documentos (`core.output_folder`). |
| `tickets/tickets.toml` | Lista de entradas hijas de un contenedor (épicas de una iniciativa, historias de una épica). |
| `verify` | Campo de una entrada: cómo se comprueba que está terminada. |
| `covers` | Campo de una entrada: qué IDs del padre cubre (`CAP-N`, `E0X-REQ-xx`). |
| `okrs` / `invariants` | Campos de una entrada: qué OKR mueve y qué invariantes la obligan. |
| `context:` | Rutas de archivos que el agente de construcción debe leer (maquetas, contratos, secciones de `EXPERIENCE.md`). |
| `sources:` | Entradas que un documento ya destiló; los agentes no las vuelven a leer. |
| `companions:` | Documentos acompañantes de un contenedor (PRD, UX, arquitectura) que heredan los niveles inferiores. |
| `parent:` | Contenedor padre de un ticket; Amelia sube por esa cadena. |
| `.memlog.md` | Registro de decisiones de Sofia, de solo agregar: autoridad sobre decisiones e IDs. |
| `<historia>-result.md` | Archivo de resultado que Amelia deja junto al ticket: estado, evidencia de verificación y decisiones (`Ruling:`). Reemplaza a `story-<slug>-plan.md` de `bmad-build`. |
| `epic-<slug>-retrospective.md` | Resultado de `bmad-retrospective` al cerrar una épica. |
| `deferred-work.md` | Problemas encontrados de paso que se difieren en lugar de corregirse. |
| `AGENTS.md` | Instrucciones breves del repositorio para cualquier agente: políticas, comandos y problemas conocidos. |
| `_bmad/custom/` | Personalizaciones del equipo y personales, sin tocar lo instalado (ver [Personalizar BMad](personalizacion.md)). |
| `rules.toml` | Reglas del equipo que aplican a varias skills a la vez; `rules.user.toml` es la versión personal. |
| `tickets.py trace` | Comprobación de trazabilidad: requisitos cubiertos, OKR mapeados, invariantes reclamadas, rutas válidas. |
| `spec_lint.py` | Linter orientativo de EARS y claridad. Solo entiende inglés. |

## Estados y marcas

| Término | Significado |
|---|---|
| `status: draft` / `final` | Estado de un documento facilitado: borrador mientras se trabaja, final al cerrar. |
| `refined: false` | Épica esbozada que todavía no pasó por su Epic Inception. |
| `refine = true` | Historia que se detallará al tomarla, no en la Epic Inception. |
| `built` | Historia construida y revisada por Amelia, pendiente de aceptación. |
| `done` | Aceptado por una persona o el orquestador. |
| `dropped` | Descartado; no cuenta como pendiente. |
| `[ASSUMPTION: …]` | Inferencia del agente sin tu confirmación. Se revisa antes de cerrar. |
| `Decision:` / `Dropped:` | Líneas fechadas en las notas de un ticket que registran una decisión o un descarte. |
| **Modos** | `freeform`, `step-by-step`, `fast` y `headless`: ritmo de facilitación de un documento. |
| **Profundidad de revisión** | `none`, `low`, `medium` (por defecto) y `high` (cuatro revisiones en paralelo) en Amelia y en `bmad-code-review`. |
| **REPLAN** | Modo de Sofia para cambios a mitad de camino («esto cambió, ¿y ahora qué?»). |

## Agentes y skills

| Nombre | Skill | En una línea |
|---|---|---|
| BMad Agent | `bmad` | Instalación, estado, actualizaciones, iniciativa activa y qué sigue. |
| Mary | `bmad-agent-analyst` | Descubrimiento previo: brief, PRFAQ, oportunidad, caso de negocio. |
| John | `bmad-agent-pm` | PRD de programa, iniciativa y épica. |
| Sally | `bmad-agent-ux-designer` | `DESIGN.md`, `EXPERIENCE.md`, marca, sitios y auditorías de UI. |
| Winston | `bmad-agent-architect` | Columnas y diseños técnicos, ADR, evaluaciones y revisiones de seguridad. |
| Sofia | `bmad-agent-po` | Árbol de tickets: contenedores, cortes, historias, tablero y replanificación. |
| Amelia | `bmad-agent-dev` | Construye historias o épicas, depura, refactoriza, simplifica y escribe pruebas de API y de extremo a extremo. Reemplaza a `bmad-build` y `bmad-qa-generate-e2e-tests` desde 7.3.0. |
| — | `bmad-code-review` | Revisión independiente de un PR, rama, commit o ticket. |
| — | `bmad-walkthrough` | Recorrido guiado de código para que una persona lo entienda y apruebe. |
| — | `bmad-retrospective` | Revisión de una épica terminada contra su `Done when`. |
| — | `bmad-facilitate` | Motor que coacha cualquier documento desde una plantilla. |
| — | `bmad-project-context` | Crea y mantiene el bloque de `AGENTS.md`. |
| — | `bmad-review` | Lentes de revisión independientes sobre un diff o un documento. |
| — | `bmad-customize` | Personalizaciones en `_bmad/custom/`. |
