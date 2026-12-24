# Fase 3 — Arquitectura: la columna de la iniciativa con Winston

> **Estado:** sesión con Winston terminada el 2026-12-24. La arquitectura base resultante está en [`_bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/`](../../_bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md).

El PRD dice *qué* debe cumplir el producto. La **arquitectura base** (plantilla *arch-spine*, «columna») fija *cómo* se construye en todo lo que comparten las épicas: el stack, los límites del backend, la autenticación, el cifrado, la auditoría, los ambientes y los contratos. La facilita Winston, el arquitecto (`/bmad-agent-architect`), con el mismo motor `bmad-facilitate` que usa John.

## Antes de empezar: ¿qué documento de arquitectura?

Winston elige el documento por el radio de impacto, igual que John:

| Trabajo | Documento |
|---|---|
| Una historia que sigue los patrones del repositorio | Ninguno: va directo a Amelia |
| Una aplicación pequeña o una herramienta de un equipo | *arch-spine* reducido o *solution-design* |
| Una capacidad con contratos, esquema o flujos de estado propios | *arch-epic* dentro de la épica |
| **Varias capacidades que comparten stack, límites y datos** | ***arch-spine* de la iniciativa** |
| Varias iniciativas con contratos entre dominios | *arch-enterprise* del programa |

**En este caso es *arch-spine*.** Las siete épicas comparten el backend, Keycloak, el cifrado y la auditoría. Si cada una decidiera esas piezas por su cuenta, se construirían de forma incompatible.

## Qué contiene una columna de arquitectura (y qué no)

Igual que el PRD de iniciativa, la columna es **delgada**: solo fija las costuras, es decir, lo que dos personas podrían construir de forma incompatible.

- **Contexto heredado:** los OKR que acotan las decisiones, las invariantes del PRD y las preguntas abiertas que resuelve.
- **Radar de acoplamiento:** las notas «Reservado para esta épica» del PRD que en realidad afectan a varias épicas.
- **Paradigma y límites:** el estilo de arquitectura, los módulos y su dueño, y un diagrama de dependencias.
- **Decisiones de arquitectura (`AD-n`),** cada una con cuatro etiquetas:
  - **Binds:** a qué épicas obliga (`all` o una lista).
  - **Prevents:** qué incompatibilidad evita.
  - **Rule:** una regla verificable por línea, en EARS cuando es un caso de error.
  - **Why:** el porqué, solo cuando no es obvio.
- **Convenciones, stack con versiones verificadas, estructura del repositorio y ambientes.**
- **Índice de contratos, mapa de capacidades** (épica → módulos → AD) **y decisiones diferidas** con su épica dueña.

**No lleva** campos de colecciones, cargas útiles exactas ni pantallas. Eso lo fija el *arch-epic* de cada épica en su Epic Inception.

```mermaid
flowchart LR
    PRD["PRD de iniciativa<br/>OKR · INV · OQ"] --> SP["arch-spine<br/>AD-1…AD-17 · stack<br/>ambientes · contratos"]
    SP --> AMB["Preparación de ambientes<br/>(AD-17)"]
    SP --> SOF["Sofia divide la iniciativa<br/>en épicas e historias"]
    SOF --> AE["arch-epic de cada épica<br/>campos · contract.yaml"]
    AMB --> AM["Amelia construye<br/>la primera historia de E01"]
    AE --> AM
```

## Cómo se ejecuta

1. **Abre un chat nuevo en la rama de trabajo.** Aquí fue `feature/arquitectura-base`, creada desde `develop`.
2. **Invoca a Winston** con `/bmad-agent-architect`:

   > crea la arquitectura base (arch-spine) a partir del PRD

   Winston lee el PRD, la iniciativa y los estándares de `docs/estandares/` antes de preguntar nada.
3. **Ten a mano las preguntas abiertas que el PRD le asignó.** En este caso eran cinco: JWE sobre TLS (OQ-5), el diseño de la auditoría (OQ-6), quién opera los sistemas externos (OQ-8), qué datos son sensibles (OQ-9) y la duración de tokens y sesiones (OQ-10).
4. **Responde las decisiones de stack que no son de Winston.** Él propone opciones con su preferencia, pero la elección de base de datos, cliente móvil o ambiente es tuya.
5. **Pide que verifique versiones y riesgos.** Winston consulta la web y lo dice cuando habla de memoria. Pregunta por vulnerabilidades conocidas antes de aceptar una biblioteca.
6. **Al cerrar**, revisa los tres puntos de menor certeza que te presenta. Son los que más fácil se rompen después.

## Qué preguntó Winston y qué cambió

Winston trabajó en modo libre, igual que John.

| Ronda | Qué preguntó Winston | Qué respondimos | Qué cambió en la arquitectura |
|---|---|---|---|
| 1 | Cliente móvil (nativo o PWA), dónde viven los tokens y qué base de datos | PWA con Blazor WebAssembly, BFF con JWE en las aplicaciones, MongoDB | AD-2 (BFF), AD-3 (PWA), AD-4 (JWE) y AD-5 (MongoDB) |
| 2 | Tres opciones de cifrado en reposo, dónde corre cada ambiente, quién opera Keycloak y los secretos, proveedor de correo, nombre del proyecto y esquema JWE | Cifrado explícito por campo; QA en Docker Compose sobre Windows; Keycloak e Infisical en contenedores, creados desde cero; correo de código abierto o simulado; `Agendamiento.*`; JWE de acuerdo | AD-8 (CSFLE), AD-9 (Infisical), AD-10 (Mailpit) y la tabla de ambientes |
| 3 | Propuso Transloco para los idiomas y Caddy como proxy | Preguntamos por sus riesgos de seguridad, pedimos la última versión de Angular y MongoDB en contenedor | Winston investigó: Transloco permite XSS si se pinta con `innerHTML`; Caddy tuvo CVE corregidos en 2.11.x. MongoDB pasó a contenedor y de 8.3 a 8.0 |
| 4 | Sesiones (OQ-10), datos sensibles (OQ-9), retención de auditoría y FluentValidation | De acuerdo con todo; `@angular/localize` en lugar de Transloco; YARP en lugar de Caddy | AD-7 (auditoría, 1 año), AD-13 (5 min, 15 min, 8 h), la lista de datos sensibles y la convención de idiomas |
| 5 | Con YARP, ¿el BFF vive en un Gateway aparte o dentro de la API? ¿Script de certificados o certificados a mano? | Gateway con BFF y script de certificados; Infisical también en desarrollo; preparar los ambientes con Winston antes de desarrollar | AD-2, AD-4 y AD-15 pasan al Gateway; AD-9 cubre desarrollo; AD-17 nueva con una lista de 8 pasos |
| 6 | Tres puntos de menor certeza: respaldo de QA, capacidad igual a número de franjas y JWE solo hasta el Gateway | Pedimos que explicara la función de la API y la del Gateway; luego confirmamos los tres | Documento cerrado como `final` |

## Qué produjo

[Arquitectura base de la iniciativa](../../_bmad-output/initiative-agendamiento-citas/arch-spine-agendamiento-citas/arch-spine-agendamiento-citas.md), con:

- **17 decisiones de arquitectura.** Las que más cambian el código:
  - **Un solo backend** con tres proyectos y siete módulos (AD-1).
  - **Un Gateway sin dominio** con YARP, BFF y JWE (AD-2, AD-4 y AD-15).
  - **Índices únicos parciales** en MongoDB para que dos personas no reserven la misma franja (AD-6).
  - **Auditoría en la misma transacción** que cada cambio (AD-7).
  - **Cifrado explícito por campo** de los datos sensibles (AD-8).
- **Las cinco preguntas del PRD resueltas** (OQ-5, OQ-6, OQ-8, OQ-9 y OQ-10).
- **Stack con versiones verificadas en la web** el día de la sesión.
- **Una lista de 8 pasos para preparar los ambientes**, cada uno con su verificación, que se ejecuta antes de la primera historia (AD-17).
- **Dos preguntas abiertas:** dónde vive el ticket de preparación de ambientes (lo decide Sofia) y la actualización de `AGENTS.md`, cuya regla de secretos contradice AD-9.
- **La revisión al cierre corrigió cuatro defectos.** El más instructivo: los índices únicos cubrían todas las citas, así que una cita cancelada en E06 habría seguido bloqueando su franja. Se volvieron parciales, solo sobre las citas confirmadas.

**Ejemplo de una decisión,** tal como queda en el documento:

```markdown
### AD-11 — Confirmación por bandeja de salida

- **Binds:** E05, E07
- **Prevents:** citas confirmadas sin correo, o correos de citas que no se grabaron.
- **Rule:** El backend inserta la confirmación en estado *pendiente* en la misma transacción que la cita.
- **Rule:** SI el envío falla, ENTONCES el servicio reintenta hasta 3 veces con espera creciente antes de marcarla *fallida*.
- **Why:** un ciclo de 5 s más el envío cumple la banda *Good* de OKR-5 (< 1 min).
```

**La API y el Gateway, en una frase:** el Gateway se ocupa del navegador y del transporte (sesión, cookie, JWE, cabeceras de seguridad); la API se ocupa del negocio (roles, reglas, MongoDB, auditoría, correo). El Gateway no sabe qué es una cita, y la API no sabe qué es una cookie.

## Problemas conocidos

- **Las etiquetas de cada decisión quedan en inglés.** La plantilla exige `Binds`, `Prevents`, `Rule` y `Why`, y la revisión las busca por ese nombre. Los títulos de sección sí se tradujeron al cerrar, como en el PRD.
- **La plantilla trae una sección de IA.** *AI and probabilistic boundaries* aplica solo si el sistema usa LLM o componentes probabilísticos. Aquí se descartó y el motor la quitó al cerrar.
- **Sin `gh`, Winston consulta GitHub por su API REST.** Para verificar versiones usó `Invoke-RestMethod` contra la API de GitHub y NuGet. No hace falta instalar nada, pero la consulta es más lenta.
- **Una decisión de arquitectura puede contradecir `AGENTS.md`.** AD-9 usa Infisical en desarrollo, y `AGENTS.md` decía «user-secrets en desarrollo». Winston no edita `AGENTS.md`: lo deja como pregunta abierta. Mary lo corrigió con `bmad-project-context`, que muestra el diff y qué pasa con cada regla antes de escribir. Hazlo antes de la primera historia: Amelia lee `AGENTS.md` en cada sesión y habría seguido la regla antigua.

## Recomendaciones para otro desarrollador

- **Pregunta por la seguridad de cada biblioteca que proponga.** Aquí esa pregunta cambió dos decisiones (Transloco y Caddy).
- **Exige versiones verificadas, no de memoria.** Winston propuso MongoDB 8.3 y, al verificar, la corrigió a 8.0: desde la 8.2, las versiones menores autoalojadas solo se publican para casos específicos.
- **Ubica cada pieza antes de cerrar.** Si una decisión mueve una responsabilidad (aquí el BFF pasó de la API al Gateway), pide que te explique qué hace cada componente. Ese resumen detecta huecos que la lista de decisiones esconde.
- **Prepara los ambientes antes de la primera historia.** Keycloak, Infisical, MongoDB con TLS y los certificados no caben en una historia de producto. Déjalos como decisión explícita (aquí AD-17) para que Sofia los planifique.
- **Comprueba que cada verificación se pueda ejecutar en su momento.** El paso 2 de AD-17 pedía abrir el Gateway, que se construye después; ahora prueba el certificado con un servidor temporal de OpenSSL.
- **Pregunta qué necesita cada servicio antes de arrancar.** Infisical guarda los secretos, pero necesita los suyos para funcionar; por eso AD-9 separa los secretos de arranque.
- **Pide probar lo que se pueda probar.** Una prueba corta con contenedores mostró que PostgreSQL rechaza una clave montada desde Windows; la documentación sola no lo hacía evidente.
- **Revisa los «puntos de menor certeza» uno por uno.** Son supuestos de Winston, como la regla de que la capacidad de un bloque es su número de franjas, y una épica posterior puede invalidarlos.
- **Deja la columna delgada.** Si te tienta definir los campos de una colección, anótalo para el *arch-epic* de la épica dueña: Winston lo pone en «Decisiones diferidas».

## Siguiente paso

1. Actualiza `AGENTS.md` con `bmad-project-context`, para alinear la regla de secretos con AD-9.
2. Escribe el ticket de la iniciativa con Sofia (`/bmad-agent-po`) y divídela en épicas. La preparación de ambientes es la primera entrada de E01 (ver la [fase 4](04-ticket-iniciativa.md)).
3. Prepara los ambientes con Winston siguiendo la lista de AD-17, antes de la Epic Inception de E01.
4. Opcional: el sistema de UX con Sally (`/bmad-agent-ux-designer`), porque hay dos interfaces.
