# 3 · Proyecto en Azure DevOps

# 3 · Proyecto en Azure DevOps

Crear el proyecto, el modelo de ramas, las políticas y los pipelines.

> **Fuente normativa:** KB `kb-azure-devops-logiciel`, documento 01 (fuente de verdad ante contradicciones)  
> y Ruta A del documento 02.

> **Orden importante:** el código va primero. No se pueden poner políticas sobre una rama que no existe, ni  
> conectar validación de build sin un pipeline, y el pipeline vive en el repositorio. Este capítulo se  
> intercala con el [capítulo 4](04-ejecucion-paso-a-paso.md).

---

## 3.1 Prerrequisitos de organización

Una sola vez por organización, no por proyecto. Requieren permisos de administrador, así que **arráncalos  
en paralelo**: pueden tener tiempo de espera.

| #   | Acción | Por qué |
| --- | --- | --- |
| 1   | Instalar la extensión **GitVersion** desde el Marketplace | Sin ella, las tareas `gitversion/setup@3` y `gitversion/execute@3` fallan |
| 2   | Confirmar el **agente self-hosted** disponible | Los `.config` se cifran con DPAPI ligado a máquina; el build debe correr en un agente con acceso al destino |
| 3   | Confirmar que ese agente tiene el **SDK del runtime destino** (`dotnet --list-sdks`) | Si falta, el pipeline no se puede completar. Detéctalo ahora, no al final |
| 4   | Confirmar acceso al feed `LogiArtifacts` | Ya existe con scope de colección. **No crear un feed nuevo** |
| 5   | Instalar **JDK 17** en el agente, con la variable de entorno `JAVA_HOME_17_X64` | Lo exigen `SonarQubeAnalyze` y OWASP Dependency Check (ambos corren sobre JVM). Sin esa variable exacta el paso falla aunque el JDK esté instalado |
| 6   | Instalar **PowerShell 7 (**`pwsh`**)** en el agente | Los pasos `pwsh:` no corren sin él: Windows solo trae PowerShell 5.1 (`powershell.exe`), que es un binario distinto |
| 7   | Solicitar una **API key de NVD** (gratuita, en [nvd.nist.gov](https://nvd.nist.gov/developers/request-an-api-key)) y guardarla como variable **secreta** del pipeline | Sin ella, OWASP Dependency Check no puede actualizar su base de CVEs y falla con `exit code 13`. El correo de activación caduca a los 7 días |

### ⚠️ Cómo iniciar el agente self-hosted

Inícialo desde `cmd.exe` (o Windows PowerShell 5.1), **nunca desde PowerShell 7 (**`pwsh`**)**.

Si se lanza desde `pwsh`, el agente hereda un `PSModulePath` con los módulos de PowerShell 7; el  
manejador de la tarea `PowerShell@2` corre bajo 5.1, intenta cargar el `Microsoft.PowerShell.Security`  
de la 7 dentro de una sesión 5.1, y falla con `TypeData ... ya existe el miembro`.

🔇 Lo traicionero: el síntoma aparece **solo cuando el pipeline tiene alguna variable secreta** (el  
manejador llama a `ConvertTo-SecureString` para materializarla). Puede tardar semanas en manifestarse,  
y el error no sugiere en nada que la causa sea cómo se arrancó el agente.

### Espacio y tiempo del primer análisis de OWASP Dependency Check

La primera corrida **descarga el histórico completo de la NVD** y arma una base local:

|     |     |
| --- | --- |
| Volumen que descarga | ~**385.000 registros** de CVE, en 193 lotes (medido, sep-2026) |
| Primera corrida (base vacía) | **~85 minutos** proyectados — nuestro primer intento murió por timeout al ~50% |
| Segundo intento (base parcialmente poblada) | **39 minutos** de actualización — más rápido porque los registros ya existían y RetireJS/KEV quedan cacheados 24 h |
| Corridas siguientes | **13 segundos** (medido) — solo cambios incrementales, y RetireJS/KEV se saltan si la última revisión fue hace menos de 24 h |
| **Espacio en disco: pico** | **~740 MB** durante la descarga |
| **Espacio en disco: final** | **~242 MB** — el `defrag` del final compacta la base y libera las páginas de transacción |
| Dónde queda la base | Carpeta del agente (`_work/_tasks/dependency-check-build-task_*/…/data/odc.mv.db`) |

> Dimensiona el disco por el **pico (~740 MB)**, no por el tamaño final: si se queda sin espacio a  
> mitad de la descarga, la base queda inutilizable y hay que rehacer la hora completa.

> ⚠️ **Sube el timeout del job antes de la primera corrida.** El default de Azure Pipelines es  
> **60 minutos**: con la descarga rondando los 70, el job muere justo antes de terminar y vuelve a  
> empezar de cero en cada intento. Pon `timeoutInMinutes: 150` en el job (basta con la primera vez,  
> pero dejarlo puesto no cuesta nada).

Por eso conviene un **agente persistente**: en uno efímero la base se pierde y cada corrida vuelve a  
pagar esa hora. Considera el espacio en disco de esa base al dimensionar el agente.

## 3.2 Crear el proyecto

| Campo | Criterio |
| --- | --- |
| **Nombre** | Verifica antes que no choque: los nombres de proyecto son únicos **por organización**. Un _repo_ sí puede llamarse igual que otro proyecto |
| **Descripción** | Deja el alcance por escrito — qué se migra y qué no |
| **Control de versiones** | Git |
| **Proceso de elemento de trabajo** | El que calce con cómo se estimó. Si el plan quedó en horas por tarea, _Scrum_ las trackea nativamente; _Basic_ alcanza para equipos chicos sin sprints |

**Un repo, no uno por capa.** `Core`, `Infrastructure` y `Api` cambian juntas casi siempre: separarlas  
complica versionado y PRs sin aportar aislamiento real.

> Considera un proyecto contenedor con un repo por aplicación (ej. proyecto _Migración .NET Core_, repo  
> _LogiFTP_), que espeja cómo está organizado el legado.

## 3.3 Modelo de ramas

Solo `main` y `develop` son permanentes. Las demás nacen cuando ocurre el evento que las origina.

```bash
git checkout -b develop main
git push -u origin develop
```

| Rama | Cuándo se crea |
| --- | --- |
| `feature/<nombre-corto>` | Al empezar una tarea |
| `release/X.Y.Z` | Al cortar una entrega |
| `hotfix/X.Y.Z` | Solo ante corrección urgente en producción |
| `support/<cliente>/X.Y` | Solo si hay que mantener una versión vieja para un cliente |

`main` **es el catálogo liberado** — lo que ya pasó el ciclo de certificación. Nunca push directo.

> ⚠️ **Las ramas de release y hotfix llevan la versión COMPLETA**: `release/4.0.0`, no `release/4.0`.  
> Con dos componentes, GitVersion no reconoce el nombre y cae a `0.1.0-beta` **sin dar error**.  
> Ver [versionamiento §5.1](../02-estandares/versionamiento.md).

### Seguimiento de despliegues: tags antes que ramas

Con varios clientes × varios ambientes, una rama `support/*` por combinación desborda el repo.

- **Tags** `deploy/<cliente>/<ambiente>/<fecha>` → registran _dónde se desplegó_. Sin costo ni  
  mantenimiento.
- **Ramas** `support/<cliente>/X.Y` → solo cuando aparece un **hotfix real** sobre una versión liberada. La  
  rama nace del tag, no al revés.

## 3.4 Políticas de rama

En **Project Settings → Repos → Branches → \[rama\] → Branch policies**:

| Rama | Revisores mínimos | Build de validación | Comentarios resueltos | Patrón de nombre |
| --- | --- | --- | --- | --- |
| `develop` | 1   | Sí  | Sí  | —   |
| `main` | 2   | Sí  | Sí  | —   |
| `release/*` | 2   | Sí  | Sí  | `release/*` |
| `hotfix/*` | 1–2 según criticidad | Sí  | Sí  | `hotfix/*` |
| `support/*` | 2   | Sí  | Sí  | `support/*` |
| `feature/*` | —   | Opcional | —   | `feature/*`, `features/*` |

**Los 2 revisores** en `main`/`release/*`/`support/*` no son burocracia: de ahí sale lo que se compone en un  
PVC hacia un banco — mismo rigor que producción.

Activa también **"Require branch names to match a pattern"**, para evitar que reaparezcan ramas ad-hoc tipo  
`dev_juanperez`.

### Políticas de aprobación entre desarrolladores

Las de la tabla anterior son el mínimo estructural. Estas son las que hacen que la revisión sea **real**  
y no un trámite — se configuran en la misma pantalla de _Branch policies_:

| Política | Por qué |
| --- | --- |
| **Prohibit the most recent pusher from approving their own changes** | Sin esto, un desarrollador puede abrir su PR y aprobarlo él mismo: el conteo de revisores se cumple, la revisión no existió. **Es la más importante de esta tabla** |
| **Reset votes when there are new changes** (reset de aprobaciones al pushear) | Si no, alguien aprueba, el autor sube commits nuevos, y esos entran con una aprobación que nunca los vio |
| **Check for comment resolution** — en modo _Required_ | Un comentario sin resolver es una duda abierta. En modo "Optional" se ignora y se pierde el punto de la revisión |
| **Check for linked work items** | Mantiene la trazabilidad contra el cronograma. Ya está sugerido en el capítulo 5 |
| **Limit merge types** | Permite forzar la estrategia acordada: _Squash_ para `feature/*` → `develop`, _Merge (no fast-forward)_ para `release/*`/`hotfix/*` → `main`. Sin esto, cada quien elige distinto y el histórico queda inconsistente. Ver [5.7](05-flujo-de-trabajo-diario.md#57-el-pr-de-principio-a-fin) |
| **Automatically include code reviewers** _(opcional)_ | Asigna revisor por ruta — útil cuando `Core` y `Infrastructure` tienen dueños distintos |

> ⚠️ **Nada de esto está activo hasta que se configure.** El pipeline puede estar perfecto y el PR se  
> puede completar igual sin revisión, sin build verde y sin work item vinculado — las políticas de rama  
> son el único punto donde eso se impide de verdad.

### Cómo queda configurado — referencia visual

Configuración real de `develop` (03-09-2026), como referencia de cómo debe verse al terminar:

> 📷 _Captura pendiente: directivas de rama configuradas en_ `develop`_._

Puntos a verificar en esa pantalla:

- **Permitir que los solicitantes aprueben sus propios cambios** → desmarcado
- **Prohibir que el insertador más reciente apruebe sus propios cambios** → marcado
- **Permitir que finalice aunque algunos revisores voten esperar o rechazar** → desmarcado
- **Cuando se envían cambios nuevos** → _Restablecer todos los votos de aprobación_
- **Limitar tipos de fusión** → solo _squash_ (en `main` sería solo _no fast-forward_)
- **Validación de compilación** → debe decir `1`, no `0`

Y el diálogo de la directiva de compilación, que es donde más se equivoca uno:

> 📷 _Captura pendiente: diálogo de agregar directiva de compilación._

| Campo | Valor | Por qué |
| --- | --- | --- |
| Filtro de ruta de acceso | Vacío | Aplica a todo el repo |
| Desencadenador | Automático | Encola al actualizar la rama de origen |
| Requisito de directiva | **Requerido** | Con "Opcional" el PR se completa con build rojo |
| Expiración de la compilación | **Inmediatamente cuando** `develop` **se actualiza** | Evita que un build verde viejo siga contando después de que la rama destino cambió |
| Nombre para mostrar | Ej. _Build, pruebas y análisis_ | Es la etiqueta que ve el desarrollador en las comprobaciones del PR |

> El build de validación se conecta después, cuando el pipeline exista (§3.6). Configura el resto ahora.

## 3.5 Versionamiento

Resumen operativo. El fundamento completo está en  
[**versionamiento**](../02-estandares/versionamiento.md).

1. **No crees ningún tag.** Un tag afirma que esa versión fue liberada.
2. MAJOR objetivo = `<MAJOR del legado> + 1` (la migración es un cambio incompatible).
3. Decláralo con `next-version: <MAJOR>.0.0` en `GitVersion.yml`, partiendo de `workflow: GitFlow/v1`.
4. Fija `AssemblyVersion` = `<MAJOR>.0.0.0` en `Directory.Build.props`.
5. El tag real se crea el día de la primera liberación certificada.

## 3.6 Pipelines

### Estructura

```
/GitVersion.yml
/Pipelines/
  azure-pipelines.yml           ← template raíz que extienden los callers
  Templates/
    gitversion.yml              ← setup + execute
    build-dotnet.yml            ← restaurar → compilar → probar → publicar
  CICD/
    <proyecto>-api.yml          ← caller con trigger y validación de PR
```

> **Sobre el nombre del caller.** La convención de la KB es `<proyecto>-dlls.yml` porque esos pipelines  
> producen paquetes DLL para el feed. Una **aplicación desplegable** produce un artefacto, no un `.nupkg` —  
> por eso `-api.yml`. Si además se empaqueta una librería para otros consumidores, es un segundo caller.

### Tres cosas que fallan en silencio

| Punto | Qué pasa si se omite |
| --- | --- |
| `fetchDepth: 0` en el checkout | Los pipelines creados después de sept-2022 traen _shallow fetch_ con profundidad 1. GitVersion no puede contar commits desde el tag 🔇 |
| `**/*.slnx` en vez de `**/*.sln` | El SDK de .NET 10 genera el formato XML nuevo. El patrón viejo no encuentra nada |
| Partir de `workflow: GitFlow/v1` | Escribir `branches:` a mano deja las ramas sin estrategias de cálculo 🔇 |

### Las pruebas corren antes de empaquetar

Publicar primero y probar después no protege nada: el artefacto ya estaría disponible para quien lo consuma.  
Usa `failTaskOnFailedTests: true` para que el pipeline se detenga de verdad.

### Publicación al feed

**No crees un feed nuevo.** `LogiArtifacts` ya existe con scope de colección, accesible desde otros  
proyectos de la misma colección.

### Análisis de calidad de código

El pipeline corre dos analizadores, ambos informativos (no bloquean el build):

- **ReSharper** (InspectCode) — `dotnet tool` autocontenido, sin requisitos de infraestructura
- **SonarQube** — necesita un servidor propio y una service connection en Azure DevOps

> 📖 El proceso completo para conectar SonarQube (verificar el servidor, instalar la extensión,  
> crear el proyecto, generar el token, crear la service connection, y probar la conexión sin  
> depender del pipeline) está en  
> [**Análisis de calidad de código**](../02-estandares/analisis-de-codigo.md) — no se repite aquí.

## 3.7 ⚠️ Validar en rama de laboratorio antes de tocar el trigger real

**Este paso no es opcional.** La KB lo lista entre los errores ya vividos: activar el trigger de golpe es el  
error más caro.

1. Crea `features/pipelines-laboratorio`.
2. Deja el trigger apuntando a `features/*pipelines*`.
3. Corre el pipeline **3–5 veces**; confirma que la versión calculada es estable y esperada.
4. Solo entonces mueve el trigger a `develop` / `main` / `release/*`.

## 3.8 Conectar el build de validación

Vuelve a **Branch policies** de `develop` y `main` → **Build validation** → selecciona el pipeline. Desde  
ahí, ningún PR mergea sin compilar y pasar las pruebas.

## 3.9 Boards

Carga el plan como work items (un PBI/Feature por fase, una Task por tarea con sus horas) en vez de dejarlo  
solo en Excel. Así queda vinculado a commits y PRs.

> ⚠️ **Es una decisión de equipo, no un paso automático — y está acoplada a una política de rama.**  
> Si activas _"Buscar elementos de trabajo vinculados: Requerido"_ (§3.4) sin haber cargado el plan en  
> Boards, **ningún PR se podrá completar**. Las dos opciones coherentes son:
> 
> - **Boards como plan vivo** → cargar el cronograma y política en _Requerido_. Da trazabilidad  
>   PR ↔ tarea ↔ horas, y sirve para la reunión de seguimiento sin abrir el Excel.
> - **El Excel sigue siendo el plan** → política en _Opcional_, aceptando que no habrá trazabilidad  
>   entre lo que se fusiona y el cronograma.
> 
> Lo que no conviene es quedarse en el medio: política en _Opcional_ "por ahora" y un Excel que nadie  
> actualiza. Ahí no hay trazabilidad ni se ahorró trabajo.

---

## 3.10 Errores comunes ya vividos

| Error | Consecuencia |
| --- | --- |
| Confundir `BaseProjectPath` con `paths.include` del trigger | Son mecanismos distintos: el filtro de rutas es relativo a la raíz del repo; `BaseProjectPath` ubica la subcarpeta del checkout multi-repo |
| Asumir que no hay GAC porque el repo es nuevo | Los repos SDK-style no lo usan, pero los scripts de despliegue legado tienen rutas reales a `GAC_MSIL` |
| Taggear "hacia atrás" sin coordinarlo | Sin tag de partida, el primer cálculo salta a un número sin sentido para el equipo |
| Activar el trigger real de golpe | Ver §3.7 |

---

**Anterior:** [2 · Arquitectura destino](02-arquitectura-destino.md) ·  
**Siguiente:** [4 · Ejecución paso a paso](04-ejecucion-paso-a-paso.md)