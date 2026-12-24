# 4 · Ejecución paso a paso

# 4 · Ejecución paso a paso

Los comandos reales, desde el clone hasta el esqueleto compilando con sus pruebas.

> Reemplaza `{Producto}` por el nombre de tu aplicación y `<MAJOR>` por el número que salió del  
> [capítulo 3 §3.5](03-montar-el-proyecto.md).

---

## 4.1 Preparar el repositorio

### Clonar en carpeta separada del legado

No reutilices el working directory del repo viejo: se mezclan historiales y remotos.

```bash
git clone <URL-DE-CLONADO> {Producto}-NET10
cd {Producto}-NET10
```

### Archivos base

```bash
dotnet new gitignore
dotnet new editorconfig
dotnet new globaljson --sdk-version 10.0.300 --roll-forward latestFeature
```

`global.json` fija el SDK para que todo el equipo compile con la misma versión mayor.

## 4.2 Crear la solución y los proyectos

```bash
dotnet new sln --name {Producto}

dotnet new classlib --name {Producto}.Core           --output src/{Producto}.Core           --framework net10.0
dotnet new classlib --name {Producto}.Infrastructure --output src/{Producto}.Infrastructure --framework net10.0
dotnet new web      --name {Producto}.Api            --output src/{Producto}.Api            --framework net10.0
```

> `dotnet new web` es **ASP.NET Core vacío**, la plantilla correcta para Minimal API. No uses `webapi`, que  
> trae controladores y un ejemplo de WeatherForecast que hay que borrar.

### Proyectos de prueba

```bash
dotnet new xunit --name {Producto}.Core.Tests         --output tests/{Producto}.Core.Tests         --framework net10.0
dotnet new xunit --name {Producto}.Architecture.Tests --output tests/{Producto}.Architecture.Tests --framework net10.0
```

### Agregar a la solución

```bash
dotnet sln add src/{Producto}.Core/{Producto}.Core.csproj \
               src/{Producto}.Infrastructure/{Producto}.Infrastructure.csproj \
               src/{Producto}.Api/{Producto}.Api.csproj \
               tests/{Producto}.Core.Tests/{Producto}.Core.Tests.csproj \
               tests/{Producto}.Architecture.Tests/{Producto}.Architecture.Tests.csproj
```

> El SDK de .NET 10 genera `{Producto}.slnx` (formato XML), no `.sln`. Tenlo presente al configurar los  
> pipelines.

## 4.3 Referencias — aquí se materializa la arquitectura

**El sentido de las flechas _es_ la regla de dependencia.**

```bash
# Infrastructure conoce a Core (implementa sus puertos)
dotnet add src/{Producto}.Infrastructure/{Producto}.Infrastructure.csproj \
  reference src/{Producto}.Core/{Producto}.Core.csproj

# Api conoce a ambos (es el composition root)
dotnet add src/{Producto}.Api/{Producto}.Api.csproj \
  reference src/{Producto}.Core/{Producto}.Core.csproj \
            src/{Producto}.Infrastructure/{Producto}.Infrastructure.csproj

# Pruebas
dotnet add tests/{Producto}.Core.Tests/{Producto}.Core.Tests.csproj \
  reference src/{Producto}.Core/{Producto}.Core.csproj

dotnet add tests/{Producto}.Architecture.Tests/{Producto}.Architecture.Tests.csproj \
  reference src/{Producto}.Core/{Producto}.Core.csproj \
            src/{Producto}.Infrastructure/{Producto}.Infrastructure.csproj \
            src/{Producto}.Api/{Producto}.Api.csproj
```

> ⚠️ **Nunca** ejecutes `dotnet add src/{Producto}.Core/... reference src/{Producto}.Infrastructure/...`.  
> Eso invierte la regla de dependencia. La prueba de §4.6 existe para que no pase inadvertido.

## 4.4 Estructura de carpetas

```bash
mkdir -p src/{Producto}.Core/{Contracts,Domain,Abstractions,Application,Diagnostics}
mkdir -p src/{Producto}.Infrastructure/{Data,Identity,Configuration,Resilience,HealthChecks}
mkdir -p src/{Producto}.Api/{Endpoints,Middleware,ExceptionHandling}

# Borra los Class1.cs y UnitTest1.cs de las plantillas
rm -f src/{Producto}.Core/Class1.cs src/{Producto}.Infrastructure/Class1.cs
rm -f tests/*/UnitTest1.cs
```

Agrega bajo `Infrastructure/` una carpeta por servicio externo que hayas identificado en el capítulo 1.

> 📖 **El _porqué_ de esta estructura y de la regla de dependencia** (por qué `Core` no puede referenciar  
> `Infrastructure`, por qué los puertos van en `Abstractions/`) está en  
> [REF_Clean_Architecture_NET_logiciel](../05-referencia/REF_Clean_Architecture_NET_logiciel.pdf)  
> — no se repite aquí. Este capítulo solo dice _qué_ crear; el capítulo 2 de esta guía aplica la regla al  
> caso de una migración, y esa fuente tiene el fundamento completo.

## 4.5 Código base

### `Core/Diagnostics/Telemetry.cs`

Declarado una sola vez, para que el negocio no dependa de ningún SDK de observabilidad. Esto es todo lo que  
se crea **por ahora** — conectar Serilog, OpenTelemetry y el resto de la instrumentación no es un paso  
obligatorio en esta fase; se hace cuando el proyecto lo necesite, siguiendo  
[REF_Observabilidad_NET_logiciel](../05-referencia/REF_Observabilidad_NET_logiciel.pdf) (ver capítulo 2, §2.5):

```csharp
using System.Diagnostics;
using System.Diagnostics.Metrics;

namespace {Producto}.Core.Diagnostics;

public static class Telemetry
{
    public const string Name = "{Producto}";

    public static readonly ActivitySource ActivitySource = new(Name);
    public static readonly Meter Meter = new(Name);
}
```

### `Core/Abstractions/` — los puertos

Un puerto por dependencia externa identificada. Documenta en el propio puerto las decisiones abiertas: es  
donde las va a leer quien lo implemente.

```csharp
namespace {Producto}.Core.Abstractions;

/// <summary>
/// Reemplaza el switch(tipo) que en el legado instanciaba la clase concreta.
/// </summary>
public interface IClienteExterno
{
    Task<Resultado> EjecutarAsync(/* ... */, CancellationToken ct = default);
}
```

### `Infrastructure/DependencyInjection.cs`

Punto único de registro, para que el host no conozca las implementaciones:

```csharp
public static class DependencyInjection
{
    public static IServiceCollection AgregarInfrastructure(this IServiceCollection services)
    {
        // Se registran aquí a medida que se implementan.
        return services;
    }
}
```

Necesita el paquete:

```bash
dotnet add src/{Producto}.Infrastructure/{Producto}.Infrastructure.csproj \
  package Microsoft.Extensions.DependencyInjection.Abstractions
```

## 4.6 Congelar la regla de dependencia

```bash
dotnet add tests/{Producto}.Architecture.Tests/{Producto}.Architecture.Tests.csproj \
  package NetArchTest.Rules
```

```csharp
using NetArchTest.Rules;
using Xunit;

public class ReglaDeDependenciaTests
{
    private static readonly Assembly Core = typeof(Core.Diagnostics.Telemetry).Assembly;

    [Fact]
    public void Core_no_debe_depender_de_Infrastructure_ni_de_Api()
    {
        var resultado = Types.InAssembly(Core)
            .Should().NotHaveDependencyOnAny("{Producto}.Infrastructure", "{Producto}.Api")
            .GetResult();

        Assert.True(resultado.IsSuccessful,
            "Core no puede referenciar capas externas. Tipos infractores: " +
            string.Join(", ", resultado.FailingTypeNames ?? []));
    }

    [Fact]
    public void Core_no_debe_depender_de_EntityFramework()
    {
        var resultado = Types.InAssembly(Core)
            .Should().NotHaveDependencyOn("Microsoft.EntityFrameworkCore")
            .GetResult();

        Assert.True(resultado.IsSuccessful, "El acceso a datos pertenece a Infrastructure.");
    }
}
```

Añade además: `Core` no depende de `Microsoft.AspNetCore`, e `Infrastructure` no depende de `Api`.

### ⚠️ Verifica que la prueba realmente falle

**Una prueba que nunca falla no protege nada.** Compruébalo una vez:

```bash
# Agrega temporalmente una clase en Core que use un DbContext
dotnet test tests/{Producto}.Architecture.Tests   # DEBE fallar
# Bórrala y vuelve a correr                        # DEBE pasar
```

> 🧪 **Detalle importante:** NetArchTest detecta dependencias **reales en IL**, no `PackageReference`  
> declaradas. Agregar el paquete de EF a `Core` sin usarlo **no** dispara la prueba; solo cuando un tipo lo  
> usa de verdad. Es el comportamiento correcto, pero conviene saberlo al verificar.

## 4.7 Verificación

```bash
dotnet build   # debe dar 0 advertencias, 0 errores
dotnet test    # todas verdes
```

---

## Checklist de cierre

- [ ] dotnet build y dotnet test pasan en local
- [ ] La prueba de dependencia falla al introducir una violación deliberada, y pasa al revertirla
- [ ] main y develop existen con políticas configuradas
- [ ] Regla de patrón de nombres de rama activa
- [ ] Ningún tag creado
- [ ] El pipeline corrió 3–5 veces estable en rama de laboratorio antes del trigger real
- [ ] Build de validación conectado a las políticas
- [ ] Las pruebas corren antes de publicar el artefacto
- [ ] El agente self-hosted tiene el SDK correcto
- [ ] Un PR completo (rama → PR → build verde → merge) ejecutado al menos una vez

---

**Anterior:** [3 · Proyecto en Azure DevOps](03-montar-el-proyecto.md) ·  
**Siguiente:** [5 · Flujo de trabajo diario](05-flujo-de-trabajo-diario.md)