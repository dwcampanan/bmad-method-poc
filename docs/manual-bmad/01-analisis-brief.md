# Fase 1 — Análisis: el brief con Mary

El primer documento es el **brief**: una o dos páginas que dicen por qué construir el producto, para quién y qué entra en la primera versión. Lo facilita Mary, la analista de negocio, con el motor de facilitación `bmad-facilitate` y la plantilla `brief`.

Resultado de este caso: [brief-agendamiento-citas.md](../../_bmad-output/brief-agendamiento-citas/brief-agendamiento-citas.md), con su vista [HTML](../../_bmad-output/brief-agendamiento-citas/brief-agendamiento-citas.html).

## Cómo se ejecuta

1. Invoca a Mary con `/bmad-agent-analyst` y pídele un brief en una frase, con lo que ya sepas: qué es el producto, el stack y las restricciones fuertes.
2. Mary crea el documento enseguida y lo va llenando mientras conversan. Si no hay una iniciativa activa (`core.active_initiative`), el brief queda suelto en `_bmad-output/<carpeta-del-brief>/`. Es lo esperado: es un documento previo al compromiso y se incorpora después a la iniciativa.
3. Trabaja en modo **libre** por defecto. Puedes pedir el modo **rápido** (redacta todo y marca los supuestos) o el modo **paso a paso** (una sección a la vez), y puedes pedirle que cierre el documento cuando quieras.
4. Cuéntale todo de una vez, sin preocuparte del orden. Mary ubica cada dato en su sección y pregunta por lo que falta, en grupos de dos o tres preguntas.
5. Antes de redactar las secciones de juicio, como criterios de éxito o qué lo hace diferente, Mary enumera las **premisas** para que las aceptes o las corrijas.
6. Al cerrar, revisa el documento y te muestra las **tres decisiones menos firmes**. Con tu visto bueno, lo marca como `status: final`, genera la vista HTML y consulta a BMad cuál es el siguiente paso.

## Qué preguntó Mary y qué cambió

La sesión tomó seis rondas. Esta tabla resume qué preguntó Mary en cada una, qué respondió el desarrollador y cómo cambió el brief.

| Ronda | Qué preguntó Mary | Qué respondimos | Qué cambió en el brief |
|---|---|---|---|
| 1. Pedido inicial | ¿Existe un consultorio real con este problema o es un caso ilustrativo? Invitó a contar todo de una vez: quién agenda hoy, quién usa la web y la app, qué es lo mínimo y qué define el éxito. | Es ilustrativo, pero tan real como sea posible. El paciente llama o escribe por WhatsApp; el médico revisa su libreta física y acepta o contrapropone. Pacientes y médicos usan la web y la app; la recepcionista, la web. | Se escribió el **problema** (cómo se agenda hoy) y la tabla de **usuarios**. El costo del status quo quedó marcado como supuesto. |
| 2. Inconsistencias | La recepcionista aparece en el sistema nuevo, pero no en el flujo actual: ¿ya existe o es un rol nuevo? ¿Uno o varios médicos? ¿El paciente reserva directo o el médico acepta? | La recepcionista solo atiende el teléfono convencional mientras el médico está. Hay un médico, y podrían ser 2 o 3. La cita se confirma al momento. Se agregaron capacidad configurable, notificaciones, cancelar, reprogramar, inasistencias, registro y la capa de seguridad (Keycloak, JWE, cifrado, servicio de secretos). | Crecieron la **solución** y las **restricciones**. Mary advirtió que la primera versión era demasiado grande y cuestionó usar JWE además de HTTPS. |
| 3. Modelo de agenda y recorte | ¿Hora exacta o turno por orden de llegada? ¿Recortamos la primera versión? ¿En qué país y bajo qué ley? | Primera versión: registro, agenda, agendar y confirmación por correo; el resto, como requerimiento posterior. Horarios: de 11:00 a 14:00 y desde las 17:30 hasta terminar, con consultas de 15 a 30 minutos y flexibilidad ante atrasos. Quito, Ecuador, con ley de protección de datos. | Se fijó el **alcance** en tres niveles: primera versión, segunda épica y más adelante. Se calcularon las franjas de 30 minutos y se añadió la **LOPDP** como restricción, sin suponer obligaciones concretas. |
| 4. Premisas y juicio | Cinco premisas numeradas. ¿Qué número indicaría que funciona y qué haría abandonar? ¿Por qué el médico dejaría la libreta o una agenda genérica? ¿La recepcionista agenda sin cuenta? | Aceptamos las premisas. La recepcionista agenda sin cuenta. Las herramientas genéricas no son flexibles, las citas son solo para pacientes con ficha y el lema del médico es atender a pocos pacientes para atenderlos mejor. | Se escribieron los **nueve criterios de éxito** (siete del producto y dos del manual), la **diferenciación** y la **visión**. |
| 5. Hueco detectado | "Solo pacientes con ficha": ¿cómo lo sabe el sistema? Ofreció tres opciones: lista precargada, aprobación manual o invitación. | Lista precargada: el paciente se registra solo si su identificación está en la lista. | Se añadió la lista de pacientes con ficha a la solución y al alcance. |
| 6. Cierre | Mostró las tres decisiones menos firmes: el manual manda sobre el producto, la confirmación llega en menos de 5 minutos y los costos secundarios del status quo. | Sí a las tres. | Brief **final**, vista HTML generada y siguiente paso sugerido. |

## Qué produjo

- **El brief**, en ocho secciones: resumen ejecutivo, problema, solución, qué lo hace diferente, a quién sirve, criterios de éxito (SC-1 a SC-9), alcance y visión. La sección "lo que se pide" se omitió porque no hay patrocinador al que pedirle financiamiento.
- **Cinco preguntas abiertas** que pasan a la siguiente fase: a qué correo va la confirmación si el paciente no tiene cuenta, cuántas citas puede tener un paciente a la vez, las reglas de la segunda épica, las obligaciones concretas de la LOPDP y la justificación de JWE además de HTTPS.
- **Una vista HTML** para leerlo y compartirlo, con un diagrama de las franjas del día.
- **La recomendación del siguiente paso:** activar una iniciativa y escribir el PRD con John.

## Recomendaciones para otro desarrollador

- **Empieza por el problema, no por el stack.** El stack se registra como restricción, pero el brief se sostiene en el *por qué*. Mary insiste en ese punto, y con razón.
- **Responde con un bloque largo, no pregunta por pregunta.** Las rondas más productivas fueron aquellas en que contamos todo de una vez. Mary ordena el contenido; tú solo tienes que ser completo.
- **Responde las inconsistencias que te señale.** Aquí, la recepcionista en el sistema nuevo y la regla de "solo pacientes con ficha" escondían decisiones que nadie había tomado. Si las dejas pasar, reaparecen como errores en el PRD o en el código.
- **Deja que te recorte el alcance.** Una primera versión pequeña recorre BMad completo antes y muestra después cómo se agrega alcance. Lo recortado no se pierde: queda escrito como requerimiento de la segunda épica.
- **Revisa cada `[ASSUMPTION: ...]`.** Es algo que Mary propuso y nadie confirmó. Al cerrar solo te muestra las tres más débiles; si hay más, pídele la lista completa.
- **Cuando estés atascado, pide opciones.** Mary ofrece alternativas concretas con una recomendación, como en la validación de la ficha; elegir entre opciones es más rápido que inventar desde cero.
- **Las decisiones técnicas finas no son del brief.** Keycloak, JWE o el servicio de secretos quedan como restricciones; los justifica la arquitectura (Winston). Lo legal se nombra, pero sus obligaciones se precisan en el PRD; Mary no inventa normativa.
- **Abre un chat nuevo antes de la siguiente fase.** El siguiente agente trabaja mejor leyendo el brief que heredando toda la conversación.

## Siguiente paso

1. Crea y activa la iniciativa pidiéndoselo a `/bmad` (`core.active_initiative`), para que el PRD y los tickets tengan su propia carpeta.
2. Escribe el PRD a nivel de iniciativa con John (`/bmad-agent-pm`), usando el brief como entrada.
3. Diseña la arquitectura base con Winston (`/bmad-agent-architect`) y, si quieres, el sistema de UX con Sally (`/bmad-agent-ux-designer`).
4. Divide la iniciativa en épicas e historias con Sofia (`/bmad-agent-po`).
