# Fase 0 — Fundamentos: los patrones que siguen todos los agentes

Lee esto antes de abrir el primer agente. BMad Method no es una colección de prompts sueltos: cada agente aplica los mismos patrones para decidir **qué documento escribir, a qué nivel, con qué formato y quién lo usa después**. Si entiendes estos patrones, entiendes por qué John no te pide el detalle de un formulario, por qué Sofia copia IDs al pie de la letra o por qué Amelia se niega a seguir sin un criterio de éxito.

Los términos y siglas (EARS, OKR, INV, OQ, CAP…) están en el [glosario](glosario.md).

Fuente: la ayuda que trae cada módulo instalado (versión 7.2.0). Puedes consultarla en cualquier momento pidiéndole a `/bmad` un tema, por ejemplo «explícame las altitudes».

## Contenido

- [1. Documentación como especificación (SDD)](#1-documentación-como-especificación-sdd)
- [2. El árbol de altitudes](#2-el-árbol-de-altitudes)
- [3. La prueba de acoplamiento: qué va en cada nivel](#3-la-prueba-de-acoplamiento-qué-va-en-cada-nivel)
- [4. Refinar justo a tiempo: la Epic Inception](#4-refinar-justo-a-tiempo-la-epic-inception)
- [5. Patrones de redacción de requisitos](#5-patrones-de-redacción-de-requisitos)
- [6. IDs estables y trazabilidad](#6-ids-estables-y-trazabilidad)
- [7. Facilitación con plantillas](#7-facilitación-con-plantillas)
- [8. Un agente por disciplina, un chat por agente](#8-un-agente-por-disciplina-un-chat-por-agente)
- [9. Patrones de diseño (UX)](#9-patrones-de-diseño-ux)
- [10. Patrones de arquitectura](#10-patrones-de-arquitectura)
- [11. Patrones de desarrollo](#11-patrones-de-desarrollo)
- [12. Patrones de validación](#12-patrones-de-validación)
- [13. Cambios a mitad de camino](#13-cambios-a-mitad-de-camino)
- [14. Higiene del repositorio y de los artefactos](#14-higiene-del-repositorio-y-de-los-artefactos)

## 1. Documentación como especificación (SDD)

**Spec-Driven Development (SDD)** significa escribir la intención antes del código, para que el agente que programa trabaje contra restricciones acordadas en lugar de adivinar. La versión ingenua de SDD fracasa: generar de entrada especificaciones gigantes de todas las capacidades futuras es una **cascada con IA** (*AI waterfall*), y esos documentos quedan obsoletos antes de usarse.

BMad aplica un **ciclo de vida iterativo** (*AI SDLC*):

1. Aclara solo lo necesario, en el nivel más bajo que contenga el trabajo.
2. Verifica los supuestos contra la realidad (el código, la documentación vigente).
3. Deja el detalle de los niveles inferiores para cuando toque construirlos.

**En BMad, una *spec* no es un `spec.md` monolítico.** Es el artefacto estructurado más pequeño que contiene el alcance de un cambio en su nivel: una historia, una épica con su PRD de épica, o una iniciativa con su PRD. La spec vive en archivos Markdown versionados en `_bmad-output/`, no en la conversación.

**Consecuencia práctica:** no todo necesita un PRD. Un error tipográfico se corrige directamente; una historia acotada va directo a Amelia (`/bmad-agent-dev`); solo cuando dos o más capacidades comparten sustantivos, estados o dependencias hace falta una iniciativa activa.

## 2. El árbol de altitudes

BMad organiza el trabajo en un único **árbol de intención y especificación** (*Intent-Spec Tree*) con niveles llamados **altitudes**. Cada nivel superior solo gestiona las costuras (*seams*) entre sus hijos directos.

| Altitud | Horizonte | Spec de producto | Spec de UX | Spec de arquitectura |
|---|---|---|---|---|
| **0. Programa** (opcional) | Entre iniciativas | Resultado, OKR escalonados, reglas comunes y mapa `INIT-01…` (`prd-program`) | Estándares compartidos de marca o sistema | `arch-enterprise`, solo si hay costuras entre dominios |
| **1. Iniciativa** (columna delgada) | Al inicio | Problema, exclusiones, `OKR-N`, `INV-N`, sustantivos compartidos y matriz de capacidades `CAP-N` (`prd`) | Sistema de UX (`ux-system`): `DESIGN.md` y `EXPERIENCE.md` | Columna del sistema (`arch-spine`): stack, costuras, autenticación, telemetría, índice de contratos |
| **2. Épica** | Justo a tiempo | Requisitos EARS atómicos `E0X-REQ-xx`, banda de OKR objetivo y mapa de historias (`prd-epic`) | UX de la épica (`ux-epic`): flujos, estados, textos, maquetas | Diseño técnico (`arch-epic`): migraciones, cargas útiles, flujos de estado y `contract.yaml` |
| **3. Historia** (unidad de verificación) | Al refinar la épica o al tomarla | Cláusulas EARS que citan `E0X-REQ-xx`, `INV-N` y `OKR-N` | Sección concreta de `EXPERIENCE.md` y maquetas en `context:` | Plan de construcción efímero (`story-<slug>-plan.md`) |

**Elige el nivel por el trabajo, nunca por el tamaño del equipo ni por el tiempo.** Empieza por el nivel más bajo que contenga el trabajo; si aparece un acoplamiento oculto, se promueve anidando (una épica pasa a vivir dentro de una iniciativa) sin rehacer nada.

En este proyecto: el brief está fuera del árbol (es análisis previo), el PRD está en la altitud 1 (`initiative-agendamiento-citas/`) y las épicas E01–E07 serán altitud 2.

## 3. La prueba de acoplamiento: qué va en cada nivel

En lugar de separar «qué» y «cómo», BMad ordena cada detalle por su **radio de impacto** (*blast radius*): ¿a cuántos hijos afecta si cambia?

| Dimensión | Se queda en el nivel padre | Baja a la épica o a la historia |
|---|---|---|
| **Regla de producto** | Capacidad `CAP-N`, invariante `INV-N`, OKR y cómo se mide | Reglas EARS detalladas, filtros, mensajes, reintentos, casos vacíos y de error |
| **Contrato de UX** | Tokens visuales de `DESIGN.md`, navegación, componentes compartidos, piso de accesibilidad | Flujos por pantalla, textos de campos, maquetas HTML |
| **Arquitectura** | Límites de servicios, dueño de cada entidad, autenticación, auditoría, índice de contratos | Columnas de tablas, cargas útiles exactas, árbol de estado de componentes |

Cuando das un detalle que pertenece a una sola épica, el agente no lo descarta ni lo expande en el nivel padre: lo guarda en tus palabras bajo «Reservado para esta épica» (*Saved for this epic*). Así no se pierde y no engorda el PRD.

## 4. Refinar justo a tiempo: la Epic Inception

Cuando la IA acelera la escritura de código, el cuello de botella pasa a ser la claridad de los requisitos, la alineación del diseño y la revisión. Por eso:

- **La épica es la unidad de entrega**, del tamaño de una roca grande: una capacidad completa y entregable, de aproximadamente una semana para una persona o una pareja, con fronteras de código que no se pisan.
- **Las historias son gruesas** (*chunky*): recorridos de punta a punta que una persona verifica en una sesión, nunca diez tickets horizontales para esquema, API y botón.
- **Las épicas futuras quedan delgadas** (`refined: false`) hasta su **Epic Inception**: la ceremonia en la que producto, diseño e ingeniería acuerdan los requisitos EARS, las invariantes que aplican, el criterio de terminado (`Done when`) y la lista de historias.

| Momento | Quién decide | Qué se produce |
|---|---|---|
| Antes de la Epic Inception | John (producto), Sally (diseño) y los interesados | PRD, `ux-system` y `arch-spine` delgados, con OKR, invariantes, capacidades y épicas esbozadas |
| En la Epic Inception | Producto, diseño (si hay interfaz) e ingeniería, con Sofia | `prd-epic`, `ux-epic`, `arch-epic` cuando hacen falta, y las historias aprobadas |
| Después | La persona o pareja dueña de la épica | Construcción historia por historia, revisión y retrospectiva |

## 5. Patrones de redacción de requisitos

Los agentes aplican tres estándares a los requisitos y a las invariantes. Los documentos narrativos (brief, PRFAQ, pitch) conservan una voz natural y quedan fuera.

### EARS: seis patrones de frase

**EARS** (*Easy Approach to Requirements Syntax*) obliga a escribir cada requisito normativo con una de seis estructuras. En este proyecto se escriben en español:

| Patrón | Cuándo se usa | Forma |
|---|---|---|
| Ubicuo | Siempre se cumple | «El <actor> deberá <respuesta>». |
| Por evento | Ante un disparador | «CUANDO <evento>, el <actor> deberá <respuesta>». |
| Por estado | Mientras dura una condición | «MIENTRAS <estado>, el <actor> deberá <respuesta>». |
| No deseado | Errores, fallas, conflictos, límites | «SI <condición>, ENTONCES el <actor> deberá <respuesta>». |
| Opcional | Si la función está incluida | «DONDE <función incluida>, el <actor> deberá <respuesta>». |
| Complejo | Combinación de los anteriores | «MIENTRAS…, CUANDO…, el <actor> deberá…». |

Ejemplo real del PRD, INV-2: «SI llegan varias solicitudes de reserva para la misma franja, incluso simultáneas, ENTONCES el backend deberá confirmar una sola cita en esa franja».

### ASD-STE100 pragmático: reglas de claridad

Tomadas del inglés técnico simplificado, pero aplicables en cualquier idioma:

- **Una palabra, un significado:** usa los sustantivos compartidos tal cual, sin sinónimos («franja» siempre es «franja»).
- **Voz activa con actor explícito:** nombra quién actúa («el backend deberá rechazar»), no «deberá ser rechazado».
- **Una obligación por frase:** nunca encadenes dos «deberá» ni juntes respuestas distintas con «y».
- **Frases cortas:** 25 palabras como máximo en especificaciones y 20 en pasos de procedimiento.
- **Verbos directos:** «validar el token», no «realizar la validación del token».
- **Límites medibles:** prohibidos «rápido», «robusto», «intuitivo», «adecuadamente», «etc.».
- **Referencias explícitas:** evita «esto», «lo anterior» o «él» cuando hay varios sustantivos en juego.

### OKR escalonados e invariantes binarias

Dos formas distintas de expresar lo que el producto debe cumplir:

- **Invariante (`INV-N`):** regla que se cumple o no, sin término medio, y que heredan todas las épicas (aislamiento, permisos por rol, auditoría). Si algo puede salir mejor o peor, no es invariante.
- **OKR escalonado (`OKR-N`):** resultado graduable con tres bandas: *Passable* (mínimo para salir; por debajo se detiene o revierte), *Good* (meta de esta entrega) y *Excellent* (aspiración de largo plazo que indica dónde dejar margen en el diseño). Cada resultado clave debe decir cómo se mide en producción; si nadie puede medirlo, se elimina o pasa a pregunta abierta.
- **Métrica de contrapeso:** vigila que un OKR no se cumpla de forma tramposa (en este proyecto, las pruebas inestables vigilan la cobertura).

Cuando una cualidad graduable también necesita un piso obligatorio, la invariante cita al OKR y toma su banda *Passable*, para que cada número viva en un solo lugar.

## 6. IDs estables y trazabilidad

Todo lo que otro documento vaya a citar recibe un **ID estable**: prefijo corto en mayúsculas, guion y número, acompañado de un nombre corto en negrita (`**INV-1 — Solo pacientes con ficha:**`). Las reglas:

- **Los IDs viajan al pie de la letra.** Sofia copia los IDs del PRD a los tickets sin renombrarlos; Amelia los copia al archivo de resultado; la revisión de código y la retrospectiva verifican contra ellos.
- **Nunca se reutiliza un ID** para otra cosa, y los nuevos continúan la numeración del prefijo.
- **Cada nivel tiene sus prefijos.** El PRD de iniciativa prohíbe `FR` y `REQ`, porque los requisitos detallados pertenecen a la épica (`E0X-REQ-xx`).

La cadena completa se puede comprobar con herramientas:

```mermaid
flowchart LR
    PRD["PRD de iniciativa<br/>OKR · INV · CAP · E01"] --> EP["Épica<br/>E01-REQ-xx"]
    EP --> H["Historia<br/>cláusulas EARS<br/>que citan REQ, INV, OKR"]
    H --> PL["Plan de construcción<br/>IDs congelados"]
    PL --> CR["Revisión y retrospectiva<br/>verifican contra los IDs"]
```

- `tickets.py trace <carpeta>` revisa la cobertura de requisitos, el mapeo de OKR, las invariantes reclamadas, las rutas de `context:` y los enlaces a planes.
- `spec_lint.py` señala, solo como aviso, faltas de EARS y de claridad. Limitación: solo entiende títulos y palabras clave en inglés (ver los problemas conocidos de la [fase 2](02-planificacion-prd.md#problemas-conocidos)).

## 7. Facilitación con plantillas

Casi todos los documentos (brief, PRD, arquitectura, UX) los produce un mismo motor, `bmad-facilitate`, siguiendo una **plantilla** con secciones, guía de redacción, criterio de terminado y rúbrica de revisión. El agente que te atiende (Mary, John, Winston, Sally) le pone su perspectiva.

- **El agente coacha, no redacta por ti.** Te hace preguntas, presiona las afirmaciones débiles y te ofrece opciones para reaccionar, pero toda decisión de producto es tuya. Lo que infiere sin tu confirmación queda marcado `[ASSUMPTION: …]` hasta que lo confirmes.
- **Modos:** `freeform` (conversación libre, por defecto), `step-by-step` (sección por sección con contador), `fast` (borrador completo con supuestos marcados para revisar después) y `headless` (sin preguntas, para automatizar). Puedes cambiar de modo o pedir que cierre en cualquier momento.
- **El documento es el único estado.** Una sesión interrumpida se retoma en un chat nuevo leyendo el archivo.
- **Cierre:** chequeo de estructura, revisión según lo que está en juego, tu lectura final, estado `final` y una vista HTML para lectores.
- **Tres intenciones:** crear, actualizar (como hicimos al pasar el PRD a la plantilla 1.5.0) y validar en solo lectura.
- **Personalización sin tocar lo instalado:** las plantillas, las skills y las reglas comunes se ajustan en `_bmad/custom/` con `bmad-customize` (ver [Personalizar BMad](personalizacion.md)).

## 8. Un agente por disciplina, un chat por agente

Cada artefacto tiene **un solo agente dueño**, para que las specs de distintos niveles nunca entren en conflicto en silencio. Una misma persona puede ponerse varios sombreros: los roles son lentes de contexto, no puestos de trabajo.

| Agente | Skill | Disciplina | Produce |
|---|---|---|---|
| **Mary**, analista | `bmad-agent-analyst` | Descubrimiento previo al compromiso | `brief`, `prfaq`, `opportunity`, `business-case`, `narrative`, `brd` |
| **John**, product manager | `bmad-agent-pm` | Contratos de producto | `prd-program`, `prd`, `prd-epic`, `srs`, `pitch`, `launch`, `prototype-plan` |
| **Sally**, diseñadora UX | `bmad-agent-ux-designer` | Experiencia y diseño | `DESIGN.md`, `EXPERIENCE.md`, `BRAND.md`, maquetas, auditorías de UI |
| **Winston**, arquitecto | `bmad-agent-architect` | Costuras técnicas | `arch-enterprise`, `arch-spine`, `arch-epic` y `contract.yaml`, RFC, ADR, revisiones de seguridad |
| **Sofia**, product owner | `bmad-agent-po` | El árbol de tickets | Contenedores de iniciativa y épica, `tickets.toml`, historias refinadas, replanificación |
| **Amelia**, desarrolladora | `bmad-agent-dev` | Construcción | Construye, depura, refactoriza, simplifica y escribe pruebas; orquesta épicas completas con subagentes |

**Por qué agentes separados y no un orquestador único:** cada sesión mantiene el contexto enfocado en la rúbrica de una disciplina (descubrimiento, arquitectura, verificación) en lugar de mezclar objetivos en un prompt largo. Por eso la regla es **un chat nuevo por especialista**: Sofia nunca hace el trabajo de John, Sally o Winston dentro de su sesión; los llama en un chat aparte.

Las puertas de aprobación siguen el mismo orden: veredicto del PRFAQ de Mary → validación del PRD de John → revisión de la columna de arquitectura de Winston → aprobación del corte de historias en la Epic Inception con Sofia → veredicto de la retrospectiva.

## 9. Patrones de diseño (UX)

Sally trabaja con dos contratos que leen los agentes de construcción:

- **`DESIGN.md`:** tokens visuales (colores, tipografía, espaciado), componentes compartidos y reglas de marca.
- **`EXPERIENCE.md`:** arquitectura de la información, flujos y estados de cada pantalla.

Patrones que aplica:

- **Sistema a nivel de iniciativa, detalle a nivel de épica.** `ux-system` fija lo compartido; `ux-epic` define flujos, estados, textos y maquetas de una épica, heredando `DESIGN.md`.
- **No construir bibliotecas especulativas.** Elige una de cuatro posturas: sin sistema (prototipos desechables), crecimiento orgánico (extraer patrones solo cuando las pantallas reales los repiten), diferencias sobre una biblioteca existente (shadcn, MUI, Tailwind) o heredar el `DESIGN.md` de la organización.
- **Estados completos antes de entregar:** vacío, cargando, error y sin permiso, resueltos antes de pasar a construcción. WCAG formal es opcional por proyecto.
- **Pruebas de usabilidad por objetivos:** 3 a 5 tareas que describen la meta del usuario, nunca la secuencia de clics.
- **Puentes con herramientas externas:** Google Stitch, Claude Design, Figma, Penpot y v0, en ambos sentidos, siempre destilados a `DESIGN.md` y `EXPERIENCE.md`.

Amelia carga esos contratos automáticamente porque recorre la cadena historia → épica → iniciativa y lee los `companions:` de cada nivel.

## 10. Patrones de arquitectura

Winston aplica tres principios:

- **Fijar solo las costuras reales.** Decide lo que dos personas podrían construir de forma incompatible (límites de servicio, dueño de cada entidad, autenticación, auditoría, contratos) y deja la estructura de archivos y las cargas útiles de una sola historia para `arch-epic` o para Amelia.
- **Realidad verificada.** Revisa el código existente y la documentación vigente de cada herramienta antes de recomendar; si habla de memoria, lo dice.
- **Escalar a la carga real.** Elige tecnología aburrida que encaje con lo que está en juego y verifica cada decisión de arquitectura (`AD-n`) contra los límites numéricos de los OKR y contra las invariantes.

Artefactos por nivel: `arch-spine` (iniciativa: stack, costuras, autenticación, telemetría, índice de contratos), `arch-epic` (épica: migraciones, cargas útiles, flujos de estado y `contract.yaml`) y documentos independientes como el ADR (`decision-record`), la evaluación tecnológica, el diseño de API o la revisión de seguridad.

En este proyecto, la arquitectura además debe respetar la [arquitectura de referencia](<../estandares/Arquitectura de referencia — Clean Architecture en .NET.md>) de la organización (tres proyectos por servicio y prueba NetArchTest). El recorrido completo con Winston está en la [fase 3](03-arquitectura-spine.md).

Dos lecciones de la columna de este proyecto:

- **Las versiones se verifican con herramientas, no de memoria.** Winston propuso MongoDB 8.3 y, al consultar la documentación vigente, la corrigió a 8.0, la línea estable autoalojada. Pide siempre la fecha de verificación del stack.
- **Los ambientes se preparan antes de desarrollar.** Keycloak, el servicio de secretos, la base con TLS y los certificados quedan como una decisión propia (AD-17) con una lista de pasos verificables. Así la primera historia de producto no carga con la infraestructura.

## 11. Patrones de desarrollo

Amelia (`/bmad-agent-dev`) entrega **una historia acotada por sesión** con su capacidad *BUILD*: lee la historia, implementa, verifica, revisa y hace commit local (nunca push). Desde BMad 7.3.0 reemplaza a `bmad-build`, que quedó obsoleta. Para una épica completa usa *ORCHESTRATE*, que reparte el trabajo entre subagentes.

- **Contrato congelado.** Los archivos de ticket y de spec no se editan. Si el código demuestra que la spec está mal, Amelia se detiene y te lo señala en lugar de cambiarla en silencio.
- **Contexto heredado.** Lee la historia y los documentos de `context:`, `references:`, `companions:` y `sources:` (`DESIGN.md`, maquetas, contratos de arquitectura).
- **Sin ticket, spec rápida.** Si le das texto libre, primero redacta un `spec-<slug>.md` breve y lo confirma contigo antes de escribir código.
- **Tamaño de sesión:** alrededor de 500 líneas cambiadas sin contar pruebas. Si es más, se dividen los objetivos independientes en lugar de dejar piezas a medio conectar.
- **Pruebas en la misma sesión:** las pruebas de comportamiento se escriben mientras se construye, en cortes verticales pequeños.
- **Archivo de resultado:** deja `<historia>-result.md` junto al ticket, con la evidencia de verificación y las decisiones menores (`Ruling:`).
- **Estados del ticket:** `built` lo marca Amelia; `done` lo marcas tú o el orquestador después de aceptar.
- **Trabajo diferido:** los problemas preexistentes que encuentra se anotan en `deferred-work.md` en lugar de arreglarse de paso.

## 12. Patrones de validación

| Quién revisa | Qué cubre | Quién conduce | Qué corrige |
|---|---|---|---|
| Revisión dentro de Amelia | El cambio recién construido | Agentes | Los hallazgos claros, por sí misma |
| `bmad-code-review` | Cualquier PR, rama, commit o ticket terminado | Agentes | Lo que tú elijas |
| `bmad-walkthrough` | Un commit, PR, archivo o carpeta | Una persona, guiada | Nada, salvo que lo pidas |
| Sally (`ux-audit`) | Una interfaz existente | Sally | Propone cortes acotados para Amelia |
| Amelia (*TEST*) | Pruebas de API y de extremo a extremo de lo que ya funciona | Agentes | Agrega pruebas trazadas a los IDs |
| `bmad-retrospective` | La épica terminada contra su `Done when` | Agentes | Propone acciones y ADR |

- **Profundidad de la revisión de Amelia:** `none` (solo los checks del repositorio), `low` (dos pasadas en la misma sesión), `medium` (por defecto: revisión independiente en dos pasadas, escalada según el riesgo) y `high` (cuatro revisiones en paralelo, verificación de las correcciones y un barrido final de huecos).
- **Cuándo parar:** cuando los hallazgos son casos menores. Si una tercera pasada sigue encontrando problemas reales, el defecto está en la spec o en reglas inconsistentes del repositorio: corrígelos allí en lugar de repetir revisiones.
- Este proyecto no usa el módulo TEA; las pruebas se cubren con estas skills (ver [Pruebas en el proyecto](pruebas.md)).

## 13. Cambios a mitad de camino

Cuando algo cambia o un ticket se bloquea, **la puerta de entrada única es Sofia en modo replanificación** (*REPLAN*, «esto cambió, ¿y ahora qué?»):

1. Sofia mide el radio de impacto sobre historias, otras épicas y documentos acompañantes.
2. Resuelve en una pasada lo que está contenido en el árbol de tickets.
3. Solo si se invalida un contrato, deriva a John (producto), Sally (UX) o Winston (arquitectura) con un encargo concreto, en chats separados.
4. Recorta, rehace o descarta las historias no empezadas, nunca reescribe planes ya construidos, y registra una decisión fechada (`Decision:`).

No parches historias futuras a mano: pierdes la trazabilidad.

## 14. Higiene del repositorio y de los artefactos

Los agentes imitan el código que tienen delante: patrones inconsistentes, archivos enormes y documentación inflada degradan cada sesión.

- **`AGENTS.md` breve:** solo políticas, comandos no obvios y problemas conocidos. Lo mantiene `bmad-project-context`.
- **Consistencia:** una misma preocupación implementada de tres formas hace que los agentes elijan al azar.
- **Pruebas de API y de extremo a extremo** para que los agentes cambien con confianza.
- **Archivos pequeños y ADR cortos** para lo que el código no explica.
- **Refactorización al cerrar cada épica**, guiada por la retrospectiva, como un cambio propio de Amelia (capacidad *REFACTOR*).
- **Cierre ordenado:** retrospectiva, hallazgos atendidos y Sofia cierra la épica. Los planes de historias terminadas se conservan: borrarlos convierte trabajo hecho en trabajo pendiente.
- **Archivar lo cerrado** en `_bmad-output/.archive/` para que los agentes no carguen historia vieja.
- **Revisar `deferred-work.md`** en cada frontera de épica: lo real pasa al backlog con Sofia y el ruido se descarta.
