# Componente genérico de almacenamiento de claves

# Componente genérico de almacenamiento de claves

> **Estado: PROPUESTA — vía paralela.** Lista de tareas y estimación para discutir. No aprobada.
> 
> **No es alcance de la migración de LogiFTP a .NET 10**: se analiza e implementa en paralelo y estas  
> horas **no** entran en el cronograma de la migración. Lo que la migración necesita entretanto está  
> en la evaluación de almacenes, sección 9 _(documento pendiente de incorporar)_.
> 
> La comparación entre almacenes candidatos — la tarea A4 de más abajo — está desarrollada en la  
> evaluación de almacenes de claves _(documento pendiente de incorporar)_.

## Situación actual (verificada en el código)

|     |     |
| --- | --- |
| Dónde vive la clave maestra | Sección `clavesEncriptacionFTP` del `Web.config` (`LogiFTPEncriptacionContraseniasKey`) |
| Cuántos lugares la leen | **8 puntos** en 3 archivos del DAL: `CONEXIONESRepository` (2), `DEMANDAS_TRANSMISIONRepository` (4), `RepositorioParametrosFTP` (2) |
| Qué protege | Las contraseñas de conexión FTP/SFTP, cifradas en la base de datos |
| Cómo se protege el `.config` **desplegado** | Cifrado con **DPAPI, ligado a la máquina** |
| Cómo está el `.config` **versionado** | ⚠️ **En claro.** Ver el hallazgo de abajo |

### ⚠️ Hallazgo de seguridad (verificado 07-09-2026, pendiente de reportar por PO-SI-D-02)

🧪 Una versión anterior de este documento afirmaba, sin verificarlo, que el `.config` estaba  
protegido con DPAPI. Eso puede ser cierto del archivo **desplegado**; del **versionado** no lo es.

| Archivo | Versionado en git | Contiene |
| --- | --- | --- |
| `WebLogiFTP/Web.config` | sí  | `LogiFTPEncriptacionContraseniasKey` **en claro**, 32 caracteres |
| `WebLogiFTPTests/app.config` | sí  | la misma clave |
| `WebLogiFTP/Conexiones.config` | sí  | 21 cadenas de conexión, **20 con usuario y clave embebidos** |
| `Entidades/App.Config` | sí  | cadena EDMX |

Ninguna sección tiene `configProtectionProvider` en el repo. Esa clave descifra **todas** las  
contraseñas FTP/SFTP guardadas en la base, y está en el historial.

Va a la Unidad de TI junto con el otro hallazgo del mismo tipo — la clave de licencia de Chilkat,  
también versionada en claro ([bloqueante #4](../bitacoras/logiftp/02-bloqueantes.md)).

⚠️ **Dos notas prácticas antes de reaccionar:** quitarla del archivo **no la saca del historial**, y  
**rotar la clave obliga a re-cifrar todas las contraseñas ya almacenadas** — el riesgo que este  
mismo documento registra más abajo.

---

Dos consecuencias del estado actual:

1. **La lectura de secretos está dispersa**, no centralizada — cambiar de almacén hoy significa tocar 8 sitios.
2. **DPAPI ligado a máquina** es la razón por la que el agente de compilación debe ser self-hosted. Un  
  almacén externo eliminaría esa restricción.

## La decisión de diseño que hay que tomar primero

Antes de escribir código hay que elegir el **mecanismo**, no solo el almacén:

**Opción A — Proveedor de configuración de .NET** (`Microsoft.Extensions.Configuration`)  
El almacén se enchufa como una fuente de configuración más. El resto de la aplicación **nunca sabe que  
existen secretos**: solo lee `IConfiguration`/`IOptions` como cualquier otro valor.

- ✅ Es el punto de extensión propio del framework, no una invención nuestra
- ✅ Azure Key Vault ya publica el suyo; se pueden apilar fuentes con precedencia
- ✅ Cero cambios en los consumidores existentes
- ❌ Orientado a leer al arrancar; no encaja con credenciales de vida corta

**Opción B — Puerto propio** (`IAlmacenDeSecretos`), estilo Clean Architecture

- ✅ Permite lectura por demanda y control explícito de caché
- ❌ Hay que construir y mantener la abstracción, y todos los consumidores cambian

**Recomendación:** A como mecanismo por defecto, más un puerto pequeño (B) solo si aparece el caso de  
credenciales dinámicas. No construir B "por si acaso".

## ⚠️ El riesgo de sobre-abstraer

"Que funcione con cualquier almacén" es donde estos componentes suelen fallar: cada almacén tiene  
funciones propias (Key Vault tiene versiones y borrado suave; Infisical tiene entornos, carpetas y  
secretos dinámicos; un archivo cifrado no tiene ninguna). Abstraer todo obliga al mínimo común  
denominador y estorba.

**El contrato debe abstraer solo esto:** leer un secreto por nombre lógico, dentro de un ámbito o  
ambiente. Todo lo demás queda **explícitamente fuera** y se accede de forma específica al proveedor  
cuando haga falta.

## Restricción que no se puede ignorar

El componente sería reutilizable en el portafolio, y buena parte del portafolio sigue en **.NET  
Framework** (el `Bll` de LogiFTP lo consumen 4 aplicaciones que no se migran). Por lo tanto la  
abstracción debe compilarse para `netstandard2.0`, no para `net10.0`.

---

## Lista de tareas

### Fase A — Investigación y decisión (23 h)

| #   | Tarea | Horas |
| --- | --- | --- |
| A1  | Inventariar dónde y cómo se leen secretos en el portafolio (en LogiFTP son 8 puntos; hay ~120 ensamblados) | 6   |
| A2  | Definir el contrato mínimo: qué se abstrae y, sobre todo, **qué no** | 4   |
| A3  | Decidir el mecanismo: proveedor de configuración vs. puerto propio | 3   |
| A4  | Evaluar almacenes candidatos contra los requisitos reales (servidores aislados, .NET Framework, rotación) — incluye prueba de Infisical autohospedado | 8   |
| A5  | Documentar la decisión con su fundamento | 2   |

### Fase B — Implementación (58 h)

| #   | Tarea | Horas |
| --- | --- | --- |
| B1  | Proyecto base `netstandard2.0` con la abstracción | 4   |
| B2  | Adapter: almacén local cifrado — reemplazo de `.config` + DPAPI, **funciona sin internet** | 10  |
| B3  | Adapter: Infisical (o el que se elija para ambientes aislados) | 12  |
| B4  | Adapter: Azure Key Vault (ambientes con salida a internet) | 8   |
| B5  | Caché y política de refresco | 6   |
| B6  | Pruebas unitarias con dobles de prueba | 8   |
| B7  | Pruebas de integración contra cada almacén real | 10  |

### Fase C — Adopción (26 h)

| #   | Tarea | Horas |
| --- | --- | --- |
| C1  | Integrar en LogiFTP .NET 10, reemplazando la lectura del `.config` | 6   |
| C2  | Validar en una aplicación legada **sin migrarla** (compatibilidad .NET Framework) | 8   |
| C3  | Plan de migración de los secretos existentes | 8   |
| C4  | Documentación de uso para otros equipos | 4   |

### Total estimado: **107 h**

Rango realista con contingencia del 15%: **~120 h**.

---

## Riesgos

| Riesgo | Detalle |
| --- | --- |
| ⚠️ **Perder la clave maestra es irreversible** | Esa clave descifra contraseñas ya almacenadas en la base. Si se pierde en la migración, **no hay forma de recuperar los datos cifrados**. La tarea C3 necesita respaldo verificado antes de tocar nada |
| **Rotar la clave obliga a re-cifrar todo** | Cambiar de almacén ≠ cambiar de clave. Son dos operaciones distintas y la segunda es mucho más costosa. Conviene no mezclarlas |
| **Adoptar 3 adapters puede ser innecesario** | Si todos los ambientes terminan siendo aislados, B4 (Key Vault) es trabajo perdido. La Fase A debería reducir el alcance antes de construir |
| **Acoplamiento con el bloqueante de cifrado** | El componente guarda la clave, no cambia el algoritmo — así que **no** depende de resolver `AlgoritmosCifrado`. Pero ambos temas tocan los mismos datos y conviene coordinarlos |

## Recomendación de alcance

**No arrancar por la Fase B.** Las 23 h de la Fase A pueden reducir el resto a la mitad: si el  
inventario (A1) muestra que casi todo el portafolio lee secretos del mismo `.config`, y la evaluación  
(A4) concluye que todos los ambientes relevantes están aislados, el componente se reduce a **una  
abstracción y un solo adapter** — unas 40 h en total en vez de 107.