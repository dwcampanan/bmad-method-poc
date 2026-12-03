# Cuándo usar TEA (Test Architect)

> **Estado:** TEA está desinstalado por ahora (2026-12-02). Se decidirá si vuelve antes de cerrar E01, que es cuando se lee OKR-3. Para reinstalarlo, pídele a `/bmad` que agregue el módulo `tea`; la regla `tea-shell-seguro` de `_bmad/custom/rules.toml` se vuelve a aplicar sola.

TEA es el módulo de pruebas de BMad. Su agente es Murat (`/bmad-tea`). Funciona por su cuenta, pero con el módulo *method* instalado se engancha en momentos concretos del recorrido. La profundidad depende del riesgo: un cambio pequeño y de bajo riesgo no necesita más que las pruebas que ya corre su construcción.

## Por qué en este proyecto es obligatorio

Lo exige el [PRD de la iniciativa](../../_bmad-output/initiative-agendamiento-citas/prd-agendamiento-citas/prd-agendamiento-citas.md):

- **INV-17:** todo desarrollo incluye pruebas automatizadas de backend y frontend.
- **OKR-3** (criterios de aceptación cubiertos por pruebas) se mide con la matriz de trazabilidad de `bmad-tea-trace`.
- **OKR-1** (pruebas negativas por endpoint) y **OKR-2** (defectos que QA deja abiertos) dependen de un plan y de una suite de pruebas.
- **OKR-4** (el manual) incluye, en su banda «bueno», documentar TEA y la retrospectiva.

## Cuándo usar cada skill

| Momento | Skill de TEA | Qué produce | En este proyecto |
|---|---|---|---|
| Después del PRD **y** la arquitectura | `bmad-tea-test-design`, nivel sistema | Estrategia de pruebas basada en riesgos (`test-design-architecture.md` y `test-design-qa.md`) | Justo después de Winston y antes de abrir E01. Se recomienda cuando el riesgo o el cumplimiento lo piden, como aquí con JWE, segundo factor, auditoría y LOPDP. Así los problemas de testabilidad llegan a la arquitectura mientras todavía se puede cambiar |
| Antes de construir las historias de una épica | `bmad-tea-test-design`, nivel épica, y luego `bmad-tea-framework` | Plan de la épica; framework de pruebas y CI | Después de que Sofia corte E01 en historias. El framework se monta una sola vez, antes de la primera historia, porque todavía no hay código |
| Antes de cada historia, con criterios cerrados | `bmad-tea-automate`, modo rojo | Pruebas de aceptación que fallan y una lista de ATDD | Opcional, para trabajar *test-first* con Amelia (`bmad-build`) |
| Después de construir | `bmad-tea-automate`, modo expansión | Suite mantenida: ejecuta las pruebas y repara las defectuosas | Para completar la cobertura de OKR-3 |
| Pruebas ya escritas | `bmad-tea-test-review` | Puntaje de 0 a 100 de calidad de las pruebas | Vigila el contrapeso de pruebas inestables |
| Al cerrar cada épica | `bmad-tea-nfr` (opcional) y luego `bmad-tea-trace` | Evidencia de requisitos no funcionales; matriz y decisión PASS, CONCERNS, FAIL o WAIVED | Antes de pasar a QA; da la cifra de OKR-3 |

Si no sabes qué paso toca, habla con Murat: él te dirige al flujo que corresponde. Para aprender pruebas desde cero, en cualquier momento, está `bmad-tea-teach-me-testing`.

Todo lo que genera TEA queda en `_bmad-output/test-artifacts/`, en una subcarpeta por flujo. Para ver la ruta configurada, ejecuta:

```
uv run _bmad/scripts/resolve_config.py --project-root . --key modules.tea.test_artifacts
```

## Secuencia en este proyecto

1. Arquitectura con Winston (`/bmad-agent-architect`).
2. Test design de sistema con Murat (`/bmad-tea-test-design`).
3. Epic Inception de E01 con Sofia (`/bmad-agent-po`).
4. Test design de E01 y montaje del framework (`/bmad-tea-framework`).
5. Construcción de E01 con Amelia (`/bmad-agent-dev`).
6. Revisión de pruebas, NFR y trazabilidad.
7. QA.

## Precauciones

- **Alertas de seguridad de TEA 4.10.1:** el detalle y la mitigación están en los problemas conocidos del [README](README.md). La regla `tea-shell-seguro` de `_bmad/custom/rules.toml` impide que TEA genere shell con texto interpolado. Aun así, revisa el código de pruebas y los pipelines que genere, como cualquier código en un PR.
- **El estado de una historia nunca lo cambia TEA.** Las pruebas del modo rojo pasan al constructor, que registra el trabajo en el plan de la historia. La historia la marcas como terminada tú, o un orquestador.
