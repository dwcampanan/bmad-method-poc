# Estándar de versionamiento para proyectos de migración

# Estándar de versionamiento para proyectos de migración

**Ámbito:** proyectos que migran una aplicación existente a .NET moderno, desde la creación del repositorio  
hasta la primera liberación y en adelante.  
**Versión:** 01 · **Fecha:** 26-08-2026

> 📖 Las fuentes numeradas `[n]` a lo largo del documento remiten a la sección **Referencias**, al pie.

---

## 0\. Guía rápida — lo que necesitas saber para trabajar hoy

> Si nunca tocaste versionamiento en este proyecto, empieza aquí. El resto del documento es el  
> fundamento — léelo cuando necesites entender el _porqué_, no para poder empezar a trabajar.

### La idea en una frase

**Nunca subes la versión a mano.** Se calcula sola, en cada build, mirando en qué rama estás y cuántos  
commits hay desde el último punto de referencia. Tu trabajo es nombrar bien la rama; la versión sale sola.

### Qué versión te va a salir, según dónde trabajes

| Si estás en… | Tu versión se ve así | ¿Qué significa? |
| --- | --- | --- |
| `feature/tu-tarea` | `4.1.0-tu-tarea.3` | Trabajo en curso. Nunca se publica a nadie |
| `develop` | `4.0.0-alpha.12` | Ya integrado, todavía no certificado |
| `release/4.0.0` | `4.0.0-beta.2` | En proceso de certificación |
| `main` (recién mergeado, sin tag) | `4.0.0-7` | Técnicamente no liberado — el número lo delata |
| `main` (con el tag puesto) | `4.0.0` | **Liberado.** Esta es la única versión "limpia" que existe |

**Regla de oro:** si ves un guion (`-algo`) en la versión, **no está liberado**. Punto. No importa cuántas  
veces se compiló ni en qué rama.

### Las 5 cosas que sí o sí debes hacer

1. **Nunca crees un tag de Git tú mismo**, salvo que estés liberando de verdad. Un tag dice "esto se  
  liberó" — si lo creas antes de tiempo, mientes en el historial y arruinas el cálculo de todo lo que  
  viene después.
2. **Nombra tus ramas de release/hotfix con la versión completa**: `release/4.0.0`, no `release/4.0`.  
  Con dos números, la herramienta no la reconoce y falla **sin avisar** — el número que sale queda mal y  
  nadie se entera hasta que alguien lo nota tarde.
3. **No edites** `AssemblyVersion` **a mano** salvo que estés subiendo de MAJOR (ej. de 4.x a 5.x). El resto  
  del tiempo, ni lo toques — lo calcula el pipeline.
4. **Si algo no calza, verifica antes de preguntar:**
  
  ```bash
  dotnet tool install --global GitVersion.Tool --version 6.3.*
  dotnet-gitversion .
  ```
  
  Te muestra exactamente qué versión calculó y por qué, sin necesidad de esperar al pipeline.
5. **No repliques manualmente lo que hace el pipeline.** Si ves `-p:Version=$(GitVersion.SemVer)` en el  
  YAML, esa versión ya viene calculada — no hay ningún paso adicional que hacer tú.

### ¿Dónde sigo?

| Si necesitas… | Ve a |
| --- | --- |
| Los comandos del día a día (cortar rama, PR, cortar release) | [flujo de trabajo diario](../01-metodo/05-flujo-de-trabajo-diario.md) |
| Entender por qué existe cada regla | Secciones 1–7 de este documento |
| El YAML/XML exacto para copiar | Sección 8 |
| Errores ya vividos, para no repetirlos | Sección 9 |
| De dónde sale cada afirmación | Sección **Referencias**, al final de este documento |

---

## 1\. El problema que resuelve

Un proyecto de migración arranca **sin nada liberado**, pero necesita producir binarios identificables desde  
el primer build. De ahí nacen dos errores frecuentes y opuestos:

- **Poner un número de release antes de liberar** (`1.0.0`, `4.0.0`) — afirma que existe una versión que  
  nadie liberó ni certificó.
- **No versionar nada** hasta el primer release — deja meses de binarios indistinguibles entre sí.

Este estándar define cómo nombrar builds **no liberados** de forma inequívoca, y cuándo un número pasa a  
significar "esto se liberó".

---

## 2\. Marco normativo

| Fuente | Qué aporta |
| --- | --- |
| Semantic Versioning 2.0.0 \[1\] | La gramática `MAJOR.MINOR.PATCH[-prerelease][+build]` y sus reglas de precedencia |
| Versionamiento de paquetes NuGet \[2\] | Implementa SemVer 2.0.0; define cómo se ordenan y resuelven las prerelease |
| Atributos de versión de .NET \[3\]\[4\] | `AssemblyVersion`, `FileVersion`, `InformationalVersion`, `PackageVersion` |
| GitVersion \[5\]\[6\]\[7\] | El puente que deriva un número SemVer a partir de la rama GitFlow |
| GitFlow \[8\] | El modelo de ramas del que se deriva la etiqueta de pre-release |
| Azure Pipelines \[9\] | Comportamiento del `checkout` (shallow fetch) que afecta el cálculo |
| KB `kb-azure-devops-logiciel` | Convención de ramas interna, `AssemblyVersion` fijo por generación, feed compartido `LogiArtifacts` |

### 2.1 GitFlow y SemVer resuelven cosas distintas

Es la confusión más común al definir un esquema de versiones:

|     | Qué define | Qué **no** define |
| --- | --- | --- |
| **GitFlow** | Dónde ocurre el trabajo: `main`, `develop`, `feature/*`, `release/*`, `hotfix/*`, `support/*` | Cómo se numeran las versiones |
| **SemVer 2.0.0** | Qué significa cada número y cada sufijo | En qué rama se trabaja |

GitFlow es un **modelo de ramas**; el artículo original no prescribe numeración. SemVer es el **estándar de**  
**numeración**; no dice nada de ramas.

**GitVersion es el puente entre ambos:** deriva un número SemVer a partir de la rama GitFlow en la que se  
está compilando. Por eso la configuración parte de `workflow: GitFlow/v1` — ahí es donde este estándar _se_  
_basa en GitFlow_.

### 2.2 Las tres reglas de SemVer que gobiernan todo lo demás

1. **MAJOR** se incrementa ante un cambio **incompatible**; **MINOR** ante funcionalidad compatible;  
  **PATCH** ante corrección compatible \[1, ítems 6–8\].
2. Un identificador de **pre-release** (`-alpha.1`, `-beta.7`, `-rc.3`) denota que la versión **no es**  
  **estable** y tiene **menor precedencia** que la versión sin él: `4.0.0-beta.7 < 4.0.0-rc.1 < 4.0.0`  
  \[1, ítems 9 y 11.4\].
3. `0.y.z` está reservado para desarrollo inicial: **nada es estable y todo puede cambiar** \[1, ítem 4\].

> **Consecuencia directa:** el sufijo `-beta.N` **ya es** la declaración formal de "esto no está liberado".  
> No hace falta inventar convenciones paralelas ni evitar numerar.

---

## 3\. Los cuatro campos de versión en .NET — no son intercambiables

Confundirlos es la causa más común de problemas de binding y de trazabilidad.

| Campo | Quién lo lee | Política |
| --- | --- | --- |
| `AssemblyVersion` | El runtime, para resolver referencias | `<MAJOR>.0.0.0` — **solo cambia en un MAJOR**. Es la recomendación explícita de Microsoft para bibliotecas .NET |
| `FileVersion` | Windows (propiedades del archivo), soporte | `MAJOR.MINOR.PATCH.<build>` — avanza en cada build. Responde "¿qué build exacto está desplegado?" |
| `InformationalVersion` | Humanos, diagnóstico, logs | SemVer completo + commit: `4.0.0-beta.7+sha.a1b2c3d`. Es la **identidad real** del binario |
| `PackageVersion` | NuGet y quien consume el paquete | SemVer completo: `4.0.0-beta.7`. Es lo que se ve en el feed |

**Regla:** la versión que se mueve build a build vive en `PackageVersion` / `InformationalVersion`, **nunca**  
en `AssemblyVersion`. Por eso el pipeline usa `updateAssemblyInfo: false` — GitVersion no debe reescribir el  
ensamblado.

> NuGet **ignora los metadatos de build** (`+sha.a1b2c3d`) al identificar un paquete: sirven para  
> trazabilidad, no para distinguir dos paquetes.

**Matiz sobre el binding.** En .NET Framework con ensamblados de nombre seguro, el CLR exige coincidencia  
exacta de `AssemblyVersion` y mover el número obliga a _binding redirects_. En .NET (Core/5+) la carga es  
más relajada: el runtime acepta automáticamente una versión superior. Para un proyecto .NET 10 puro el  
riesgo es bajo — la política se mantiene porque es la guía de Microsoft, y porque en una migración conviven  
ensamblados .NET Framework donde el binding estricto **sí** aplica.

> ⚠️ **Obligación operativa:** al pasar a un MAJOR nuevo hay que actualizar `AssemblyVersion` en  
> `Directory.Build.props`. El pipeline lo calcula solo (`$(GitVersion.Major).0.0.0`); las compilaciones  
> locales, no.

**Desviación consciente de la guía oficial:** Microsoft recomienda _no_ fijar `InformationalVersion` a mano  
y dejar que SourceLink lo genere \[4\]. Este estándar sí lo fija desde el pipeline  
(`-p:InformationalVersion=$(GitVersion.InformationalVersion)`, sección 8.3) porque el valor de GitVersion ya  
incluye rama y SHA — la misma información que aportaría SourceLink — y mantiene una sola fuente de verdad.  
Reevaluar si más adelante se adopta SourceLink.

---

## 4\. Qué número inicial le corresponde a un proyecto de migración

```
¿El proyecto reemplaza a una aplicación existente?
├── SÍ → Continúa la línea del producto.
│        Toma el MAJOR actual del legado e incrementa en 1.
│        Justificación: una migración de plataforma con cambio de contrato
│        es, por definición de SemVer, un cambio incompatible → bump MAJOR.
│
└── NO → Producto nuevo sin antecedente.
         Arranca en 0.1.0 y permanece en 0.x hasta la primera liberación
         estable, que pasa a 1.0.0.
```

### 4.1 Por qué continuar la línea y no reiniciar en 1.0.0

Reiniciar en `1.0.0` es defendible sobre el papel ("es otro producto"), pero tiene un costo concreto en este  
portafolio:

- El feed `LogiArtifacts` tiene **scope de colección**: los paquetes del legado y los del migrado conviven en  
  el mismo índice.
- Como el legado **no se retira de inmediato** —sus consumidores binarios siguen vivos—, ambas líneas se  
  publican en paralelo.
- Un `Logiciel.<App>.Core 1.1.0` junto a un `Logiciel.<App>.Bll 3.5.4` **se lee como un downgrade**. Quien  
  ordene por versión verá el artefacto migrado como más viejo que el legado.

Continuar la línea (`3.5 → 4.0`) elimina esa ambigüedad y además **comunica el cambio incompatible**, que es  
exactamente para lo que sirve el MAJOR.

### 4.2 Aplicación al caso LogiFTP

| Dato | Valor |
| --- | --- |
| `AssemblyVersion` del legado | `3.5.0.0` |
| MAJOR objetivo del migrado | `4.0.0` |
| Naturaleza del cambio | Incompatible: SOAP → REST, .NET Framework → .NET 10 |

---

## 5\. Ciclo de vida: qué versión produce cada rama

La etiqueta de pre-release la determina la rama; el número, la línea del producto. **Se usan las etiquetas**  
**por defecto del preset** `GitFlow/v1` — no se sobrescriben, para minimizar la desviación respecto a la  
herramienta (justificación en 8.1).

| Rama | Versión producida | Significado | ¿Se publica al feed? |
| --- | --- | --- | --- |
| `feature/<nombre>` | `4.1.0-<nombre-de-la-rama>.1` | Trabajo en curso, no integrado | No  |
| `develop` | `4.0.0-alpha.34` | Integrado, no certificado | Sí, como prerelease |
| `release/4.0.0` | `4.0.0-beta.3` | Candidata a liberación, en certificación | Sí, como prerelease |
| `main` **con tag** | `4.0.0` | **Liberado** — pasó el ciclo completo | Sí, como estable |
| `hotfix/4.0.1` | `4.0.1-beta.2` | Corrección urgente sobre liberado | Sí, como prerelease |

**El número no cambia de significado por decreto: cambia porque el sufijo desaparece.** Pasar de  
`4.0.0-beta.3` a `4.0.0` _es_ la liberación.

> ⚠️ `feature/*` **no solo cambia de etiqueta — también incrementa el MINOR.** Una rama `feature/algo`  
> creada desde `develop` (que apunta a `4.0.0`) produce `4.1.0-algo.N`, no `4.0.0-algo.N`. Es el  
> comportamiento real del preset, verificado con GitVersion 6.3.0 — no hay que interpretarlo como que el  
> proyecto "ya pasó" a 4.1: es solo cómo el preset nombra un build de feature branch, y **nunca se publica**  
> **al feed** (ver tabla arriba), así que no genera ambigüedad de cara a un consumidor.

### 5.1 Las ramas de release y hotfix llevan la versión COMPLETA en el nombre

> `release/4.0.0`**, no** `release/4.0`**.**

El nombre de una rama de release **es** una fuente de versión: GitVersion lo lee para saber qué se está  
certificando. Pero solo reconoce una versión semántica de tres componentes.

| Nombre de rama | Versión calculada |     |
| --- | --- | --- |
| `release/4.0.0` | `4.0.0-beta.1` | ✅ El nombre fija la versión |
| `release/4.0` | `0.1.0-beta.1` | ❌ No se reconoce |
| `release/v4.0` | `0.1.0-beta.1` | ❌ El prefijo `v` no se admite |
| `releases/4.0` | `0.1.0-beta.1` | ❌   |

**Por qué importa aunque exista** `next-version`**:** con `release/4.0`, la versión correcta viene de  
`next-version`, no del nombre de la rama. Funciona — hasta que `next-version` se retire al crear el primer  
tag (sección 6). Ahí las release candidates pasan a `0.1.0-beta` **sin ningún error visible**.

Nombrar la rama con la versión completa hace que ambos mecanismos coincidan, y el retiro de `next-version`  
no cambia nada.

> Mismo criterio para `hotfix/4.0.1`, que produce `4.0.1-beta.1` con el incremento de PATCH correcto.

---

## 6\. Cuándo se crea un tag de Git — y cuándo no

> **Regla central: un tag de Git afirma que esa versión fue liberada. No se crea antes de que eso ocurra.**

| Situación | ¿Tag? | Qué se hace |
| --- | --- | --- |
| Repositorio nuevo de migración, nada liberado | **No** | Declarar el objetivo con `next-version` |
| Builds de `develop`, `feature/*` o `release/*` | **No** | El sufijo `-alpha.N` / `-<rama>.N` / `-beta.N` los identifica |
| Primera liberación real (merge a `main` certificado) | **Sí** | `git tag 4.0.0` sobre el commit liberado |
| Cada liberación posterior | **Sí** | Un tag por versión liberada |
| Repo existente con una versión ya reconocida por el equipo | **Sí** | Taggear esa versión como línea base _antes_ de activar el cálculo automático |

### 6.1 `next-version`: declarar el destino sin afirmar la llegada

```yaml
next-version: 4.0.0
```

Le dice a GitVersion **hacia dónde va la línea**, no dónde está. Sin tags y con esta clave, `develop`  
produce `4.0.0-alpha.N`: builds de desarrollo camino a la 4.0.0, explícitamente marcados como no liberados.

Es un **mecanismo de arranque**, documentado por GitVersion para repositorios sin historial de tags \[5\].  
Cuando la 4.0.0 se libere de verdad se crea el tag `4.0.0` y `next-version` **se retira** — de ahí en  
adelante GitVersion calcula desde tags reales. Usarlo así, desde la creación hasta el primer tag, es  
exactamente el uso temporal que la documentación contempla, no una desviación — la advertencia de \[5\]  
aplica si se deja fijo indefinidamente.

> Debe ser una versión semántica **completa**: `4.0` aborta el cálculo.

### 6.2 Por qué el tag prematuro es un problema real, no formal

1. **Afirma un hecho falso** en el historial: "aquí se liberó la 1.0.0".
2. **Corrompe el cálculo posterior**: GitVersion cuenta desde el último tag; un tag falso desplaza toda la  
  numeración siguiente.
3. **Contamina el feed**: si algo se publica como estable, los consumidores lo resuelven por defecto creyendo  
  que está certificado.

---

## 7\. Convivencia entre el legado y el migrado

Mientras ambas líneas estén vivas —situación **indefinida**, no transitoria, cuando el legado tiene  
consumidores binarios propios:

1. **Las líneas de versión no se cruzan.** El legado continúa en su MAJOR (`3.5.x`); el migrado vive en el  
  siguiente (`4.x`). Ninguna versión del migrado puede ser menor que una del legado.
2. **Si los artefactos comparten prefijo de nombre en el mismo feed**, la separación por MAJOR es  
  obligatoria, no opcional.
3. **Un cambio de regla de negocio que deba aplicarse en ambas** genera dos versiones independientes: un  
  `PATCH` en la línea del legado y otro en la del migrado. No se sincronizan números entre líneas.

---

## 8\. Configuración de referencia

### 8.1 `GitVersion.yml` (raíz del repositorio)

> ⚠️ **Sintaxis de GitVersion 6.** Ver sección 9 — la configuración que circula en documentación previa usa  
> claves de la versión 5 que en la 6 significan otra cosa o no existen \[7\].

**Partir del preset, no escribir la configuración de ramas desde cero.** En GitVersion 6 cada rama tiene  
asignadas _estrategias_ de cálculo además de su regex e incremento. Una configuración escrita a mano deja  
esas estrategias sin asignar, y el síntoma es silencioso: `main` ignora `next-version` y calcula una versión  
sin relación con la línea del producto.

```yaml
workflow: GitFlow/v1

# Objetivo declarado. No afirma que la versión exista: se retira cuando
# se cree el primer tag real de liberación.
# Debe ser una versión semántica COMPLETA — "4.0" falla al parsear.
next-version: 4.0.0

# El ensamblado solo lleva MAJOR.MINOR; la versión real vive en el paquete.
assembly-versioning-scheme: MajorMinor

# No se sobrescriben las etiquetas de pre-release: se usan los defaults
# del preset (develop=alpha, release=beta, feature=nombre de la rama,
# hotfix=beta), para minimizar la desviación respecto a la herramienta.
```

> **Se evaluó sobrescribir las etiquetas con una escala de tres pasos (**`alpha → beta → rc`**) y se descartó**  
> a favor de los defaults del preset: menos configuración que mantener y explicar, sin perder nada — ambos  
> esquemas respetan la regla de precedencia de SemVer \[1, ítem 11.4\]. El default real de `GitFlow/v1` es  
> `develop=alpha`, `release=beta`, `feature=<nombre de la rama>` — verificado ejecutando GitVersion 6.3.0  
> sin ningún override, no documentado explícitamente en \[6\].

#### Comportamiento verificado

Contrastado contra **GitVersion 6.3.0** sobre un repositorio real, con `next-version: 4.0.0`, **sin**  
**overrides de etiqueta** y **sin ningún tag**:

| Rama | Versión calculada |
| --- | --- |
| `feature/<nombre>` | `4.1.0-<nombre>.1` — nota el MINOR incrementado, ver §5 |
| `develop` | `4.0.0-alpha.4` |
| `release/4.0.0` | `4.0.0-beta.1` |
| `hotfix/4.0.1` | `4.0.1-beta.1` |
| `main` **sin** tag | `4.0.0-4` |
| `main` **con** tag `4.0.0` | `4.0.0` |

Las dos últimas filas son la demostración del modelo: **el tag es lo que convierte una pre-release en**  
**release.** Mientras `main` no tenga tag, GitVersion le anexa el conteo de commits como sufijo de  
pre-release — es decir, se niega a declarar liberado algo que nadie liberó.

> Las ramas `support/*` no llevan etiqueta por diseño: mantienen versiones ya liberadas y nacen de un tag,  
> del cual heredan su línea de versión.

### 8.2 `Directory.Build.props` (raíz, aplica a todos los proyectos)

Fija lo que **no** debe moverse build a build:

```xml
<Project>
  <PropertyGroup>
    <!-- Solo cambia en un MAJOR. Protege el binding de los consumidores. -->
    <AssemblyVersion>4.0.0.0</AssemblyVersion>

    <Company>Logiciel Cía. Ltda.</Company>
    <Product>LogiFTP</Product>

    <!-- Valor para compilaciones locales.
         El pipeline sobrescribe Version/FileVersion/InformationalVersion. -->
    <Version>4.0.0-local</Version>
  </PropertyGroup>
</Project>
```

### 8.3 Paso de build en el pipeline

GitVersion **no** reescribe el ensamblado (`updateAssemblyInfo: false`); las versiones se pasan  
explícitamente a MSBuild:

```yaml
- task: DotNetCoreCLI@2
  displayName: 'Compilar con la versión calculada'
  inputs:
    command: 'build'
    projects: '**/*.slnx'
    arguments: >-
      --configuration Release --no-restore
      -p:Version=$(GitVersion.SemVer)
      -p:AssemblyVersion=$(GitVersion.Major).0.0.0
      -p:FileVersion=$(GitVersion.AssemblySemFileVer)
      -p:InformationalVersion=$(GitVersion.InformationalVersion)
```

El checkout que precede a GitVersion necesita el historial completo — los pipelines creados después de  
sept-2022 traen _shallow fetch_ activado por defecto (profundidad 1) \[9\]:

```yaml
- checkout: self
  fetchDepth: 0
```

---

## 9\. Errores a evitar

Los marcados con 🔇 **no producen ningún error visible**: el pipeline pasa en verde con la versión  
equivocada.

| #   | Error | Consecuencia |
| --- | --- | --- |
| 1   | Crear un tag antes de liberar | Afirma un release inexistente y desplaza todo el cálculo posterior |
| 2   | Usar sintaxis de GitVersion 5 con el binario 6 | `tag:` ya no se reconoce (ahora es `label:`). Y `mode: ContinuousDelivery` **cambió de significado**: en v6 equivale a lo que v5 llamaba `ContinuousDeployment` 🔇 |
| 3   | Escribir la configuración de ramas desde cero en vez de partir de `workflow: GitFlow/v1` | Las ramas quedan sin estrategias de cálculo. `main` ignora `next-version` 🔇 |
| 4   | Declarar `next-version` con dos componentes (`4.0`) | GitVersion aborta: _"Failed to parse 4.0 into a Semantic Version"_ |
| 5   | Nombrar las ramas de release con dos componentes (`release/4.0`) | El nombre no se reconoce como fuente de versión; queda dependiendo de `next-version`. Al retirarlo, las candidatas caen a `0.1.0-beta`. Ver 5.1 🔇 |
| 6   | Dejar el `fetchDepth` por defecto en el checkout | Con clon superficial GitVersion no puede contar commits desde el último tag 🔇 |
| 7   | Mover `AssemblyVersion` en cada build | Rompe el binding de los consumidores; obliga a redirects |
| 8   | Reiniciar en `1.0.0` una app que el equipo conoce en `3.5` | Ambigüedad en el feed compartido: parece un downgrade |
| 9   | Publicar una prerelease sin su sufijo | Los consumidores la resuelven por defecto creyendo que está certificada |
| 10  | Sincronizar números entre la línea legada y la migrada | Son productos con ciclos independientes; forzar paridad genera saltos artificiales |

---

## 10\. Resumen operativo

Al crear un repositorio de migración:

1. **No crear ningún tag.**
2. Determinar el MAJOR objetivo: `<MAJOR del legado> + 1`.
3. Declararlo con `next-version: <MAJOR>.0.0`, partiendo de `workflow: GitFlow/v1`.
4. Fijar `AssemblyVersion` = `<MAJOR>.0.0.0` en `Directory.Build.props`.
5. Nombrar las ramas de release y hotfix con la versión **completa**: `release/4.0.0`, `hotfix/4.0.1`.
6. Dejar que las ramas produzcan sus etiquetas automáticamente con los defaults del preset (`-alpha` en  
  `develop`, `-<nombre-de-rama>` en `feature/*`, `-beta` en `release/*` y `hotfix/*`) — no sobrescribirlas  
  salvo que haya una razón concreta.
7. Crear el tag `<MAJOR>.0.0` **el día de la primera liberación certificada**, sobre `main`, y retirar  
  `next-version`.

### 10.1 Verificación local antes de confiar en el pipeline

La configuración se puede probar sin correr Azure Pipelines, y conviene hacerlo: **cuatro de los diez**  
**errores de la sección 9 fallan en silencio**, y así fue como se detectaron.

```bash
dotnet tool install --global GitVersion.Tool --version 6.3.*
dotnet-gitversion <ruta-del-repo>
```

Devuelve el JSON completo de variables. Contrastar `SemVer` en cada rama contra la tabla de la sección 8.1.

> Requiere al menos un commit en el repositorio: sin historial, GitVersion no tiene desde dónde calcular.

---

## Referencias

\[1\] Preston-Werner, T. _Semantic Versioning 2.0.0_. semver.org, 2013. https://semver.org/spec/v2.0.0.html

\[2\] Microsoft. _Package versioning_. NuGet Docs. https://learn.microsoft.com/nuget/concepts/package-versioning

\[3\] Microsoft. _NuGet pack and restore as MSBuild targets_. NuGet Docs. https://learn.microsoft.com/nuget/reference/msbuild-targets

\[4\] Microsoft. _Versioning and .NET libraries_. .NET Docs. https://learn.microsoft.com/dotnet/standard/library-guidance/versioning

\[5\] GitTools. _GitVersion — Configuration Reference_. https://gitversion.net/docs/reference/configuration

\[6\] GitTools. _GitVersion — Version Incrementing_. https://gitversion.net/docs/reference/version-increments

\[7\] GitTools. _GitVersion — Breaking Changes_. GitHub. https://github.com/GitTools/GitVersion/blob/main/BREAKING_CHANGES.md

\[8\] Driessen, V. _A successful Git branching model_. nvie.com, 2010. https://nvie.com/posts/a-successful-git-branching-model/

\[9\] Microsoft. _steps.checkout definition_. Azure Pipelines YAML schema. https://learn.microsoft.com/azure/devops/pipelines/yaml-schema/steps-checkout

> Los hallazgos marcados como "verificado" en este documento (comportamiento real de GitVersion 6.3.0 no  
> documentado explícitamente en \[5\]/\[6\]) se comprobaron ejecutando la herramienta contra el repositorio  
> real — no están en ninguna de las fuentes de arriba. Repetir la comprobación si cambia la versión mayor  
> de GitVersion (procedimiento en la sección 10.1).