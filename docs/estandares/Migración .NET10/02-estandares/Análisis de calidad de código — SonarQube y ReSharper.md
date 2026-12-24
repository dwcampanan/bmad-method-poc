# Análisis de calidad de código — SonarQube y ReSharper

# Análisis de calidad de código — SonarQube y ReSharper

Cómo queda conectado el análisis de calidad al pipeline: qué corre localmente sin servidor,  
qué necesita el servidor SonarQube, y los pasos para conectar un proyecto nuevo.

> 📖 Referenciado desde [3.6 Pipelines](../01-metodo/03-montar-el-proyecto.md#36-pipelines)  
> de la guía principal. Este documento tiene el detalle; la guía solo remite aquí.

---

## 0\. Resumen — qué hace falta y qué no

Dos analizadores, con requisitos muy distintos:

|     | ReSharper (InspectCode) | SonarQube |
| --- | --- | --- |
| **Cómo corre** | `dotnet tool`, dentro del build | Servidor aparte + [scanner](../05-referencia/glosario.md#scanner) que le sube resultados |
| **Requiere servidor** | No  | Sí  |
| **Requiere configuración en Azure DevOps** | No  | Sí — [service connection](../05-referencia/glosario.md#service-connection) |
| **Bloquea el pipeline** | No (informativo) | No (informativo) |
| **Activo por defecto en el repo** | Sí  | Depende de si el servidor está conectado |

**Si tu proyecto no tiene un servidor SonarQube disponible todavía**, puedes migrar con ReSharper solo — no bloquea nada. Retoma la sección 3 en cuanto el servidor exista.

---

## 0.1 Inventario de herramientas

Todo lo que hoy participa en la revisión automática de código del pipeline — se actualiza a medida  
que se agrega o quita algo, no es una lista cerrada.

| Herramienta | Tipo | Rol | Estado |
| --- | --- | --- | --- |
| `SonarAnalyzer.CSharp` | Paquete NuGet (`Directory.Build.props`) | Análisis estático del **código propio**, al compilar | ✅ Informativo |
| **ReSharper InspectCode** (`JetBrains.ReSharper.GlobalTools`) | `dotnet tool` en el pipeline (no es extensión) | Análisis estático **de toda la solución** | ✅ Informativo |
| **SonarQube Server** (SonarSource) | Extensión de Azure DevOps | **Histórico y decisión** (Quality Gate) sobre lo que ya detecta el analizador | ✅ Informativo — solo `main` (límite de Community) |
| **Auditoría de NuGet** (`restore`) | Incluida en el SDK | Vulnerabilidades en **paquetes NuGet** | 🔴 **Bloquea** en alta/crítica |
| `dotnet list package` | Incluida en el SDK | Reporte de salud de dependencias | ✅ Informativo |
| **OWASP Dependency Check** | Extensión de Azure DevOps | Vulnerabilidades en **todo binario del repo**, no solo NuGet | ✅ Informativo |

### Qué evalúa cada una, en concreto

`SonarAnalyzer.CSharp` — corre en cada `dotnet build`, también local, así que el hallazgo aparece  
en el IDE mientras se escribe:

- **Bugs**: desreferencia de nulos, comparaciones imposibles, `IDisposable` sin liberar, código inalcanzable
- **Seguridad**: credenciales embebidas (`S2068`), criptografía débil, deserialización insegura
- **Corrección async**: `async void`, `await` faltante, `Main` que no espera (`S6966`)
- **Olores**: complejidad ciclomática, duplicación, nombres (`S101`), `catch` vacío (`S108`)
- ⚠️ Sus reglas **no** se promueven a error con `TreatWarningsAsErrors` (el propio paquete las excluye),  
  así que no bloquea aunque lo parezca

**ReSharper InspectCode** — su valor está en el análisis **a nivel de solución completa**, que un  
analizador por archivo no hace bien:

- Miembros `public` sin usar **en toda la solución** (código muerto entre proyectos)
- Parámetros, campos privados y `using` sin usar
- Redundancias: casts, calificadores, inicializadores innecesarios
- Inconsistencias de nulabilidad contra las anotaciones declaradas
- Modernización de lenguaje (pattern matching, expresiones, `var`)

**SonarQube Server** — usa el mismo motor de reglas que el analizador, así que **no aporta reglas**  
**nuevas**; aporta lo que un analizador local no puede:

- **Tendencia histórica**: si la deuda sube o baja corrida a corrida
- **Quality Gate**: convierte los hallazgos en una decisión pasa/no pasa
- **Línea base "New Code"**: separa lo nuevo de la deuda heredada
- **Flujo de revisión de Security Hotspots** con estado (por revisar / revisado / corregido)
- Ingesta de cobertura y métricas de duplicación del proyecto entero

**Auditoría de NuGet (**`restore`**)** — el gate más barato y temprano que existe:

- Paquetes **directos y transitivos** contra la GitHub Advisory Database
- Coincidencia **exacta** por ID + rango de versiones afectadas → casi sin falsos positivos
- Código por severidad: `NU1901` baja · `NU1902` moderada · `NU1903` alta · `NU1904` crítica
- También detecta referencias de paquete innecesarias (`NU1510`)

`dotnet list package` — mismo origen de datos que la auditoría, pero como **reporte**:

- `--deprecated`: paquetes que **su propio autor marcó como obsoletos**, con el motivo (_Legacy_,  
  _CriticalBugs_, _Other_) y el paquete alternativo sugerido. **Ninguna otra herramienta cubre esto**
- `--outdated`: existe versión más nueva (señal de mantenimiento — y su ausencia por años, señal de abandono)
- `--vulnerable`: los mismos CVEs, pero listables con severidad sin romper el build

**OWASP Dependency Check** — el único que identifica componentes por **evidencia en archivos** y no  
por el grafo de paquetes:

- **Assembly Analyzer**: lee metadatos de los ensamblados .NET encontrados en el repo (requiere runtime .NET 8)
- **File Name / MSBuild Project / Dependency Bundling / Hint Analyzers**: detectan librerías por nombre,  
  por proyecto y dentro de paquetes agrupados
- **CPE Analyzer**: mapea cada componente a su identificador en NVD
- **Known Exploited Vulnerability Analyzer**: cruza contra **CISA KEV** — cuáles CVEs están siendo  
  **explotados activamente** hoy. Es priorización que ninguna otra herramienta aquí da
- Fuentes: **NVD** (NIST, canónica) + CISA KEV + RetireJS (librerías JS)
- ⚠️ Su coincidencia por CPE es **heurística** → produce falsos positivos (la propia herramienta lo  
  advierte en cada corrida). Tiene archivo de supresiones para eso

### ¿Por qué dos herramientas para vulnerabilidades de dependencias?

Parecen redundantes y no lo son. La diferencia es **cómo identifican lo que analizan**:

|     | Auditoría de NuGet | OWASP Dependency Check |
| --- | --- | --- |
| Identifica por | Grafo de paquetes (ID + versión) | Evidencia en archivos (metadatos del binario) |
| Ve DLLs referenciadas por `HintPath`, no-NuGet | ❌ Ciego | ✅ Sí |
| Ve librerías JS, binarios nativos, libs embebidas | ❌   | ✅   |
| Falsos positivos | Casi ninguno | Sí, por CPE heurístico |
| Fuente | GitHub Advisory DB | NVD + CISA KEV |

**El caso concreto que lo justifica en este portafolio:** el legado de LogiFTP referencia  
`ChilkatDotNet48.dll` por `HintPath` desde `..\Referencias\`, **no como paquete NuGet**. Para la  
auditoría de NuGet ese archivo no existe — no está en el grafo, nunca lo va a evaluar. OWASP sí lo ve.  
Lo mismo aplica a cualquier DLL de terceros, librería embebida o binario nativo que entre al repo.

De ahí la división de roles: **NuGet bloquea** (preciso, inmediato, casi sin ruido) y  
**OWASP informa** (cobertura amplia, pero con falsos positivos que no deben detener a nadie).

### Puntos a validar con el equipo (decisiones abiertas)

| Punto | Contexto |
| --- | --- |
| **Fijar la versión de la CLI de dependency-check** (input `Installer Version`, hoy en `latest`) | La extensión descarga la CLI desde GitHub **en cada corrida**. Dos consecuencias: (1) no es determinista — una versión nueva con un cambio de comportamiento entra sin que nadie lo decida; (2) requiere acceso a GitHub en cada build, lo que **no funciona en servidores aislados**. Validado de punta a punta: `13.0.0` |
| **Alcance del gate de NuGet: ¿bloquea también en local y en ramas de trabajo?** | La auditoría de NuGet rompe el `restore` en **cualquier** contexto (build local del desarrollador incluido), no solo al liberar. Es más estricto que la política que definimos para el gate del pipeline (que solo muerde en `main`/`release`), y tiene la misma tensión: un CVE alto publicado de madrugada puede dejar sin compilar a todo el equipo hasta que alguien suba la versión del paquete. Se dejó bloqueando en alta/crítica por ahora — **decidir con el equipo** si eso es lo deseado o si conviene relajarlo en ramas de trabajo |
| **Compartir la base NVD entre agentes** | La base (~242 MB) vive **dentro de la carpeta de cada agente** (`_work/_tasks/...`), así que cada agente nuevo vuelve a pagar la descarga inicial (~1 h). Se puede apuntar a una carpeta común con `--data`, pero hay que resolver la concurrencia (usa archivos de lock). Para varios agentes, la vía que contempla la herramienta es una **base centralizada externa** (MySQL/PostgreSQL) o un **mirror interno** de los datos NVD — que además destrabaría los servidores sin internet |

### Descartado, y por qué

| Herramienta | Motivo |
| --- | --- |
| **Owasp Zap Scan** (`solucionespsg`) | Es DAST (ataca una app **desplegada**), no SAST — no aplica hasta que exista un ambiente de despliegue real (ver tarea de despliegue, pendiente) |
| **Microsoft Security DevOps** | Evaluado, no agregado — atado al ecosistema Microsoft, y lo que aporta (detección de secretos, IaC) ya se solapa parcialmente con `SonarAnalyzer.CSharp` (regla S2068) |

> ⚠️ **Ninguna combinación de estas herramientas cubre el OWASP Top 10 completo.** Cada una cubre  
> una porción — inyección real, control de acceso roto y SSRF necesitan análisis de flujo de datos  
> (taint analysis, no disponible en SonarQube Community) o pruebas dinámicas (DAST).

---

## 1\. Analizador local (`SonarAnalyzer.CSharp`) — sin servidor, sin conexión

Esto es **distinto** del servidor SonarQube. Es un paquete NuGet que corre en `dotnet build`, usa el mismo motor de reglas, pero no necesita nada configurado en Azure DevOps.

```xml
<!-- En Directory.Build.props, aplica a todos los proyectos de una vez -->
<ItemGroup>
  <PackageReference Include="SonarAnalyzer.CSharp" Version="10.33.0.1635">
    <PrivateAssets>all</PrivateAssets>
    <IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
  </PackageReference>
</ItemGroup>
```

`PrivateAssets="all"` + `IncludeAssets` sin `compile` asegura que el analizador **no se propaga** a quien consuma tu paquete NuGet — solo afecta tu propia compilación.

### Ajustes de reglas que probablemente necesites

Con `TreatWarningsAsErrors` activo (recomendado), cualquier regla que dispare rompe el build. Dos ajustes que salieron al aplicarlo por primera vez, en `.editorconfig`:

```ini
[*.cs]

# S1135 (comentarios TODO): la regla detecta la palabra inglesa "TODO" sin
# distinguir mayúsculas/minúsculas. En un codebase comentado en español
# dispara con la palabra "todo" ("Todo cambio de esquema..."), sin relación
# con una tarea pendiente real.
dotnet_diagnostic.S1135.severity = none
```

**S101** (naming — acrónimos de 3+ letras en PascalCase, ej. `Ftp` no `FTP`) se dejó **activa**: es la guía oficial de .NET. Si el código legado usa mayúsculas completas (`ClienteFTP`, `GestorFTP`), es una decisión de equipo si el código nuevo adopta `Ftp` o si prefieren desactivar `S101` para mantener consistencia visual con el legado — ver `01-guia-migracion/02-arquitectura-destino.md` para el criterio usado en el piloto.

**S125** (código comentado) también se dejó activa — evita que queden bloques de código muerto en comentarios. Si necesitas dejar un roadmap de lo que falta implementar, escríbelo en prosa (`<remarks>`), no como statements de C# comentados.

### Verificar que las reglas realmente aplican

```bash
dotnet build
```

Si algo rompe, revisa el código de regla (`S####`) en el mensaje — [reglas de SonarSource para C#](https://rules.sonarsource.com/csharp/) tiene el detalle de cada una.

---

## 2\. Conectar un servidor SonarQube — cuando ya existe uno

Si tu organización tiene un servidor SonarQube corriendo, así se conecta un proyecto nuevo. Si no existe, ver el Anexo A (levantar uno desde cero).

### 2.1 Verificar que el servidor está arriba

```powershell
# ¿El servicio está corriendo? (nombre puede variar; buscar por si acaso)
Get-Service | Where-Object { $_.Name -like "*sonar*" -or $_.DisplayName -like "*sonar*" } | Format-List Name, DisplayName, Status

# Si aparece "Stopped", iniciarlo (requiere PowerShell como administrador):
Start-Service <NombreExacto>

# Confirmar que el puerto responde (9000 es el default):
Test-NetConnection <host> -Port 9000
```

Si `Start-Service` falla con _"No se puede abrir el servicio"_, es un problema de permisos — reabre PowerShell **como administrador**, no de que el servicio no exista.

### 2.2 Primer acceso y datos que necesitas anotar

Entra a `http://<host>:9000` en el navegador. Anota:

- **URL exacta** (la vas a necesitar para la service connection)
- **Edición**: ícono de ayuda → _About_, o pie de página. Community/Developer/Enterprise — cambia si hay análisis por rama/PR disponible (ver Anexo B)

### 2.3 Instalar la extensión de SonarQube en Azure DevOps

**Esto es un prerrequisito de organización, no de proyecto** — se hace una sola vez, requiere ser Project Collection Administrator.

1. **Organization Settings** (ícono de engranaje) → **Extensions** → **Installed**
2. Si no aparece "SonarQube": **Browse Marketplace** → buscar **"SonarQube"** (publisher _sonarsource_) → **Get it free** → **Install**
3. Si el servidor de Azure DevOps no tiene salida a internet: descargar el `.vsix` desde [marketplace.visualstudio.com/items?itemName=SonarSource.sonarqube](https://marketplace.visualstudio.com/items?itemName=SonarSource.sonarqube) en una máquina con internet, y subirlo manualmente desde **Browse Marketplace → Upload extension**

### 2.4 Crear el proyecto en SonarQube

1. En la UI de SonarQube: **Projects → Create Project → Manually**
2. **Project key**: sin espacios (ej. `LogiFTP-v4`) — es lo que va en `sonarQubeProjectKey` del pipeline
3. **Display name**: puede llevar espacios (ej. `LogiFTP v4`) — es el `projectName`
4. **Visibility**: **Private**, salvo razón concreta para lo contrario. Público significa visible para cualquiera con acceso al servidor, incluso sin sesión iniciada si el servidor permite acceso anónimo — no es apropiado para código propietario de un cliente
5. **New Code definition**: **"Use the global setting" → "Previous version"** si el proyecto sigue un esquema de versiones definido (como el de `versionamiento.md`). Evitar "Reference branch" si el servidor es **Community Build** — esa edición no soporta análisis multi-rama, así que no habría con qué comparar

### 2.5 Generar el token

**My Account** (ícono de usuario) → **Security** → sección de generar token:

| Campo | Valor |
| --- | --- |
| Name | algo identificable, ej. `azure-devops-<proyecto>` |
| **Type** | **Project Analysis Token** — no _User Token_ (hereda todos los permisos del usuario que lo genera) ni _Global_ (alcance mayor al necesario) |
| Project | el proyecto creado en 2.4 |
| Expires in | evitar "No expiration" si el servidor lo permite |

**Generate** → copiar el valor inmediatamente, no se vuelve a mostrar.

> ⚠️ **El token nunca se comparte fuera del formulario donde se usa.** No se pega en chats, tickets, ni se hardcodea en YAML. Va directo en el campo del paso 2.6, o como variable de entorno local para pruebas (sección 3).

### 2.6 Crear la service connection en Azure DevOps

**Project Settings → Service connections → New service connection → SonarQube**:

| Campo | Valor |
| --- | --- |
| Server URL | la del paso 2.2 |
| Token | el del paso 2.5 |
| Service connection name | el que se use luego en `sonarQubeServiceConnection` del pipeline |
| Description | qué servidor es, para qué proyecto, qué tipo de token — ver ejemplo abajo |
| Grant access permission to all pipelines | **Sin marcar.** Cada pipeline nuevo pide aprobación explícita en su primera corrida — más trazable que abrirlo a todo el proyecto de una |

Ejemplo de descripción:

```
SonarQube Community Build (http://<host>:9000). Análisis de calidad de código
del proyecto <ProjectKey>. Token: Project Analysis Token, alcance limitado a
este proyecto. Usada por Pipelines/Templates/build-dotnet.yml.
```

### 2.7 Activarlo en el pipeline

En `Pipelines/Templates/build-dotnet.yml`:

```yaml
- name: enableSonarQube
  type: boolean
  default: true            # false hasta tener la connection creada

- name: sonarQubeServiceConnection
  type: string
  default: '<nombre-de-la-connection-del-paso-2.6>'

- name: sonarQubeProjectKey
  type: string
  default: '<ProjectKey-del-paso-2.4>'
```

Y en el paso `SonarQubePrepare@6`, pasar `sonar.projectVersion` — sin esto, "Previous version" (2.4) no tiene con qué comparar:

```yaml
extraProperties: |
  sonar.projectVersion=$(GitVersion.MajorMinorPatch)
```

`MajorMinorPatch` (sin el sufijo `-beta.N`) para que la línea base de "código nuevo" se mueva solo en releases reales, no en cada commit.

---

## 3\. Probar la conexión sin esperar al pipeline

Antes de correr el pipeline completo en Azure DevOps, se puede validar la conexión al servidor con el scanner en local — **cada quien lo corre en su propia terminal**, el token nunca se comparte:

```bash
dotnet tool install --global dotnet-sonarscanner

cd <ruta-del-repo>

dotnet sonarscanner begin /k:"<ProjectKey>" /d:sonar.host.url="http://<host>:9000" /d:sonar.token="<TOKEN>" /v:"<versión>"

dotnet build

dotnet sonarscanner end /d:sonar.token="<TOKEN>"
```

Si termina con `ANALYSIS SUCCESSFUL`, el dashboard queda disponible en `http://<host>:9000/dashboard?id=<ProjectKey>`.

### ⚠️ Limpieza necesaria después de la primera corrida local

El scanner crea una carpeta `.sonarqube/` (o `.scannerwork/` según la versión) con resultados intermedios. **Agregar al** `.gitignore` **antes de commitear**, si no está ya:

```gitignore
.sonarqube/
.scannerwork/
```

### Qué NO vas a ver en esta prueba local

- **Cobertura de pruebas** — el scanner solo la reporta si corre `dotnet test` con recolección de cobertura y se le apunta al reporte generado. Un `dotnet build` simple (como en el ejemplo de arriba) siempre muestra 0.0%, y **no significa que las pruebas no sirvan**, solo que no se generó/adjuntó el reporte en esa corrida.
- **Blame/autoría por línea** — si el repo no tiene commits todavía, SonarQube no puede correr `git blame` y lo reporta como advertencia (`Missing blame information`). Se resuelve solo en cuanto exista al menos un commit.

### ⚠️ Pendiente de verificar: formato de cobertura hacia SonarQube

`build-dotnet.yml` corre `dotnet test --collect:"XPlat Code Coverage"` (formato Cobertura, vía coverlet). **No está confirmado si el analizador de C# de SonarQube lo consume automáticamente** sin una propiedad adicional apuntando al reporte (`sonar.cs.*.reportsPaths`, el nombre exacto depende de la versión del plugin). Validar esto la primera vez que el pipeline completo corra en Azure DevOps — si el dashboard sigue mostrando 0% de cobertura con pruebas reales corriendo, es la causa más probable.

---

## Anexo A — Si no existe ningún servidor SonarQube todavía

**SonarQube Community Build es gratis** (LGPL-3.0), sin límite de líneas de código. El costo real es la infraestructura:

| Requisito | Mínimo |
| --- | --- |
| RAM | 4 GB dedicados (SonarQube + Elasticsearch embebido) |
| CPU | 2 núcleos para <50 proyectos |
| Base de datos | PostgreSQL — el H2 embebido por defecto es **solo para pruebas** |
| Kernel (Linux) | `vm.max_map_count ≥ 524288`, si no Elasticsearch no arranca |
| Instalación recomendada | Docker Compose (SonarQube + Postgres) |

Levantar esto es trabajo de infraestructura — coordinar con quien administre servidores, no algo que se resuelva solo con configuración de repo.

## Anexo B — Limitación de Community Build

**Community Build solo analiza la rama principal** (`main`) — sin análisis de `feature/*`/`release/*` ni decoración de [Pull Requests](../05-referencia/glosario.md#pr-pull-request). El analizador local (`SonarAnalyzer.CSharp`, sección 1) sí cubre cualquier rama porque no depende del servidor — es la forma de tener señal de calidad en cada [PR](../05-referencia/glosario.md#pr-pull-request) sin pagar licencia.

| Edición | Análisis multi-rama / [PR](../05-referencia/glosario.md#pr-pull-request) | Costo aproximado |
| --- | --- | --- |
| Community Build | ❌ Solo `main` | Gratis |
| Developer | ✅   | ~\$2.500/año (100K [LOC](../05-referencia/glosario.md#loc-lines-of-code)) |
| Enterprise | ✅   | ~\$16.000/año (1M [LOC](../05-referencia/glosario.md#loc-lines-of-code)) |

## Anexo C — Tipos de token de SonarQube

| Tipo | Alcance | Cuándo usar |
| --- | --- | --- |
| **Project Analysis Token** | Solo el proyecto para el que se generó | ✅ Para conectar un pipeline de CI a un proyecto específico |
| Global Analysis Token | Cualquier proyecto de la instancia | Solo si una misma conexión va a servir a muchos proyectos del portafolio a la vez |
| User Token | Todos los permisos del usuario que lo generó | ❌ Evitar para CI — si esa persona cambia de contraseña o se va, el pipeline se rompe, y el token es más poderoso de lo necesario |