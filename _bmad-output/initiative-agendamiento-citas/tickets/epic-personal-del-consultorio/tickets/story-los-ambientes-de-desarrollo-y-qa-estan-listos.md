---
id: 1
type: story
title: "Los ambientes de desarrollo y QA están listos"
parent: epic-personal-del-consultorio
invariants: [INV-7, INV-8, INV-10, INV-12]
context:
  - _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md
after: []
refined: false
hitl: true
risk: high
---

# Los ambientes de desarrollo y QA están listos

## Description

Los servicios de los que depende el sistema de citas quedan funcionando y verificados en el equipo de desarrollo y en la máquina Windows de QA. Así, la primera historia de producto no carga con instalarlos.

**Qué queda listo:** Keycloak (cuentas y segundo factor), Infisical (secretos), MongoDB (datos), PostgreSQL (base de Keycloak y de Infisical), Mailpit (correo de prueba) y el collector de OpenTelemetry (telemetría). Todos corren en Docker, y su configuración vive en `deploy/compose/`.

**Qué hace una persona:** instala Docker Desktop, confía la CA de cada ambiente, registra el segundo factor del administrador y ejecuta la preparación en la máquina de QA.

**Orden de trabajo:** los 8 pasos de la lista de la arquitectura base, con asesoría de Winston.

## Requirements

- **REQ-01 — Configuración como código:** El repositorio deberá contener en `deploy/compose/` la configuración de cada servicio de los ambientes.
- **REQ-02 — Repositorio sin secretos:** El repositorio no deberá contener secretos, claves privadas, la CA ni certificados.
- **REQ-03 — Certificados válidos:** CUANDO una persona ejecuta el script de certificados, el script deberá generar una CA por ambiente y un certificado por contenedor.
- **REQ-04 — Solo TLS:** SI un cliente intenta conectarse sin TLS a MongoDB, Keycloak, Infisical o Mailpit, ENTONCES el servicio deberá rechazar la conexión.
- **REQ-05 — Secretos por identidad:** CUANDO la identidad de máquina del Api o la del Gateway solicita uno de sus secretos, Infisical deberá entregarlo.
- **REQ-06 — Secretos ajenos:** SI una identidad de máquina solicita un secreto de la otra, ENTONCES Infisical deberá denegar el acceso.
- **REQ-07 — Transacciones:** El *replica set* de MongoDB deberá confirmar transacciones de varios documentos.
- **REQ-08 — Usuario limitado:** SI el usuario de la aplicación accede a otra base de datos, ENTONCES MongoDB deberá denegar el acceso.
- **REQ-09 — Clave de cifrado de campos:** La clave maestra guardada en Infisical deberá permitir cifrar y descifrar un campo de MongoDB.
- **REQ-10 — Segundo factor del administrador:** CUANDO el administrador inicia sesión, Keycloak deberá exigir la contraseña y un código de una aplicación de autenticación.
- **REQ-11 — Realm reproducible:** CUANDO Keycloak arranca con una base vacía, Keycloak deberá importar el realm con los cuatro roles, los dos clientes y las duraciones de AD-13.
- **REQ-12 — Correo de prueba:** CUANDO un cliente envía un correo por SMTP con STARTTLS, Mailpit deberá mostrarlo en su API.
- **REQ-13 — Telemetría:** CUANDO un cliente envía una traza por OTLP, el collector deberá registrarla.
- **REQ-14 — QA cerrado:** SI un equipo externo intenta conectarse a un servicio del Compose de QA distinto del Gateway, ENTONCES la máquina de QA deberá rechazar la conexión.

## Invariants & Boundaries

- Binding invariants: `INV-7` (segundo factor), `INV-8` (sesiones cortas), `INV-10` (cifrado en tránsito), `INV-12` (secretos fuera del código)
- Fuera de esta entrada: el código del Api, del Gateway y de las aplicaciones. Sus servicios se agregan al Compose en las historias que los crean.
- Fuera de esta entrada: la política de contraseñas, los textos y los temas del realm, que se deciden en el diseño técnico de E01.

## Verification

Cada caso se ejecuta en desarrollo y en QA, salvo que indique otra cosa.

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-01 | Clon nuevo del repositorio y secretos del ambiente | Todos los servicios arrancan | `docker compose up` y estado de cada contenedor |
| REQ-02 | Archivos versionados, incluido el realm exportado | Ningún secreto, clave, CA ni certificado | Búsqueda en `git ls-files` y revisión del realm |
| REQ-03 | Script de certificados ejecutado y CA confiada | Cada certificado es aceptado, y el navegador no muestra advertencia | `openssl verify -CAfile <CA> -verify_hostname <servicio>` y navegador contra `openssl s_server -www` con el certificado del Gateway |
| REQ-04 | Conexión sin TLS a cada servicio | Conexión rechazada | Cliente de cada servicio sin TLS |
| REQ-05 | Cada identidad pide su secreto de prueba | El SDK devuelve el secreto | Programa de prueba con `Infisical.Sdk` |
| REQ-06 | Cada identidad pide el secreto de la otra | Acceso denegado | El mismo programa de prueba |
| REQ-07 | Transacción que escribe dos documentos | `rs.status()` muestra un primario, y los dos documentos existen | `mongosh` |
| REQ-08 | Lectura de otra base con el usuario de la aplicación | Error de autorización | `mongosh` |
| REQ-09 | Un campo de texto | La base guarda el campo cifrado, y el programa recupera el texto original | Programa de prueba con la clave leída de Infisical |
| REQ-10 | Inicio de sesión con contraseña y sin código | Sin acceso hasta ingresar el código | Navegador, hecho por una persona |
| REQ-11 | Keycloak con base vacía | Cuatro roles, dos clientes, token de 5 min, sesión de 15 min de inactividad y 8 h como máximo | Consola o API de administración de Keycloak |
| REQ-12 | Correo de prueba | El correo aparece en la lista | API de Mailpit |
| REQ-13 | Traza de prueba | La traza aparece en el registro del collector | Registro del contenedor |
| REQ-14 | Conexión desde otro equipo a los puertos de los servicios (solo QA) | Conexión rechazada | Prueba de puertos desde otro equipo de la red |

Verify: los 8 pasos de la preparación de ambientes pasan su verificación en el equipo de desarrollo y en la máquina de QA, y el archivo de resultado guarda la evidencia de cada uno sin secretos.

## References

- parent — _bmad-output/initiative-agendamiento-citas/tickets/epic-personal-del-consultorio/epic-personal-del-consultorio.md, sección Done when
- architecture — _bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md, Preparación de ambientes, AD-5, AD-8, AD-9, AD-12, AD-13, AD-15 y AD-17

## Notes

- Decision: 2026-12-24 — Usa `REQ-NN` locales y no cubre requisitos de E01, porque prepara la infraestructura y los `E01-REQ-xx` nacen en la Epic Inception.
- Unknown: ¿dónde se guardan los secretos que los contenedores necesitan antes de que Infisical funcione (clave de cifrado de Infisical, contraseñas de PostgreSQL, `keyFile` de MongoDB)? AD-9 solo deja fuera de Infisical las credenciales de la identidad de máquina. Responsable: Winston.
- Unknown: ¿cómo llega el navegador a Keycloak en QA para iniciar sesión, si solo el Gateway publica un puerto (AD-15)? Afecta a REQ-10 en QA y al inicio de sesión de E01. Responsable: Winston.
- Comprobación adicional por riesgo alto: borrar los contenedores y volúmenes de desarrollo, y levantar el ambiente otra vez solo con los archivos del repositorio y los secretos.
