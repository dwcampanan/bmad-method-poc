---
title: "Agendamiento de citas para un consultorio médico"
template: brief
version: 1.4.0
status: final
created: "2026-12-02"
updated: "2026-12-04"
sources: []
---

# Agendamiento de citas para un consultorio médico

## Resumen ejecutivo

Un médico de Quito atiende a un grupo reducido de pacientes propios en dos bloques diarios: de 11:00 a 14:00, y desde las 17:30 hasta terminar. Hoy cada cita se negocia por llamada o por WhatsApp y se anota en una libreta física. Agendar depende de que el médico esté disponible para contestar: lo interrumpe y deja sin respuesta a quien escribe fuera de horario.

Este sistema permite que sus pacientes, o la recepcionista en su nombre, agenden solos una hora exacta en la agenda que el médico configura, con confirmación inmediata por correo. Hay una web en Angular y una app móvil en Blazor sobre un backend .NET 10, en español con opción de inglés y con los datos personales protegidos según la ley ecuatoriana. Las herramientas genéricas de agenda no sirven aquí, porque no entienden un cupo pequeño, flexible y reservado a pacientes con ficha. Ese cupo es el centro de la forma de trabajar del médico: pocos pacientes, mejor atendidos.

La primera versión se limita a la lista de pacientes con ficha, el registro, la configuración de la agenda, el agendamiento y la confirmación por correo. Es un caso ilustrativo: su otro objetivo es servir de recorrido completo de BMad Method para el manual del equipo en `docs/manual-bmad/`.

## Problema

Caso ilustrativo, construido para el manual de BMad pero modelado lo más cerca posible de un consultorio real. Cuando el realismo del producto y lo que conviene al manual choquen, manda el manual, porque es el entregable del proyecto.

Contexto del consultorio, en Quito (Ecuador):

- Un solo médico, cuyo lema es atender a pocos pacientes para atenderlos mejor. Solo atiende a pacientes que ya tienen ficha médica en el consultorio.
- El médico no pasa todo el día en el consultorio: atiende de 11:00 a 14:00, y desde las 17:30 hasta terminar con los pacientes agendados.
- Cada consulta dura entre 15 y 30 minutos. El médico respeta las horas agendadas, pero es flexible: si un paciente se atrasa o no llega, atiende al siguiente y termina antes.
- La recepcionista atiende el teléfono convencional, que solo está disponible mientras el médico está en el consultorio.

Cómo se agenda hoy:

1. El paciente llama por celular o escribe por WhatsApp al consultorio para preguntar si el médico tiene disponibilidad en una fecha y hora.
2. El médico revisa su agenda, que lleva en una libreta física, y acepta la cita o propone otra fecha u hora.
3. La cita queda confirmada en ese momento, durante la llamada o la conversación de WhatsApp.

El dolor principal es que **agendar depende de que el médico esté disponible para contestar**: lo interrumpe, y quien escribe fuera de horario se queda sin respuesta.

Costos secundarios: cuadrar un horario toma varios mensajes, la agenda solo se puede consultar donde está la libreta y hay riesgo de doble agendamiento u olvido.

## Solución

Una plataforma de agendamiento, con web y app móvil, donde los pacientes del consultorio agendan su cita sin depender de que el médico esté disponible para contestar.

- **Lista de pacientes con ficha:** el médico o la recepcionista registran en el sistema a los pacientes que tienen ficha médica en el consultorio.
- **Registro solo para pacientes de la lista:** el paciente crea su cuenta con nombre, alias, identificación, correo, celular y contraseña. Solo puede hacerlo si su número de identificación está en la lista.
- **Agenda configurada por el médico:** el médico define sus bloques de atención (hora de inicio, número de pacientes y tiempo máximo por paciente). Con eso el sistema calcula las horas disponibles: franjas de 30 minutos, 6 citas en el bloque de 11:00 a 14:00 y, desde las 17:30, tantas franjas como pacientes defina el médico.
- **Agendamiento con hora exacta y confirmación inmediata:** el paciente elige una hora libre y la cita queda confirmada en el momento, igual que hoy por teléfono. La hora es una referencia, no un compromiso al minuto: en el consultorio, el médico adelanta al siguiente paciente si alguien se atrasa o no llega.
- **Agendamiento por la recepcionista:** cuando un paciente llama al teléfono convencional, la recepcionista lo agenda desde la web; el paciente debe estar en la lista, pero no necesita tener cuenta.
- **Confirmación por correo** cuando el agendamiento es exitoso.

Restricciones que fijó el usuario (el detalle técnico lo decide la arquitectura):

- Backend en .NET 10, web en Angular (última versión), app móvil en Blazor.
- Todo texto visible para el usuario en español, con opción de cambiar a inglés.
- Sesiones con Keycloak.
- Comunicación cifrada entre el front y el backend; la información se transfiere con JWE.
- Datos sensibles del usuario cifrados en la base de datos y en tránsito.
- Cumplimiento de la Ley Orgánica de Protección de Datos Personales de Ecuador (LOPDP). Las obligaciones concretas se precisan en el PRD.
- Secretos en un servicio de secretos.

## Qué lo hace diferente

La alternativa real no es otro software: es seguir con la libreta y WhatsApp, o adoptar una agenda genérica (Google Calendar compartido, Calendly y similares).

- **Frente a la libreta y WhatsApp:** el paciente agenda a cualquier hora sin interrumpir al médico, y la agenda no se queda en el consultorio.
- **Frente a las agendas genéricas:** ninguna se adapta a cómo trabaja este médico, con bloques de capacidad fija, una tarde que termina cuando termina la atención, horas que son una referencia flexible y un cupo reservado a sus pacientes con ficha. Una agenda pública abre el consultorio a cualquiera, y eso contradice su lema de atender a pocos pacientes para atenderlos mejor.

## A quién sirve

| Usuario | Canal | Qué necesita | Cómo se ve el éxito |
|---|---|---|---|
| Paciente con ficha | Web y app móvil | Conseguir una cita sin esperar respuesta del médico | Agenda en minutos, a cualquier hora, y recibe la confirmación por correo |
| Médico | Web y app móvil | Controlar cuántos pacientes recibe, cuándo y quiénes | Su agenda se llena sola dentro de los límites que fijó, solo con sus pacientes y sin interrupciones |
| Recepcionista | Web | Mantener la lista de pacientes con ficha y agendar a quien llama al teléfono convencional | Agenda al paciente de la lista durante la llamada, tenga o no cuenta |

## Criterios de éxito

Primera versión del producto:

- **SC-1 — Agendamiento sin el médico:** el médico no interviene en ninguna cita agendada por el sistema; todas las agenda el paciente o la recepcionista.
- **SC-2 — Cero doble agendamiento:** ninguna franja tiene más de una cita, incluso si dos personas eligen la misma hora al mismo tiempo.
- **SC-3 — Capacidad respetada:** nunca se agendan más citas que las que el médico configuró por bloque.
- **SC-4 — Solo pacientes con ficha:** ninguna persona sin ficha médica en el consultorio logra agendar.
- **SC-5 — Confirmación entregada:** toda cita agendada genera su correo de confirmación en menos de 5 minutos.
- **SC-6 — Bilingüe sin textos fijos:** toda pantalla y todo correo están disponibles en español e inglés, sin textos visibles escritos en el código.
- **SC-7 — Datos protegidos:** los datos sensibles se guardan cifrados en la base de datos y no hay secretos en el repositorio.

Manual de BMad:

- **SC-8 — Recorrido completo:** el manual cubre de punta a punta el camino del brief hasta la primera épica implementada y aceptada.
- **SC-9 — Reproducible sin ayuda:** un desarrollador que no conoce BMad repite el flujo siguiendo solo el manual.

Señal para detenerse: si el flujo de BMad no logra llevar la primera épica a implementación, el caso deja de servir para el manual, aunque el producto parezca viable. Esto se revisa antes de abrir la segunda épica.

## Alcance

Primera versión, mínima pero recorriendo BMad de punta a punta:

- Lista de pacientes con ficha, mantenida por el médico o la recepcionista.
- Registro e inicio de sesión, solo para pacientes de la lista.
- Configuración de la agenda del médico.
- Agendamiento con hora exacta, por el paciente o por la recepcionista.
- Confirmación por correo.
- Español e inglés en todo texto visible.
- Las restricciones de seguridad y protección de datos desde el inicio.

Queda como requerimiento para una segunda épica:

- Cancelaciones, reprogramaciones e inasistencias.
- Recordatorio un día antes de la cita; si la cita es el mismo día, se envía justo después de la confirmación.

Fuera del horizonte inmediato:

- Notificaciones por WhatsApp.
- Varios médicos.

## Visión

Si funciona, el sistema acompaña al consultorio cuando crezca a 2 o 3 médicos, cada uno con su propia agenda y sus propios pacientes, y con notificaciones por WhatsApp, que es el canal que los pacientes ya usan. El principio no cambia: pocos pacientes por médico, mejor atendidos.

## Preguntas abiertas

- **Correo sin cuenta:** cuando la recepcionista agenda a un paciente sin cuenta, ¿a qué correo va la confirmación? Probablemente la lista de pacientes con ficha deba guardar el correo. Lo decide el PRD.
- **Citas por paciente:** ¿cuántas citas puede tener un mismo paciente a la vez?
- **Segunda épica:** ¿qué hace el sistema con una inasistencia (solo registrarla, o limitar a quien acumula varias)? ¿Hay plazo mínimo para cancelar o reprogramar?
- **LOPDP:** qué obligaciones concretas aplican (consentimiento, derechos del titular, plazos de conservación). Lo precisa el PRD; no se asume ninguna.
- **JWE sobre TLS:** la arquitectura debe justificar qué riesgo cubre cifrar la carga útil además de HTTPS.
