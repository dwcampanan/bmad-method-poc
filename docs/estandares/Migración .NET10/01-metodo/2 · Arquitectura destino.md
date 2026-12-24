# 2 · Arquitectura destino

# 2 · Arquitectura destino

Cómo se traduce el código legado a la estructura de tres capas.

> **Fuente normativa:** [REF_Clean_Architecture_NET_logiciel](../05-referencia/REF_Clean_Architecture_NET_logiciel.pdf)  
> y [REF_Observabilidad_NET_logiciel](../05-referencia/REF_Observabilidad_NET_logiciel.pdf)  
> (gestionados por el equipo de arquitectura — copia sin modificar, solo referenciada aquí). Este capítulo  
> **aplica** esos estándares al caso de una  
> migración — dice qué crear y en qué orden — pero **no repite su fundamento**. El _porqué_ de cada regla  
> vive en esos documentos; si necesitas ese detalle, ve directo a la fuente en vez de buscarlo aquí.

---

## 2.1 Dónde va cada pieza

| Pieza legada | Capa destino |
| --- | --- |
| DTOs / POCOs | `Core/Contracts/` |
| Reglas de negocio puras, invariantes | `Core/Domain/` |
| Orquestación (lo que hoy hace el gestor) | `Core/Application/` — un caso de uso por operación |
| Contratos de lo externo | `Core/Abstractions/` — un puerto por dependencia |
| Clientes de servicios externos | `Infrastructure/{Servicio}/` — adapter que implementa el puerto |
| Acceso a datos | `Infrastructure/Data/` — repositorio que implementa su puerto |
| Seguridad transversal | `Infrastructure/Identity/` o middleware en `Api/` |
| Manejo de excepciones | `Api/ExceptionHandling/` — centralizado, no `try/catch` por método |
| Endpoints | `Api/Endpoints/` — delgados: petición → caso de uso → respuesta |

## 2.2 La regla de dependencia

```
Api ──────► Infrastructure ──────► Core
 │                                  ▲
 └──────────────────────────────────┘

Core no referencia a nadie.
```

Esto no es una convención de carpetas: **se materializa en las referencias entre proyectos**, y se congela  
con una prueba automatizada (ver capítulo 4).

## 2.3 El patrón que más valor aporta: eliminar los `switch` de infraestructura

El código legado suele decidir la implementación concreta dentro de la lógica de negocio:

```csharp
// Legado — el gestor conoce las implementaciones concretas
switch (tipoServidor)
{
    case "FTP":
    case "FTPS":
        var ftp = new ClienteFTP();
        msgretorno = ftp.Upload(...);
        break;
    case "SFTP":
        var sftp = new ClienteSFTP();
        msgretorno = sftp.Upload(...);
        break;
}
```

Con un puerto, esa decisión sale del caso de uso y se resuelve por inyección o factory:

```csharp
// Migrado — el caso de uso no sabe si detrás hay FTP o SFTP
var cliente = _factoriaClientes.ObtenerPara(tipoServidor);
var resultado = await cliente.SubirAsync(...);
```

**Beneficio concreto:** el caso de uso se puede probar con un doble, sin servidor FTP.

## 2.4 Decidir el contrato del `Api`

Esta decisión **rompe o no** a los consumidores actuales, así que va antes de escribir endpoints.

| Si el legado expone… | Y migras a… | Impacto |
| --- | --- | --- |
| SOAP (ASMX/WCF) | REST/JSON (Minimal API) | **Rompe.** Todo consumidor debe cambiar su código cliente |
| SOAP | SOAP (CoreWCF) | Compatible, pero arrastra el modelo viejo |

**Inventaria los consumidores antes de decidir**, no después. Es coordinación externa, no una decisión  
interna del equipo.

### Aprovechar el corte para consolidar

Cuando el contrato se rompe igual, consolidar tiene poco costo marginal. Dos patrones que aparecen seguido:

**a) Pares de métodos que solo difieren en el tipo de retorno.** En SOAP era común duplicar  
`Operacion` (string) y `OperacionFTP` (objeto). En JSON, un solo endpoint que devuelve el objeto cubre ambos.

**b) Getters de un solo campo.** Varios métodos que consultan la misma entidad y devuelven un campo cada  
uno se reemplazan por un `GET /recurso/{id}` que devuelve el DTO completo — de N llamadas a 1.

> **Ejemplo real.** Los 13 métodos del servicio de LogiFTP se reducen a **8 endpoints** aplicando ambos  
> patrones.

## 2.5 Observabilidad — referenciada, no obligatoria todavía

La instrumentación completa (Serilog, OpenTelemetry, correlación de las tres señales, criterio de cuándo  
usar log vs. métrica vs. traza) está desarrollada en  
[REF_Observabilidad_NET_logiciel](../05-referencia/REF_Observabilidad_NET_logiciel.pdf) — **no se repite  
aquí**. Consúltala cuando llegue el momento de instrumentar de verdad.

**No es un paso obligatorio en esta fase temprana de la migración.** Lo único que se crea desde ya, como  
parte del esqueleto de `Core` (capítulo 4, §4.5), es `Core/Diagnostics/Telemetry.cs` — el `ActivitySource`  
y `Meter` compartidos. Es barato de crear ahora y evita que el resto del código dependa de un SDK de  
observabilidad concreto más adelante, pero conectarlo de verdad (exportadores, instrumentación automática,  
spans y métricas de negocio) se hace cuando el proyecto lo necesite, siguiendo esa fuente.

**Un dato que sí conviene anotar ahora, aunque la instrumentación no esté conectada:** qué campo del código  
legado sirve como dimensión `outcome` — la mayoría de servicios legados ya tiene un código de resultado, y  
es mejor identificarlo durante el diagnóstico (capítulo 1) que inventar uno nuevo después.

> **Ejemplo real.** `ResultadoEjecucionInfo.Codigo` de LogiFTP ya distingue `"0"` éxito, `"1"` error y  
> `"2"` parcial (el archivo se envió pero falló el registro o el respaldo). Cuando se conecte  
> observabilidad, se reusa tal cual — no hace falta definir un outcome nuevo.

---

## Resultado esperado de este capítulo

- [ ] Cada pieza del inventario asignada a una capa
- [ ] Lista de puertos que hay que definir
- [ ] Contrato del Api decidido, con el impacto en consumidores por escrito
- [ ] Mapa de endpoints (¿espejo 1:1 o consolidado?)
- [ ] Identificado qué campo del legado sirve como outcome

---

**Anterior:** [1 · Diagnóstico y alcance](01-diagnostico-y-alcance.md) ·  
**Siguiente:** [3 · Proyecto en Azure DevOps](03-montar-el-proyecto.md)