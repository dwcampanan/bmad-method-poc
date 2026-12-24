---
type: epic
title: "Agendamiento con confirmación"
parent: initiative-agendamiento-citas
covers: [E05, CAP-6, CAP-7]
okrs: [OKR-1, OKR-2, OKR-3, OKR-4, OKR-5, OKR-6]
invariants: [INV-1, INV-2, INV-3, INV-4, INV-5, INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17, INV-19]
sources:
  - _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md
refined: false
risk: high
---

# Agendamiento con confirmación

## Description

El paciente, o la recepcionista en su nombre, reserva una franja disponible. La cita queda confirmada de inmediato, el paciente y el médico reciben el correo, y el médico consulta su agenda diaria. Con esta épica se completa la primera versión.

## Outcome

El paciente con ficha obtiene su cita confirmada en un máximo de 1 minuto (OKR-6, banda Bueno), sin depender de la respuesta del médico.

## OKRs

| ID | Medida | Situación actual | Aceptable | Bueno | Excelente | Medición y frecuencia | Épicas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | **Pruebas negativas por endpoint:** proporción de endpoints con pruebas automatizadas para solicitudes sin token, con rol no autorizado, con carga útil sin cifrado JWE, con datos inválidos y con inyección SQL | — | 100 % con pruebas de token y de rol | 100 % con las cinco categorías | Las cinco categorías y un análisis dinámico automatizado (OWASP ZAP) en el pipeline | Reporte de pruebas en CI, en cada pull request | E01–E05 |
| OKR-2 | **Defectos pendientes de QA:** defectos de severidad alta o crítica abiertos al cierre de una épica | — | 0 críticos y hasta 2 altos | 0 altos | 0 de severidad media o superior | Informe de QA al cierre de cada épica | E01–E05 |
| OKR-3 | **Cobertura de criterios de aceptación:** proporción de criterios de aceptación de las historias cubiertos por pruebas automatizadas de backend y frontend | — | 80 % | 100 % | 100 %, con flujos de extremo a extremo en CI | Verificación de cada historia en `bmad-build`, consolidada en la retrospectiva de la épica (`bmad-retrospective`) | E01–E05 |
| OKR-4 | **Recorrido documentado:** alcance del recorrido de BMad documentado en el manual | Fase de análisis (brief) | Desde el brief hasta E01 implementada y aceptada | Hasta E05, incluidas la revisión de código y la retrospectiva | Las siete épicas | Revisión del responsable al cierre de cada épica | Todas |
| OKR-5 | **Oportunidad de la confirmación:** tiempo transcurrido entre la confirmación de la cita y la recepción del correo | Inmediata, sujeta a la disponibilidad del médico | Menos de 5 min | Menos de 1 min | Menos de 10 s | Prueba de extremo a extremo con un buzón de prueba en CI y sesión de QA | E05 |
| OKR-6 | **Tiempo de agendamiento:** tiempo transcurrido desde el ingreso del paciente hasta la visualización de la cita confirmada | Varios mensajes por WhatsApp | Hasta 3 min | Hasta 1 min | Hasta 30 s | Sesión de QA sobre el recorrido del paciente, al cierre de E05 | E03–E05 |

## Invariants

- **INV-1 — Solo pacientes con ficha:** SI una persona ausente de la lista de pacientes con ficha intenta registrarse o agendar una cita, ENTONCES el backend deberá rechazar la solicitud.
- **INV-2 — Una cita por franja:** SI llegan varias solicitudes de reserva para la misma franja, incluso simultáneas, ENTONCES el backend deberá confirmar una sola cita en esa franja.
- **INV-3 — Capacidad respetada:** SI una reserva haría que un bloque supere la capacidad configurada por el médico, ENTONCES el backend deberá rechazar la reserva.
- **INV-4 — Cada paciente ve solo lo suyo:** SI un paciente solicita información de otro paciente, ENTONCES el backend deberá denegar el acceso.
- **INV-5 — El consultorio ve a todos:** El backend deberá permitir al médico y a la recepcionista consultar la información de todos los pacientes, para contactarlos cuando sea necesario.
- **INV-19 — Una cita diaria por paciente:** SI un paciente ya tiene una cita en una fecha, ENTONCES el backend deberá rechazar otra reserva del mismo paciente para esa fecha.

También obligan, con el texto del ticket de la iniciativa: INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17.

## Done when

- Ante dos solicitudes simultáneas sobre la misma franja, el backend confirma una sola cita (INV-2).
- El correo de confirmación llega al paciente y al médico en menos de 1 minuto (OKR-5, banda Bueno).
- En QA, el paciente ve su cita confirmada en un máximo de 1 minuto desde su ingreso (OKR-6, banda Bueno).
- La recepcionista reserva en nombre de un paciente sin cuenta, y el correo llega a la dirección de la lista.
- El médico consulta los pacientes y las horas del día de atención.

## Boundaries

- Non-goal: cancelación, reprogramación e inasistencias; owner: epic-cambios-a-la-cita.
- Non-goal: recordatorios; owner: epic-recordatorios.
- Non-goal: notificaciones por WhatsApp.
- Touch point: cálculo de disponibilidad — ofrece las franjas; owner: epic-agenda-del-medico.
- Touch point: cuentas de paciente — identifican a quien reserva; owner: epic-registro-y-acceso.

## References

- parent — _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md, sección Capabilities
- prd — _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md, sección Mapa de épicas (E05)
- architecture — _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md, AD-6, AD-7, AD-10 y AD-11

## Notes

- Reservado para esta épica (PRD): «La notificación de agendamiento también le debe llegar al doctor», porque conoce a sus pacientes y sabe con quién se demorará más. Solo lo mantiene enterado: no hace nada en el sistema con ella.
- Reservado para esta épica (PRD): El médico revisa quiénes vienen y a qué hora el día de consulta.
