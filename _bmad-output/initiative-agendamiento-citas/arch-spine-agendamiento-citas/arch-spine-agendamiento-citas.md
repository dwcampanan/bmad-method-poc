---
title: "Arquitectura base — Agendamiento de citas para un consultorio médico"
template: arch-spine
version: 1.0.0
status: final
created: "2026-12-24"
updated: "2026-12-24"
sources:
  - _bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md
  - _bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md
  - docs/estandares/Arquitectura de referencia — Clean Architecture en .NET.md
  - docs/estandares/Observabilidad en .NET — Logs, Métricas y Trazas.md
  - docs/estandares/Migración .NET10/02-estandares/Mínimo de calidad exigible — proyectos .NET 10.md
---

# Arquitectura base — Agendamiento de citas para un consultorio médico

## Contenido

- [Contexto e invariantes heredadas](#contexto-e-invariantes-heredadas): OKR, INV y preguntas del PRD que resuelve
- [Radar de acoplamiento](#radar-de-acoplamiento): señales transversales de las notas reservadas
- [Paradigma y límites](#paradigma-y-límites): módulos, Gateway y diagrama de dependencias
- [Decisiones de arquitectura](#decisiones-de-arquitectura): AD-1 a AD-17
- [Convenciones](#convenciones): nombres, fechas, validación, idiomas, rutas
- [Stack](#stack): versiones verificadas
- [Estructura y operación](#estructura-y-operación): ambientes, Compose, preparación de ambientes, repositorio, entidades
- [Índice de contratos](#índice-de-contratos)
- [Mapa de capacidades](#mapa-de-capacidades): épica → módulos → AD
- [Decisiones diferidas](#decisiones-diferidas)
- [Preguntas abiertas](#preguntas-abiertas)

## Contexto e invariantes heredadas

Este documento es la columna de arquitectura de la [iniciativa](../initiative-agendamiento-citas.md) y se deriva del [PRD](../prd-agendamiento-citas/prd-agendamiento-citas.md). Está dirigido a quien diseña cada épica (`arch-epic`) y a los agentes que la construyen. No hay una arquitectura empresarial padre ni código existente: es un producto nuevo.

**OKR que acotan las decisiones** (ver [OKR](../prd-agendamiento-citas/prd-agendamiento-citas.md#okr)):

| OKR | Qué mide | Aceptable | Bueno |
|---|---|---|---|
| OKR-1 | Pruebas negativas por endpoint | 100 % con token y rol | 100 % con las cinco categorías |
| OKR-3 | Criterios de aceptación con pruebas automatizadas | 80 % | 100 % |
| OKR-5 | Confirmación → correo recibido | < 5 min | < 1 min |
| OKR-6 | Ingreso → cita confirmada visible | ≤ 3 min | ≤ 1 min |

**Invariantes heredadas** (ver [Invariantes](../prd-agendamiento-citas/prd-agendamiento-citas.md#invariantes)): solo pacientes con ficha (INV-1), una cita por franja (INV-2), capacidad respetada (INV-3), cada paciente ve solo lo suyo (INV-4), el consultorio ve a todos (INV-5), tokens de Keycloak (INV-6), segundo factor (INV-7), sesiones cortas (INV-8), entradas validadas (INV-9), cifrado en tránsito con JWE (INV-10), cifrado en reposo (INV-11), secretos fuera del código (INV-12), huella de auditoría (INV-13), logs sin datos sensibles (INV-14), errores genéricos (INV-15), bilingüe sin textos fijos (INV-16), pruebas automatizadas siempre (INV-17), la agenda es del médico (INV-18), una cita diaria por paciente (INV-19) y el administrador solo gestiona al personal (INV-20).

**Sustantivos compartidos:** paciente con ficha, miembro del personal, cuenta, bloque de atención, franja, cita, confirmación y registro de auditoría, con el sistema de registro que fija la [tabla del PRD](../prd-agendamiento-citas/prd-agendamiento-citas.md#sustantivos-compartidos-y-sistemas-externos).

**Normas de la organización que obligan:** la [arquitectura de referencia](<../../../docs/estandares/Arquitectura de referencia — Clean Architecture en .NET.md>), la guía de [observabilidad](<../../../docs/estandares/Observabilidad en .NET — Logs, Métricas y Trazas.md>) y el [mínimo de calidad](<../../../docs/estandares/Migración .NET10/02-estandares/Mínimo de calidad exigible — proyectos .NET 10.md>).

**Preguntas del PRD que resuelve esta columna:**

| Pregunta | Resolución |
|---|---|
| JWE sobre TLS (OQ-5) | Se mantiene JWE con claves asimétricas por sesión, terminado en el Gateway (AD-4) |
| Diseño de la auditoría (OQ-6) | Colección de solo inserción, en la misma transacción que la mutación, con retención de 1 año (AD-7) |
| Responsables de los sistemas externos (OQ-8) | El equipo opera Keycloak e Infisical en contenedores Docker (AD-9, AD-17); el correo va a Mailpit fuera de producción (AD-10) |
| Datos sensibles (OQ-9) | Lista confirmada por el responsable de la prueba de concepto (AD-8) |
| Duración de tokens y sesiones (OQ-10) | 5 minutos el token de acceso; 15 minutos de inactividad y 8 horas como máximo la sesión (AD-13) |

## Radar de acoplamiento

Señales transversales que aparecen en las notas «Reservado para esta épica» del PRD. Solo se fija aquí lo que toca a más de una épica; el resto queda para la Epic Inception de cada una.

| Nota de origen | Señal transversal | Dónde se fija |
|---|---|---|
| E01: una sola cuenta de administrador | Aprovisionamiento directo en Keycloak, fuera del backend | AD-12 |
| E01: validar tipo, longitud y expresiones regulares en todos los campos | Validación en Core, la misma para todas las épicas (INV-9) | Convenciones |
| E03: consentimiento y aviso de privacidad | Solo E03; el registro del consentimiento se audita como cualquier mutación | AD-7, E03 |
| E04: indicar otra fecha si no hay hora | Solo E04, sobre el cálculo de franjas | E04 |
| E05: el correo también va al médico | Bandeja de salida con varios destinatarios, reutilizada por E07 | AD-10, AD-11 |
| E05: el médico revisa quiénes vienen y a qué hora | Lectura de datos de pacientes, auditada | AD-7 |

## Paradigma y límites

**Paradigma:** Clean Architecture en su variante de puertos y adaptadores, según la arquitectura de referencia, dentro de un único servicio organizado como monolito modular (AD-1). Los casos de uso siguen CQRS ligero: un comando o una consulta por acción, con un pipeline de *behaviours* para validación, auditoría y medición.

**Módulos** (una carpeta con el mismo nombre en `Domain/`, `Application/` y `Api/Endpoints/`):

| Módulo | Dueño de | Épica |
|---|---|---|
| `Staff` | Miembro del personal | E01 |
| `Identity` | Enlace entre la cuenta de Keycloak y el usuario, alta de cuentas por la API de administración (la sesión vive en el Gateway) | E01, E03 |
| `Patients` | Paciente con ficha | E02, E03 |
| `Schedule` | Bloque de atención, cálculo de franjas | E04 |
| `Appointments` | Cita | E05, E06 |
| `Notifications` | Confirmación y bandeja de salida | E05, E07 |
| `Audit` | Registro de auditoría | E01 (transversal) |

**Regla entre módulos:** un módulo lee otro solo por un puerto de su `Abstractions/`, nunca por sus repositorios ni colecciones.

**Gateway:** `Agendamiento.Gateway` es el único punto de entrada de los clientes (AD-2, AD-15). No tiene dominio: no referencia Core ni Infrastructure, y la prueba de arquitectura lo hace cumplir.

```mermaid
flowchart LR
    Web[Web Angular] -->|cookie + JWE sobre TLS| Gw[Agendamiento.Gateway<br/>YARP + BFF + JWE]
    Pwa[PWA Blazor WebAssembly] -->|cookie + JWE sobre TLS| Gw
    Gw -->|OIDC y páginas de inicio de sesión| KC[Keycloak]
    Gw -->|token de Keycloak sobre TLS| Api[Agendamiento.Api<br/>endpoints]
    Api --> Core[Agendamiento.Core<br/>dominio + casos de uso]
    Api --> Infra[Agendamiento.Infrastructure<br/>adaptadores]
    Infra --> Core
    Infra --> Mongo[(MongoDB replica set)]
    Infra -->|API de administración| KC
    Infra --> Inf[Infisical]
    Gw --> Inf
    Infra --> Mail[Mailpit / SMTP]
    Api -->|OTLP| Col[OpenTelemetry Collector]
    Gw -->|OTLP| Col
```

## Decisiones de arquitectura

### AD-1 — Un solo servicio de backend

- **Binds:** all
- **Prevents:** que cada épica cree su propio servicio, base o despliegue para una carga de un médico y pocos pacientes.
- **Rule:** El backend es un único servicio con tres proyectos (`Agendamiento.Core`, `Agendamiento.Infrastructure`, `Agendamiento.Api`). Cada capacidad es un módulo (carpeta) dentro de cada proyecto, no un servicio aparte.
- **Rule:** `Agendamiento.Gateway` es un host sin dominio (AD-15), no un segundo servicio: no sigue la regla de tres proyectos ni contiene reglas de negocio.
- **Why:** la arquitectura de referencia exige tres proyectos por servicio; un segundo servicio no aporta nada a esta escala.

### AD-2 — BFF con cookie de sesión

- **Binds:** all
- **Prevents:** que la web y la app móvil manejen tokens de forma distinta o los guarden en el navegador.
- **Rule:** `Agendamiento.Gateway` actúa como BFF: ejecuta el flujo OIDC *authorization code* con PKCE contra Keycloak como cliente confidencial.
- **Rule:** El Gateway guarda los tokens en el servidor y entrega al navegador solo una cookie de sesión HttpOnly, Secure y SameSite=Strict (INV-8).
- **Rule:** El Gateway exige un encabezado antifalsificación en cada mutación.
- **Rule:** El Gateway reenvía cada solicitud de `/api` a `Agendamiento.Api` con el token de acceso de Keycloak de la sesión.
- **Rule:** `Agendamiento.Api` valida el token de Keycloak de cada solicitud (firma, emisor, audiencia y expiración) y no acepta cookies (INV-6).
- **Why:** un navegador no puede guardar un secreto; separar la sesión del negocio deja la API como servidor de recursos puro y permite probar sus endpoints con tokens (OKR-1).

### AD-3 — App móvil como PWA

- **Binds:** all
- **Prevents:** binarios nativos por plataforma y un segundo modelo de sesión.
- **Rule:** La app móvil es una aplicación Blazor WebAssembly instalable como PWA. Usa la misma sesión del Gateway (AD-2) que la web en Angular.

### AD-4 — JWE en la carga útil

- **Binds:** all
- **Prevents:** que cada cliente invente su propio esquema de cifrado de la carga útil (INV-10).
- **Rule:** El Gateway publica su clave pública en un JWKS (`/bff/jwks`). El cliente cifra el cuerpo de cada solicitud con JWE (`ECDH-ES+A256KW`, `A256GCM`) hacia esa clave.
- **Rule:** El cliente genera un par de claves efímero por sesión y envía su clave pública al Gateway. El Gateway cifra cada respuesta hacia esa clave.
- **Rule:** Angular y Blazor usan la misma biblioteca JOSE de JavaScript; Blazor la invoca por interoperabilidad con JS.
- **Rule:** El Gateway descifra cada solicitud y cifra cada respuesta; entre el Gateway y `Agendamiento.Api` la carga útil viaja sin JWE, dentro de TLS.
- **Rule:** SI una solicitud con cuerpo llega sin JWE válido, ENTONCES el Gateway la rechaza con 400 antes de reenviarla (categoría JWE de OKR-1).
- **Rule:** La clave privada del Gateway vive en el servicio de secretos (AD-9), nunca en el repositorio.
- **Why:** una clave simétrica entregada por la misma conexión TLS no agrega protección frente a esa conexión.

### AD-5 — MongoDB como base de datos

- **Binds:** all
- **Prevents:** que una épica introduzca otro motor o acceda a la base desde Core.
- **Rule:** MongoDB es la única base de datos del backend. Solo `Agendamiento.Infrastructure/Data/` usa el driver oficial de MongoDB para .NET; la prueba NetArchTest prohíbe `MongoDB.*` en Core.
- **Rule:** MongoDB Community corre en un contenedor Docker (imagen oficial `mongo`) en todos los ambientes, como *replica set* de un nodo, para permitir transacciones de varios documentos.
- **Rule:** El contenedor de MongoDB exige autenticación, TLS y un `keyFile` del *replica set*, y no publica su puerto fuera de la red de Docker en QA.
- **Rule:** Los repositorios construyen cada filtro con los *builders* tipados del driver, nunca desde JSON o texto del usuario (INV-9, inyección NoSQL).
- **Why:** elección del usuario.

### AD-6 — Integridad de la agenda por índices únicos

- **Binds:** E04, E05, E06
- **Prevents:** reservas duplicadas por condiciones de carrera entre solicitudes simultáneas.
- **Rule:** La colección de citas tiene un índice único parcial sobre fecha y hora de inicio de la franja, que solo cubre las citas en estado confirmada (INV-2).
- **Rule:** La colección de citas tiene un índice único parcial sobre paciente y fecha, que solo cubre las citas en estado confirmada (INV-19).
- **Rule:** Un cambio de estado de E06 (cancelada, reprogramada) saca la cita de ambos índices y libera la franja.
- **Rule:** El backend acepta solo una hora que pertenezca a las franjas calculadas del bloque vigente. Un bloque con capacidad N produce N franjas de 30 minutos, de modo que el índice de franja también hace cumplir INV-3.
- **Rule:** SI la inserción viola un índice único, ENTONCES el backend responde que la franja ya no está disponible, sin reintentar.

### AD-7 — Auditoría en la misma transacción (OQ-6)

- **Binds:** all
- **Prevents:** mutaciones sin huella o huellas con datos sensibles (INV-13, INV-14).
- **Rule:** El backend escribe cada registro de auditoría en una colección de solo inserción, en la misma transacción que la mutación que audita.
- **Rule:** Un *behaviour* del pipeline de casos de uso audita cada lectura de datos de un paciente o del personal.
- **Rule:** Cada registro guarda actor, rol, acción, tipo e identificador del recurso, instante UTC y `traceId`, nunca valores de campos.
- **Rule:** El backend conserva cada registro de auditoría durante 1 año; un índice TTL de MongoDB elimina los registros más antiguos (R-3).
- **Why:** a esta carga, una inserción adicional por operación no amenaza OKR-6.

### AD-8 — Cifrado explícito por campo (INV-11)

- **Binds:** all
- **Prevents:** datos sensibles legibles en la base o en sus respaldos, y que cada épica cifre a su manera.
- **Rule:** Los datos sensibles (OQ-9, resuelta) son la identificación, el correo, el celular, los nombres y el alias del paciente, y el correo y el teléfono del personal.
- **Rule:** `Agendamiento.Infrastructure` cifra cada campo sensible con el cifrado explícito de MongoDB (CSFLE, `ClientEncryption`) antes de escribirlo. MongoDB Community no ofrece cifrado automático.
- **Rule:** Los campos que se buscan por igualdad (número de identificación, correo) usan el algoritmo determinista; el resto usa el aleatorio.
- **Rule:** La búsqueda por nombre de un paciente se hace en memoria sobre la lista descifrada, nunca sobre la base.
- **Rule:** La clave maestra usa el proveedor `local` y se guarda en el servicio de secretos (AD-9); las claves de datos viven en la colección `__keyVault`.
- **Why:** MongoDB desaconseja el proveedor `local` en producción; es aceptable en la prueba de concepto y cambiar a un KMS remoto solo toca Infrastructure.

### AD-9 — Secretos en Infisical (INV-12)

- **Binds:** all
- **Prevents:** secretos en el repositorio, en `appsettings` o repartidos por componente.
- **Rule:** Infisical autoalojado en un contenedor es el servicio de secretos de todos los ambientes, desarrollo incluido, con un entorno de Infisical por ambiente (`dev`, `qa`).
- **Rule:** `Agendamiento.Api` y `Agendamiento.Gateway` leen sus secretos al arrancar con `Infisical.Sdk`, cada uno con su propia identidad de máquina y acceso solo a sus secretos.
- **Rule:** Fuera de Infisical solo quedan dos grupos: las credenciales de la identidad de máquina (user-secrets de .NET en desarrollo, variables de entorno del Compose en QA) y los secretos de arranque.
- **Rule:** Un secreto de arranque es el que un contenedor de terceros necesita para arrancar: la clave de cifrado y `AUTH_SECRET` de Infisical, las contraseñas de PostgreSQL, Redis y MongoDB, el `keyFile` de MongoDB, la contraseña inicial y la de base de datos de Keycloak, y las claves privadas TLS. Es una excepción a INV-12: Infisical no puede entregar lo que se necesita antes de que funcione.
- **Rule:** Ningún secreto que lee `Agendamiento.Api` o `Agendamiento.Gateway` es un secreto de arranque, salvo la clave privada TLS de cada uno.
- **Rule:** Un script de `deploy/compose/` genera los secretos de arranque, distintos en cada ambiente, en archivos locales que Git ignora. El Compose los monta como archivo donde la imagen lo admite (MongoDB, PostgreSQL) y los pasa por variables desde un `.env` donde no (Infisical).
- **Rule:** SI un secreto de arranque ya existe, ENTONCES el script lo conserva: Infisical no arranca si su clave de cifrado se reemplaza sin rotarla.
- **Rule:** El gestor de contraseñas del equipo guarda una copia de los secretos de arranque de QA. Sin la clave de cifrado de Infisical se pierde la clave maestra de CSFLE, y los datos cifrados quedan ilegibles.
- **Rule:** Infisical guarda la cadena de conexión de MongoDB, los secretos de los clientes de Keycloak, la clave privada de JWE, la clave maestra de CSFLE y las credenciales SMTP.
- **Rule:** SI Infisical no responde al arrancar, ENTONCES el servicio no arranca, sin valores de respaldo.
- **Rule:** En CI, cada job genera sus propios secretos de prueba efímeros y los pasa por variables de entorno; nunca usa secretos de `dev` ni de `qa`.

### AD-10 — Correo por SMTP con Mailpit fuera de producción

- **Binds:** E05, E07
- **Prevents:** acoplar el backend a un proveedor de correo y depender de un buzón real para medir OKR-5.
- **Rule:** Core declara un puerto de envío de correo; `Infrastructure/Notifications/` lo implementa por SMTP con STARTTLS.
- **Rule:** En desarrollo, CI y QA, el servidor SMTP es Mailpit (código abierto). La prueba de extremo a extremo de OKR-5 consulta la API de Mailpit.
- **Rule:** El proveedor real y la autenticación del dominio (SPF, DKIM, DMARC, R-4) quedan para antes de una liberación real.

### AD-11 — Confirmación por bandeja de salida

- **Binds:** E05, E07
- **Prevents:** citas confirmadas sin correo, o correos de citas que no se grabaron.
- **Rule:** El backend inserta la confirmación en estado *pendiente* en la misma transacción que la cita.
- **Rule:** Un servicio en segundo plano (`Infrastructure/BackgroundJobs/`) revisa las confirmaciones pendientes cada 5 segundos, envía el correo y marca la confirmación como *enviada* o *fallida*.
- **Rule:** SI el envío falla, ENTONCES el servicio reintenta hasta 3 veces con espera creciente antes de marcarla *fallida*.
- **Why:** un ciclo de 5 s más el envío cumple la banda *Good* de OKR-5 (< 1 min).

### AD-12 — Roles y propiedad en el backend

- **Binds:** all
- **Prevents:** reglas de acceso repartidas entre endpoints y clientes.
- **Rule:** Keycloak emite cuatro roles de realm: `patient`, `receptionist`, `doctor` y `admin`. `Agendamiento.Api` los traduce a políticas de autorización por endpoint.
- **Rule:** Los casos de uso de Core verifican la propiedad: un paciente solo accede a recursos cuyo paciente coincide con el `sub` del token de Keycloak (INV-4).
- **Rule:** El backend crea las cuentas del personal y de los pacientes con la API de administración de Keycloak, usando un cliente de cuenta de servicio con permisos mínimos.
- **Rule:** Keycloak exige la acción obligatoria de OTP a todo usuario del realm (INV-7). La cuenta del administrador se aprovisiona directamente en Keycloak.

### AD-13 — Duración de tokens y sesiones (OQ-10)

- **Binds:** all
- **Prevents:** que la web y la app móvil tengan sesiones de distinta duración.
- **Rule:** El token de acceso de Keycloak dura 5 minutos; el Gateway lo renueva con el token de actualización mientras la sesión siga viva.
- **Rule:** La sesión del Gateway expira tras 15 minutos de inactividad y a las 8 horas como máximo.
- **Rule:** El realm de Keycloak usa los mismos límites de sesión (inactividad de 15 minutos, máximo de 8 horas).

### AD-14 — Errores con ProblemDetails (INV-15)

- **Binds:** all
- **Prevents:** filtrar rutas, versiones o detalles de la base, y que cada cliente interprete errores distintos.
- **Rule:** `Api/ExceptionHandling/` responde cada error con ProblemDetails (RFC 9457) y un campo `code` estable en inglés (`slot.unavailable`).
- **Rule:** `Agendamiento.Gateway` responde sus propios errores (sesión, antifalsificación, JWE) con el mismo formato.
- **Rule:** Los clientes muestran el mensaje localizado que corresponde a `code`; el backend nunca envía texto para el usuario en un error.

### AD-15 — Gateway con YARP, un origen por cliente y otro para Keycloak

- **Binds:** all
- **Prevents:** CORS con credenciales, cookies que crucen sitios y un segundo punto de entrada a la API.
- **Rule:** `Agendamiento.Gateway` es un host ASP.NET Core con YARP. Sirve la web en un origen y la PWA en otro, cada uno con su propia cookie de sesión.
- **Rule:** En cada origen, el Gateway atiende `/bff` y reenvía `/api` hacia `Agendamiento.Api` (AD-2).
- **Rule:** `Agendamiento.Api` solo acepta conexiones desde la red interna de Docker; su puerto no se publica en QA.
- **Rule:** El Gateway sirve Keycloak en un tercer origen (por ejemplo, `auth.<dominio>`). Reenvía solo `/realms/` y `/resources/`, rechaza `/admin/` y `/realms/master/`, y sobrescribe los encabezados `X-Forwarded-*`. En ese origen no aplica JWE ni la sesión del BFF, y conserva la CSP de Keycloak.
- **Rule:** Los tres orígenes son subdominios de un mismo dominio, para que la cookie `SameSite=Strict` (AD-2) funcione al volver del inicio de sesión.
- **Rule:** La URL pública de Keycloak (opción `hostname`) es el emisor de todos los tokens. El Gateway y el Api se comunican con Keycloak por la red interna de Docker (`hostname-backchannel-dynamic`).
- **Rule:** En QA, las consolas de administración de Keycloak e Infisical se publican solo en `127.0.0.1` de la máquina de QA.
- **Rule:** El Gateway agrega los encabezados HSTS, CSP, `X-Content-Type-Options` y `frame-ancestors`, y no expone ninguna ruta de configuración de YARP.
- **Rule:** Cada componente se comunica por TLS 1.2 o superior, también dentro de Docker (INV-10), con una única excepción: el tramo entre `infisical-proxy` e Infisical.
- **Rule:** La imagen de Infisical no sirve TLS. Un contenedor `nginx` (`infisical-proxy`) termina TLS y es la única entrada a Infisical, que corre en una red interna compartida solo con ese proxy, PostgreSQL y Redis.
- **Rule:** PostgreSQL, Redis y `otel-collector` rechazan toda conexión de red sin TLS: PostgreSQL solo admite entradas `hostssl` en `pg_hba.conf`, Redis desactiva su puerto sin TLS (`port 0`) y los receptores OTLP del collector exigen TLS.
- **Rule:** Cada cliente verifica el certificado del servidor contra la CA del ambiente: Keycloak con `db-tls-mode=verify-server`; Infisical con `sslmode=verify-full` y `DB_ROOT_CERT` hacia PostgreSQL, y con `rediss://` y `NODE_EXTRA_CA_CERTS` hacia Redis; el Api y el Gateway con `OTEL_EXPORTER_OTLP_CERTIFICATE` hacia el collector. Ningún cliente desactiva esa verificación.
- **Rule:** Los clientes no presentan certificado propio: en PostgreSQL y Redis se autentican con contraseña (Redis usa `tls-auth-clients no`), y al collector solo se llega por la red interna de Docker.
- **Rule:** Un script de `deploy/compose/certs/` genera con OpenSSL una CA por ambiente y un certificado por contenedor (Gateway, Api, MongoDB, PostgreSQL, Redis, Keycloak, `infisical-proxy`, Mailpit y `otel-collector`). Ni la CA ni los certificados se suben al repositorio.
- **Rule:** Un archivo montado desde Windows llega al contenedor con permisos abiertos, y PostgreSQL rechaza así su clave privada. El arranque del contenedor copia la clave a una ruta interna con permisos 0600 y el usuario del servicio como dueño; lo mismo aplica al `keyFile` de MongoDB.

### AD-16 — Telemetría según el estándar de la organización

- **Binds:** all
- **Prevents:** telemetría con datos sensibles o atada a un proveedor.
- **Rule:** El backend aplica la [guía de observabilidad](<../../../docs/estandares/Observabilidad en .NET — Logs, Métricas y Trazas.md>): Serilog y OpenTelemetry solo en el host, OTLP hacia un collector, y Core declarando sus fuentes en `Diagnostics/`.
- **Rule:** El host registra la fuente `MongoDB.Driver` del driver (3.7 o superior) para trazar cada consulta.
- **Rule:** El backend registra eventos de seguridad con nombre propio (`agendamiento.auth.login_failed`, `agendamiento.auth.role_changed`) sin datos sensibles (INV-14).
- **Rule:** La métrica `agendamiento.confirmation.delivery` mide el tiempo entre la confirmación de la cita y el envío del correo, para vigilar OKR-5 en QA.

### AD-17 — Ambientes listos antes de construir

- **Binds:** all
- **Prevents:** que la primera historia de E01 cargue con instalar Keycloak, Infisical y MongoDB, o que cada desarrollador los configure distinto (R-1).
- **Rule:** Antes de la primera historia de E01, los ambientes de desarrollo y QA quedan preparados y verificados con la lista de [preparación de ambientes](#preparación-de-ambientes), con el asesoramiento de arquitectura.
- **Rule:** Toda la configuración de ambientes vive como código en `deploy/compose/` (Compose, realm de Keycloak exportado, script de certificados); nada se configura solo a mano.

## Convenciones

| Tema | Convención |
|---|---|
| Nombres | Clases, métodos, colecciones y campos en inglés (`Patient`, `appointments`, `startTime`); documentación y comentarios en español |
| Identificadores | `Guid` versión 7 (`Guid.CreateVersion7()`), guardado como binario estándar de MongoDB |
| Fechas y horas | Instantes en UTC (ISO 8601). La fecha y la hora de una cita y de un bloque se expresan en la hora local de `America/Guayaquil` |
| Validación (INV-9) | Cada comando y consulta tiene su validador de FluentValidation en `Core/Application/Validators/`, ejecutado por un *behaviour* |
| Errores | ProblemDetails con `code` estable (AD-14) |
| Textos visibles (INV-16) | Angular: `@angular/localize`, con un build por idioma servido en `/es/` y `/en/`; cambiar de idioma recarga la página sin perder la sesión. Un texto traducido nunca se pinta con `innerHTML`. Blazor: `IStringLocalizer` con `.resx`. Backend: `.resx` para correos, según el idioma preferido del destinatario |
| Mutaciones | Un caso de uso por mutación; la mutación y su auditoría van en una transacción (AD-7) |
| Logs | `[LoggerMessage]` con nombre de evento `agendamiento.<módulo>.<evento>`; nunca un dato sensible (INV-14) |
| Configuración | Clases *Options* validadas al arrancar en `Infrastructure/Configuration/`; secretos solo desde Infisical (AD-9) |
| Rutas HTTP | `/api/<módulo-en-plural>` en minúsculas con guiones, reenviadas por el Gateway; `/bff/login`, `/bff/logout`, `/bff/user` y `/bff/jwks` los atiende el Gateway |
| Pruebas (INV-17) | Por endpoint, las cinco categorías negativas de OKR-1, con «inyección SQL» leída como inyección NoSQL (AD-5) |

## Stack

Versiones verificadas en la web el 2026-12-24. Se fija la línea; el parche exacto se toma al crear cada proyecto.

| Componente | Versión |
|---|---|
| .NET SDK y runtime | 10.0 (último parche: 10.0.16, del 2026-12-08) |
| Angular | 22.3.x (`latest` en npm: 22.3.4, verificado el 2026-12-24); se usa siempre la última estable |
| Blazor WebAssembly (PWA) | .NET 10.0 |
| MongoDB Server (Community) | 8.0.x en contenedor (`mongo:8.0`), como *replica set*. Las versiones menores rápidas (8.1 a 8.3) se publican sobre todo para Atlas; la autoalojada estable es la 8.0 |
| MongoDB .NET Driver y `MongoDB.Driver.Encryption` | 3.14 o superior (trazas nativas desde 3.7) |
| Keycloak | 26.8.x (26.8.1 trae correcciones de seguridad) |
| Infisical (autoalojado) y `Infisical.Sdk` | servidor: última imagen estable; SDK 2.3.x |
| nginx (`infisical-proxy`) | última imagen estable de `nginx:alpine` |
| Mailpit | última imagen estable de `axllent/mailpit` |
| OpenTelemetry .NET | 1.19.x, según la guía de observabilidad |
| Serilog.AspNetCore | 10.0.x, según la guía de observabilidad |
| YARP (`Yarp.ReverseProxy`) | 2.3.0 |
| FluentValidation | 12.2.0 |
| NetArchTest (`NetArchTest.Rules`) | 1.3.2 |

## Estructura y operación

**Ambientes:**

| Ambiente | Dónde | Qué corre |
|---|---|---|
| Desarrollo local | Docker Desktop del desarrollador | Las dependencias en contenedores (MongoDB, Keycloak, Infisical, Mailpit, collector). El Gateway y el Api pueden correr desde el IDE, leyendo sus secretos del Infisical local (entorno `dev`) |
| CI | GitHub Actions | Build, pruebas unitarias, de arquitectura y de API contra MongoDB y Mailpit en contenedores |
| QA | Docker Compose en una máquina Windows | Todo el Compose, con Keycloak e Infisical propios del ambiente (entorno `qa`) |

**Servicios del Compose:** `gateway` (YARP, BFF, archivos estáticos de Angular y de la PWA), `api`, `mongo` (*replica set* de un nodo), `keycloak`, `infisical` con su Redis y su entrada TLS `infisical-proxy` (nginx), `postgres` (una base para Keycloak y otra para Infisical), `mailpit` y `otel-collector`. En QA, solo el `gateway` publica un puerto hacia la red; las consolas de Keycloak e Infisical se publican solo en `127.0.0.1` de esa máquina (AD-15). La consola de Mailpit se publica solo en desarrollo.

### Preparación de ambientes

Lista que ejecuta el desarrollador con asesoramiento de arquitectura antes de la primera historia de E01 (AD-17). Cada paso deja su configuración en `deploy/compose/` y termina con su verificación.

| # | Paso | Verificación |
|---|---|---|
| 1 | Instalar Docker Desktop (contenedores Linux) en el equipo de desarrollo y en la máquina Windows de QA | `docker compose version` responde |
| 2 | Generar la CA del ambiente y los certificados de cada contenedor con el script de `deploy/compose/certs/`; confiar la CA en la máquina; generar los secretos de arranque con su script (AD-9) | `openssl verify -CAfile <CA> -verify_hostname <servicio>` acepta cada certificado; el navegador abre sin advertencia un servidor temporal (`openssl s_server -www`) que usa el certificado del Gateway; `git status` no muestra ningún secreto ni certificado |
| 3 | Levantar `postgres` y Redis con TLS, y luego Infisical con `infisical-proxy`; crear el proyecto `agendamiento`, los entornos `dev` y `qa`, y una identidad de máquina para el Api y otra para el Gateway | El SDK lee por TLS un secreto de prueba con cada identidad; PostgreSQL y Redis rechazan una conexión sin TLS |
| 4 | Levantar MongoDB con TLS, autenticación y `keyFile`; iniciar el *replica set*; crear el usuario de la aplicación con permisos solo sobre su base | `rs.status()` muestra un primario; una transacción de prueba confirma |
| 5 | Generar la clave maestra de CSFLE y la clave privada de JWE, y guardarlas en Infisical junto con la cadena de conexión de MongoDB | Una prueba cifra y descifra un campo con la clave de Infisical |
| 6 | Levantar Keycloak con su base en `postgres` y su URL pública definitiva, publicado en `127.0.0.1:443` por un archivo Compose de preparación y con su nombre en `hosts`; crear el realm, los cuatro roles, el cliente confidencial del Gateway, el cliente de cuenta de servicio del Api, la duración de tokens (AD-13) y la acción obligatoria de OTP; exportar el realm, sin secretos, a `deploy/compose/` | La cuenta del administrador inicia sesión con segundo factor en la URL pública de Keycloak |
| 7 | Levantar Mailpit y el collector de OpenTelemetry, ambos con TLS | Un correo de prueba por SMTP aparece en la API de Mailpit; el collector recibe una traza de prueba por TLS y rechaza una sin TLS |
| 8 | Repetir en QA desde los mismos archivos, con secretos de arranque propios y los del entorno `qa`; copiar los de arranque al gestor de contraseñas | Los pasos 2 a 7 se verifican en la máquina de QA; otro equipo de la red no puede conectarse a ningún servicio |

El Gateway todavía no existe durante la preparación, por eso el paso 2 prueba su certificado con un servidor temporal. La historia de E01 que crea el Gateway retira el archivo Compose de preparación y comprueba que el navegador abre el Gateway y el inicio de sesión sin advertencia de certificado, que `/admin/` y `/realms/master/` se rechazan, y que la consola de Keycloak sigue disponible en `127.0.0.1`.

**Envoltura operativa:** no hay SLO de producción ni costos medidos, porque todo es local y de código abierto. Respaldo de QA: `mongodump` diario de MongoDB y `pg_dump` diario de las bases de Infisical y Keycloak; restaurarlos exige los secretos de arranque (AD-9). Antes de entregar cada historia: build sin advertencias, pruebas en verde con la de arquitectura incluida, y las pruebas negativas de OKR-1 para cada endpoint nuevo.

**Estructura mínima del repositorio:**

```
src/
├── backend/
│   ├── Agendamiento.Core/
│   ├── Agendamiento.Infrastructure/
│   ├── Agendamiento.Api/
│   └── Agendamiento.Gateway/  # YARP + BFF + JWE, sin dominio
├── web/                     # Angular
└── pwa/Agendamiento.Pwa/    # Blazor WebAssembly
tests/
├── Agendamiento.ArchitectureTests/
├── Agendamiento.UnitTests/
└── Agendamiento.ApiTests/
deploy/
└── compose/                 # docker-compose, realm de Keycloak, certs/ (solo el script)
```

**Entidades principales** (solo nombres y relaciones; los campos se fijan en cada `arch-epic`):

```mermaid
erDiagram
    STAFF_MEMBER ||--|| KEYCLOAK_ACCOUNT : "se vincula a"
    PATIENT ||--o| KEYCLOAK_ACCOUNT : "se vincula a"
    SCHEDULE_BLOCK ||--|{ SLOT : "genera (calculada)"
    SLOT ||--o| APPOINTMENT : "la ocupa"
    PATIENT ||--o{ APPOINTMENT : "tiene"
    APPOINTMENT ||--|{ CONFIRMATION : "genera"
    AUDIT_EVENT }o--|| PATIENT : "registra acceso a"
```

## Índice de contratos

Ningún contrato existe todavía; cada uno nace en el `arch-epic` de su épica dueña.

| Contrato | Estado | Épica dueña | Ubicación |
|---|---|---|---|
| Sesión BFF (`/bff/*`) y sobre JWE del Gateway | Planificado | E01 | `epic-*/arch-epic-*/contract.yaml` de E01 |
| Registro de auditoría | Planificado | E01 | `arch-epic` de E01 |
| OpenAPI del backend | Generado | Todas | `/openapi/v1.json` del Api, solo fuera de producción |
| Disponibilidad de franjas | Planificado | E04 | `arch-epic` de E04 |
| Reserva de cita y confirmación | Planificado | E05 | `arch-epic` de E05 |

## Mapa de capacidades

| Épica | Capacidades | Módulos | Decisiones que la rigen |
|---|---|---|---|
| Preparación de ambientes (antes de E01) | — | `deploy/compose/` | AD-5, AD-8, AD-9, AD-12, AD-13, AD-15, AD-17 |
| E01 Personal del consultorio | CAP-1, CAP-2 | `Staff`, `Identity`, `Audit`, `Agendamiento.Gateway` | AD-1 a AD-5, AD-7 a AD-9, AD-12 a AD-16 |
| E02 Pacientes con ficha | CAP-3 | `Patients` | AD-7, AD-8, AD-12 |
| E03 Registro y acceso | CAP-2, CAP-4 | `Identity`, `Patients` | AD-2, AD-8, AD-12, AD-13 |
| E04 Agenda del médico | CAP-5 | `Schedule` | AD-6, AD-12 |
| E05 Agendamiento con confirmación | CAP-6, CAP-7 | `Appointments`, `Notifications` | AD-6, AD-7, AD-10, AD-11 |
| E06 Cambios a la cita | CAP-6 | `Appointments` | AD-6, AD-7 |
| E07 Recordatorios | CAP-7 | `Notifications` | AD-10, AD-11 |

E01 construye la base de seguridad completa (BFF, JWE, CSFLE, auditoría, Infisical), como pide el riesgo de que esa base retrase E01 (R-1).

## Decisiones diferidas

| Decisión | Épica dueña | Cuándo se revisa |
|---|---|---|
| Campos y documentos de cada colección | La épica que crea la colección | Su `arch-epic` |
| Citas confirmadas cuando el médico cambia un bloque (OQ-7) | E04 | Epic Inception de E04 |
| Ajustes del realm de Keycloak más allá de la base (política de contraseñas, textos, temas) | E01 | `arch-epic` de E01 |
| Qué recorridos requieren la PWA además de la web (R-2) | Cada épica | Su Epic Inception |
| Proveedor de correo real y autenticación del dominio (R-4) | — | Antes de una liberación real |
| KMS remoto para la clave maestra de CSFLE | — | Antes de una liberación real |
| Análisis dinámico con OWASP ZAP (banda *Excellent* de OKR-1) | — | Después de E05 |

## Preguntas abiertas

- **Ticket de la preparación de ambientes:** dónde vive en el árbol (historia previa dentro de E01 o entrada del backlog). Lo decide Sofia (`bmad-agent-po`) antes de la Epic Inception de E01.
- **`AGENTS.md` y los secretos de desarrollo:** la política actual dice «user-secrets en desarrollo», y AD-9 deja user-secrets solo para las credenciales de la identidad de máquina de Infisical. Hay que actualizar `AGENTS.md` con `bmad-project-context` antes de la primera historia.

