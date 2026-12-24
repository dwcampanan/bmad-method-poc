---
type: epic
title: "Personal del consultorio"
parent: initiative-agendamiento-citas
covers: [E01, CAP-1, CAP-2]
okrs: [OKR-1, OKR-2, OKR-3, OKR-4]
invariants: [INV-6, INV-7, INV-8, INV-9, INV-10, INV-11, INV-12, INV-13, INV-14, INV-15, INV-16, INV-17, INV-20]
sources:
  - _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md
refined: false
risk: high
---

# Personal del consultorio

## Description

El administrador administra las cuentas del médico y de la recepcionista con sus datos básicos: nombres completos, correo electrónico y teléfono. Es la primera épica que persiste información, así que valida por primera vez la base de seguridad completa: tokens de Keycloak, JWE, validación de entradas, cifrado en reposo y auditoría. Su aceptación es la condición de continuidad del caso.

## Outcome

El médico y la recepcionista entran al sistema con su propia cuenta y segundo factor, creada por el administrador.

## OKRs

| ID | Medida | Situación actual | Aceptable | Bueno | Excelente | Medición y frecuencia | Épicas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | **Pruebas negativas por endpoint:** proporción de endpoints con pruebas automatizadas para solicitudes sin token, con rol no autorizado, con carga útil sin cifrado JWE, con datos inválidos y con inyección SQL | — | 100 % con pruebas de token y de rol | 100 % con las cinco categorías | Las cinco categorías y un análisis dinámico automatizado (OWASP ZAP) en el pipeline | Reporte de pruebas en CI, en cada pull request | E01–E05 |
| OKR-2 | **Defectos pendientes de QA:** defectos de severidad alta o crítica abiertos al cierre de una épica | — | 0 críticos y hasta 2 altos | 0 altos | 0 de severidad media o superior | Informe de QA al cierre de cada épica | E01–E05 |
| OKR-3 | **Cobertura de criterios de aceptación:** proporción de criterios de aceptación de las historias cubiertos por pruebas automatizadas de backend y frontend | — | 80 % | 100 % | 100 %, con flujos de extremo a extremo en CI | Verificación de cada historia en `bmad-build`, consolidada en la retrospectiva de la épica (`bmad-retrospective`) | E01–E05 |
| OKR-4 | **Recorrido documentado:** alcance del recorrido de BMad documentado en el manual | Fase de análisis (brief) | Desde el brief hasta E01 implementada y aceptada | Hasta E05, incluidas la revisión de código y la retrospectiva | Las siete épicas | Revisión del responsable al cierre de cada épica | Todas |

## Invariants

- **INV-7 — Segundo factor:** CUANDO un usuario de cualquier rol inicia sesión, Keycloak deberá exigir, además de la contraseña, un código de una aplicación de autenticación.
- **INV-13 — Huella de auditoría:** el diseño de la auditoría corresponde a la arquitectura (OQ-6).
  - El backend deberá auditar cada lectura y cada modificación de información, con especial atención a la información sensible.
  - Como mínimo, el backend deberá auditar el alta y el cambio de cada cuenta del personal y cada cambio en la lista de pacientes.
  - Como mínimo, el backend deberá auditar quién crea cada cita (paciente o recepcionista) y quién consulta los datos de un paciente.
- **INV-20 — El administrador solo gestiona al personal:**
  - El backend deberá permitir al administrador crear y mantener las cuentas del médico y de la recepcionista.
  - SI el administrador solicita información de un paciente, ENTONCES el backend deberá denegar el acceso.

También obligan, con el texto del ticket de la iniciativa: INV-6, INV-8, INV-9, INV-10, INV-11, INV-12, INV-14, INV-15, INV-16, INV-17.

## Done when

- El administrador crea la cuenta del médico y la de la recepcionista, y ambos inician sesión con segundo factor (INV-7).
- El registro de auditoría identifica a quien creó cada cuenta (INV-13).
- Los ambientes de desarrollo y QA pasan las verificaciones de la lista de AD-17.

## Boundaries

- Non-goal: cuentas de pacientes; owner: epic-registro-y-acceso.
- Non-goal: pantalla para crear administradores; la única cuenta de administrador se aprovisiona en Keycloak.
- Touch point: Keycloak e Infisical — esta épica los pone en marcha y las demás los usan.

## References

- parent — _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md, sección Capabilities
- prd — _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md, sección Mapa de épicas (E01)
- architecture — _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md, AD-1 a AD-5, AD-7 a AD-9 y AD-12 a AD-17

## Notes

- Reservado para esta épica (PRD): «Solo existe una cuenta de administrador, debe existir una pantalla que crear el médico y recepcionista. Con la información básica de cada uno: nombres completos, dirección de correo electrónico, teléfono.»
- Reservado para esta épica (PRD): «De todos los campos se debe realizar validaciones como: tipo de dato, longitud, expresiones regulares.»
- Decision: 2026-12-24 — La preparación de ambientes (AD-17) es la primera entrada, las demás historias la esperan y puede empezar antes de la Epic Inception.
- Decision: 2026-12-24 — La historia que crea el Gateway retira el archivo Compose de preparación y comprueba que el navegador abre el Gateway y el inicio de sesión sin advertencia de certificado, que `/admin/` y `/realms/master/` se rechazan, y que la consola de Keycloak sigue en `127.0.0.1` (AD-15, AD-17).
- Open question: ¿el médico entra desde la app móvil ya en esta épica? Si no, epic-registro-y-acceso crea la base de la app y epic-agenda-del-medico la espera. Responsable: Epic Inception de E01.
