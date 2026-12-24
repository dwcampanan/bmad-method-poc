---
type: epic
title: "Pacientes con ficha"
parent: initiative-agendamiento-citas
covers: [E02, CAP-3]
okrs: [OKR-1, OKR-2, OKR-3, OKR-4]
invariants: [INV-1, INV-5, INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17, INV-20]
sources:
  - _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md
refined: false
risk: medium
---

# Pacientes con ficha

## Description

El médico o la recepcionista administran la lista de pacientes con ficha médica, que habilita el acceso al resto del sistema. Cada paciente de la lista registra un correo electrónico válido.

## Outcome

El consultorio decide qué pacientes pueden usar el sistema, y cada paciente de la lista queda habilitado.

## OKRs

| ID | Medida | Situación actual | Aceptable | Bueno | Excelente | Medición y frecuencia | Épicas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | **Pruebas negativas por endpoint:** proporción de endpoints con pruebas automatizadas para solicitudes sin token, con rol no autorizado, con carga útil sin cifrado JWE, con datos inválidos y con inyección SQL | — | 100 % con pruebas de token y de rol | 100 % con las cinco categorías | Las cinco categorías y un análisis dinámico automatizado (OWASP ZAP) en el pipeline | Reporte de pruebas en CI, en cada pull request | E01–E05 |
| OKR-2 | **Defectos pendientes de QA:** defectos de severidad alta o crítica abiertos al cierre de una épica | — | 0 críticos y hasta 2 altos | 0 altos | 0 de severidad media o superior | Informe de QA al cierre de cada épica | E01–E05 |
| OKR-3 | **Cobertura de criterios de aceptación:** proporción de criterios de aceptación de las historias cubiertos por pruebas automatizadas de backend y frontend | — | 80 % | 100 % | 100 %, con flujos de extremo a extremo en CI | Verificación de cada historia en `bmad-build`, consolidada en la retrospectiva de la épica (`bmad-retrospective`) | E01–E05 |
| OKR-4 | **Recorrido documentado:** alcance del recorrido de BMad documentado en el manual | Fase de análisis (brief) | Desde el brief hasta E01 implementada y aceptada | Hasta E05, incluidas la revisión de código y la retrospectiva | Las siete épicas | Revisión del responsable al cierre de cada épica | Todas |

## Invariants

- **INV-1 — Solo pacientes con ficha:** SI una persona ausente de la lista de pacientes con ficha intenta registrarse o agendar una cita, ENTONCES el backend deberá rechazar la solicitud.
- **INV-5 — El consultorio ve a todos:** El backend deberá permitir al médico y a la recepcionista consultar la información de todos los pacientes, para contactarlos cuando sea necesario.
- **INV-13 — Huella de auditoría:** el diseño de la auditoría corresponde a la arquitectura (OQ-6).
  - El backend deberá auditar cada lectura y cada modificación de información, con especial atención a la información sensible.
  - Como mínimo, el backend deberá auditar el alta y el cambio de cada cuenta del personal y cada cambio en la lista de pacientes.
  - Como mínimo, el backend deberá auditar quién crea cada cita (paciente o recepcionista) y quién consulta los datos de un paciente.
- **INV-20 — El administrador solo gestiona al personal:**
  - El backend deberá permitir al administrador crear y mantener las cuentas del médico y de la recepcionista.
  - SI el administrador solicita información de un paciente, ENTONCES el backend deberá denegar el acceso.

También obligan, con el texto del ticket de la iniciativa: INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-14, INV-15, INV-16, INV-17.

## Done when

- La recepcionista da de alta a un paciente y este queda habilitado (INV-1).
- El registro de auditoría identifica a quien efectuó el alta y a quienes consultaron los datos del paciente (INV-13).
- El médico y la recepcionista consultan a todos los pacientes, y el backend deniega el acceso al administrador (INV-5, INV-20).

## Boundaries

- Non-goal: creación de la cuenta del paciente; owner: epic-registro-y-acceso.
- Touch point: autenticación del personal — da acceso a la lista; owner: epic-personal-del-consultorio.

## References

- parent — _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md, sección Capabilities
- prd — _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md, sección Mapa de épicas (E02)
- architecture — _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md, AD-7, AD-8 y AD-12

## Notes

- Open question: ¿dónde se registra el idioma preferido de quien recibe un correo, incluido el paciente sin cuenta? Responsable: John, antes de la Epic Inception de E02.
