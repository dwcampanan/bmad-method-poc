# Arquitectura de referencia — Clean Architecture en .NET

Plantilla genérica basada en la estructura de 3 proyectos (`{Proyecto}.Core`, `{Proyecto}.Infrastructure`, `{Proyecto}.Api`). Cada carpeta se completa, cuando aplica, con el **patrón** de diseño o de arquitectura que representa — no como etiqueta decorativa, sino como referencia rápida de qué problema resuelve esa carpeta y por qué existe.

> **Nota sobre el alcance.** Esta plantilla describe patrones y responsabilidades, no herramientas concretas. Cualquier motor de base de datos, cola de mensajes, proveedor de identidad, o librería de validación/resiliencia es intercambiable sin tocar esta estructura — esa intercambiabilidad es, de hecho, el objetivo de separar Core de Infrastructure.

## Visión general

Las tres capas se organizan alrededor de una única regla: **toda dependencia apunta hacia el centro (Core), y Core no depende de nada del proyecto.** Infrastructure implementa lo que Core necesita; Api conecta ambas capas y expone el sistema al exterior. Esta forma de organizar el código es una variante de **Puertos y Adaptadores (arquitectura hexagonal)**: Core define los puertos, Infrastructure los implementa como adaptadores secundarios (_driven_ — el sistema los invoca a ellos), Api aloja los adaptadores primarios (_driving_ — ellos invocan al sistema, como los Endpoints) y además actúa como composition root.

```mermaid
graph LR
    Api["{Proyecto}.Api<br/>(transporte + composition root)"]
    Infra["{Proyecto}.Infrastructure<br/>(adaptadores concretos)"]
    Core["{Proyecto}.Core<br/>(dominio + casos de uso)"]

    Api --> Core
    Api --> Infra
    Infra --> Core
```

Toda flecha apunta hacia Core. Ninguna sale de Core.

---

## `{Proyecto}.Core`

**Qué contiene:** el dominio y los casos de uso. Es el centro de la arquitectura — todo apunta hacia él, él no apunta hacia nada. Agrupa dos capas que muchas plantillas separan en dos proyectos (Domain + Application); aquí conviven en uno solo porque a esta escala separar más no aporta, solo agrega proyectos que mantener.

### Jerarquía esperada

```
{Proyecto}.Core/
├── Domain/
│   ├── Entities/
│   ├── ValueObjects/
│   ├── Events/
│   ├── Enums/
│   └── Specifications/
├── Abstractions/
├── Application/
│   ├── Behaviours/
│   └── Validators/
├── Contracts/
├── Diagnostics/
└── Constants/
```

### Patrones en esta capa

- **Entity** (DDD): objeto con identidad propia que persiste a través de cambios de estado.
- **Value Object** (DDD): objeto inmutable definido solo por sus valores, sin identidad propia.
- **Domain Event** (DDD): registro de un hecho de negocio ya ocurrido, relevante para otras partes del sistema.
- **Specification** (DDD): encapsula una condición o regla de negocio reutilizable.
- **Ports** (Hexagonal): interfaces que el dominio expone hacia el exterior, sin conocer su implementación.
- **Use Case / Interactor**: orquesta una acción completa del negocio usando el dominio y los puertos.
- **Decorator**: envuelve una llamada con lógica antes/después de delegar al siguiente eslabón; a veces descrito como _Chain of Responsibility_ para el mismo mecanismo.
- **Strategy**: encapsula una regla intercambiable; si varias reglas se combinan en vez de sustituirse, se acerca más a _Composite_.
- **DTO**: modelo de datos para transportar información entre capas, sin lógica de negocio.
- **Singleton**: instancia única con un punto de acceso global.

### Descripción y patrones

| Carpeta / archivo | Qué contiene | Patrón |
| --- | --- | --- |
| `Domain/Entities/` | Objetos con identidad propia (un Id) cuyo estado cambia con el tiempo pero siguen siendo "el mismo objeto" (un pedido, un usuario). Si son pocas, pueden vivir sueltas directamente en `Domain/`. | **Entity** |
| `Domain/ValueObjects/` | Objetos sin identidad propia, definidos solo por sus valores (un rango de fechas, una dirección, un dinero con su moneda). Normalmente inmutables. | **Value Object** |
| `Domain/Events/` | Hechos de negocio ya ocurridos ante los que otras partes del sistema podrían necesitar reaccionar ("SolicitudAprobada"). Solo hace falta si el proyecto publica eventos. | **Domain Event** |
| `Domain/Enums/` | Enumeraciones que representan un concepto cerrado del negocio (estados, categorías, roles), para no repetir strings mágicos por el código. | No aplica (tipo del lenguaje) |
| `Domain/Specifications/` | Encapsula una condición de consulta reutilizable ("problemas sin resolver de más de 30 días"), para no repetir la misma expresión en varios lugares. | **Specification** |
| `Abstractions/` | Los puertos: interfaces que describen qué necesita el negocio de algo externo, sin decir cómo se hace. También viven aquí las excepciones que representan "el puerto falló". | **Ports** |
| `Application/` | Los casos de uso: clases que orquestan las reglas de `Domain/` y los puertos de `Abstractions/` para cumplir una acción completa que pide el usuario. | **Use Case / Interactor** |
| `Application/Behaviours/` | Comportamientos que se ejecutan alrededor de cada caso de uso sin que este lo sepa: registro, validación automática, medición de tiempo. Aplica si el proyecto organiza sus casos de uso siguiendo CQRS (comandos y consultas separados), con un pipeline de comportamientos sobre cada uno; no hace falta si los casos de uso son servicios simples. | **Decorator** — típico en un contexto CQRS |
| `Application/Validators/` | Reglas de validación de la entrada de un caso de uso, separadas de su lógica. Útil cuando son numerosas o se quieren probar de forma aislada. | **Strategy** |
| `Contracts/` | Modelos de entrada y salida de un caso de uso, distintos de las entidades de dominio. Evita que un cambio en el formato que ve el cliente obligue a tocar la entidad de negocio, y viceversa. | **DTO** |
| `Diagnostics/` | Punto único donde el dominio declara sus propias fuentes de trazas y métricas, para que los servicios de aplicación puedan instrumentarse sin depender de ningún proveedor de observabilidad concreto. | **Singleton** |
| `Constants/` | Valores fijos compartidos por varias clases del dominio (límites, nombres de claim, códigos), cuando no encajan naturalmente como Enum. | No aplica |

### Buenas prácticas

- Cero referencias a implementaciones concretas: solo la biblioteca base del lenguaje y abstracciones puras del framework.
- Cero referencias hacia Infrastructure o Api. La dependencia va siempre hacia adentro.
- Los servicios de aplicación solo dependen de interfaces (puertos) y de tipos de la biblioteca base, nunca de una implementación concreta.
- Las excepciones de infraestructura se declaran aquí, como parte del contrato del puerto, para que quien las traduce (Api) lo haga de forma uniforme sin conocer el detalle técnico.
- La validación de reglas de negocio vive aquí, no en el transporte. Si una regla se repite en el endpoint, es señal de que se filtró a la capa equivocada.
- Extraer una clase base o un genérico solo cuando la duplicación es real, estable y verificada — no antes.
- Congelar la regla de dependencia con una prueba de arquitectura.

### Dependencias

| Depende de | De quien depende |
| --- | --- |
| Nada del proyecto (solo la biblioteca base del lenguaje y abstracciones). | Infrastructure y Api dependen de Core. Nunca al revés. |

---

## `{Proyecto}.Infrastructure`

**Qué contiene:** los adaptadores — la implementación concreta de cada puerto declarado en Core. Es la capa que sabe de protocolos, cadenas de conexión y detalles de un proveedor específico.

### Jerarquía esperada

```
{Proyecto}.Infrastructure/
├── Data/
│   └── Migrations/
├── {ServicioExterno}/
│   ├── Identity/
│   ├── VectorStore/ (o Search/)
│   ├── Ai/
│   ├── Notifications/
│   ├── Storage/
│   ├── Payments/
│   ├── MessageBus/
│   └── Caching/
├── Configuration/
├── Resilience/
├── HealthChecks/
├── BackgroundJobs/
└── DependencyInjection.cs
```

### Patrones en esta capa

- **Repository**: media entre el dominio y el almacenamiento de datos, ocultando el detalle de acceso.
- **Adapter** (_secundario_ / driven): implementa un puerto del dominio con una tecnología concreta; el sistema lo invoca a él, no al revés.
- **Gateway**: variante de Adapter enfocada en encapsular el acceso a un sistema externo.
- **Cache-Aside**: la aplicación consulta el caché y, si falla, carga el dato y lo guarda — la variante de caché más común.
- **Options**: agrupa parámetros de configuración relacionados en un objeto validado al arranque.
- **Circuit Breaker / Retry / Timeout**: patrones de resiliencia para llamadas salientes que pueden fallar o demorar.
- **Health Check**: expone si una dependencia externa está disponible.
- **Competing Consumers**: varios procesos consumen la misma cola de trabajo en paralelo.

### Descripción y patrones

| Carpeta / archivo | Qué contiene | Patrón |
| --- | --- | --- |
| `Data/` (también `Persistence/`) | Implementación del acceso a la base de datos principal del sistema. | **Repository** |
| `Data/Migrations/` | Historial de cambios de esquema, solo si se usa una herramienta de migraciones versionadas. | No aplica |
| `{ServicioExterno}/` | Una carpeta por cada integración externa, nombrada por lo que hace, no por el proveedor (`VectorStore/` en vez del nombre del producto), para que cambiar de proveedor no obligue a renombrar la carpeta. | **Adapter secundario** |
| `Identity/` | Adaptadores de autenticación/autorización externa (un proveedor de identidad, un directorio corporativo, emisión de tokens). | **Adapter** |
| `VectorStore/` · `Search/` | Bases de datos vectoriales o motores de búsqueda. | **Adapter** |
| `Ai/` | Proveedores de modelos de IA (generación de embeddings, LLMs). | **Adapter** |
| `Notifications/` | Envío de correo, SMS o push notifications. | **Adapter** |
| `Storage/` | Almacenamiento de archivos/blobs. | **Adapter** |
| `Payments/` | Pasarelas de pago. | **Adapter / Gateway** |
| `MessageBus/` | Colas o buses de mensajes para comunicación asíncrona entre servicios. | **Adapter** |
| `Caching/` | Un caché distribuido u otro mecanismo de caché distinto al caché en memoria del proceso. | **Cache-Aside** |
| `Configuration/` | Clases de opciones que se enlazan a la configuración del proceso, con sus reglas de validación. | **Options** |
| `Resilience/` | Políticas de reintento, circuit breaker y timeout, centralizadas para que un mismo criterio de resiliencia se aplique de forma consistente a las llamadas salientes que lo necesiten. | **Circuit Breaker / Retry / Timeout** |
| `HealthChecks/` | Implementación de un chequeo de disponibilidad por cada dependencia externa (¿responde la base de datos?, ¿responde el proveedor de IA?). | **Health Check** |
| `BackgroundJobs/` (también `HostedServices/`) | Tareas que corren en segundo plano dentro del mismo proceso, como limpiezas periódicas o consumidores de una cola. | **Competing Consumers** (si consume de una cola con varios workers) |
| `DependencyInjection.cs` (también `ServiceCollectionExtensions.cs`) | Único archivo que registra todos los adaptadores de esta capa en el contenedor de inyección de dependencias. | No aplica — alimenta el Composition Root de `Program.cs`; no es uno por sí solo |

### Buenas prácticas

- Implementa las interfaces de Core; nunca las redefine. Si un adaptador necesita algo que el puerto no expone, el puerto se amplía en Core, no se rodea desde aquí.
- Traduce excepciones técnicas a las excepciones declaradas en Core. El resto del sistema nunca ve la excepción nativa del proveedor.
- Dueña de la resiliencia: reintentos, circuit breakers, timeouts, pooling de conexiones. Esto es infraestructura, no negocio.
- Dueña de la instrumentación específica de tecnología cuando no hay instrumentación automática disponible.
- Sin lógica de negocio. Si un adaptador empieza a decidir "quién puede hacer qué", esa lógica pertenece a Core.
- Configuración validada al arranque, nunca leída de forma dispersa por el código.
- Secretos nunca en el repositorio: gestores de secretos locales en desarrollo, variables de entorno o un vault en producción.
- Un único punto de registro para que Api no necesite conocer el detalle de cada adaptador.

### Dependencias

| Depende de | De quien depende |
| --- | --- |
| Core (implementa sus puertos, usa sus tipos de dominio). | Api depende de Infrastructure solo para registrar sus servicios (vía el módulo de registro) — no debería referenciar tipos concretos de Infrastructure en ningún otro lugar. |

---

## `{Proyecto}.Api`

**Qué contiene:** el punto de composición (composition root) y la capa de transporte — HTTP, gRPC, CLI, mensajería entrante, lo que corresponda. Es la única capa que conoce tanto Core como Infrastructure a la vez, porque es quien los conecta.

### Jerarquía esperada

```
{Proyecto}.Api/
├── Endpoints/
├── Middleware/
├── ExceptionHandling/
├── Filters/
├── OpenApi/
├── HealthChecks/
├── Program.cs
├── appsettings.json
└── Properties/launchSettings.json
```

### Patrones en esta capa

- **Adapter** (_primario_ / driving): traduce un protocolo externo a una llamada interna; invoca al sistema.
- **Decorator**: envuelve una llamada con lógica antes/después de delegar al siguiente eslabón; a veces descrito como _Chain of Responsibility_ para el mismo mecanismo.
- **Exception Shielding**: traduce errores internos a una respuesta segura, sin filtrar detalles técnicos.
- **Health Check**: expone si una dependencia externa está disponible.
- **Composition Root**: única ubicación donde se conectan todas las dependencias de la aplicación.

### Descripción y patrones

| Carpeta / archivo | Qué contiene | Patrón |
| --- | --- | --- |
| `Endpoints/` (también `Controllers/`) | Traduce una petición entrante a una llamada a un caso de uso de Core, y su resultado a una respuesta. No debería tener ninguna lógica que no sea ese mapeo. | **Adapter primario** |
| `Middleware/` | Componentes de middleware propios del proyecto, cuando el pipeline estándar del framework no alcanza. | **Decorator** |
| `ExceptionHandling/` | Manejador global de excepciones que centraliza la traducción de errores de infraestructura a la respuesta correspondiente. | **Exception Shielding** |
| `Filters/` | Filtros reutilizables sobre los endpoints (validación de entrada común, autorización adicional). | **Decorator** |
| `OpenApi/` | Personalizaciones del esquema de documentación de la API (esquemas de seguridad, ejemplos, transformadores). | No aplica |
| `HealthChecks/` | Solo el mapeo del endpoint de disponibilidad que agrega los chequeos ya implementados en Infrastructure; la lógica de cada chequeo no vive aquí. | **Health Check** |
| `Program.cs` | El composition root: registra los servicios de Core e Infrastructure, configura el pipeline de middleware y conecta la observabilidad. | **Composition Root** |
| `appsettings.json` / `appsettings.{Entorno}.json` | Configuración no sensible del proceso, por entorno. | No aplica |
| `Properties/launchSettings.json` | Perfiles de ejecución local (puertos, variables de entorno de desarrollo). | No aplica |

### Buenas prácticas

- Sin lógica de negocio. Un endpoint solo traduce: recibe la petición, llama al caso de uso, mapea el resultado a un código HTTP.
- Manejo de excepciones centralizado, no un try/catch por endpoint.
- Rate limiting en los endpoints anónimos, especialmente login/registro — son el único punto de entrada sin autenticación previa.
- La documentación interactiva de la API nunca se expone en producción.
- La observabilidad automática se registra aquí, junto a las fuentes de negocio que declara Core.
- CORS, autenticación y autorización se configuran aquí, nunca en Core ni en Infrastructure.
- Es la única capa autorizada a referenciar Infrastructure directamente — y solo para registrar sus servicios en el composition root.

### Dependencias

| Depende de | De quien depende |
| --- | --- |
| Core (casos de uso, contratos) e Infrastructure (solo para el registro de dependencias). | De nadie — es el punto de entrada del proceso. |

---

## Resumen comparativo

| Capa | Contiene | Puede depender de | Patrón que la define |
| --- | --- | --- | --- |
| **Core** | Dominio + casos de uso | Nada (solo la biblioteca base) | Ports |
| **Infrastructure** | Adaptadores concretos | Core | Adapter secundario (driven) |
| **Api** | Transporte + composition root | Core, Infrastructure (solo registro) | Composition Root + Adapter primario (driving) |