# Fase 4 — Tickets: el ticket de la iniciativa con Sofia

> **Estado:** ticket aprobado el 2026-12-24. Está en [`initiative-agendamiento-citas.md`](../../_bmad-output/initiative-agendamiento-citas/initiative-agendamiento-citas.md). Las épicas E01–E07 se crearon el mismo día, en [`tickets/`](../../_bmad-output/initiative-agendamiento-citas/tickets/).

El PRD dice *qué* construir y la arquitectura base, *cómo*. El **ticket de la iniciativa** los une en un contrato breve del que cuelgan las épicas y las historias. Lo escribe Sofia, la product owner (`/bmad-agent-po`).

```mermaid
flowchart LR
    PRD["PRD<br/>OKR · INV · CAP · E01–E07"] --> T["Ticket de la iniciativa<br/>initiative-*.md"]
    SP["arch-spine<br/>AD-1…AD-17"] --> T
    T --> E["Épicas E01–E07<br/>tickets.toml"]
    E --> H["Historias<br/>en cada Epic Inception"]
```

## Qué contiene el ticket (y qué no)

| Sección | Qué lleva | De dónde sale |
|---|---|---|
| `Outcome` | Una frase: quién se beneficia, qué cambia y con qué medida | PRD |
| `OKRs`, `Capabilities`, `Invariants` | Los mismos IDs del PRD, sin renumerar | PRD |
| `Done when` | De tres a seis comprobaciones finales, ligadas a OKR e INV | PRD |
| `Boundaries` | Exclusiones y sistemas externos, con su épica dueña | PRD y arquitectura |
| `Notes` | Decisiones fechadas, supuestos y preguntas abiertas con responsable | La sesión con Sofia |

**No lleva** los recorridos, el detalle de cada épica ni las reglas de cada `AD-n`. Esos quedan en el PRD y en la arquitectura base, enlazados en `companions:`.

Junto al ticket, Sofia crea `.memlog.md`, su registro de decisiones de solo agregar. Se versiona con el ticket.

## Cómo se ejecuta

1. **Abre un chat nuevo en la rama de trabajo.** Aquí fue `feature/ticket-iniciativa`, creada desde `develop`.
2. **Comprueba que el PRD y la arquitectura base estén en `final`.** Sofia no incorpora borradores.
3. **Invoca a Sofia** con el encargo completo:

   > /bmad-agent-po escribe el ticket de la iniciativa a partir del PRD y la arquitectura base, y decide dónde va la preparación de ambientes

4. **Revisa los supuestos y las preguntas abiertas** antes de aprobar.
5. **Aprueba.** Tu «sí» autoriza el commit del ticket. Sofia nunca hace push.

## Ejemplo: dónde va un trabajo que no entrega ninguna capacidad

La arquitectura exige preparar los ambientes antes de la primera historia (AD-17), pero esa preparación no es una función del producto. Sofia comparó tres lugares:

| Opción | Veredicto | Motivo |
|---|---|---|
| **Primera entrada de E01** | Elegida | Las demás historias de E01 la esperan, y el bloqueo queda registrado |
| Ticket en el backlog | Descartada | `tickets.py` no permite que una historia de épica espere a un ticket del backlog |
| Épica propia | Descartada | Una épica entrega una capacidad, y esta alteraría el mapa del PRD |

BMad desaconseja las historias solo de preparación: lo normal es incluir ese trabajo en la primera historia que lo necesita. Aquí es una excepción, registrada en `Notes`:

```markdown
- Decision: 2026-12-24 — La preparación de ambientes (AD-17) es la primera entrada de E01,
  con participación de una persona (`hitl = true`), y las demás historias de E01 la esperan. […]
```

## Qué encontró Sofia al cruzar los documentos

- **Un dato sin dueño:** la arquitectura envía los correos en el idioma preferido del destinatario, pero el PRD no dice dónde se registra. Queda para John.
- **Una verificación imposible:** el paso 2 de la preparación de ambientes pide abrir el Gateway, que se construye después. Winston ya lo corrigió en la arquitectura base: el certificado se prueba con un servidor temporal de OpenSSL.
- **Una referencia obsoleta:** OKR-3 cita `bmad-build`, reemplazada por Amelia (`bmad-agent-dev`). Sofia lo copió tal cual, porque el cambio le corresponde a John en el PRD.

## Dividir la iniciativa en épicas

Con el ticket aprobado, pídele a Sofia que divida la iniciativa. Si el PRD trae un mapa de épicas, lo adopta tal cual y te muestra el corte una sola vez para confirmarlo.

| Épica | Espera a |
|---|---|
| E01 Personal del consultorio | — |
| E02 Pacientes con ficha | E01 |
| E03 Registro y acceso | E02 |
| E04 Agenda del médico | E01 |
| E05 Agendamiento con confirmación | E02, E03 y E04 |
| E06 Cambios a la cita | E05 |
| E07 Recordatorios | E05 y **E06** |

**Ejemplo de un ajuste al mapa:** el PRD solo hacía esperar E07 a E05. Sofia propuso que esperara también a E06, para no enviar recordatorios de citas canceladas o reprogramadas. El cambio quedó como `Decision:` en el ticket. Cada dependencia dice qué necesita:

```toml
after = [
  { epic = 5, needs = "el agendamiento y las confirmaciones por correo" },
  { epic = 6, needs = "los estados de cita cancelada y reprogramada" },
]
```

**Cada épica nace delgada** (`refined: false`): resultado, OKR, invariantes, límites, criterio de terminado y las notas «Reservado para esta épica» del PRD. No lleva requisitos `E0X-REQ-xx` ni historias de producto; eso se escribe en su Epic Inception.

**Una entrada puede nacer con una pregunta pendiente.** La preparación de ambientes lleva el campo `unknown`, con la pregunta que Winston debía resolver antes de que alguien la empezara. Resuelta la pregunta, Sofia cierra el campo.

## Detallar una entrada revela huecos

Al detallar una entrada, Sofia escribe un requisito por comportamiento y una prueba para cada uno. Ese ejercicio muestra lo que los documentos anteriores no resolvieron. En la [historia de ambientes](<../../_bmad-output/initiative-agendamiento-citas/tickets/epic-personal-del-consultorio/tickets/story-los-ambientes-de-desarrollo-y-qa-estan-listos.md>) aparecieron dos huecos de la arquitectura:

| Requisito que se intentó probar | Hueco encontrado | Cómo lo resolvió Winston |
|---|---|---|
| Los secretos viven en Infisical (AD-9) | Infisical y PostgreSQL necesitan claves y contraseñas antes de que Infisical funcione | Un script genera los secretos de arranque por ambiente, en archivos que Git ignora (AD-9) |
| El administrador inicia sesión en QA con segundo factor | El navegador debe llegar a Keycloak, pero en QA solo el Gateway publica un puerto (AD-15) | El Gateway sirve Keycloak en un tercer origen, sin su administración (AD-15) |

Sofia no elige la respuesta, porque le corresponde a Winston. Deja cada hueco como `Unknown:` en las notas de la historia, que sigue en `refined: false` y no puede empezar hasta resolverlos. Winston los resuelve en la arquitectura base, y Sofia actualiza la historia y cierra cada `Unknown:`.

**Resolver un hueco puede revelar otro.** Al verificar la documentación, Winston encontró que la imagen de Infisical no sirve TLS. Agregó un `nginx` delante y registró el tramo sin cifrar como excepción a INV-10.

**Una excepción a una invariante la aceptas tú.** Las invariantes no admiten cumplimiento parcial, así que ningún agente puede relajarlas en silencio. Al actualizar la historia, Sofia mostró las dos excepciones de Winston y pidió aprobarlas:

| Invariante | Excepción | Motivo |
|---|---|---|
| INV-12, secretos fuera del código | Los secretos de arranque quedan fuera de Infisical | Se necesitan antes de que Infisical funcione |
| INV-10, cifrado en tránsito | El tramo entre `infisical-proxy` e Infisical va sin TLS | La imagen de Infisical no sirve TLS |

Quedaron como `Decision:` en el ticket de la iniciativa. Falta que John las refleje en el PRD.

**Aprobada la historia, pasa a `refined: true`,** y `tickets.py next` la muestra en `ready_to_start`.

## Problemas conocidos

- **Los títulos de sección quedan en inglés.** `tickets.py` busca `Capabilities`, `OKRs`, `Invariants` y `Notes` por ese nombre; el contenido va en español. También quedan en inglés las marcas `Open question:`, `Parked:` y `Unknown:`, que el script lee.
- **`tickets.py trace` marca todo sin cubrir.** Antes de crear las épicas, muestra cada capacidad en `uncovered_ids`, cada OKR en `unmapped_okrs` y `clean: false`. Es lo esperado: todavía no hay épicas que los cubran.
- **`trace` vuelve a dar `clean: false` cuando una épica recibe su primera entrada.** Al agregar la preparación de ambientes, E01 mostró sus cuatro OKR en `unmapped_okrs`. Se corrige al planificar sus historias de producto, en la Epic Inception.

## Recomendaciones para otro desarrollador

- **Comprueba el resultado con `tickets.py status`.** `has_spec` debe ser `true` y `unadopted_runs` debe quedar vacío: significa que el PRD y la arquitectura ya forman parte del árbol.
- **No corrijas el ticket a mano.** Pide el cambio a Sofia; si nace en el PRD o en la arquitectura, corrige primero ese documento con su agente.
- **Cada pregunta abierta necesita un responsable y un momento.** Sin ellos, nadie la resuelve antes de que bloquee una historia.

## Siguiente paso

1. Actualiza `AGENTS.md` con `bmad-project-context`, para alinear la regla de secretos con AD-9.
2. Construye la historia de ambientes con Amelia (`/bmad-agent-dev`); los pasos manuales los hace una persona.
3. Pide a John que refleje en el PRD las excepciones a INV-10 e INV-12 y que defina el idioma de los correos, antes de la Epic Inception de E02.
