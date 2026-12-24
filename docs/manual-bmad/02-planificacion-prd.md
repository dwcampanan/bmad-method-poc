# Fase 2 — Requerimientos: el PRD de la iniciativa con John

> **Estado:** sesión con John terminada el 2026-12-02. El PRD resultante está en [`_bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/`](../../_bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md).

El brief dice *por qué* construir el producto y qué entra en la primera versión. El **PRD** (Product Requirements Document) lo convierte en un contrato de producto que los demás agentes pueden usar: Winston diseña la arquitectura sobre él, Sally la experiencia y Sofia lo divide en épicas e historias. Lo facilita John, el Product Manager (`/bmad-agent-pm`), con el motor `bmad-facilitate`.

## Antes de empezar: ¿iniciativa, épica o historia?

BMad organiza el trabajo en un árbol de niveles («altitudes») y pide trabajar en el **nivel más bajo que contenga todo el impacto del cambio**:

| Nivel | Cuándo usarlo | Documento de John |
|---|---|---|
| Historia | Un cambio acotado que cabe en una sola entrega | Ninguno: se va directo a Amelia (`/bmad-agent-dev`) |
| Épica (`epic-*`) | Una sola capacidad coherente, con varias historias | PRD de épica (`prd-epic`) |
| **Iniciativa** (`initiative-*`) | **Dos o más capacidades que dependen entre sí** | **PRD de iniciativa (`prd`)** |
| Programa (`program-*`) | Varias iniciativas bajo un mismo objetivo | PRD de programa (`prd-program`) |

**En este caso es una iniciativa.** La primera versión del brief tiene capacidades acopladas: la lista de pacientes con ficha condiciona el registro y el agendamiento de la recepcionista, y la configuración de la agenda condiciona las franjas que se pueden reservar. Ninguna se entrega sola.

Si dudas, empieza por el nivel más bajo: BMad permite promover una épica a iniciativa (anidándola) sin rehacer el trabajo.

## Qué contiene un PRD de iniciativa (y qué no)

Esto sorprende al principio: **el PRD de iniciativa es delgado y no lleva requisitos funcionales detallados.** Solo fija lo que cruza entre épicas:

- El problema y lo que queda fuera (*non-goals*).
- Los objetivos medibles por niveles (`OKR-N`): *Passable* (mínimo para salir), *Good* (meta) y *Excellent* (largo plazo). Cada uno debe indicar cómo se mide en producción.
- Las **invariantes** (`INV-N`): reglas que se cumplen o no, sin término medio, y que aplican a todas las épicas. Desde BMad 7.2.0 se escriben con el patrón EARS (ver [Actualización a BMad 7.2.0](#actualización-a-bmad-720)).
- Los sustantivos compartidos del dominio (paciente, ficha, bloque, franja, cita).
- La **matriz de capacidades** (`CAP-N`), desde BMad 7.2.0: cada capacidad duradera del producto con las épicas que la construyen y los OKR que mueve.
- El mapa de épicas (`E01`, `E02`…) como esbozos.

Los requisitos detallados (`E0X-REQ-xx` desde BMad 7.2.0, con reglas, errores y casos borde) se escriben **después**, en el PRD de cada épica, justo antes de construirla. Si John no te pide el detalle de un formulario, no es un olvido: es el diseño del método.

## Cómo se ejecuta

1. **Abre un chat nuevo.** John trabaja mejor leyendo el brief que heredando la conversación con Mary.
2. **Activa la iniciativa.** Pídeselo a `/bmad` («crea y activa la iniciativa *agendamiento-citas*») o deja que John lo pregunte. BMad crea `_bmad-output/initiative-<slug>/initiative-<slug>.md` y escribe `active_initiative` en `_bmad/custom/config.user.toml`.
3. **Invoca a John** con `/bmad-agent-pm` y dale el brief como entrada:

   > John, crea el PRD de la iniciativa a partir de `_bmad-output/brief-agendamiento-citas/brief-agendamiento-citas.md`

4. **Lleva las preguntas abiertas del brief.** Mary dejó cinco; aquí se resuelven o se asignan a una épica:
   - ¿A qué correo va la confirmación si la recepcionista agenda a un paciente sin cuenta?
   - ¿Cuántas citas puede tener un paciente a la vez?
   - ¿Cuáles son las reglas de la segunda épica (cancelar, reprogramar, inasistencias)?
   - ¿Qué obligaciones concretas de la LOPDP aplican?
   - ¿Por qué usar JWE además de HTTPS? (lo decide Winston, pero el PRD debe decir qué protege)
5. **Convierte las restricciones transversales en invariantes.** En este caso hay dos candidatas claras:
   - Todo texto visible en español con opción de inglés, sin textos fijos en el código.
   - Los datos personales y de salud cifrados en reposo y en tránsito, según la LOPDP.
6. **Al cerrar**, revisa el mapa de épicas: Sofia lo adopta **tal cual** al dividir la iniciativa, así que un error aquí se arrastra al backlog.

## Problemas conocidos

- **Sin iniciativa activa, el estado de los tickets falla.** `tickets.py status` responde `no active initiative: set core.active_initiative...`. No es un error de instalación: falta el paso 2.
- **La iniciativa activa no se versiona.** `_bmad/custom/config.user.toml` está en `.gitignore` (`*.user.toml`) porque es una preferencia personal. Quien clone el repositorio debe activar la iniciativa en su máquina, pidiéndoselo a `/bmad`.
- **El brief queda fuera de la carpeta de la iniciativa.** Mary lo creó antes de que existiera la iniciativa, en `_bmad-output/brief-agendamiento-citas/`. Es lo esperado: John lo lee como entrada y no hace falta moverlo.
- **El motor usa una carpeta temporal fuera del proyecto.** `bmad-facilitate` guarda la plantilla combinada y las revisiones en `%TEMP%\bmad-facilitate-<hash>\`. Si tu configuración de Claude Code bloquea las lecturas fuera del directorio de trabajo, el agente no puede leerla. Puedes agregarla con `/add-dir`, aunque en esta sesión el comando no la agregó. No se pierde nada: el agente lee la plantilla original en `.claude/skills/bmod-method/doc-templates/template-prd.md`, que es idéntica mientras no tengas personalizaciones en `_bmad/custom/`.
- **El linter de especificaciones no sirve para documentos en español.** `spec_lint.py`, nuevo en BMad 7.2.0, solo revisa secciones con título en inglés (`## Invariants`, `## Requirements`) y busca las palabras *shall*, *if* y *then*. Con títulos en español no lee nada y da cero avisos. Si lee una regla en español, la marca como «falta el *shall*». Sus avisos son orientativos según la propia guía de BMad, así que la revisión de EARS queda a cargo de John y de Sofia.
- **Los títulos de sección vienen en inglés.** La plantilla trae *Problem and users*, *Epic map* y los demás títulos en inglés. Se pueden traducir al cerrar sin romper nada: el control de avance del motor deja de reconocerlos y cuenta los marcadores de sección abierta.

## Qué preguntó John y qué cambió

John trabajó en modo libre: siguió el hilo de la conversación y fue escribiendo el PRD por detrás, sin pedir aprobación sección por sección.

| Ronda | Qué preguntó John | Qué respondimos | Qué cambió en el PRD |
|---|---|---|---|
| 1 | No hay iniciativa activa: ¿la creo? ¿El corte de épicas que propongo sirve? ¿La LOPDP se cumple de verdad o es demostración? | Crear `initiative-agendamiento-citas`; épicas separadas; LOPDP solo demostrativa | Se creó y activó la iniciativa; John escribió el borrador con el problema, el alcance y las preguntas del brief |
| 2 | ¿Qué quieres que quede demostrado al salir y quién lo va a juzgar? Pregunta sin propuesta, para no condicionar la respuesta | Una API segura (Keycloak, JWE, validación, inyección SQL); la juzgan las pruebas automatizadas, QA y el responsable | John separó lo que se cumple o no se cumple (invariantes) de lo que se gradúa (OKR) y propuso tres objetivos con bandas |
| 3 | ¿Falta un objetivo del paciente? ¿Hay alguien real para probar el manual? | Agregar el objetivo del paciente; quitar la prueba con un desarrollador nuevo | OKR-5 (confirmación a tiempo) y OKR-6 (tiempo para agendar) |
| 4 | Quién ve qué y qué huella debe quedar, antes de proponer ninguna regla | Cada paciente ve solo lo suyo, el consultorio ve a todos, se audita todo, y una lista de prácticas de seguridad | 17 invariantes en cinco grupos |
| 5 | Tres choques: el segundo factor frente al tiempo para agendar, auditar lecturas y quién configura la agenda | App de autenticación para todos (SMS después), auditar todo, solo el médico | INV-7, INV-13 e INV-18; el diseño de la auditoría pasó a la arquitectura (OQ-6) |
| 6 | Borrador de los sustantivos compartidos para corregir: ¿la franja se guarda?, ¿el bloque es por día o por fecha? | «La opción más fácil» | Franja calculada al vuelo y bloque por día de la semana; la consecuencia quedó como pregunta abierta (OQ-7) |
| 7 | Cuéntame los recorridos | El usuario narró cómo se agenda **hoy** | John lo tradujo a cómo será con el sistema (UJ-1 a UJ-5) y guardó en la épica de agendamiento que el médico también recibe el correo |
| 8 | ¿Empezamos por E01? ¿Las cuentas del personal se crean directamente en Keycloak? | Sí a E01; no: hace falta un administrador con una pantalla para crear al médico y a la recepcionista | Épica nueva «Personal del consultorio» como E01 y renumeración de las demás; INV-20 (el administrador no ve pacientes) |
| 9 | Responsables de las preguntas abiertas; ¿qué obligaciones de la LOPDP? | Correo válido en la lista; una cita diaria por paciente; John explicó las obligaciones con una tabla orientativa | INV-19; consentimiento y aviso de privacidad en E03; el resto de la LOPDP quedó abierto para una liberación real |
| 10 | Cuatro riesgos candidatos y su medida | Los cuatro son reales; las medidas propuestas, aceptadas | R-1 a R-4 |
| 11 | ¿Registro formal? ¿Títulos en español? | Sí a ambos | Redacción formal en todo el documento |

## Qué produjo

[PRD de la iniciativa](../../_bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md), con:

- **3 objetivos y 6 resultados clave**, cada uno con sus tres bandas y cómo se mide en CI o en QA: API segura (OKR-1 a OKR-3), manual reproducible (OKR-4) y paciente autónomo (OKR-5 y OKR-6).
- **20 invariantes**, escritas en EARS, que heredan todas las épicas: acceso por rol, segundo factor, JWE sobre TLS, cifrado en reposo, auditoría de lecturas y cambios, logs sin datos sensibles, errores genéricos, bilingüismo y pruebas automatizadas.
- **6 recorridos** con un diagrama de flujo, y una tabla de sustantivos compartidos con su diagrama entidad-relación.
- **7 capacidades** (CAP-1 a CAP-7), cada una con las épicas que la construyen.
- **7 épicas**, empezando por **E01 — Personal del consultorio**: es la más chica y la primera que estrena toda la base de seguridad.
- **10 decisiones diferidas y 4 riesgos.** OQ-2 está resuelta. OQ-1 está resuelta, salvo un punto que decide E03. Pasan a Winston (arquitectura), todas antes de la Epic Inception de E01, las preguntas sobre:
  - JWE sobre TLS (OQ-5);
  - el diseño de la auditoría (OQ-6);
  - los responsables de los sistemas externos (OQ-8);
  - qué datos son sensibles (OQ-9);
  - la duración de tokens y sesiones (OQ-10).

  También pasan a Winston los riesgos de volumen de auditoría (R-3) y de correos en spam (R-4).
- **La revisión al cierre encontró 4 defectos altos y 7 medios, sin críticos.** El más instructivo: un texto que seguía diciendo «la primera épica» después de renumerar las épicas. Las decisiones que la revisión no podía tomar sola, como qué es un dato sensible o cuánto dura un token, quedaron como preguntas abiertas con responsable, sin inventar la respuesta.

## Actualización a BMad 7.2.0

El PRD se escribió con BMad 7.1 (plantilla `prd` 1.4.0) y se actualizó a la 7.2.0 (plantilla 1.5.0) pidiéndole a John que lo pusiera al día:

> John, actualiza el PRD de la iniciativa a la plantilla de BMad 7.2.0

John comparó el documento con la plantilla nueva y propuso solo lo que cambió. Los IDs existentes (`OKR-N`, `INV-N`, `E01`…) se conservaron. Qué hubo que decidir:

| Cambio de la plantilla | Qué decidimos |
|---|---|
| Matriz de capacidades (`CAP-N`) nueva entre los recorridos y el mapa de épicas | Siete capacidades. El acceso, la cita y el correo se reparten entre varias épicas: la inicial y la que la amplía después |
| Invariantes en sintaxis EARS, con una sola obligación por frase y 25 palabras como máximo | EARS en español. Las invariantes con varias reglas se dividen bajo el mismo ID, una regla por línea, para no romper las referencias |
| Prohibidos los prefijos `FR` y `REQ` en el PRD de iniciativa | No había ninguno |

**EARS en español.** EARS fija seis patrones de frase para un requisito. En español quedan así:

- «El <actor> deberá <respuesta>».
- «CUANDO <evento>, el <actor> deberá <respuesta>».
- «MIENTRAS <estado>, el <actor> deberá <respuesta>».
- «SI <condición no deseada>, ENTONCES el <actor> deberá <respuesta>».
- «DONDE <función incluida>, el <actor> deberá <respuesta>».
- Una combinación de los anteriores.

La guía de BMad suma reglas de claridad tomadas de ASD-STE100: voz activa con un actor explícito, una obligación por frase, frases cortas y nada de calificativos vagos. Esas reglas no exigen escribir en inglés.

Por ejemplo, INV-2 pasó de «ninguna franja admite más de una cita, incluso ante solicitudes simultáneas» a «SI llegan varias solicitudes de reserva para la misma franja, incluso simultáneas, ENTONCES el backend deberá confirmar una sola cita en esa franja».

El brief también pasó de la plantilla 1.3.0 a la 1.4.0, sin cambios de contenido. La 1.4.0 quita la sección *The ask*, que este brief no tenía. EARS no aplica al brief, porque es un documento narrativo.

## Recomendaciones para otro desarrollador

- **No pelees con la delgadez del PRD.** Si quieres escribir el detalle de una pantalla, anótalo como pregunta para la épica; John la guardará para el PRD de épica.
- **Exige que cada objetivo diga cómo se mide.** Un OKR sin medición en producción no le sirve a Sofia para asignarlo a una épica.
- **Usa invariantes para lo que no se negocia.** Idioma, seguridad y cumplimiento legal aplican a todas las épicas; como invariantes, cada historia las hereda sin repetirlas.
- **Responde «qué quieres demostrar» con tus palabras.** John pregunta sin proponer nada a propósito. Después propone bandas numéricas, y esas quedan marcadas como suyas hasta que las confirmes de forma explícita.
- **Las listas de seguridad suelen ser invariantes, no OKR.** Si lo que pides se cumple o no se cumple, va a invariantes. Un OKR mide algo que puede salir mejor o peor.
- **Narra los recorridos en futuro.** Si cuentas cómo se trabaja hoy, John lo traduce a cómo será con el sistema, y esa traducción es suya: revísala.
- **«La opción más fácil» es una respuesta válida.** John elige, lo anota como decisión y convierte la consecuencia en una pregunta abierta para la épica que corresponda.
- **Una capacidad que aparece tarde puede ser una épica nueva.** Aquí la pantalla del administrador apareció al final. Renumerar las épicas antes de que Sofia adopte el mapa es barato; después, no.
- **Decide el registro (formal o conversacional) al inicio.** Cambiarlo al final obliga a reescribir todo el documento.
- **El agente no inventa obligaciones legales.** Ante la LOPDP, John da una orientación y deja que tú elijas qué entra. Para un cumplimiento real hace falta validación legal.
- **Pregunta «qué falta» cuando quieras.** John responde con una tabla del estado de cada sección y lo que te toca decidir.

## Siguiente paso

1. Diseña la arquitectura base con Winston (`/bmad-agent-architect`, plantilla *arch-spine*), en un chat nuevo. Aquí es obligatoria: el PRD fija Keycloak, JWE y cifrado, y la arquitectura de referencia de `docs/estandares/` define los proyectos y las capas del backend. Ver la [fase 3](03-arquitectura-spine.md).
2. Opcional: el sistema de UX con Sally (`/bmad-agent-ux-designer`, plantilla *ux-system*), porque hay dos interfaces (web y móvil).
3. Divide la iniciativa en épicas e historias con Sofia (`/bmad-agent-po`), empezando por la Epic Inception de E01.

Las pruebas se cubren solo con skills de BMad, sin el módulo TEA: consulta [Pruebas en el proyecto](pruebas.md).
