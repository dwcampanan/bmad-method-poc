---
type: initiative
title: "Agendamiento de citas para un consultorio médico"
okrs: [OKR-1, OKR-2, OKR-3, OKR-4, OKR-5, OKR-6]
sources:
  - _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md
companions:
  - _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md
risk: high
---

# Agendamiento de citas para un consultorio médico

## Description

Los pacientes con ficha de un consultorio de Quito, o la recepcionista en su nombre, reservan una hora exacta dentro de la agenda que define el médico y reciben la confirmación por correo. Hoy cada cita depende de que el médico responda una llamada o un mensaje y la anote en una libreta. Es un producto nuevo y, a la vez, el caso de estudio del manual de BMad: si el realismo del producto y el manual entran en conflicto, prevalece el manual.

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

Métrica de contrapeso: número de pruebas que fallan de forma intermitente en CI. Resguarda la validez de OKR-1 y OKR-3.

## Capabilities

| ID | Capacidad o entrega | Épicas responsables | OKR que mueve |
| --- | --- | --- | --- |
| CAP-1 | **Personal del consultorio:** cuentas del médico y de la recepcionista, administradas por el administrador | E01 | OKR-1, OKR-2, OKR-3, OKR-4 |
| CAP-2 | **Acceso seguro con segundo factor:** inicio de sesión de todos los roles | E01, E03 | OKR-1, OKR-2, OKR-3 |
| CAP-3 | **Lista de pacientes con ficha:** habilita el acceso al resto del sistema | E02 | OKR-1, OKR-2, OKR-3 |
| CAP-4 | **Registro del paciente:** creación de la cuenta, condicionada a la lista | E03 | OKR-1, OKR-6 |
| CAP-5 | **Agenda y disponibilidad:** bloques de atención y cálculo de franjas | E04 | OKR-1, OKR-6 |
| CAP-6 | **Ciclo de vida de la cita:** reserva y, después, cancelación, reprogramación e inasistencias | E05, E06 | OKR-1, OKR-6 |
| CAP-7 | **Notificaciones por correo:** confirmación y, después, recordatorios | E05, E07 | OKR-5 |
| E01 | **Personal del consultorio:** el administrador crea las cuentas del médico y de la recepcionista, y ambos inician sesión con segundo factor | E01 | OKR-1, OKR-2, OKR-3, OKR-4 |
| E02 | **Pacientes con ficha:** el médico o la recepcionista administran la lista que habilita el acceso | E02 | OKR-1, OKR-2, OKR-3 |
| E03 | **Registro y acceso:** el paciente de la lista crea su cuenta e inicia sesión con segundo factor | E03 | OKR-1, OKR-2, OKR-3, OKR-6 |
| E04 | **Agenda del médico:** el médico configura sus bloques y el sistema calcula las franjas disponibles | E04 | OKR-1, OKR-2, OKR-3, OKR-6 |
| E05 | **Agendamiento con confirmación:** el paciente o la recepcionista reservan una franja, y el paciente y el médico reciben el correo | E05 | OKR-1, OKR-2, OKR-3, OKR-5, OKR-6 |
| E06 | **Cambios a la cita:** cancelación, reprogramación e inasistencias (versión posterior) | E06 | OKR-4 |
| E07 | **Recordatorios:** correo el día anterior a la cita, o tras la confirmación si es para el mismo día (versión posterior) | E07 | OKR-4 |

## Invariants

**Acceso y agenda**

- **INV-1 — Solo pacientes con ficha:** SI una persona ausente de la lista de pacientes con ficha intenta registrarse o agendar una cita, ENTONCES el backend deberá rechazar la solicitud.
- **INV-2 — Una cita por franja:** SI llegan varias solicitudes de reserva para la misma franja, incluso simultáneas, ENTONCES el backend deberá confirmar una sola cita en esa franja.
- **INV-3 — Capacidad respetada:** SI una reserva haría que un bloque supere la capacidad configurada por el médico, ENTONCES el backend deberá rechazar la reserva.
- **INV-4 — Cada paciente ve solo lo suyo:** SI un paciente solicita información de otro paciente, ENTONCES el backend deberá denegar el acceso.
- **INV-5 — El consultorio ve a todos:** El backend deberá permitir al médico y a la recepcionista consultar la información de todos los pacientes, para contactarlos cuando sea necesario.
- **INV-18 — La agenda es del médico:** SI un usuario distinto del médico intenta configurar los bloques de atención o su capacidad, ENTONCES el backend deberá rechazar el cambio.
- **INV-19 — Una cita diaria por paciente:** SI un paciente ya tiene una cita en una fecha, ENTONCES el backend deberá rechazar otra reserva del mismo paciente para esa fecha.
- **INV-20 — El administrador solo gestiona al personal:**
  - El backend deberá permitir al administrador crear y mantener las cuentas del médico y de la recepcionista.
  - SI el administrador solicita información de un paciente, ENTONCES el backend deberá denegar el acceso.

**Identidad y sesiones**

- **INV-6 — Tokens de Keycloak:** El backend deberá autenticar y autorizar cada solicitud solo con tokens emitidos por Keycloak.
- **INV-7 — Segundo factor:** CUANDO un usuario de cualquier rol inicia sesión, Keycloak deberá exigir, además de la contraseña, un código de una aplicación de autenticación.
- **INV-8 — Sesiones cortas:**
  - Keycloak deberá emitir tokens con el tiempo de expiración corto que fije la arquitectura (OQ-10).
  - El backend deberá emitir las cookies con los atributos HttpOnly y Secure.

**Protección de datos**

- **INV-9 — Entradas validadas:**
  - CUANDO el backend recibe un dato del usuario por formulario, URL o API, el backend deberá validar su tipo, longitud y formato.
  - El backend deberá sanear cada dato del usuario antes de usarlo, para prevenir la inyección XML y XSS.
  - El backend deberá ejecutar cada consulta a la base de datos con parámetros, para prevenir la inyección SQL.
- **INV-10 — Cifrado en tránsito:**
  - Cada componente del sistema deberá comunicarse solo por HTTPS con TLS 1.2 o superior.
  - Las aplicaciones web y móvil y el backend deberán cifrar con JWE la carga útil que intercambian.
- **INV-11 — Cifrado en reposo:**
  - El backend deberá almacenar cifrados los datos sensibles (OQ-9), en la base de datos y en disco.
  - Keycloak deberá almacenar las contraseñas con un algoritmo de hash seguro (bcrypt o Argon2), nunca en texto plano.
- **INV-12 — Secretos fuera del código:**
  - Cada componente del sistema deberá obtener sus secretos del servicio de secretos.
  - El equipo de desarrollo no deberá subir secretos al repositorio.

**Auditoría, registros y errores**

- **INV-13 — Huella de auditoría:** el diseño de la auditoría corresponde a la arquitectura (OQ-6).
  - El backend deberá auditar cada lectura y cada modificación de información, con especial atención a la información sensible.
  - Como mínimo, el backend deberá auditar el alta y el cambio de cada cuenta del personal y cada cambio en la lista de pacientes.
  - Como mínimo, el backend deberá auditar quién crea cada cita (paciente o recepcionista) y quién consulta los datos de un paciente.
- **INV-14 — Logs sin datos sensibles:**
  - CUANDO ocurre un evento de seguridad, como un inicio de sesión fallido o un cambio de permisos, el backend deberá registrarlo en los logs.
  - El backend no deberá escribir datos sensibles (OQ-9) en ningún log.
- **INV-15 — Errores genéricos:** SI ocurre una falla, ENTONCES el sistema deberá mostrar al usuario un mensaje genérico, sin rutas internas, versiones ni detalles de la base de datos.

**Construcción**

- **INV-16 — Bilingüe sin textos fijos:**
  - El sistema deberá ofrecer cada pantalla y cada correo electrónico en español y en inglés.
  - El equipo de desarrollo deberá tomar todo texto visible de los recursos de localización, nunca de textos fijos en el código fuente.
- **INV-17 — Pruebas automatizadas siempre:** El equipo de desarrollo deberá entregar cada cambio con pruebas automatizadas de backend y de frontend.

## Done when

- El médico y la recepcionista, creados por el administrador, inician sesión con segundo factor, y la auditoría identifica a quien creó cada cuenta (E01, INV-7, INV-13).
- En QA, un paciente de la lista se registra, inicia sesión y ve su cita confirmada en un máximo de 1 minuto, y una persona fuera de la lista no logra registrarse (OKR-6, INV-1).
- Ante dos solicitudes simultáneas sobre la misma franja, el backend confirma una sola cita, y el correo llega al paciente y al médico en menos de 1 minuto (OKR-5, INV-2).
- El reporte de CI muestra las cinco categorías de pruebas negativas en el 100 % de los endpoints y el 100 % de los criterios de aceptación con pruebas automatizadas (OKR-1, OKR-3).
- Cada informe de QA de E01 a E05 cierra con 0 defectos críticos y 0 altos abiertos (OKR-2).
- El manual documenta el recorrido de BMad hasta E05, incluidas la revisión de código y la retrospectiva (OKR-4).

## Boundaries

- Non-goal: agenda pública para personas sin ficha médica en el consultorio.
- Non-goal: soporte para varios médicos.
- Non-goal: notificaciones por WhatsApp.
- Non-goal: segundo factor por SMS en la primera versión.
- Non-goal: liberación a producción; las mediciones se toman en CI y en QA.
- Touch point: Keycloak — cuentas, segundo factor y tokens; owner: E01.
- Touch point: Infisical — secretos del Api y del Gateway; owner: E01.
- Touch point: servidor de correo (Mailpit fuera de producción) — confirmaciones y recordatorios; owner: E05.

## References

- prd — _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md, secciones OKR, Invariantes, Matriz de capacidades y Mapa de épicas
- architecture — _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md, secciones Decisiones de arquitectura (AD-1 a AD-17) y Preparación de ambientes
- brief — _bmad-output/brief-agendamiento-citas/brief-agendamiento-citas.md

## Notes

- Decision: 2026-12-24 — La preparación de ambientes (AD-17) es la primera entrada de E01, con participación de una persona (`hitl = true`), y las demás historias de E01 la esperan. No va al backlog porque `tickets.py` no permite que una historia de épica espere a un ticket del backlog. No es una épica porque no entrega ninguna capacidad y alteraría el mapa del PRD. Es una excepción a la regla de no crear historias de preparación, exigida por AD-17 para contener R-1.
- Decision: 2026-12-24 — La preparación de ambientes puede empezar antes de la Epic Inception de E01, porque la lista de AD-17 ya fija su contenido.
- Decision: 2026-12-24 — La arquitectura base resuelve OQ-5 (AD-4), OQ-6 (AD-7), OQ-8 (AD-9, AD-10, AD-17), OQ-9 (AD-8) y OQ-10 (AD-13).
- Decision: 2026-12-24 — «Inyección SQL» en INV-9 y OKR-1 se prueba como inyección NoSQL, porque la base es MongoDB (AD-5 y convenciones de la arquitectura base).
- Decision: 2026-12-24 — La iniciativa se cierra con E01 a E05 aceptadas en la banda Bueno; antes del cierre, E06 y E07 se construyen o se descartan con su motivo.
- Decision: 2026-12-24 — El corte en épicas adopta el mapa del PRD con un cambio: E07 espera también a E06, para no recordar citas canceladas o reprogramadas.
- Decision: 2026-12-24 — E01 decide en su Epic Inception si crea la base de la app móvil; si no, la crea E03 y E04 la espera.
- Decision: 2026-12-24 — La arquitectura base admite dos excepciones: los secretos de arranque quedan fuera del servicio de secretos (INV-12, AD-9), y el tramo entre `infisical-proxy` e Infisical va sin TLS (INV-10, AD-15).
- Open question: OQ-1 — ¿qué correo prevalece cuando el paciente tiene cuenta y su correo difiere del de la lista? Responsable: Epic Inception de E03.
- Open question: OQ-3 — ¿cómo se tratan las inasistencias y existe un plazo mínimo para cancelar o reprogramar? Responsable: Epic Inception de E06.
- Open question: OQ-7 — ¿qué pasa con las citas confirmadas cuando el médico reduce o elimina un bloque? Responsable: Epic Inception de E04.
- Open question: OQ-4 — ¿cómo se cumplen los derechos del titular, la notificación de vulneraciones, la conservación y la transferencia internacional de la LOPDP? Responsable: responsable de la prueba de concepto, con validación legal, antes de una liberación real.
- Open question: ¿dónde se registra el idioma preferido de quien recibe un correo, incluido el paciente sin cuenta? La arquitectura base lo usa para los correos (INV-16), pero el PRD no lo define. Responsable: John, antes de la Epic Inception de E02.
- Decision: 2026-12-24 — El paso 2 de la preparación de ambientes prueba el certificado del Gateway con un servidor temporal de OpenSSL (AD-17). La historia de E01 que crea el Gateway comprueba que el navegador lo abre sin advertencia.
- Open question: `AGENTS.md` pide user-secrets en desarrollo y AD-9 los limita a las credenciales de la identidad de máquina de Infisical. Responsable: `bmad-project-context`, antes de la primera historia.
- Parked: proveedor de correo real con SPF, DKIM y DMARC (R-4), y KMS remoto para la clave maestra de cifrado; se revisan antes de una liberación real.
- Parked: análisis dinámico con OWASP ZAP, banda Excelente de pruebas negativas; se revisa después de E05.
