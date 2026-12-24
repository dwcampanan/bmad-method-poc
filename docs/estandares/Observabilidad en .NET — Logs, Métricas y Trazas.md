# Observabilidad en .NET — Logs, Métricas y Trazas

# Observabilidad en .NET — Logs, Métricas y Trazas

Guía para integrar la telemetría en un servicio .NET de Logiciel. Versiones y APIs validadas en noviembre de 2026 contra .NET 10, OpenTelemetry .NET 1.19 y las convenciones semánticas de OpenTelemetry 1.44.0.

> **Estado del paquete común.** Hoy todo este código vive dentro de cada servicio. Parte se va a extraer a paquetes NuGet comunes (ver [Qué es de quién](#qu%C3%A9-es-de-qui%C3%A9n)). Mientras tanto, esta guía muestra el código tal como está. Cuando existan los paquetes, se actualiza para explicar cómo integrarlos en un servicio, no cómo funcionan por dentro.
> 
> Donde un ejemplo depende del dominio de un servicio, se tomó de LogiFTP y se indica.

---

## Visión general

Tres señales, un mismo incidente: los logs dicen qué pasó, las trazas muestran dónde se fue el tiempo y las métricas confirman si es un caso aislado o una tendencia. Lo que las une es el identificador de la traza (`trace_id`) junto con el resultado de la operación (`logiciel.operation.outcome`).

```mermaid
graph TD
    Hub(["trace_id + logiciel.operation.outcome"])
    Logs["Logs<br/>qué pasó"]
    Metricas["Métricas<br/>tendencia o caso aislado"]
    Trazas["Trazas<br/>dónde se fue el tiempo"]

    Hub --- Logs
    Hub --- Metricas
    Hub --- Trazas
```

Cinco principios atraviesan todo el documento:

1. **El resultado de una operación no es lo mismo que un fallo del sistema.** Un recurso inexistente, un pedido inválido o una cancelación pedida por el cliente son resultados esperados del negocio, no anomalías. Solo un fallo real (una dependencia caída, una excepción no controlada) marca Error en la traza y en el log.
2. **El servicio emite salidas estándar y no sabe a dónde van.** Las tres señales salen por OTLP y siguen las convenciones semánticas de OpenTelemetry. El destino (un collector, el backend de un cliente) se elige con configuración, nunca en el código.
3. **Una sola identidad para las tres señales.** Si el log y la traza no dicen el mismo `service.name`, el backend no puede pasar de una a la otra.
4. **El negocio no depende de ningún SDK.** Core e Infrastructure escriben en las abstracciones del BCL (`ActivitySource`, `Meter`) y en `ILogger`. Solo el host configura OpenTelemetry y Serilog.
5. **La telemetría nunca altera la operación.** Si falla al registrar algo, la operación sigue igual y se avisa con un log.

---

## Qué es de quién

El código de la telemetría se reparte en tres destinos. Cada bloque de código de esta guía indica a cuál pertenece.

| Destino | Qué contiene | Depende de |
| --- | --- | --- |
| **Paquete del host** (nombre por definir) | Identidad del servicio, registro de OpenTelemetry, salidas de log (consola, archivo, OTLP), formateador OTLP/JSON, adaptación de los logs a la convención, request logging, exclusión de rutas ruidosas | OpenTelemetry, Serilog, ASP.NET Core |
| **Paquete de Core** (nombre por definir; por ejemplo `Logiciel.Common.Logs.Core`) | El tipo `Outcome` y sus clases (`OutcomeKind`), `BusinessOperation` (la parte genérica), los nombres genéricos (`logiciel.operation.*`, `logiciel.operations`) y las constantes de la convención | Solo el BCL y `Microsoft.Extensions.Logging.Abstractions` |
| **Cada servicio** | Su fuente (`Telemetry`), su catálogo de resultados y operaciones, sus atributos y métricas propios (`<servicio>.*`), sus spans, sus `LogEvents` y nombres de evento, su contrato de telemetría | El paquete de Core en Core e Infrastructure; el paquete del host en el host |

> ⚠️ **Hoy hay piezas mezcladas** que se separan al extraer los paquetes. Donde ocurre, el documento lo marca con una nota **"Al extraer"**. Los dos casos principales:
> 
> - `BusinessOperation` incluye métodos propios del servicio donde nació (`SetProtocol`, `SetCopyProtocols`, `SetAudit` con `TransferAudit`, `Complete` con `ExecutionResult`).
> - La tabla que traduce los logs a la convención (`OtelLogNames`) mezcla reglas genéricas con los nombres propios del servicio.

### Capas y dependencias

```mermaid
flowchart LR
    subgraph Servicio
        Core["Core<br/>ActivitySource · Meter · ILogger"]
        Infra["Infrastructure<br/>spans técnicos · métricas propias"]
        Host["Host (Api)<br/>Serilog + SDK de OpenTelemetry"]
    end
    Core --> Host
    Infra --> Host
    Host -->|"consola"| Out1["texto u OTLP/JSON"]
    Host -->|"archivo"| Out2["OTLP/JSON, una línea por registro"]
    Host -->|"OTLP"| Col["Collector o backend"]
```

---

## Configuración del host

_Destino: paquete del host, salvo donde se indique._

### Paquetes

| Paquete | Versión | Dónde |
| --- | --- | --- |
| `OpenTelemetry.Extensions.Hosting` | 1.19.1 | Host |
| `OpenTelemetry.Exporter.OpenTelemetryProtocol` | 1.19.1 | Host |
| `OpenTelemetry.Instrumentation.AspNetCore` | 1.19.0 | Host |
| `OpenTelemetry.Instrumentation.Runtime` | 1.19.0 | Host |
| `OpenTelemetry.Instrumentation.SqlClient` | 1.19.0 | Host, si el servicio usa SQL Server |
| `OpenTelemetry.Instrumentation.Http` | 1.19.0 | Host, si el servicio llama a otros por HTTP |
| `Serilog.AspNetCore` | 10.0.0 | Host |
| `Microsoft.Extensions.Logging.Abstractions` | 10.0.x | Core e Infrastructure |
| `Microsoft.Extensions.Telemetry.Abstractions` | 10.10.0 | Core, para `[LogProperties]` |

### Identidad del servicio

Se calcula una vez al arrancar, y de ella leen Serilog y OpenTelemetry:

```csharp
public sealed record ServiceIdentity(string Name, string Namespace, string Version, string Environment, string InstanceId)
{
    public const string ServiceName = "<servicio>-api"; // ← lo único propio de cada servicio
    public const string ServiceNamespace = "logiciel";  // el mismo en todos los servicios
    public const string UnknownVersion = "unknown";

    public static ServiceIdentity From(IHostEnvironment environment, Assembly? assembly = null)
    {
        var version = (assembly ?? typeof(ServiceIdentity).Assembly)
            .GetCustomAttribute<AssemblyInformationalVersionAttribute>()?
            .InformationalVersion;

        return new ServiceIdentity(
            ServiceName,
            ServiceNamespace,
            string.IsNullOrWhiteSpace(version) ? UnknownVersion : version,
            environment.EnvironmentName.ToLowerInvariant(),
            Guid.NewGuid().ToString());
    }
}
```

| Atributo del recurso | Valor | Por qué |
| --- | --- | --- |
| `service.name` | Fijo, en `kebab-case` (`<servicio>-api`) | Si lo armara cada señal por su cuenta, terminarían distintos |
| `service.namespace` | `logiciel` | Agrupa todos los servicios; Prometheus lo une al nombre en `job` (`logiciel/<servicio>-api`) |
| `service.version` | La versión informativa que fija GitVersion, con el commit como sufijo (`4.2.0+83407d4…`) | Desde un log se llega al commit exacto. `unknown` y no `1.0.0`, para que la falta se vea |
| `deployment.environment.name` | `ASPNETCORE_ENVIRONMENT` en minúsculas | Son los valores de la convención; el nombre anterior, `deployment.environment`, quedó obsoleto |
| `service.instance.id` | Un UUID por arranque | Distingue réplicas y reinicios. Lo genera la identidad y no el SDK, para que los logs por OTLP lleven el mismo valor |

> **Al extraer:** `ServiceName` pasa a ser un parámetro. `OTEL_SERVICE_NAME` y `OTEL_RESOURCE_ATTRIBUTES` no cambian la identidad: se fija en el código.

### Arranque: logger de arranque, logger definitivo y Fatal

```csharp
// 1) Antes del host: consola en texto, para que un fallo al construirlo no se pierda.
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console(outputTemplate: LogOutputs.ConsoleTextTemplate, formatProvider: CultureInfo.InvariantCulture)
    .CreateBootstrapLogger();

try
{
    var builder = WebApplication.CreateBuilder(args);

    var identity = ServiceIdentity.From(builder.Environment);
    builder.Services.AddSingleton(identity); // también la informan /health y OpenAPI

    // 2) Logger definitivo: niveles desde "Serilog", salidas desde "Observability:Logs".
    var resource = ObservabilityExtensions.ServiceResource(identity);
    builder.Services.AddSerilog((services, loggerConfig) => loggerConfig
        .ReadFrom.Configuration(builder.Configuration)
        .ReadFrom.Services(services)
        .Enrich.FromLogContext()
        .WriteToServiceOutputs(builder.Configuration, resource, services));

    builder.Services.AddServiceTelemetry(builder.Configuration, identity);
    // ...
    var app = builder.Build();
    // ... middleware (ver Request logging)
    await app.RunAsync();
    return 0;
}
catch (Exception ex) when (ex is not HostAbortedException)
{
    Log.Fatal(ex, "La aplicación terminó inesperadamente.");
    return 1;
}
finally
{
    await Log.CloseAndFlushAsync();
}
```

- **Se devuelve 1, no se relanza:** un orquestador interpreta el código distinto de cero como fallo, y relanzar imprimiría la excepción otra vez sin formato.
- `HostAbortedException` **queda fuera:** `dotnet ef` y la generación de OpenAPI en compilación detienen el host lanzándola a propósito. No es un fallo.
- `CloseAndFlushAsync` **en el** `finally`**:** sin él, el último registro (justamente el Fatal) puede no llegar a escribirse.

### Salidas de log

`WriteToServiceOutputs` (`LogOutputs`) configura tres salidas, cada una con su interruptor en `Observability:Logs`:

| Salida | Formato | Por defecto | Para qué |
| --- | --- | --- | --- |
| Consola | Texto (`[15:00:36 INF] Categoría: mensaje`) u OTLP/JSON | Texto | Leerla a ojo; OTLP/JSON si un agente recoge la salida estándar del contenedor |
| Archivo | OTLP/JSON: un `ExportLogsServiceRequest` por línea ([OTLP File Exporter](https://opentelemetry.io/docs/specs/otel/protocol/file-exporter/)) | Encendido | Respaldo si no hay transporte, y lo que comparte un cliente ante un incidente |
| OTLP | OpenTelemetry, por el SDK | Apagado | El camino principal donde hay collector |

Decisiones que conviene conocer:

- **Las salidas se configuran en código y no en** `Serilog:WriteTo`**.** La configuración de .NET no permite quitar en `appsettings.{Ambiente}.json` un sink declarado en el base. Con un interruptor, un ambiente apaga la salida que no usa sin redeclarar las demás. `Serilog:WriteTo` queda libre para sinks de terceros (Splunk, GELF, Seq…), que Serilog carga sin código.
- **El archivo y OTLP dicen lo mismo.** Comparten el recurso y la traducción de nombres, así que un log cargado desde el archivo queda igual que uno recibido por OTLP. Un collector lo lee tal cual con el receptor `otlp_json_file`.
- **El archivo no depende del collector ni de** `OTEL_SDK_DISABLED`**.** Se escribe en el momento, sin cola: un log escrito está en el archivo aunque el proceso caiga justo después.
- **Los logs por OTLP pasan de Serilog al proveedor del SDK** (`WriteTo.Providers` con el `OpenTelemetryLoggerProvider`). Así salen con el mismo recurso y el mismo exportador que las trazas, y con el nombre del evento. No se usa `UseOtlpExporter`, porque activaría los logs aunque estén apagados.

### OpenTelemetry: trazas, métricas y logs

```csharp
var telemetry = services.AddOpenTelemetry()
    .ConfigureResource(resource => resource.AddServiceIdentity(identity))
    .WithTracing(tracing => tracing
        .AddSource(Telemetry.Name)                        // spans propios, declarados en Core
        .AddAspNetCoreInstrumentation(options =>
            options.Filter = ctx => !PathFilter.IsNoisy(ctx.Request.Path))
        .AddSqlClientInstrumentation()                    // si el servicio usa SQL Server
        .AddHttpClientInstrumentation()                   // si el servicio llama a otros por HTTP
        .AddOtlpExporter())                               // sin endpoint: variables OTEL_*
    .WithMetrics(metrics => metrics
        .AddMeter(Telemetry.Name)                         // métricas propias, declaradas en Core
        .AddAspNetCoreInstrumentation()
        .AddSqlClientInstrumentation()                    // si el servicio usa SQL Server
        .AddHttpClientInstrumentation()                   // si el servicio llama a otros por HTTP
        .AddRuntimeInstrumentation()                      // GC, memoria, thread pool, excepciones
        .AddOtlpExporter());

if (LogOutputs.IsOtlpEnabled(configuration))
{
    telemetry.WithLogging(
        logging => logging
            .AddProcessor(new OtlpLogProcessor())         // antes del exportador
            .AddOtlpExporter(exporter => ApplyLogsVariables(exporter, configuration)),
        options => options.IncludeFormattedMessage = true);
}
```

```csharp
private static ResourceBuilder AddServiceIdentity(this ResourceBuilder resource, ServiceIdentity identity) =>
    resource
        .AddService(
            serviceName: identity.Name,
            serviceNamespace: identity.Namespace,
            serviceVersion: identity.Version,
            autoGenerateServiceInstanceId: false,
            serviceInstanceId: identity.InstanceId)
        .AddAttributes([new("deployment.environment.name", identity.Environment)]);
```

- **Sin endpoint en el código.** `AddOtlpExporter()` lee `OTEL_EXPORTER_OTLP_*`. Para los logs, `ApplyLogsVariables` aplica a mano las variables propias de la señal (`OTEL_EXPORTER_OTLP_LOGS_*`), porque `AddOtlpExporter` solo lee las generales.
- **Sin** `SetSampler` **en el código.** El muestreo se elige con `OTEL_TRACES_SAMPLER` y `OTEL_TRACES_SAMPLER_ARG`; un `SetSampler` las taparía. Ver [Muestreo](#muestreo).
- **Instrumentación automática frente a propia.** La automática (`Add{X}Instrumentation`) cubre lo genérico. La propia (`AddSource`/`AddMeter` con el nombre del servicio) es la que el servicio declara para lo que la automática no ve.

### Adaptación de los logs a la convención

Serilog y `[LoggerMessage]` producen propiedades en PascalCase (`StatusCode`, `RequestPath`, `OrderId`). Antes de salir, `OtlpLogProcessor` (OTLP) y `OtelJsonFormatter` (archivo) usan la misma tabla, `OtelLogNames`, para:

- renombrar cada propiedad a su atributo (`RequestPath` → `url.path`, `Outcome` → `logiciel.operation.outcome`);
- dar a los eventos propios su nombre (`EventId` 1000 → `<servicio>.operation.completed`);
- quitar lo que sobra: `SourceContext` (es el scope), `EventId`, `{OriginalFormat}`, `RequestId` y `ConnectionId`;
- escribir la excepción como `exception.type` (nombre completo), `exception.message` y `exception.stacktrace`. El exportador del SDK usa el nombre corto y no se puede configurar.

> **Al extraer:** el mecanismo y las reglas genéricas (request logging, excepción, lo que se quita) van al paquete del host. Los renombres de las propiedades propias (`OrderId` → `<servicio>.order.id`) y los nombres de evento los aporta cada servicio. Hoy están en la misma tabla.

### Request logging y rutas ruidosas

```csharp
app.UseForwardedHeaders(forwardedHeadersOptions); // primero: corrige la IP para los demás
app.UseNoisyPathMetricsExclusion();               // /health, /openapi, /scalar fuera de las métricas HTTP

app.UseSerilogRequestLogging(options =>           // ANTES de UseExceptionHandler (por fuera)
{
    options.GetLevel = RequestLoggingLevel.For;
    options.EnrichDiagnosticContext = RequestLoggingEnrichment.Enrich; // client.address
    options.MessageTemplate = "HTTP {RequestMethod:l} {RequestPath:l} responded {StatusCode} in {Elapsed:0.0000} ms";
});

app.UseExceptionHandler();
```

```csharp
public static LogEventLevel For(HttpContext httpContext, double elapsedMilliseconds, Exception? exception)
{
    if (exception is not null)
    {
        return LogEventLevel.Error;   // se le escapó al manejador: nadie más la registró
    }

    return PathFilter.IsNoisy(httpContext.Request.Path)
        ? LogEventLevel.Verbose       // se descarta
        : LogEventLevel.Information;  // incluidos los 5xx: su Error lo escribe el manejador
}
```

- **Un fallo, un solo Error.** El manejador global de excepciones (`IExceptionHandler`) escribe el Error con la excepción adjunta. Si el resumen de la petición también marcara Error, cada fallo contaría dos veces. Por eso el request logging va por fuera de `UseExceptionHandler`: si mueves el middleware, la regla deja de valer sin que nada falle.
- `PathFilter` **es la única lista de rutas ruidosas** (`/health`, `/openapi`, `/scalar`, comparadas por segmentos). La usan el request logging, el filtro de trazas y la exclusión de métricas. Con una lista por señal, una ruta nueva quedaría excluida en una y no en otra.
- `client.address` es la IP de la conexión (`RemoteIpAddress`; las IPv4 mapeadas a IPv6 se escriben como IPv4). `UseForwardedHeaders` sin proxies conocidos no confía en `X-Forwarded-For`. Antes de desplegar detrás de un proxy hay que registrar sus direcciones.
- `:l` **en la plantilla** escribe el valor sin comillas (`HTTP GET /api/orders`, no `HTTP "GET" "/api/orders"`).

### La fuente propia del servicio

_Destino: cada servicio, en Core._

```csharp
public static class Telemetry
{
    public const string Name = "<Servicio>";

    public static readonly ActivitySource ActivitySource = new(new ActivitySourceOptions(Name)
    {
        TelemetrySchemaUrl = SemanticConventions.SchemaUrl, // https://opentelemetry.io/schemas/1.44.0
    });

    public static readonly Meter Meter = new(new MeterOptions(Name)
    {
        TelemetrySchemaUrl = SemanticConventions.SchemaUrl,
    });
}
```

Se declara una sola vez y la usan Core e Infrastructure. `TelemetrySchemaUrl` declara qué versión de la convención se sigue: cuando la convención renombra algo, el collector o el backend pueden traducirlo sin tocar el servicio.

---

## Configuración

Toda la configuración se puede dar como variable de entorno o como clave en `appsettings`. Si están las dos, gana la variable de entorno. En las variables de entorno, el separador de secciones `:` se escribe `__` (`Observability__Logs__File__Path`).

### Mecanismo: las variables estándar de OpenTelemetry

Van en la raíz de `appsettings`, no dentro de una sección: el SDK las lee de `IConfiguration`.

| Variable | Para qué |
| --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Endpoint del collector o del backend, para las tres señales |
| `OTEL_EXPORTER_OTLP_{TRACES,METRICS,LOGS}_ENDPOINT` | Endpoint de una sola señal; gana sobre el general. Con `http/protobuf` es la URL completa (`…/v1/logs`). También existen `_PROTOCOL` y `_HEADERS` por señal |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `grpc` (puerto 4317) o `http/protobuf` (puerto 4318) |
| `OTEL_EXPORTER_OTLP_HEADERS` | Cabeceras, por ejemplo una clave de API. **Siempre por variable de entorno o almacén de secretos, nunca en** `appsettings` |
| `OTEL_EXPORTER_OTLP_TIMEOUT` | Tiempo de espera de cada envío, en milisegundos |
| `OTEL_TRACES_SAMPLER` / `OTEL_TRACES_SAMPLER_ARG` | Muestreo de trazas |
| `OTEL_SDK_DISABLED` | `true` apaga todo el envío por OTLP; la consola y el archivo siguen |

### Mecanismo: la sección `Observability:Logs`

```json
"Observability": {
  "Logs": {
    "Console": { "Format": "text" },
    "File": { "Enabled": true, "Path": "/app/logs/<servicio>-logs-.jsonl", "RetentionDays": 30 },
    "Otlp": { "Enabled": false }
  }
}
```

| Clave | Valores |
| --- | --- |
| `Console:Format` | `text` u `otlp-json`. Otro valor impide arrancar |
| `File:Enabled` | Escribe el archivo OTLP/JSON |
| `File:Path` | Carpeta y prefijo; Serilog agrega la fecha (`<servicio>-logs-20261104.jsonl`, `…_001.jsonl`). **Obligatoria si el archivo está encendido:** sin ella, el servicio no arranca |
| `File:RetentionDays` | Días que se conservan los archivos |
| `Otlp:Enabled` | Envía los logs por OTLP |

Los niveles van en `Serilog:MinimumLevel`.

### Valores por defecto decididos

Son los que trae el código y los que traerá el paquete. Cada uno tiene un motivo:

| Valor | Por defecto | Por qué |
| --- | --- | --- |
| Archivo de logs | Encendido | Un `appsettings` que no lo mencione no deja al servicio sin logs |
| Logs por OTLP | Apagados | Solo se envía donde alguien lo configuró |
| Consola | `text` | En desarrollo la lee una persona |
| Rotación del archivo | Diaria y a los 100 MB (fija en código) | —   |
| Retención del archivo | 30 días, sin límite de cantidad (`retainedFileCountLimit: null`) | Con el límite por defecto de Serilog (31 archivos), los cortes por tamaño borraban a los ~10 días |
| `OTEL_EXPORTER_OTLP_TIMEOUT` | `2000` | Con un collector que no responde, el apagado no puede tardar más que la gracia de `docker stop` (10 s) |
| Muestreo | `parentbased_always_on` (el del SDK) | Todo, respetando la decisión de quien llama (ver [Muestreo](#muestreo)) |
| Niveles | `Information`, con `Microsoft.AspNetCore` en `Warning` | Evita las líneas del framework que repiten el resumen de cada petición |
| Endpoint OTLP | `http://localhost:4317` (el del SDK) | Cada ambiente define el suyo |

### Valores usados en el ambiente de desarrollo

Son de referencia, no regla: cada ambiente define los suyos.

| Clave | Valor usado | Nota |
| --- | --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://127.0.0.1:4317` | Collector local en Docker Desktop. Ver el aviso de abajo |
| `OTEL_EXPORTER_OTLP_ENDPOINT` (servicio en contenedor) | `http://collector:4317` | En la red del stack de observabilidad (`telemetry_net`) |
| `Observability:Logs:File:Path` | `C:/LocalLogs/<fase>/<servicio>/<servicio>-logs-.jsonl` | En contenedor, `/app/logs/…` sobre un volumen |
| `Observability:Logs:Otlp:Enabled` | `true` cuando el stack local está levantado | —   |

> ⚠️ `localhost` **en Windows.** Docker Desktop publica el puerto del collector solo en IPv4. Una conexión nueva a `localhost` intenta primero `::1` y tarda unos 2 s en pasar a IPv4. Con el tiempo de espera de 2 s, cada envío vence y no llega nada, **sin ningún error visible**. Con un collector local, usar `127.0.0.1`.

---

## Logs

### Cuándo conviene un log

La pregunta que decide el nivel no es "qué tan grave suena", sino quién tiene que actuar al verlo.

| Nivel | Criterio | Ejemplos |
| --- | --- | --- |
| Critical (Fatal) | El proceso no puede continuar | Fallo al arrancar (configuración inválida, un secreto que falta) |
| Error | Algo no se pudo cumplir y un operador tiene que mirar | Excepción no controlada; una operación que falló aunque respondió 200. Nunca por un error del propio consumidor |
| Warning | Se sirvió la petición, pero degradada, o con una decisión que alguien debería conocer | Un reintento, un resultado parcial, una credencial que no se pudo descifrar |
| Information | Evento de negocio auditable, como máximo uno por acción | El log auditable de cada operación; el resumen de cada petición |
| Debug | Decisiones internas, apagado en producción | Un id derivado, el tamaño de un lote |
| Trace | Evitar en la mayoría de los servicios | Volcaría datos de negocio o payloads completos |

### Cómo se coloca en el código: `[LoggerMessage]`

_Destino: cada servicio._

La convención es el generador de código `[LoggerMessage]`, que exigen los analizadores CA1848 y CA1727. Nunca interpolación de strings.

```csharp
[LoggerMessage(
    EventId = LogEvents.UnhandledError,          // 3000
    EventName = nameof(LogEvents.UnhandledError),
    Level = LogLevel.Error,
    Message = "Error no controlado al procesar {Path:l}")]
private partial void LogUnhandledError(Exception exception, PathString path);
```

- `EventId` **por capa**, en una clase `LogEvents` por proyecto: Core 1000–1999, Infrastructure 2000–2999, Api 3000–3999. Un número no se reutiliza ni se cambia: es la clave con que el host le da al log su nombre de evento.
- **Cada evento propio tiene nombre** (`eventName` en OTLP), con el prefijo del servicio: `<servicio>.operation.completed`, `<servicio>.retry`, `<servicio>.unhandled_error`. El nombre es parte del contrato; el número no sale del servicio.
- **Cada marcador del mensaje es un atributo.** El host lo renombra al de la convención (`{Path}` → `url.path`).
- `:l` escribe el texto sin comillas.

Cuando parte de los datos es opcional, va en un objeto con `[LogProperties]` (paquete `Microsoft.Extensions.Telemetry.Abstractions`). Cada propiedad es un atributo con su nombre, sin pasar por el texto, y las vacías no se escriben. Ejemplo de LogiFTP, donde cada operación pertenece a una demanda:

```csharp
[LoggerMessage(
    EventId = LogEvents.OperationCompleted,
    EventName = nameof(LogEvents.OperationCompleted),
    Message = "{Operation:l} {Outcome:l} en la demanda {DemandCode:l} ({DurationMs} ms)")]
private static partial void OperationCompleted(
    ILogger logger,
    LogLevel level,                          // el nivel se decide según el resultado
    string operation,
    string outcome,
    string? demandCode,
    double durationMs,
    [LogProperties(OmitReferenceName = true, SkipNullProperties = true)] AuditFields fields,
    Exception? exception);
```

El mensaje lleva solo lo que siempre está. Lo demás queda como campos para filtrar, no pegado en el texto.

### Reglas transversales

- **Un evento, una entrada.** Se registra donde se maneja, no donde se captura y se relanza. El antipatrón más común: un adaptador registra Error y relanza, y la capa que traduce a HTTP vuelve a registrar Error.
- **No repetir lo que ya da el resumen de cada petición** (método, ruta, estado, duración, `client.address`).
- **Nunca registrar** contraseñas, tokens, cadenas de conexión ni credenciales.
- **Datos personales:** si un log auditable lleva usuario, IP o nombres de archivo, el contrato del servicio lo advierte. Cada cliente lo considera en su política de privacidad y de retención.
- **401/403/404 no son, por sí solos, Warning ni Error.** Son tráfico normal: van al resultado de negocio y a la métrica.
- **El evento de negocio más importante suele ser el que falta.** Un contador dice cuántas veces pasó, no quién lo pidió: para eso está el log auditable.

### Buenas prácticas

- Inyectar `ILogger<T>` por constructor. La categoría del log es la clase que lo escribe.
- Core e Infrastructure dependen solo de `Microsoft.Extensions.Logging.Abstractions`, nunca de Serilog.
- No hace falta código para la correlación: Serilog toma `traceId` y `spanId` de la actividad en curso, que es la misma que exporta OpenTelemetry.

---

## Métricas

### Cuándo conviene una métrica propia

Se justifica solo si cumple las dos condiciones:

- responde algo que la instrumentación automática no puede responder, y
- la respuesta útil es una tendencia, no un caso puntual.

| Motivo | Descripción | Ejemplo (LogiFTP) |
| --- | --- | --- |
| (A) Resultado de negocio invisible | El protocolo de transporte no lo distingue | Las transferencias responden HTTP 200 aunque fallen: `logiciel.operations` |
| (B) Latencia sin instrumentación | Una dependencia sin instrumentación automática | El cliente FTP/SFTP: `logiftp.transfer.duration` |
| (C) Saturación de un recurso propio | Un límite interno, una cola, un reintento | `logiftp.transfer.retries` |

### La métrica genérica: `logiciel.operations`

_Destino: paquete de Core (el instrumento y sus dimensiones)._

Todos los servicios cuentan sus operaciones en la misma métrica, con las mismas dimensiones, y se distinguen por `service.name`. Así un mismo panel sirve para cualquiera.

| Dimensión | Valor |
| --- | --- |
| `logiciel.operation.name` | La operación, del catálogo del servicio (`create_order`, `list_orders`…) |
| `logiciel.operation.outcome` | El [resultado de negocio](#resultado-de-negocio-y-correlaci%C3%B3n) |
| `error.type` | Solo si el resultado es de la clase Fallido, con el mismo valor. Con él, la tasa de fallos se calcula sin conocer los valores de cada servicio. No agrega series |
| Dimensiones propias | Solo si el servicio lo justifica, con su prefijo (`<servicio>.*`) |

La mide `BusinessOperation` una vez por ejecución, al cerrarse (ver [Resultado de negocio](#resultado-de-negocio-y-correlaci%C3%B3n)).

### Métricas propias

_Destino: cada servicio, junto al componente que mide._

Ejemplo de LogiFTP, la duración de las llamadas al servidor FTP/SFTP:

```csharp
private static readonly Histogram<double> Duration = Telemetry.Meter.CreateHistogram<double>(
    TelemetrySignals.Metrics.TransferDuration,   // "logiftp.transfer.duration"
    unit: "s",
    description: "Duración de las operaciones con el servidor de transferencia.",
    advice: new InstrumentAdvice<double>
    {
        HistogramBucketBoundaries = [0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10, 30, 60, 120, 300],
    });
```

- **Buckets explícitos.** Sin ellos, el SDK usa límites pensados para milisegundos: una métrica en segundos cae siempre en el primer bucket, y los percentiles no distinguen nada. `InstrumentAdvice<T>` los declara junto al instrumento. Para un instrumento de terceros, la alternativa es `AddView(...)` en el `MeterProviderBuilder`.
- **Medir con** `Stopwatch`**, no con la duración del span.** Las métricas no se muestrean; las trazas sí.
- **Los nombres van en un solo lugar** (`TelemetrySignals.Metrics`): son contrato, porque los consultan los paneles y las alertas.

### Reglas de nombres y cardinalidad

- **Nombres:** minúsculas con puntos. Lo genérico con prefijo `logiciel.`; lo propio con el del servicio (`<servicio>.`). No usar namespaces de la convención para lo propio: `app.*`, por ejemplo, ya lo usan las aplicaciones móviles y de navegador.
- **Unidades UCUM**, nunca en el nombre (`<servicio>.job.duration` con `s`, no `…duration_seconds`). Las duraciones siempre en segundos.
- **Ninguna dimensión de cardinalidad libre:** usuario, id de un recurso, texto libre. El identificador de un pedido no es dimensión: para eso están las trazas y los logs.
- **Un presupuesto de series** antes de agregar una dimensión. Se calcula multiplicando los valores posibles de cada dimensión: en `logiciel.operations`, operaciones × resultados × dimensiones propias.
- **No duplicar la automática.** La duración de una petición ya la da `http.server.request.duration`.

### En Prometheus

Los nombres se convierten: `logiciel.operations` → `logiciel_operations_total`, `<servicio>.job.duration` → `<servicio>_job_duration_seconds_bucket`. `service.namespace/service.name` llega en la etiqueta `job` y `service.instance.id` en `instance`, que cambia en cada reinicio: conviene sumar sin `instance`.

```promql
# Tasa de fallos por servicio y operación; sirve para cualquier servicio de Logiciel
sum by (job, logiciel_operation_name) (rate(logiciel_operations_total{error_type!=""}[5m]))
  / sum by (job, logiciel_operation_name) (rate(logiciel_operations_total[5m]))
```

### Buenas prácticas

- `AddRuntimeInstrumentation()`: GC, memoria, thread pool y excepciones del proceso. Suele avisar antes de una degradación grave.
- `dotnet.exceptions` cuenta cada vez que se lanza una excepción, también al relanzarla con `throw;`. Por eso conviene registrar con filtros de excepción y no capturar y relanzar (ver [Resultado de negocio](#resultado-de-negocio-y-correlaci%C3%B3n)).
- El primer dato llega a los ~60 s: es el intervalo de exportación por defecto del SDK.

---

## Trazas

### Spans de negocio

_Destino: cada servicio, en Core._

Uno por caso de uso. Los abre `BusinessOperation.Start` (ver [Resultado de negocio](#resultado-de-negocio-y-correlaci%C3%B3n)), con nombre `Módulo.Acción` en inglés: `Orders.Create`, `Orders.List`, `Invoices.Send`…

Cuándo conviene un span propio:

- Una operación de negocio agrupa varias llamadas técnicas que se quieren ver como una sola unidad.
- **Un camino de lectura frecuente no tiene ningún span propio.** Es un hueco común: solo se instrumentan las escrituras, y la lectura, el camino más transitado, queda invisible.
- Una llamada técnica no tiene instrumentación automática.
- Se necesita buscar o filtrar por esa operación en el backend de trazas.

### Spans técnicos

_Destino: cada servicio, en Infrastructure._

Para las librerías que no generan trazas por su cuenta (por ejemplo, un cliente FTP, la compresión o el cifrado). Cuelgan solos del span en curso (`Activity.Current`).

```csharp
public static Activity? StartClient(string name, string host, int port, string protocol)
{
    var activity = Telemetry.ActivitySource.StartActivity(name, ActivityKind.Client);

    activity?.SetTag("server.address", host);
    activity?.SetTag("server.port", port);
    activity?.SetTag("network.protocol.name", protocol);

    return activity;
}

public static bool RecordFailureAndPropagate(this Activity? activity, Exception exception)
{
    activity?.SetStatus(ActivityStatusCode.Error, exception.Message);
    activity?.SetTag("error.type", exception.GetType().FullName);
    activity?.AddException(exception);

    return false; // para usarlo en un filtro de excepción
}
```

- **Tipo:** `Client` para llamadas a otro servicio; `Internal` para trabajo local (comprimir, cifrar).
- **Atributos de la convención** (`server.*`, `network.protocol.name`), que cualquier backend reconoce.
- **Sin credenciales, rutas ni nombres de archivo en los atributos.** Los mensajes de las excepciones sí pueden citarlos: sin ellos el error no se diagnostica.
- **En los spans técnicos, Error significa que la llamada falló.** Qué significa para el negocio lo decide el caso de uso.
- **Reintentos como eventos del span** (`<servicio>.retry`, con el intento y la espera), y el total como atributo. No como spans aparte.
- **El** `using` **va solo en el span que uno abrió.** Un componente que anota `Activity.Current` (por ejemplo, una política de reintentos) no lo cierra: cerrarlo termina la operación antes de tiempo, y lo que se registre después no se exporta.

### Qué poner en el span

- Atributos para filtrar: los identificadores relevantes del caso (`<servicio>.order.id`).
- **El resultado de negocio como atributo, no como estado.** `SetStatus(Error)` se reserva para fallos reales, con `error.type` y la excepción. Nunca para un resultado esperado (pedido inválido, no encontrado, cancelado), aunque el endpoint responda 4xx.
- Todo span de negocio debería llevar su resultado antes de cerrarse.

### Muestreo

Sin configurar, el SDK usa `parentbased_always_on`. Para bajar el porcentaje, sin recompilar:

```bash
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.25
```

**Por qué _parent-based_.** Un muestreador _parent-based_ solo decide en la raíz de la traza. Cada span que tiene padre (el que llega en la cabecera `traceparent` de quien llama, o el span en curso dentro del proceso) hereda la decisión del padre: si el padre se registró, el hijo también; si no, tampoco. Eso evita dos problemas:

- **Trazas incompletas entre servicios.** Si cada servicio decidiera por su cuenta, una traza podría quedar registrada en uno y descartada en el siguiente: en el backend aparecería con huecos, justo en la petición que se quería investigar. Con _parent-based_, la decisión la toma el primer servicio y los demás la respetan.
- **Trazas huérfanas dentro del proceso.** El filtro de rutas ruidosas descarta el span de una petición como `/health/ready`. Con `always_on` a secas, el span SQL que esa petición genera se registraría igual, sin su padre: una traza huérfana en cada sondeo. Con _parent-based_, el span SQL hereda el descarte.

La parte después de `parentbased_` (`always_on`, `traceidratio`) solo se aplica a las raíces: las peticiones que llegan sin `traceparent`.

> **SQL:** la instrumentación de SqlClient 1.19 ya escribe el texto de la consulta en `db.query.text`, con los literales reemplazados por `?`. No agregar el `CommandText` crudo: anularía esa protección.

---

## Resultado de negocio y correlación

### El catálogo de resultados

_Destino: el tipo y sus clases, al paquete de Core; los valores, a cada servicio._

Ejemplo de LogiFTP:

```csharp
public enum OutcomeKind { Success, Partial, Rejected, Failed }

public sealed record Outcome(string Value, OutcomeKind Kind)
{
    // Instancias fijas: imposible registrar un valor fuera del catálogo.
    public static readonly Outcome Success = new("success", OutcomeKind.Success);
    public static readonly Outcome ValidationError = new("validation_error", OutcomeKind.Rejected);
    public static readonly Outcome DemandNotFound = new("demand_not_found", OutcomeKind.Rejected);
    public static readonly Outcome Cancelled = new("cancelled", OutcomeKind.Rejected);
    public static readonly Outcome PartialRecordFailed = new("partial_record_failed", OutcomeKind.Partial);
    public static readonly Outcome TransferFailed = new("transfer_failed", OutcomeKind.Failed);
    public static readonly Outcome UnhandledError = new("unhandled_error", OutcomeKind.Failed);
    // ...
}
```

| Clase | Significado | Span | Log auditable | `error.type` |
| --- | --- | --- | --- | --- |
| Éxito | Se hizo todo lo pedido | Sin Error | Information | —   |
| Rechazado | Resultado de negocio esperado: pedido inválido, algo que no existe, cancelación pedida | Sin Error | Information | —   |
| Parcial | Se hizo lo principal, pero algo quedó degradado | Sin Error | Warning | —   |
| Fallido | Falló una dependencia o el sistema | **Error** | Error (salvo `unhandled_error`, ver abajo) | El resultado |

- **Las clases son comunes; los valores, de cada servicio.** Un panel o una alerta para varios servicios se basa en la clase (los fallidos, por `error.type`), no en los valores.
- **Valores en inglés,** `snake_case`**, fijos.** Nunca texto libre: el mensaje de error va al log.
- **Una cancelación pedida** (el cliente cortó, el servicio se apaga) es un rechazo. Una que nadie pidió (un tiempo de espera interno) es un fallo.

### Un solo punto de registro: `BusinessOperation`

_Destino: paquete de Core, la parte genérica (ver la nota "Al extraer")._

El resultado se calcula una vez y se reparte a las tres señales desde un solo lugar, para que nunca queden desincronizadas:

| Señal | Qué recibe | Cuándo |
| --- | --- | --- |
| Traza | `logiciel.operation.outcome`; con Fallido, estado Error, `error.type` y la excepción | Al registrar el resultado (`Record`) |
| Métrica | Una medición en `logiciel.operations`, con el **último** resultado | Al cerrar (`Dispose`) |
| Log | El log auditable, con el resultado final y la duración, si la ejecución es auditable | Al cerrar (`Dispose`) |

**No depende de que haya span.** `StartActivity` devuelve `null` si nadie escucha o si el muestreo lo descarta, pero las métricas no se muestrean: `BusinessOperation` guarda lo que necesita el contador, haya span o no.

Uso en un caso de uso (ejemplo de LogiFTP, recortado):

```csharp
public async Task<decimal> ExecuteAsync(FileSizeRequest request, CancellationToken ct = default)
{
    using var operation = BusinessOperation.Start("Transfers.FileSize", Operations.FileSize, request.DemandCode);

    try
    {
        var connection = await parameters.GetConnectionAsync(request.DemandCode, ct: ct);
        if (connection is null)
        {
            operation.Record(Outcome.DemandNotFound); // un rechazo, aunque hoy responda 500
            throw new InvalidOperationException($"No hay conexión configurada para la demanda '{request.DemandCode}'.");
        }

        operation.SetProtocol(connection.Protocol); // dimensión propia del servicio
        var client = clientFactory.Resolve(connection.Protocol);

        decimal result;
        try
        {
            result = await client.GetRemoteFileSizeAsync(request.FtpLocation, request.DemandCode, ct);
        }
        catch (Exception ex) when (!ex.IsRequestedCancellation(ct) && operation.RecordAndPropagate(Outcome.TransferFailed, ex))
        {
            throw; // no se ejecuta: el filtro devuelve false
        }

        operation.Record(Outcome.Success); // cuando ya ocurrió, no antes
        return result;
    }
    catch (OperationCanceledException) when (ct.IsCancellationRequested && operation.RecordAndPropagate(Outcome.Cancelled))
    {
        throw;
    }
    catch (Exception ex) when (!ex.IsRequestedCancellation(ct) && !operation.HasOutcome && operation.RecordAndPropagate(Outcome.UnhandledError, ex))
    {
        throw;
    }
}
```

- **Filtros de excepción en vez de capturar y relanzar.** `RecordAndPropagate` registra y devuelve `false`: la excepción sigue sin capturarse, con la pila intacta, y `dotnet.exceptions` no la cuenta dos veces. El `throw;` del cuerpo solo existe para el compilador.
- **Cuidado con los filtros que devuelven** `false`**:** se evalúan también los `catch` siguientes. Por eso el filtro general excluye la cancelación y lo que ya tiene resultado (`HasOutcome`).
- **Sin resultado registrado, no se mide nada.** No se inventa un valor fuera del catálogo; el span sin resultado es donde se nota el olvido.
- **La telemetría nunca altera la operación.** Si medir o escribir el log falla en `Dispose`, se captura y se avisa con un Warning (`<servicio>.telemetry.failed`). `Dispose` corre después del `return`: una excepción ahí cambiaría una respuesta ya calculada.
- `unhandled_error` **deja el log auditable en Information.** Su Error ya lo escribe el manejador global con la excepción: un fallo, un solo Error.

> **Al extraer:** son genéricos `Start`, `Record`, `RecordAndPropagate`, `HasOutcome`, `SetTag` y el cierre (una medición y un log por ejecución, sin alterar la operación). Son propios del servicio donde nació y hay que generalizarlos:
> 
> - `SetProtocol` y `SetCopyProtocols` (dimensiones y atributos propios);
> - `SetAudit` con `TransferAudit` y los campos del log auditable;
> - `Complete` con `ExecutionResult` (el tipo de respuesta del servicio).

### Cómo se usa en un incidente

```mermaid
flowchart LR
    A["1. Métrica<br/>logiciel_operations_total<br/>con error_type sube"] --> B["2. Trazas<br/>filtrar por ese resultado"]
    B --> C["3. Logs<br/>filtrar por el trace_id"]
    C --> D["4. Spans<br/>desglose de la traza"]
```

| Paso | Ejemplo (Prometheus, Tempo, Loki) |
| --- | --- |
| La métrica confirma una tendencia | `sum by (logiciel_operation_outcome) (increase(logiciel_operations_total{job="logiciel/<servicio>-api"}[1h]))` |
| Las trazas muestran los casos | `{ span.logiciel.operation.outcome = "<resultado>" }` |
| Los logs muestran esa petición | `{service_name="<servicio>-api"} \| trace_id="<id>"` |
| Los spans muestran dónde se fue el tiempo | El desglose de la traza: span de negocio → span técnico del cliente → conexión |

El resumen de la petición (con `url.path` y `client.address`) y el log auditable comparten el `trace_id`: desde uno se llega al otro.

---

## Contrato de telemetría

_Destino: cada servicio, en su repositorio._

Cada servicio publica **qué configuración acepta y qué emite exactamente**: sus logs, trazas y métricas. Es para quien opera el servicio y su observabilidad, del equipo o del cliente, sin necesidad de leer el código.

### Cómo está hoy

Son dos piezas, y una prueba las mantiene alineadas con el código:

| Pieza | Qué tiene | Quién la escribe |
| --- | --- | --- |
| **Contrato** (`docs/telemetry-contract.md`) | Configuración, formato del archivo de logs, identidad, eventos, spans, métricas, valores de los resultados, avisos de datos personales y política de cambios | A mano |
| **Registro** (`telemetry/registry/`, formato [OTel Weaver](https://github.com/open-telemetry/weaver)) | Definición formal de atributos, spans, métricas y eventos propios: nombre, tipo y estabilidad. Si difiere del contrato, manda el registro, salvo en los valores de `logiciel.operation.*`, que son de cada servicio y están en el contrato | A mano |
| **Prueba de alineación** | Comprueba que el código, el registro y el contrato dicen lo mismo: versión de la convención, atributos genéricos, catálogo de resultados y operaciones | —   |

Weaver también permite validar el registro (`check`), detectar cambios incompatibles contra otra versión (`compat`) y comparar lo que emite el servicio con el registro (`livecheck`). Hoy se corren a mano; todavía no está definido cómo se integran al flujo de trabajo.

Lo que el contrato define en todos los casos:

- **Estabilidad de cada elemento.** _Estable:_ se pueden construir paneles y alertas sobre él. _En desarrollo:_ sirve para diagnosticar y puede cambiar. Los spans técnicos, por ejemplo, están en desarrollo: describen cómo está hecho el servicio por dentro.
- **Política de cambios.** Renombrar o quitar algo estable es incompatible. El contrato se versiona con el servicio, y todo cambio de telemetría va en las notas de la versión, en un apartado **Telemetría**, con los incompatibles marcados.

> **A dónde queremos llegar.** Que el registro de Weaver sea la única fuente: que genere el contrato y las constantes de C#, y que `check`, `compat` y `livecheck` corran en CI. Está diferido hasta que madure cada pieza:
> 
> | Paso | Espera a |
> | --- | --- |
> | `check`, `compat` y `livecheck` en CI | La definición final de los pipelines |
> | Registro en formato v2 (revisa qué atributos lleva cada span) | Que v2 salga de alfa |
> | Generación del contrato y del código | El registro en v2 |
> | Registro común con `logiciel.operation.*`, del que dependa el de cada servicio | Los paquetes comunes |

---

## Pruebas

_Destino: cada servicio._

Aquí va solo lo que es propio de la telemetría del servicio. Lo genérico se prueba en los paquetes comunes (ver abajo). Fragmentos guía en NUnit; la telemetría de Core se prueba **sin el SDK de OpenTelemetry**, con los listeners del BCL.

### Cada caso de uso registra el resultado correcto (`ActivityListener`)

Una prueba por cada salida del caso de uso: éxito, cada rechazo y cada fallo.

```csharp
var spans = new List<Activity>();
using var listener = new ActivityListener
{
    ShouldListenTo = source => source.Name == Telemetry.Name,
    Sample = (ref ActivityCreationOptions<ActivityContext> _) => ActivitySamplingResult.AllDataAndRecorded,
    ActivityStopped = spans.Add,
};
ActivitySource.AddActivityListener(listener);

// Act: el caso de uso con una dependencia que falla.

var span = spans.Single(s => s.OperationName == "Orders.Create");
Assert.That(span.GetTagItem("logiciel.operation.outcome"), Is.EqualTo("payment_failed"));
Assert.That(span.Status, Is.EqualTo(ActivityStatusCode.Error));
```

Para un rechazo, el mismo patrón con `Is.EqualTo(ActivityStatusCode.Unset)`.

> El listener es global del proceso: una prueba ve los spans de cualquier otra que corra en paralelo. Filtrar por la fuente y por el nombre, o correr esas pruebas sin paralelismo.

### La regla de dependencias (arquitectura)

Con `NetArchTest.Rules`:

```csharp
[TestCase("Core")]
[TestCase("Infrastructure")]
public void Business_Layers_Should_Not_Depend_On_Telemetry_Libraries(string layer)
{
    var result = Types.InAssembly(AssemblyOf(layer))
        .Should()
        .NotHaveDependencyOnAny("OpenTelemetry", "Serilog")
        .GetResult();

    Assert.That(result.IsSuccessful, Is.True);
}
```

### Otras pruebas del servicio

- **Convención de logs** (por reflexión): todo `[LoggerMessage]` del servicio tiene `EventId` y `EventName`, en el rango de su capa y sin repetir.
- **Alineación con el contrato:** el catálogo de resultados y de operaciones, y los nombres propios, coinciden con el contrato y el registro.
- **Métricas propias:** si el servicio declara alguna, que se mide con la unidad y las dimensiones del contrato (`MeterListener`).

**Criterio para una prueba de arquitectura:** protege una decisión (no un estilo) que se rompe sin que nada más lo note, y casi sin falsos positivos. Cada una se ve fallar antes de darla por buena: se rompe a propósito lo que protege.

### Lo que se prueba en los paquetes comunes

Mientras no existan los paquetes, estas pruebas viven en el servicio; al extraerlos, se van con ellos:

- `BusinessOperation`: la medición en el contador no depende del span; una sola medición y un solo log por ejecución; el nivel del log auditable según la clase del resultado; una falla al registrar no altera la operación.
- El host: arranca, responde y se apaga sin errores con un collector que no responde; usa el endpoint configurado; respeta `OTEL_TRACES_SAMPLER` (falla si alguien agrega un `SetSampler`).
- Las salidas de log: el archivo se escribe por defecto, se puede apagar y dice lo mismo que OTLP; el request logging usa el nivel correcto.

---

## Escenarios de despliegue

El servicio es el mismo en todos los casos. Solo cambia la configuración.

| Escenario | Configuración | Qué pasa |
| --- | --- | --- |
| **Hay un collector o un agente que recibe OTLP** (Collector, Grafana Alloy, agentes de Datadog, Elastic, Splunk…) | `OTEL_EXPORTER_OTLP_ENDPOINT`; si el destino lo exige, `_PROTOCOL` y `_HEADERS`; `Observability__Logs__Otlp__Enabled=true` | Las tres señales salen por OTLP; el archivo queda de respaldo |
| **No hay collector** | Nada | Trazas y métricas no salen y el servicio funciona igual. Los logs quedan en el archivo: un collector los carga con `otlp_json_file`, y ante una incidencia el cliente comparte los archivos del período |
| **Un agente recoge la salida estándar del contenedor** | `Observability__Logs__Console__Format=otlp-json` | La consola sale en el mismo formato que el archivo |

### Cuando el cliente tiene su propio backend

| Nivel | Qué es | Código nuestro |
| --- | --- | --- |
| 1\. Preset OTLP | Endpoint, protocolo y cabeceras documentados para su backend | Ninguno |
| 2\. Paquete de terceros | Un sink de Serilog o un exportador existente, incluido en la publicación y activado por configuración | Ninguno en logs; en trazas y métricas, que el paquete del host lo conozca |
| 3\. Conector propio | Autenticación que no es una cabecera fija (Entra ID, SigV4, OAuth), un protocolo que el exportador no habla, transformaciones que exige el backend | Sí  |

Regla: ¿tiene un collector o un agente que acepte OTLP? → nivel 1. Si no, ¿su backend recibe OTLP con una cabecera fija? → nivel 1. Si no, ¿existe un sink o exportador mantenido? → nivel 2. Si nada alcanza → nivel 3; antes, preguntar si puede instalar un collector: casi siempre sale más barato.

### Nuestro stack

El de los ambientes de prueba es Collector → Loki, Tempo y Prometheus (que recibe las métricas por OTLP), con Grafana y tableros genéricos que sirven a cualquier servicio que use `logiciel.operations`. Un servicio solo tiene que cumplir esta guía para aparecer en él.

---

## Checklist para integrar un servicio

1. **Host:** incorporar las piezas del [paquete del host](#qu%C3%A9-es-de-qui%C3%A9n) (identidad, salidas de log, OpenTelemetry, request logging, `PathFilter`) y fijar `ServiceIdentity.ServiceName`. Mientras no exista el paquete, se copian de un servicio que ya las tenga.
2. `appsettings.json` **base:** `Serilog:MinimumLevel`, `Observability:Logs` con `File:Path` del contenedor, `OTEL_EXPORTER_OTLP_TIMEOUT`. Por ambiente: el endpoint y la ruta local.
3. **Core:** la fuente `Telemetry` con el nombre del servicio y `TelemetrySchemaUrl`; el catálogo de resultados y de operaciones; los atributos propios con el prefijo del servicio.
4. **Casos de uso:** `BusinessOperation` en cada uno, con un resultado en cada salida y filtros de excepción.
5. **Infrastructure:** spans técnicos para lo que no tiene instrumentación automática; métricas propias solo con motivo A/B/C.
6. **Logs:** `[LoggerMessage]` con `EventId` en el rango de la capa y un nombre de evento por cada uno.
7. **Pruebas:** el resultado de cada caso de uso, la regla de dependencias, la convención de logs y la alineación con el contrato.
8. **Contrato:** `docs/telemetry-contract.md` y, si se adopta, el registro de Weaver.
9. **Verificación de punta a punta:** contra el stack, recorrer métrica → trazas → logs con un caso real.

---

## Resumen comparativo

| Señal | Responde a | Une con las demás por | Ejemplo (LogiFTP) |
| --- | --- | --- | --- |
| Logs | Qué pasó | `trace_id` (automático) y `logiciel.operation.outcome` en el log auditable | `logiftp.operation.completed`: `upload success en la demanda D-001 (72.6 ms)` |
| Métricas | Tendencia o caso aislado | Dimensión `logiciel.operation.outcome` (y `error.type` en los fallos) | `logiciel.operations` |
| Trazas | Dónde se fue el tiempo | `trace_id` y atributo `logiciel.operation.outcome` | `Transfers.Download` > `TransferClient.Download` > `TransferClient.Connect` |

## Referencias

- [Convenciones semánticas de OpenTelemetry 1.44.0](https://opentelemetry.io/docs/specs/semconv/)
- [OTLP File Exporter](https://opentelemetry.io/docs/specs/otel/protocol/file-exporter/) y [codificación JSON de OTLP](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding)
- [Variables de entorno del SDK](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/)
- [OTel Weaver](https://github.com/open-telemetry/weaver)