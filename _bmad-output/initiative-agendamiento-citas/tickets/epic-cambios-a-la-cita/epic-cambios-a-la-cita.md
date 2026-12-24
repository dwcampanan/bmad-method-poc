---
type: epic
title: "Cambios a la cita"
parent: initiative-agendamiento-citas
covers: [E06, CAP-6]
okrs: [OKR-4]
invariants: [INV-2, INV-3, INV-4, INV-5, INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17, INV-19]
sources:
  - _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md
refined: false
risk: medium
---

# Cambios a la cita

## Description

Las citas confirmadas se cancelan o se reprograman, y las inasistencias quedan registradas. Es una entrega posterior a la primera versión, condicionada a que E01 esté implementada y aceptada.

## Outcome

El consultorio y sus pacientes mantienen la agenda al día cuando una cita cambia.

## OKRs

| ID | Medida | Situación actual | Aceptable | Bueno | Excelente | Medición y frecuencia | Épicas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-4 | **Recorrido documentado:** alcance del recorrido de BMad documentado en el manual | Fase de análisis (brief) | Desde el brief hasta E01 implementada y aceptada | Hasta E05, incluidas la revisión de código y la retrospectiva | Las siete épicas | Revisión del responsable al cierre de cada épica | Todas |

## Invariants

- **INV-2 — Una cita por franja:** SI llegan varias solicitudes de reserva para la misma franja, incluso simultáneas, ENTONCES el backend deberá confirmar una sola cita en esa franja.
- **INV-3 — Capacidad respetada:** SI una reserva haría que un bloque supere la capacidad configurada por el médico, ENTONCES el backend deberá rechazar la reserva.
- **INV-4 — Cada paciente ve solo lo suyo:** SI un paciente solicita información de otro paciente, ENTONCES el backend deberá denegar el acceso.
- **INV-5 — El consultorio ve a todos:** El backend deberá permitir al médico y a la recepcionista consultar la información de todos los pacientes, para contactarlos cuando sea necesario.
- **INV-19 — Una cita diaria por paciente:** SI un paciente ya tiene una cita en una fecha, ENTONCES el backend deberá rechazar otra reserva del mismo paciente para esa fecha.

También obligan, con el texto del ticket de la iniciativa: INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17.

## Done when

- Una cita cancelada o reprogramada libera su franja, y otro paciente puede reservarla (INV-2).
- Una inasistencia queda registrada en la cita.

## Boundaries

- Non-goal: recordatorios; owner: epic-recordatorios.
- Touch point: cita confirmada — esta épica cambia su estado; owner: epic-agendamiento-con-confirmacion.

## References

- parent — _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md, sección Capabilities
- prd — _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md, sección Mapa de épicas (E06)
- architecture — _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md, AD-6 y AD-7

## Notes

- Open question: OQ-3 — ¿cómo se tratan las inasistencias y existe un plazo mínimo para cancelar o reprogramar? Responsable: Epic Inception de E06.
