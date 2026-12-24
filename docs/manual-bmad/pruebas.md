# Pruebas en el proyecto: solo skills de BMad

**Decisión (2026-12-02):** el proyecto no usa el módulo TEA (Test Architect). Las pruebas se cubren solo con las skills de BMad que ya están instaladas: los módulos *core-tools*, *method* y *toolsmith*.

**Desde BMad 7.3.0** las pruebas las escribe Amelia (`/bmad-agent-dev`): construye cada historia con sus pruebas (capacidad *BUILD*) y agrega las pruebas de API y de extremo a extremo (capacidad *TEST*). `bmad-qa-generate-e2e-tests` se retiró y `bmad-build` quedó obsoleta.

## Por qué se descartó TEA

- Al actualizarlo a la 4.10.1, skills.sh mostró alertas de seguridad de Snyk y Socket sobre `bmad-tea-test-design`, `bmad-tea-test-review` y `bmod-tea`. La única que afectaba al código era un ejemplo que ejecutaba `execSync` con texto interpolado.
- Bajar a la 4.7.1 no las quitaba, porque el contenido señalado ya estaba en esa versión.
- Para la prueba de concepto, las skills de BMad cubren lo que exige el PRD. TEA sumaba un módulo más que mantener y auditar.

Si en el futuro hace falta una estrategia de pruebas basada en riesgos, se puede reinstalar pidiéndoselo a `/bmad` (módulo `tea`).

## Qué exige el PRD

- **INV-17:** todo desarrollo incluye pruebas automatizadas de backend y frontend.
- **OKR-1:** pruebas negativas por endpoint, medidas con el reporte de pruebas en CI.
- **OKR-3:** criterios de aceptación cubiertos por pruebas, medidos con la verificación de cada historia que hace Amelia, consolidada en la retrospectiva de la épica.

## Qué skill usar en cada momento

| Momento | Skill de BMad | Qué hace con las pruebas |
|---|---|---|
| Construir cada historia | Amelia (`/bmad-agent-dev`, capacidad *BUILD*) | Escribe el código **y sus pruebas de comportamiento**, revisa y verifica. Deja la evidencia de cada criterio en el archivo de resultado de la historia (`<historia>-result.md`) |
| Después de construir, para funcionalidades que ya funcionan | Amelia (`/bmad-agent-dev`, capacidad *TEST*) | Agrega pruebas de caja negra de API, de extremo a extremo o de navegador con el *harness* de pruebas del proyecto, sin tocar el código del producto. Corre cada prueba dos veces sin reintentos para detectar pruebas inestables, nunca afloja una aserción y marca como falla esperada (`xfail`) la prueba que expone un defecto |
| Código que no construyó Amelia, o un PR o una rama | `bmad-code-review` | Revisión con profundidad `low`, `medium` o `high`. Si Amelia ya hizo una revisión `high`, se puede omitir |
| Una persona necesita entender y aprobar el código | `bmad-walkthrough` | Recorrido guiado por un commit, un PR o una carpeta |
| Al cerrar cada épica | `bmad-retrospective` | Compara lo construido con el «hecho cuando» de la épica, detecta deriva entre historias y propone acciones. De aquí sale la cifra de OKR-3 |

## Secuencia en este proyecto

1. Arquitectura con Winston (`/bmad-agent-architect`). Define el *harness* de pruebas del backend (.NET 10), el frontend (Angular) y la aplicación móvil (Blazor).
2. Epic Inception de E01 con Sofia (`/bmad-agent-po`).
3. Construcción de cada historia de E01 con Amelia (`/bmad-agent-dev`, capacidad *BUILD*).
4. Pruebas de API y de extremo a extremo con Amelia (capacidad *TEST*).
5. Retrospectiva de E01 con `bmad-retrospective`.
6. QA.

## Precauciones

- **Que el código generado no ejecute shell con texto interpolado.** Rechaza en la revisión cualquier `exec` o `execSync` armado con plantillas de cadena: deben usarse `execFileSync` o `spawn` con los argumentos en una lista. Es la misma regla que INV-9 aplica a las consultas.
- **Fija las GitHub Actions por SHA completo** en los pipelines, no por tag.
