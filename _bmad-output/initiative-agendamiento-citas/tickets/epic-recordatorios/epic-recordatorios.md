---
type: epic
title: "Recordatorios"
parent: initiative-agendamiento-citas
covers: [E07, CAP-7]
okrs: [OKR-4]
invariants: [INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17]
sources:
  - _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md
refined: false
risk: low
---

# Recordatorios

## Description

El paciente recibe un recordatorio por correo el día anterior a la cita, o inmediatamente después de la confirmación si la cita es para el mismo día. Es una entrega posterior a la primera versión.

## Outcome

El paciente recuerda su cita sin que el consultorio tenga que contactarlo.

## OKRs

| ID | Medida | Situación actual | Aceptable | Bueno | Excelente | Medición y frecuencia | Épicas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-4 | **Recorrido documentado:** alcance del recorrido de BMad documentado en el manual | Fase de análisis (brief) | Desde el brief hasta E01 implementada y aceptada | Hasta E05, incluidas la revisión de código y la retrospectiva | Las siete épicas | Revisión del responsable al cierre de cada épica | Todas |

## Invariants

- **INV-14 — Logs sin datos sensibles:**
  - CUANDO ocurre un evento de seguridad, como un inicio de sesión fallido o un cambio de permisos, el backend deberá registrarlo en los logs.
  - El backend no deberá escribir datos sensibles (OQ-9) en ningún log.
- **INV-16 — Bilingüe sin textos fijos:**
  - El sistema deberá ofrecer cada pantalla y cada correo electrónico en español y en inglés.
  - El equipo de desarrollo deberá tomar todo texto visible de los recursos de localización, nunca de textos fijos en el código fuente.

También obligan, con el texto del ticket de la iniciativa: INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-15, INV-17.

## Done when

- El paciente recibe el recordatorio el día anterior a su cita, en español o en inglés (INV-16).
- Una cita confirmada para el mismo día envía el recordatorio tras la confirmación.
- Una cita cancelada no envía recordatorio, y una reprogramada lo envía según su nueva fecha.

## Boundaries

- Non-goal: recordatorios por WhatsApp o SMS.
- Touch point: envío de correos por bandeja de salida — se reutiliza; owner: epic-agendamiento-con-confirmacion.
- Touch point: estados de la cita — deciden si se envía el recordatorio; owner: epic-cambios-a-la-cita.

## References

- parent — _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md, sección Capabilities
- prd — _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md, sección Mapa de épicas (E07)
- architecture — _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md, AD-10 y AD-11

## Notes

- Decision: 2026-12-24 — Espera también a epic-cambios-a-la-cita, aunque el PRD solo la hace depender de E05, para no recordar citas canceladas o reprogramadas.
