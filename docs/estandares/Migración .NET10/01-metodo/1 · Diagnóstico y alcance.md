# 1 · Diagnóstico y alcance

# 1 · Diagnóstico y alcance

**Antes de escribir una línea de código.** Este capítulo determina qué se migra, qué no, y cuánto trabajo  
real hay detrás. Saltárselo es la causa más común de que una estimación se duplique a mitad de camino.

---

## 1.1 Confirmar el alcance contra el código

No asumas el alcance por el nombre del servicio ni por lo que diga el ticket. Ábrelo y cuéntalo.

```bash
# ¿Cuántos métodos expone realmente?
grep -c "^\s*\[WebMethod\]" <Servicio>.asmx.cs
```

> **Ejemplo real.** En LogiFTP se hablaba de "12 métodos". El conteo dio **13** activos, más 2 ya  
> comentados. Un método de diferencia es un endpoint, sus pruebas y su documentación.

Deja el alcance por escrito, incluyendo **lo que queda fuera**. Es la parte que se reinterpreta.

## 1.2 Mapear las dependencias hacia abajo

Qué clases invoca el servicio, qué librerías de terceros usa, y el tamaño de cada una como proxy de  
esfuerzo.

```bash
wc -l <cada archivo del alcance>
grep -h "^using" <archivos> | sort -u
```

## 1.3 Mapear las dependencias hacia arriba — quién te consume

> **Este paso es el que más cambia una estimación, y el más fácil de omitir.**

Un ensamblado en una carpeta compartida no es solo "la capa de negocio de mi app": puede ser una dependencia  
binaria de otras aplicaciones que **no** están en el alcance.

```bash
# Quién consume mi componente:
grep '","Logiciel.<MiApp>\.' data/dep-graph-dllscompartidas.csv

# De qué depende mi componente:
grep '^"Logiciel.<MiApp>\.' data/dep-graph-dllscompartidas.csv
```

> **Ejemplo real.** `Logiciel.LogiFTP.Bll` resultó consumido por **4 aplicaciones fuera del alcance**  
> (LogiFlow ×3 ensamblados, LogiGenDocs, LogiNotificador, SistemasExternos). Consecuencia: la versión  
> .NET Framework **no se puede retirar** al terminar. La coexistencia deja de ser transitoria y pasa a ser  
> indefinida — dos implementaciones que hay que mantener sincronizadas.

## 1.4 Distinguir referencia real de referencia muerta

Hay un patrón recurrente en el portafolio: `HintPath` y `using` presentes, sin ninguna invocación real.

```bash
grep -rn "NombreDelTipo" --include=*.cs . | grep -v "/obj/"
```

Antes de dar una dependencia por obligatoria, busca el uso real. Antes de darla por muerta, confírmalo con  
el equipo dueño.

> **Ejemplo real.** `using LogiSeg.Bll;` aparecía en 4 repositorios del DAL de LogiFTP, pero su única  
> llamada estaba **comentada** → referencia muerta, se retira. En cambio `LogiSeg.Recursos.Mensajero` en la  
> capa de seguridad **sí** tenía 3 llamadas reales. Dos dependencias al mismo producto, con destinos  
> opuestos.

## 1.5 Clasificar: extraíble vs. coexistente

Cada pieza cae en una de dos categorías, que implican trabajo muy distinto:

| Categoría | Criterio | Destino |
| --- | --- | --- |
| **Extraíble sin duplicar** | Lógica pura: sin I/O, sin dependencias de framework, sin estado | Librería compartida, referenciable desde ambos runtimes |
| **Debe coexistir** | Toca estado compartido (misma BD, mismos servidores) o depende de piezas no portables (`System.Web`, WCF, ORM legado) | Se reimplementa apuntando al **mismo** estado; ambas versiones se mantienen sincronizadas |

**Ojo con la base de datos compartida.** Todas las apps del portafolio comparten una sola. Cualquier cambio  
de esquema sigue **expand/contract** (aditivo primero, retiro en un script posterior), coordinado con todas  
las apps que tocan ese objeto. No se puede versionar el esquema por app.

## 1.6 Validar las librerías de terceros contra el runtime destino

**Antes de estimar.** Es la mayor fuente de desviación.

| Verificar | Por qué |
| --- | --- |
| ¿Existe paquete NuGet para el runtime destino? | Si no, hay que reemplazar la librería: rediseño, no port |
| ¿La licencia actual cubre esa edición? | Suele ser bloqueo administrativo, no técnico |
| ¿La superficie de API es equivalente? | Determina si es cambio de referencia o reescritura |
| ¿Depende de `System.Web`? | Bloqueante duro: no compila en .NET moderno |

### El caso especial: librerías de cifrado

Si el alcance incluye cifrado, **trátalo como bloqueante de máxima prioridad**. No basta con "cifrar  
equivalente": los datos ya cifrados en la base y los archivos históricos deben seguir siendo descifrables.

Una implementación distinta pero "equivalente" **no da error**: devuelve datos corruptos en silencio.

> **Ejemplo real.** En LogiFTP, `AlgoritmosCifrado.Bll.GestorUtf8` resultó tener uso real en tres frentes  
> (contraseñas en BD, cifrado y descifrado de archivos). Es el bloqueante de mayor riesgo de esa migración,  
> por encima de la librería SFTP comercial, que sí tenía camino resuelto.

---

## Resultado esperado de este capítulo

Antes de pasar al capítulo 2 deberías tener por escrito:

- [ ] Lista exacta de métodos/operaciones en alcance, y lo que queda fuera
- [ ] Inventario de archivos con su tamaño
- [ ] Lista de consumidores hacia arriba, con la decisión de si el legado se retira o no
- [ ] Cada dependencia clasificada: real / muerta / pendiente de confirmar
- [ ] Cada pieza clasificada: extraíble / coexistente
- [ ] Cada librería de terceros con su camino a .NET 10 confirmado o marcado como bloqueante

---

**Siguiente:** [2 · Arquitectura destino](02-arquitectura-destino.md)