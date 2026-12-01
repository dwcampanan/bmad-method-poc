# Mínimo de calidad exigible — proyectos .NET 10

# Mínimo de calidad exigible — proyectos .NET 10

Qué debe cumplir **todo** proyecto nuevo o migrado del portafolio (perfil LogiFTP: .NET 10,  
Clean Architecture, Minimal API, agente self-hosted), y qué queda a criterio de cada equipo.

> 📖 El detalle de cómo se conecta cada herramienta está en  
> [Análisis de calidad de código](analisis-de-codigo.md). Este documento define **qué es obligatorio**,  
> no cómo instalarlo.

---

## Principio de fondo

**Bloquea lo determinista. Informa lo interpretable. Enseña en el IDE.**

Un gate solo se justifica si su fallo significa casi siempre "hay un problema real", y si depende  
de algo que el desarrollador controla. Todo lo demás informa. Y lo más formativo no es el gate:  
es el analizador que corre en el IDE mientras se escribe el código, mucho antes del PR.

Bloquear con señal ruidosa entrena al equipo a buscar cómo saltarse el gate — y ahí se pierden las  
dos cosas: la herramienta y la disciplina.

---

## 1\. Obligatorio y bloqueante

Sin esto, el PR no mergea. Son deterministas, sin falsos positivos, y el autor del cambio los controla.

| #   | Requisito | Por qué es bloqueante |
| --- | --- | --- |
| 1   | **Compila sin errores** | Sin discusión posible |
| 2   | **Pruebas unitarias en verde** (`failTaskOnFailedTests: true`) | Una prueba roja es inequívoca y reproducible |
| 3   | **Prueba de regla de dependencia** (NetArchTest: `Core` no depende de `Infrastructure`/`Api`/EF/ASP.NET) | Protege exactamente lo que exige el estándar de Clean Architecture, con cero falsos positivos — y cuando falla, **enseña** la regla al que la rompió |
| 4   | **Políticas de rama activas**: ≥1 revisor en `develop`, ≥2 en `main`/`release/*`, build de validación conectado, comentarios resueltos | El gate real no está en el pipeline, está en la política de rama |
| 5   | **Auditoría de NuGet en** `restore`: vulnerabilidades de severidad **alta y crítica** rompen el build (`NU1903`/`NU1904` promovidas a error por `TreatWarningsAsErrors`) | Es el gate más barato y más formativo que existe: falla en segundos, en el IDE del desarrollador, **antes de compilar y antes del pipeline**. No necesita servidor, extensión ni API key — viene en el SDK |

> Severidades **baja y moderada** (`NU1901`/`NU1902`) quedan excluidas de la promoción a error vía  
> `WarningsNotAsErrors`: siguen visibles como advertencia (informan), pero no detienen el trabajo.  
> Se mantiene `NuGetAuditLevel` en `low` justamente para que no desaparezcan del log.

> ⚠️ El punto 3 solo protege si la prueba **realmente falla** ante una violación. Verifícalo una vez  
> introduciendo una violación deliberada — una prueba que nunca falla no protege nada.

## 2\. Obligatorio tenerlo, informativo su resultado

Debe estar configurado en todo proyecto, pero no detiene el pipeline.

| #   | Requisito | Rol |
| --- | --- | --- |
| 5   | `SonarAnalyzer.CSharp` en `Directory.Build.props` | El más formativo de todos: corre en cada build, también local, así que el desarrollador ve el hallazgo **en su IDE mientras escribe** |
| 6   | **ReSharper InspectCode** en el pipeline, con reporte publicado como artefacto | Calidad general; candidato natural a ser el **primer gate** cuando el equipo tenga datos |
| 7   | **OWASP Dependency Check**, con reporte publicado | Vulnerabilidades conocidas en paquetes (A06:2021) |
| 8   | **SonarQube** donde exista servidor disponible | Con Community Build, solo analiza `main` — sin análisis de PR ni de ramas |

## 3\. Explícitamente fuera del mínimo

| Qué | Por qué no |
| --- | --- |
| **Umbral de cobertura** (ej. 80%) | En una migración con deuda heredada garantiza rojo permanente, y termina gamificándose con pruebas vacías. **Medir y publicar** la cobertura sí; bloquear por ella, no. Regla razonable más adelante: "que no baje respecto a la rama base" |
| **Quality Gate de SonarQube como gate de PR** | Técnicamente imposible con Community Build (no analiza PRs). Requiere Developer Edition |
| **OWASP como gate simple** | Su resultado depende de la base NVD, que cambia a diario: un CVE publicado de madrugada pone en rojo un build que ayer estaba verde, sin cambios de código. Si algún día bloquea, debe ser con **umbral CVSS** + **archivo de supresiones auditable** |

---

## 4\. Ruta de graduación

El mínimo es un punto de partida, no un techo. Un proyecto puede subir el listón cuando tenga  
**datos propios**, no por decreto:

1. **Semanas 1–4:** todo lo informativo corre y se revisa, sin bloquear. Se cuenta cuántos hallazgos  
  fueron reales y cuántos ruido.
2. **Primer gate nuevo recomendado:** ReSharper, solo severidad _error_ (no warnings). Es determinista  
  y autocontenido — no depende de servidor ni de base externa.
3. **Después:** OWASP con umbral CVSS y supresiones, una vez triado el backlog inicial.
4. **Si se adquiere Developer Edition:** Quality Gate de SonarQube sobre _new code_ en PR.

## 5\. Condiciones para que cualquier gate sea legítimo

Antes de volver algo bloqueante, debe existir:

- **Un dueño nombrado** que afine sus reglas cuando genere ruido.
- **Una válvula de escape documentada y auditable** (cómo se aprueba una excepción, y quién la aprueba).
- **Alcance sobre el cambio, no sobre la deuda**: un gate de PR juzga lo que trae ese PR, no el histórico.

Sin las tres, el primer falso positivo doloroso termina en "desactívenlo", permanentemente.

---

**Ver también:** [Análisis de calidad de código](analisis-de-codigo.md) ·  
[3.4 Políticas de rama](../01-metodo/03-montar-el-proyecto.md#34-pol%C3%ADticas-de-rama)