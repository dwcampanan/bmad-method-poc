# Esquema de pruebas para migraciones

# Esquema de pruebas para migraciones

> **Estado: PROPUESTA** — para discutir con el equipo. No aprobada.  
> **Fecha:** 08-09-2026

Aplica a cualquier migración de una aplicación legada, no solo a LogiFTP.

## Por qué hace falta un esquema

Una migración tiene una propiedad que un proyecto nuevo no tiene: **lo correcto no lo define una  
especificación, lo define el sistema anterior**. Eso agrega un nivel de prueba que las pirámides  
habituales no contemplan, y si no se nombra aparece disfrazado de prueba unitaria — que es  
exactamente lo que pasó en LogiFTP.

## Diagnóstico de lo que hay hoy en LogiFTP

| Qué | Casos | ¿En el CI? |
| --- | --- | --- |
| `LogiFTP.Architecture.Tests` | 5   | ✅   |
| `LogiFTP.Core.Tests/ContratosTests` | 7   | ✅   |
| `LogiFTP.Core.Tests/Equivalencia/*` | 35  | ✅   |
| `tests/arnes-legado` (captura del legado) | —   | ❌   |
| `tests/comparador` (diff legado ↔ migrado) | —   | ❌   |
| `tests/ambiente` (contenedores + script) | —   | ❌   |
| Spikes de viabilidad (Chilkat, `FtpWebRequest`) | —   | ❌ y **se pierden**: viven en un directorio temporal |

Cuatro problemas concretos:

1. **Las 35 pruebas de** `Equivalencia/` **no son de equivalencia.** Verifican una **lectura** del  
  legado, con dobles de prueba, sin ejecutar nada del legado. Si la lectura fue equivocada, la  
  prueba consagra el error. Ya ocurrió: tres mensajes divergían y solo se vieron al comparar la  
  cadena exacta, y una conclusión sobre el `DataSet` de `TablaDemandasTransmision` fue **desmentida  
  por la ejecución real**. El nombre invita a confiar más de lo que corresponde.
2. **La equivalencia real no puede fallar un build.** El comparador es una consola: se verifica  
  solo cuando alguien se acuerda de correrla.
3. **Cero cobertura de la capa Api y de los adapters.** Un endpoint puede romperse con el CI en verde.
4. **El pipeline filtra por** `**/*Tests.csproj`, así que el arnés y el comparador quedan fuera  
  por cómo se llaman los archivos, no porque alguien lo haya decidido.

---

## Los seis niveles

| #   | Nivel | Qué prueba | Dependencias | En CI | Bloquea el merge |
| --- | --- | --- | --- | --- | --- |
| 1   | **Unitarias** | Lógica de `Core` con dobles de prueba | ninguna | ✅   | ✅   |
| 2   | **Arquitectura** | Regla de dependencia y ubicación de clases | ninguna | ✅   | ✅   |
| 3   | **Contrato de API** | Rutas, forma del JSON, códigos de estado | ninguna (repositorio falso) | ✅   | ✅   |
| 4   | **Integración** | Adapters contra dependencias reales **efímeras** | Docker | ✅ _(job aparte)_ | ✅   |
| 5   | **Equivalencia** | Legado **vivo** ↔ migrado **vivo** | legado + base compartida | ❌   | ✅ _como puerta del PR_ |
| 6   | **Evidencia** | Preguntas cerradas de viabilidad | variable | ❌   | ❌ _pero se archiva_ |

### 1 · Unitarias

Un caso por rama de decisión. Un doble por puerto, nunca dobles parciales de la clase bajo prueba.  
Sin red, sin disco, sin reloj.

### 2 · Arquitectura

Congela la regla de dependencia y las convenciones de ubicación. Ya existe y funciona: una prueba  
detectó que un record llamado `InfoRespaldo` violaba la convención de nombres de interfaz.

### 3 · Contrato de API — **falta**

`WebApplicationFactory` con el repositorio sustituido por un doble. Verifica lo que la capa de  
transporte agrega y las unitarias no ven: ruta, verbo, forma del JSON, código de estado, y el mapeo  
de errores. **No toca base de datos, así que corre en el CI como cualquier unitaria.**

Es el hueco más urgente: hoy los 7 endpoints de consulta no tienen ninguna red automatizada.

### 4 · Integración — **falta**

Adapters contra dependencias reales, pero **efímeras y sembradas**: SQL Server, FTP y SFTP en  
contenedores que nacen y mueren con la corrida.

> ⚖️ **Aquí sí van datos sembrados, y en el nivel 5 no.** Son objetivos opuestos: la integración  
> necesita **determinismo** (los mismos datos en cada corrida, o la prueba no es repetible), y la  
> equivalencia necesita **datos reales** (una base sembrada solo contiene los casos que a alguien se  
> le ocurrió poner, y son justamente las combinaciones reales lo que hay que verificar).  
> La objeción de no sembrar era correcta **para la equivalencia**; para la integración es al revés.

### 5 · Equivalencia — **existe pero no como puerta**

La única forma válida es **legado vivo contra migrado vivo**, los dos leyendo la misma base en el  
mismo instante.

> 🧪 **Verificado el 08-09-2026.** Se corrieron los dos modos seguidos y dieron distinto:  
> contra la captura en disco, 36 coincidencias y **2 diferencias**; contra el legado vivo por SOAP,  
> 42 coincidencias y **0 diferencias**. La diferencia no era del código migrado: alguien había  
> agregado una demanda a la base de test entre la captura y la corrida. **La captura había  
> caducado.**
> 
> Conclusión: contra una base compartida que cambia, cualquier comparación diferida produce falsos  
> positivos. La captura sirve para correr sin el legado arriba, no para dar un veredicto.

No corre en CI porque necesita el servicio legado hospedado. **Es puerta manual del PR**: el informe  
del comparador se adjunta al PR de cada rebanada, y sin él el PR no se aprueba.

### 6 · Evidencia — **existe pero se pierde**

Programas mínimos que contestan **una pregunta cerrada de viabilidad**. No se mantienen ni se  
corren de nuevo: se corren una vez, se archiva el resultado y se citan en el documento de  
bloqueantes.

Ejemplos reales de esta semana, hoy en un directorio temporal:

- ¿Chilkat carga en .NET 10 y la licencia actual cubre `ChilkatDnCore`? → sí, `UnlockStatus = 2`
- ¿`FtpWebRequest` sobrevive en .NET 10 con `TreatWarningsAsErrors`? → no compila sin suprimir SYSLIB0014
- ¿`AlgoritmosCifrado` es referenciable desde .NET 10? → **pendiente**, es el bloqueante más caro

**Deben vivir en el repo** (`tests/evidencia/`), aunque no se compilen en el CI. Perder el programa  
que respondió una pregunta de 38 h es perder la posibilidad de rehacer la verificación cuando  
alguien la ponga en duda.

---

## Convenciones

**Nombres de proyecto**, para que el filtro del pipeline sea una decisión y no un accidente:

| Sufijo | Nivel | ¿Lo toma `**/*Tests.csproj`? |
| --- | --- | --- |
| `*.UnitTests` | 1   | ✅   |
| `*.ArchitectureTests` | 2   | ✅   |
| `*.ContractTests` | 3   | ✅   |
| `*.IntegrationTests` | 4   | ✅ _(job aparte, con Docker)_ |
| `herramientas/*` | 5 y 6 | ❌ por diseño |

**Nombres de casos**: en español, describiendo el comportamiento y no el método  
(`Demanda_inexistente_devuelve_codigo_1`, no `TestObtenerDemanda2`).

**Caracterización**: cada caso cita el punto del legado que fija, por archivo y línea. Si es una  
divergencia deliberada, el nombre lo dice y el comentario explica qué hacía el legado, para que  
revertirla sea trivial.

**El vocabulario importa**: `Caracterizacion/` para lo derivado de leer el legado,  
`Equivalencia/` reservado para lo que compara contra el legado **ejecutándose**. Mezclarlos es lo  
que hace que alguien confíe en la garantía equivocada.

---

## Puerta por rebanada

Antes del PR de cada rebanada vertical:

| Requisito | Cómo se comprueba |
| --- | --- |
| Niveles 1–4 en verde | El CI, automático |
| Nivel 5 sin diferencias, o con las diferencias aceptadas por escrito | Informe del comparador adjunto al PR |
| Divergencias deliberadas documentadas | Una prueba por divergencia, con el comportamiento legado citado |

---

## Lo que falta, en orden

| #   | Trabajo | Por qué en ese orden |
| --- | --- | --- |
| 1   | Renombrar `Equivalencia/` → `Caracterizacion/` | Cuesta minutos y corrige la garantía que el nombre promete |
| 2   | Nivel 3: pruebas de contrato de la API | Único hueco que deja al CI en verde con un endpoint roto |
| 3   | Mover los spikes a `tests/evidencia/` | Se pierden en cuanto se limpie el temporal |
| 4   | Nivel 4: integración con contenedores efímeros | Necesario antes de que existan los adapters de transferencia |
| 5   | Formalizar la puerta del nivel 5 en la política de PR | Depende de acordar la convención de arriba |

## Impacto en el cronograma

La Fase 6 del [cronograma](../bitacoras/logiftp/03-cronograma.md) presupuesta 36 h de pruebas  
como una fase al final. Este esquema las reparte por rebanada, y agrega dos niveles que no estaban  
previstos (contrato de API e integración con contenedores). No es más trabajo del que ya haría  
falta, pero **cambia la distribución entre fases** y eso hay que reflejarlo antes de comprometer  
fechas.

**Ver también:** [Mínimo de calidad exigible](../02-estandares/minimo-de-calidad.md) ·  
[Análisis de calidad de código](../02-estandares/analisis-de-codigo.md) ·  
[Convención de commits y PR](convencion-de-commits-y-pr.md)