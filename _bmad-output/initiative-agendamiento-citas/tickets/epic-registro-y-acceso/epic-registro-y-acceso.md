---
type: epic
title: "Registro y acceso"
parent: initiative-agendamiento-citas
covers: [E03, CAP-2, CAP-4]
okrs: [OKR-1, OKR-2, OKR-3, OKR-4, OKR-6]
invariants: [INV-1, INV-4, INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17]
sources:
  - _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md
refined: false
risk: medium
---

# Registro y acceso

## Description

El paciente crea su cuenta si su número de identificación consta en la lista de pacientes con ficha. Registra nombre, alias, identificación, correo, celular y contraseña, y luego inicia sesión con segundo factor.

## Outcome

El paciente con ficha entra al sistema por sí mismo, sin intervención del consultorio.

## OKRs

| ID | Medida | Situación actual | Aceptable | Bueno | Excelente | Medición y frecuencia | Épicas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | **Pruebas negativas por endpoint:** proporción de endpoints con pruebas automatizadas para solicitudes sin token, con rol no autorizado, con carga útil sin cifrado JWE, con datos inválidos y con inyección SQL | — | 100 % con pruebas de token y de rol | 100 % con las cinco categorías | Las cinco categorías y un análisis dinámico automatizado (OWASP ZAP) en el pipeline | Reporte de pruebas en CI, en cada pull request | E01–E05 |
| OKR-2 | **Defectos pendientes de QA:** defectos de severidad alta o crítica abiertos al cierre de una épica | — | 0 críticos y hasta 2 altos | 0 altos | 0 de severidad media o superior | Informe de QA al cierre de cada épica | E01–E05 |
| OKR-3 | **Cobertura de criterios de aceptación:** proporción de criterios de aceptación de las historias cubiertos por pruebas automatizadas de backend y frontend | — | 80 % | 100 % | 100 %, con flujos de extremo a extremo en CI | Verificación de cada historia en `bmad-build`, consolidada en la retrospectiva de la épica (`bmad-retrospective`) | E01–E05 |
| OKR-4 | **Recorrido documentado:** alcance del recorrido de BMad documentado en el manual | Fase de análisis (brief) | Desde el brief hasta E01 implementada y aceptada | Hasta E05, incluidas la revisión de código y la retrospectiva | Las siete épicas | Revisión del responsable al cierre de cada épica | Todas |
| OKR-6 | **Tiempo de agendamiento:** tiempo transcurrido desde el ingreso del paciente hasta la visualización de la cita confirmada | Varios mensajes por WhatsApp | Hasta 3 min | Hasta 1 min | Hasta 30 s | Sesión de QA sobre el recorrido del paciente, al cierre de E05 | E03–E05 |

## Invariants

- **INV-1 — Solo pacientes con ficha:** SI una persona ausente de la lista de pacientes con ficha intenta registrarse o agendar una cita, ENTONCES el backend deberá rechazar la solicitud.
- **INV-4 — Cada paciente ve solo lo suyo:** SI un paciente solicita información de otro paciente, ENTONCES el backend deberá denegar el acceso.
- **INV-7 — Segundo factor:** CUANDO un usuario de cualquier rol inicia sesión, Keycloak deberá exigir, además de la contraseña, un código de una aplicación de autenticación.

También obligan, con el texto del ticket de la iniciativa: INV-6, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17.

## Done when

- Un paciente de la lista completa su registro e inicia sesión con segundo factor (INV-7).
- Una persona ausente de la lista no logra registrarse (INV-1).
- El registro muestra el aviso de privacidad y guarda el consentimiento explícito del paciente.

## Boundaries

- Non-goal: segundo factor por SMS.
- Non-goal: derechos del titular y demás obligaciones de la LOPDP pendientes en OQ-4.
- Touch point: lista de pacientes con ficha — condiciona el registro; owner: epic-pacientes-con-ficha.

## References

- parent — _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md, sección Capabilities
- prd — _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md, sección Mapa de épicas (E03)
- architecture — _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md, AD-2, AD-8, AD-12 y AD-13

## Notes

- Reservado para esta épica (PRD): Consentimiento explícito del paciente para el tratamiento de sus datos de salud y aviso de privacidad visible en el registro, como cumplimiento demostrativo de la LOPDP (OQ-4).
- Open question: OQ-1 — ¿qué correo prevalece cuando el paciente tiene cuenta y su correo difiere del de la lista? Responsable: Epic Inception de E03.
- Decision: 2026-12-24 — Si E01 no crea la base de la app móvil, la crea esta épica y epic-agenda-del-medico la espera.
