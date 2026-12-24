---
type: epic
title: "Agenda del médico"
parent: initiative-agendamiento-citas
covers: [E04, CAP-5]
okrs: [OKR-1, OKR-2, OKR-3, OKR-4, OKR-6]
invariants: [INV-3, INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17, INV-18]
sources:
  - _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md
refined: false
risk: medium
---

# Agenda del médico

## Description

El médico configura sus bloques de atención por día de la semana y horario (mañana o tarde), con su capacidad máxima de pacientes. El sistema calcula las franjas disponibles de una fecha a partir de esos bloques.

## Outcome

El médico controla cuántos pacientes recibe y en qué horarios, sin comunicarlo a la recepcionista.

## OKRs

| ID | Medida | Situación actual | Aceptable | Bueno | Excelente | Medición y frecuencia | Épicas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | **Pruebas negativas por endpoint:** proporción de endpoints con pruebas automatizadas para solicitudes sin token, con rol no autorizado, con carga útil sin cifrado JWE, con datos inválidos y con inyección SQL | — | 100 % con pruebas de token y de rol | 100 % con las cinco categorías | Las cinco categorías y un análisis dinámico automatizado (OWASP ZAP) en el pipeline | Reporte de pruebas en CI, en cada pull request | E01–E05 |
| OKR-2 | **Defectos pendientes de QA:** defectos de severidad alta o crítica abiertos al cierre de una épica | — | 0 críticos y hasta 2 altos | 0 altos | 0 de severidad media o superior | Informe de QA al cierre de cada épica | E01–E05 |
| OKR-3 | **Cobertura de criterios de aceptación:** proporción de criterios de aceptación de las historias cubiertos por pruebas automatizadas de backend y frontend | — | 80 % | 100 % | 100 %, con flujos de extremo a extremo en CI | Verificación de cada historia en `bmad-build`, consolidada en la retrospectiva de la épica (`bmad-retrospective`) | E01–E05 |
| OKR-4 | **Recorrido documentado:** alcance del recorrido de BMad documentado en el manual | Fase de análisis (brief) | Desde el brief hasta E01 implementada y aceptada | Hasta E05, incluidas la revisión de código y la retrospectiva | Las siete épicas | Revisión del responsable al cierre de cada épica | Todas |
| OKR-6 | **Tiempo de agendamiento:** tiempo transcurrido desde el ingreso del paciente hasta la visualización de la cita confirmada | Varios mensajes por WhatsApp | Hasta 3 min | Hasta 1 min | Hasta 30 s | Sesión de QA sobre el recorrido del paciente, al cierre de E05 | E03–E05 |

## Invariants

- **INV-3 — Capacidad respetada:** SI una reserva haría que un bloque supere la capacidad configurada por el médico, ENTONCES el backend deberá rechazar la reserva.
- **INV-18 — La agenda es del médico:** SI un usuario distinto del médico intenta configurar los bloques de atención o su capacidad, ENTONCES el backend deberá rechazar el cambio.

También obligan, con el texto del ticket de la iniciativa: INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17.

## Done when

- Con un bloque configurado, la consulta de disponibilidad muestra franjas de 30 minutos cuyo número no excede la capacidad (INV-3).
- El backend rechaza la configuración de un bloque por un usuario distinto del médico (INV-18).
- Si no hay franjas en la fecha pedida, el sistema presenta la siguiente fecha con disponibilidad.

## Boundaries

- Non-goal: reserva de una franja; owner: epic-agendamiento-con-confirmacion.
- Non-goal: bloques definidos por fecha; se definen por día de la semana.
- Touch point: autenticación del médico — da acceso a la configuración; owner: epic-personal-del-consultorio.

## References

- parent — _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md, sección Capabilities
- prd — _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md, sección Mapa de épicas (E04)
- architecture — _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md, AD-6 y AD-12

## Notes

- Reservado para esta épica (PRD): El médico indica «los días que va en los 2 horarios (mañana y tarde) y hasta cuántos pacientes puede atender en cada horario».
- Reservado para esta épica (PRD): Si no hay hora en la fecha pedida, se indica otra fecha.
- Open question: OQ-7 — ¿qué pasa con las citas confirmadas cuando el médico reduce o elimina un bloque? Responsable: Epic Inception de E04.
- Decision: 2026-12-24 — Si E01 no crea la base de la app móvil, esta épica espera a epic-registro-y-acceso, que la crea.
