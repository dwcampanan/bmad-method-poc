---
title: "Agendamiento de citas para un consultorio médico"
template: prd
version: 1.5.0
status: final
created: "2026-12-02"
updated: "2026-12-04"
sources:
  - _bmad-output/brief-agendamiento-citas/brief-agendamiento-citas.md
  - _bmad-output/brief-agendamiento-citas/brief-agendamiento-citas.html
---

# Agendamiento de citas para un consultorio médico

## Contenido

- [Problema y usuarios](#problema-y-usuarios)
- [OKR](#okr)
- [Alcance y exclusiones](#alcance-y-exclusiones)
- [Invariantes](#invariantes)
- [Sustantivos compartidos y sistemas externos](#sustantivos-compartidos-y-sistemas-externos)
- [Recorridos](#recorridos)
- [Matriz de capacidades](#matriz-de-capacidades)
- [Mapa de épicas](#mapa-de-épicas)
- [Decisiones diferidas y riesgos](#decisiones-diferidas-y-riesgos)

## Problema y usuarios

Este documento está dirigido a los responsables de construir las épicas: arquitectura, la Product Owner (Sofia) y los agentes de desarrollo. Se basa en el [brief del proyecto](../../brief-agendamiento-citas/brief-agendamiento-citas.md). Se trata de un producto nuevo y, a la vez, de un caso ilustrativo para el manual de BMad ubicado en [docs/manual-bmad/](../../../docs/manual-bmad/). En caso de conflicto entre el realismo del producto y las necesidades del manual, prevalecen estas últimas.

**Problema.** Un médico de Quito atiende a un número reducido de pacientes, todos con ficha médica en su consultorio, en dos bloques diarios: de 11:00 a 14:00 y desde las 17:30 hasta concluir la atención. Actualmente, cada cita se acuerda por llamada telefónica o WhatsApp y se registra en una libreta física. El agendamiento depende, por tanto, de la disponibilidad del médico para responder: interrumpe su trabajo y deja sin respuesta a quienes escriben fuera del horario de atención. A ello se suman costos secundarios: acordar un horario requiere varios mensajes, la agenda solo puede consultarse en el lugar donde se encuentra la libreta y existe riesgo de doble agendamiento.

**Solución.** Una plataforma compuesta por una aplicación web en Angular, una aplicación móvil en Blazor y un backend en .NET 10. En ella, los pacientes con ficha, o la recepcionista en su nombre, reservan una hora exacta dentro de la agenda definida por el médico y reciben una confirmación inmediata por correo electrónico.

| Usuario | Canal | Necesidad |
|---|---|---|
| Paciente con ficha | Web y aplicación móvil | Obtener una cita en cualquier momento, sin depender de la respuesta del médico |
| Médico | Web y aplicación móvil | Controlar cuántos pacientes recibe, en qué horarios y a quiénes atiende |
| Recepcionista | Web | Mantener la lista de pacientes con ficha y agendar a quienes llaman al teléfono convencional |
| Administrador | Web | Crear y mantener las cuentas del médico y de la recepcionista; no accede a la información de los pacientes |

**Quedan excluidos como usuarios:** las personas sin ficha médica en el consultorio, puesto que el sistema no constituye una agenda pública, y otros médicos.

## OKR

La evaluación se realiza en tres instancias sucesivas: las pruebas automatizadas de backend y frontend, el equipo de QA y el responsable de la prueba de concepto. Al no existir un ambiente productivo, las mediciones se toman en el pipeline de integración continua y en el ambiente de QA.

**Objetivo 1 — Demostrar con evidencia verificable que la API es segura.**

| Id | Medida | Situación actual | Aceptable | Bueno | Excelente | Medición y frecuencia | Épicas |
|---|---|---|---|---|---|---|---|
| OKR-1 | **Pruebas negativas por endpoint:** proporción de endpoints con pruebas automatizadas para solicitudes sin token, con rol no autorizado, con carga útil sin cifrado JWE, con datos inválidos y con inyección SQL | — | 100 % con pruebas de token y de rol | 100 % con las cinco categorías | Las cinco categorías y un análisis dinámico automatizado (OWASP ZAP) en el pipeline | Reporte de pruebas en CI, en cada pull request | E01–E05 |
| OKR-2 | **Defectos pendientes de QA:** defectos de severidad alta o crítica abiertos al cierre de una épica | — | 0 críticos y hasta 2 altos | 0 altos | 0 de severidad media o superior | Informe de QA al cierre de cada épica | E01–E05 |
| OKR-3 | **Cobertura de criterios de aceptación:** proporción de criterios de aceptación de las historias cubiertos por pruebas automatizadas de backend y frontend | — | 80 % | 100 % | 100 %, con flujos de extremo a extremo en CI | Verificación de cada historia en `bmad-build`, consolidada en la retrospectiva de la épica (`bmad-retrospective`) | E01–E05 |

**Objetivo 2 — Documentar en el manual el recorrido completo de BMad, de modo que otro desarrollador pueda reproducirlo.**

| Id | Medida | Situación actual | Aceptable | Bueno | Excelente | Medición y frecuencia | Épicas |
|---|---|---|---|---|---|---|---|
| OKR-4 | **Recorrido documentado:** alcance del recorrido de BMad documentado en el manual | Fase de análisis (brief) | Desde el brief hasta E01 implementada y aceptada | Hasta E05, incluidas la revisión de código y la retrospectiva | Las siete épicas | Revisión del responsable al cierre de cada épica | Todas |

**Objetivo 3 — Permitir que el paciente obtenga su cita sin depender del médico.**

| Id | Medida | Situación actual | Aceptable | Bueno | Excelente | Medición y frecuencia | Épicas |
|---|---|---|---|---|---|---|---|
| OKR-5 | **Oportunidad de la confirmación:** tiempo transcurrido entre la confirmación de la cita y la recepción del correo | Inmediata, sujeta a la disponibilidad del médico | Menos de 5 min | Menos de 1 min | Menos de 10 s | Prueba de extremo a extremo con un buzón de prueba en CI y sesión de QA | E05 |
| OKR-6 | **Tiempo de agendamiento:** tiempo transcurrido desde el ingreso del paciente hasta la visualización de la cita confirmada | Varios mensajes por WhatsApp | Hasta 3 min | Hasta 1 min | Hasta 30 s | Sesión de QA sobre el recorrido del paciente, al cierre de E05 | E03–E05 |

**Métrica de contrapeso:**

- **Pruebas inestables:** número de pruebas que fallan de forma intermitente en CI. Resguarda la validez de OKR-1 y OKR-3, ya que una cobertura elevada sustentada en pruebas inestables carece de valor probatorio.

## Alcance y exclusiones

**Incluido en la primera versión:**

- Administración de las cuentas del personal (médico y recepcionista) por parte de un administrador.
- Lista de pacientes con ficha, administrada por el médico o la recepcionista.
- Registro e inicio de sesión, restringidos a los pacientes de la lista.
- Configuración de la agenda por parte del médico.
- Agendamiento con hora exacta, efectuado por el paciente o por la recepcionista.
- Confirmación por correo electrónico.
- Disponibilidad en español e inglés de todo texto visible.
- Seguridad y protección de datos desde el inicio, incluidos el consentimiento explícito del paciente y el aviso de privacidad como cumplimiento demostrativo de la LOPDP.

**Previsto para versiones posteriores:**

- Cancelaciones, reprogramaciones e inasistencias (E06). Se incorporan después de E05, siempre que E01 haya sido implementada y aceptada, conforme a la condición de continuidad establecida en el brief.
- Recordatorio el día anterior a la cita o, si la cita es para el mismo día, inmediatamente después de su confirmación (E07).
- Segundo factor de autenticación por SMS. Se incorpora si el código mediante aplicación de autenticación resulta una barrera para los pacientes.

**Fuera del horizonte inmediato:**

- Notificaciones por WhatsApp.
- Soporte para varios médicos.

## Invariantes

Las siguientes reglas son de cumplimiento obligatorio para todas las épicas y no admiten cumplimiento parcial. En esta versión, el cumplimiento de la LOPDP tiene carácter demostrativo (véase OQ-4).

Cada regla sigue un patrón EARS en español: «El <actor> deberá…», «CUANDO <evento>, el <actor> deberá…» o «SI <condición>, ENTONCES el <actor> deberá…». Una invariante con varias reglas las agrupa bajo su mismo ID, una regla por línea.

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

## Sustantivos compartidos y sistemas externos

| Sustantivo | Definición | Estados principales | Sistema de registro |
|---|---|---|---|
| **Paciente con ficha** | Persona habilitada en la lista del consultorio, identificada de forma única por su número de identificación y con un correo electrónico válido | Habilitado, deshabilitado | Base de datos del backend |
| **Miembro del personal** | Médico o recepcionista, con nombres completos, correo electrónico y teléfono, dado de alta por el administrador | Activo, inactivo (a confirmar en la Epic Inception de E01) | Base de datos del backend y Keycloak |
| **Cuenta** | Identidad y credenciales de un usuario: paciente, recepcionista, médico o administrador | Sin cuenta, activa, bloqueada | Keycloak |
| **Bloque de atención** | Definición, establecida por el médico para un día de la semana y un horario (mañana o tarde), de la hora de inicio y del número máximo de pacientes que atiende | Vigente, reemplazado | Base de datos del backend |
| **Franja** | Hora exacta de 30 minutos dentro de un bloque. Se calcula en el momento de la consulta a partir de los bloques y las citas, y no se almacena | Libre, ocupada | Calculada |
| **Cita** | Franja reservada para un paciente, con su fecha y hora exactas | Confirmada (E06 incorpora cancelada, reprogramada e inasistida) | Base de datos del backend |
| **Confirmación** | Correo electrónico que notifica al paciente y al médico la reserva de la cita | Pendiente, enviada, fallida | Base de datos del backend y servidor de correo |
| **Registro de auditoría** | Constancia de quién realizó o consultó qué información y cuándo (INV-13) | — | Definido por la arquitectura (OQ-6) |

Por simplicidad, la franja se calcula en el momento de la consulta y el bloque se define por día de la semana, no por fecha. En consecuencia, la cita almacena su fecha y hora, y el tratamiento de las citas ya confirmadas cuando el médico modifica un bloque se decide en E04 (OQ-7).

```mermaid
erDiagram
    MIEMBRO_DEL_PERSONAL ||--|| CUENTA : "accede con"
    PACIENTE_CON_FICHA ||--o| CUENTA : "se registra con"
    BLOQUE_DE_ATENCION ||--|{ FRANJA : "se divide en"
    FRANJA ||--o| CITA : "la ocupa"
    PACIENTE_CON_FICHA ||--o{ CITA : "tiene"
    CITA ||--|| CONFIRMACION : "genera"
```

**Sistemas externos:**

| Sistema | Información intercambiada | Responsable del sistema externo |
|---|---|---|
| Keycloak | Cuentas, inicio de sesión con segundo factor y tokens | Por definir (OQ-8) |
| Servidor de correo | Correos de confirmación dirigidos al paciente y al médico | Proveedor externo, por definir (OQ-8) |
| Servicio de secretos | Claves, cadenas de conexión y llaves de JWE | Por definir (OQ-8) |

```mermaid
flowchart LR
    Web[Web Angular] -- JWE sobre HTTPS --> API[Backend .NET 10]
    App[App Blazor] -- JWE sobre HTTPS --> API
    Web -- inicio de sesión --> KC[Keycloak]
    App -- inicio de sesión --> KC
    KC -- claves para validar tokens --> API
    API -- alta de cuentas --> KC
    API -- confirmaciones --> Mail[Servidor de correo]
    Vault[Servicio de secretos] -- secretos --> API
```

## Recorridos

En la actualidad, el médico o la recepcionista acuerdan cada cita por teléfono o WhatsApp, y el médico comunica a la recepcionista los días en que atiende en cada horario. Con el sistema, los recorridos son los siguientes:

- **UJ-1 — El paciente agenda solo:** el paciente inicia sesión con su segundo factor (E03), selecciona la fecha deseada y consulta las horas disponibles; si no las hay, el sistema le presenta la siguiente fecha con disponibilidad (E04). Reserva una hora (E05), y tanto él como el médico reciben el correo de confirmación (E05).
- **UJ-2 — La recepcionista agenda a quien llama:** el paciente llama al teléfono convencional y solicita una fecha. La recepcionista lo localiza en la lista (E02), consulta las horas disponibles en esa fecha o le propone otra (E04) y, con la conformidad del paciente, reserva la hora en su nombre (E05). El paciente y el médico reciben el correo de confirmación (E05).
- **UJ-3 — El médico arma su semana:** el médico define los días en que atiende en la mañana y en la tarde, así como el número máximo de pacientes de cada horario (E04), sin necesidad de comunicarlo a la recepcionista.
- **UJ-4 — El médico se prepara para la consulta:** el médico recibe un correo por cada cita agendada, lo que le permite anticipar, a partir de su conocimiento de cada paciente, qué consultas requerirán más tiempo. El día de atención consulta la relación de pacientes y sus horas, y los recibe en el consultorio (E05). El correo tiene fines exclusivamente informativos y no requiere ninguna acción en el sistema.
- **UJ-5 — Un paciente entra al sistema:** la recepcionista o el médico incorporan a la lista a un paciente con ficha (E02), y dicho paciente crea su cuenta con su número de identificación (E03).
- **UJ-6 — El administrador incorpora al personal:** el administrador crea las cuentas del médico y de la recepcionista con sus datos básicos, y cada uno inicia sesión con segundo factor (E01).

```mermaid
flowchart TD
    A[El paciente requiere una cita] --> B{¿Canal de solicitud?}
    B -- Web o aplicación móvil --> C[Inicio de sesión con segundo factor · E03]
    B -- Llamada al consultorio --> D[La recepcionista lo localiza en la lista · E02]
    C --> E[Horas disponibles en la fecha solicitada · E04]
    D --> E
    E --> F{¿Hay disponibilidad?}
    F -- No --> G[Siguiente fecha con disponibilidad · E04] --> E
    F -- Sí --> H[Reserva de la hora · E05]
    H --> I[Correo al paciente y al médico · E05]
```

## Matriz de capacidades

Cada capacidad es una función duradera del producto; las épicas son las entregas que la construyen. Una capacidad puede repartirse entre una épica inicial y otra posterior que la amplía.

| ID | Capacidad | Épicas responsables | OKR que mueve |
|---|---|---|---|
| CAP-1 | **Personal del consultorio:** cuentas del médico y de la recepcionista, administradas por el administrador | E01 | OKR-1, OKR-2, OKR-3, OKR-4 |
| CAP-2 | **Acceso seguro con segundo factor:** inicio de sesión de todos los roles | E01, E03 | OKR-1, OKR-2, OKR-3 |
| CAP-3 | **Lista de pacientes con ficha:** habilita el acceso al resto del sistema | E02 | OKR-1, OKR-2, OKR-3 |
| CAP-4 | **Registro del paciente:** creación de la cuenta, condicionada a la lista | E03 | OKR-1, OKR-6 |
| CAP-5 | **Agenda y disponibilidad:** bloques de atención y cálculo de franjas | E04 | OKR-1, OKR-6 |
| CAP-6 | **Ciclo de vida de la cita:** reserva y, después, cancelación, reprogramación e inasistencias | E05, E06 | OKR-1, OKR-6 |
| CAP-7 | **Notificaciones por correo:** confirmación y, después, recordatorios | E05, E07 | OKR-5 |

## Mapa de épicas

La implementación comienza por **E01**, por tres motivos: no depende de ninguna otra épica, es la de menor tamaño y es la primera que persiste información, de modo que valida por primera vez la base de seguridad completa. Su aceptación constituye además la condición de continuidad del caso establecida en el brief. E01 es también la épica que presenta mayor incertidumbre para el responsable de la prueba de concepto (véase R-1), razón adicional para abordarla en primer lugar.

### E01: Personal del consultorio
- **Capacidades:** CAP-1, CAP-2.
- **Alcance:** administración, por parte del administrador, de las cuentas del médico y de la recepcionista con sus datos básicos (nombres completos, correo electrónico y teléfono), e inicio de sesión del personal con segundo factor.
- **Criterio de aceptación de la épica:** el administrador crea la cuenta del médico y la de la recepcionista; ambos inician sesión con segundo factor, y el registro de auditoría identifica a quien creó cada cuenta.
- **Resultados que impulsa:** OKR-1, OKR-2, OKR-3 y OKR-4. Por ser la primera épica que persiste información, valida por primera vez la base de seguridad completa: tokens de Keycloak, cifrado JWE, validación de entradas, cifrado en reposo y auditoría.
- **Dependencias:** el diseño de la auditoría (OQ-6) y la cuenta del administrador, única y aprovisionada directamente en Keycloak.

Reservado para esta épica:
- «Solo existe una cuenta de administrador, debe existir una pantalla que crear el médico y recepcionista. Con la información básica de cada uno: nombres completos, dirección de correo electrónico, teléfono.»
- «De todos los campos se debe realizar validaciones como: tipo de dato, longitud, expresiones regulares.»

### E02: Pacientes con ficha
- **Capacidades:** CAP-3.
- **Alcance:** administración, por parte del médico o de la recepcionista, de la lista de pacientes con ficha médica, que habilita el acceso al resto del sistema. Cada paciente de la lista registra un correo electrónico válido (OQ-1).
- **Criterio de aceptación de la épica:** el alta de un paciente por parte de la recepcionista deja al paciente habilitado, y el registro de auditoría identifica a quien efectuó el alta y a quienes consultaron sus datos.
- **Resultados que impulsa:** OKR-1, OKR-2 y OKR-3.
- **Dependencias:** la autenticación del personal (E01).

### E03: Registro y acceso
- **Capacidades:** CAP-2, CAP-4.
- **Alcance:** creación de la cuenta del paciente, condicionada a que su número de identificación conste en la lista de pacientes con ficha, con los datos nombre, alias, identificación, correo, celular y contraseña; e inicio de sesión con segundo factor.
- **Criterio de aceptación de la épica:** un paciente incluido en la lista completa su registro e inicia sesión, y una persona no incluida en ella no logra registrarse (INV-1).
- **Resultados que impulsa:** OKR-1, OKR-2, OKR-3 y OKR-6.
- **Dependencias:** la lista de pacientes con ficha (E02).

Reservado para esta épica:
- Consentimiento explícito del paciente para el tratamiento de sus datos de salud y aviso de privacidad visible en el registro, como cumplimiento demostrativo de la LOPDP (OQ-4).

### E04: Agenda del médico
- **Capacidades:** CAP-5.
- **Alcance:** configuración, exclusiva del médico, de los bloques de atención por día de la semana y horario (mañana o tarde), con su capacidad máxima de pacientes; y cálculo de las franjas disponibles para una fecha determinada.
- **Criterio de aceptación de la épica:** una vez configurado un bloque, la consulta de disponibilidad de la fecha correspondiente presenta franjas de 30 minutos cuyo número no excede la capacidad definida (INV-3).
- **Resultados que impulsa:** OKR-1, OKR-2, OKR-3 y OKR-6.
- **Dependencias:** la autenticación del médico (E01).

Reservado para esta épica:
- El médico indica «los días que va en los 2 horarios (mañana y tarde) y hasta cuántos pacientes puede atender en cada horario».
- Si no hay hora en la fecha pedida, se indica otra fecha.

### E05: Agendamiento con confirmación
- **Capacidades:** CAP-6, CAP-7.
- **Alcance:** reserva de una franja disponible por parte del paciente o, en su nombre, de la recepcionista; confirmación inmediata de la cita con notificación por correo al paciente y al médico; y consulta de la agenda diaria por parte del médico.
- **Criterio de aceptación de la épica:** ante dos solicitudes simultáneas sobre la misma franja, solo una se confirma (INV-2), y el correo de confirmación se entrega dentro de la banda establecida en OKR-5.
- **Resultados que impulsa:** OKR-1, OKR-2, OKR-3, OKR-5 y OKR-6.
- **Dependencias:** la lista de pacientes con ficha (E02), las cuentas de paciente (E03) y el cálculo de disponibilidad (E04).

Reservado para esta épica:
- «La notificación de agendamiento también le debe llegar al doctor», porque conoce a sus pacientes y sabe con quién se demorará más. Solo lo mantiene enterado: no hace nada en el sistema con ella.
- El médico revisa quiénes vienen y a qué hora el día de consulta.

### E06: Cambios a la cita
- **Capacidades:** CAP-6.
- **Alcance:** cancelación y reprogramación de citas, y registro de inasistencias. Su detalle se define en la Epic Inception correspondiente.
- **Dependencias:** el agendamiento (E05).

### E07: Recordatorios
- **Capacidades:** CAP-7.
- **Alcance:** envío de un recordatorio por correo el día anterior a la cita, o inmediatamente después de la confirmación cuando la cita es para el mismo día. Su detalle se define en la Epic Inception correspondiente.
- **Dependencias:** el agendamiento y las confirmaciones por correo (E05).

## Decisiones diferidas y riesgos

| Id | Decisión o pregunta | Responsable | Plazo |
|---|---|---|---|
| OQ-1 | **Correo sin cuenta:** resuelta. La lista de pacientes con ficha registra un correo electrónico válido de cada paciente, al que se envía la confirmación cuando el paciente no tiene cuenta. Queda por decidir qué correo prevalece cuando el paciente tiene cuenta y ambos difieren | E03 | Epic Inception de E03 |
| OQ-2 | **Citas por paciente:** resuelta. Un paciente puede tener como máximo una cita por día (INV-19) | — | Resuelta |
| OQ-3 | **Inasistencias y plazos:** tratamiento de las inasistencias y existencia de un plazo mínimo para cancelar o reprogramar | E06 | Epic Inception de E06 |
| OQ-4 | **LOPDP:** en esta versión el cumplimiento es demostrativo y abarca el consentimiento explícito y el aviso de privacidad (E03). Quedan pendientes, para una liberación real y con validación legal: derechos del titular (acceso, rectificación, eliminación, oposición, portabilidad), notificación de vulneraciones, política de conservación y transferencia internacional de datos | Responsable de la prueba de concepto | Antes de una liberación real |
| OQ-5 | **JWE sobre TLS:** riesgo que mitiga el cifrado de la carga útil en adición a HTTPS | Arquitectura | Antes de la Epic Inception de E01 |
| OQ-6 | **Diseño de la auditoría:** mecanismo para auditar todas las lecturas y modificaciones (INV-13) sin registrar datos sensibles en los logs (INV-14) ni degradar el agendamiento | Arquitectura | Antes de la Epic Inception de E01 |
| OQ-7 | **Bloque modificado con citas confirmadas:** tratamiento de las citas ya confirmadas cuando el médico reduce o elimina un bloque | E04 | Epic Inception de E04 |
| OQ-8 | **Responsables de los sistemas externos:** quién despliega y opera Keycloak y el servicio de secretos, y qué proveedor de correo se utiliza | Arquitectura | Antes de la Epic Inception de E01 |
| OQ-9 | **Definición de datos sensibles:** qué datos del paciente y del personal se consideran sensibles a efectos de INV-11 e INV-14 (por ejemplo: identificación, correo, celular, nombres y datos de salud del paciente; correo y teléfono del personal) | Responsable de la prueba de concepto, con la arquitectura | Antes de la Epic Inception de E01 |
| OQ-10 | **Duración de tokens y sesiones:** tiempo de expiración del token de acceso y de la sesión inactiva (INV-8) | Arquitectura | Antes de la Epic Inception de E01 |

**Riesgos para la iniciativa**

| Id | Riesgo | Medida prevista |
|---|---|---|
| R-1 | **La base de seguridad retrasa E01:** Keycloak con segundo factor, JWE, cifrado en reposo y auditoría de lecturas se implementan por primera vez en la épica de menor tamaño. Un atraso deja al manual sin su primera épica completa, que es la condición de continuidad del caso | La arquitectura resuelve OQ-5, OQ-6, OQ-8, OQ-9 y OQ-10 antes de la Epic Inception de E01, y la épica se corta en historias que entreguen cada mecanismo de seguridad por separado |
| R-2 | **Doble frontend:** cada épica construye y prueba la aplicación web en Angular y la aplicación móvil en Blazor, lo que duplica el esfuerzo de desarrollo y de pruebas | Cada Epic Inception decide qué recorridos requieren ambas aplicaciones; los recorridos del administrador y de la recepcionista pueden limitarse a la web, conforme a la tabla de usuarios |
| R-3 | **Volumen de auditoría:** auditar todas las lecturas puede degradar el agendamiento o saturar el almacenamiento | El diseño de la auditoría (OQ-6) incluye su impacto en el rendimiento y una política de retención |
| R-4 | **Correos en spam:** si la confirmación llega a la carpeta de spam, el paciente no se entera de su cita y no se cumple OKR-5 | La arquitectura elige un proveedor de correo con autenticación del dominio (SPF, DKIM y DMARC), y la prueba de extremo a extremo de OKR-5 verifica la entrega al buzón |
