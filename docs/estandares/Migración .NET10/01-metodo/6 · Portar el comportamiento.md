# 6 · Portar el comportamiento

# 6 · Portar el comportamiento

Los capítulos anteriores dejan el proyecto montado y el equipo trabajando. Este trata la parte donde  
las migraciones fallan de verdad: **reproducir un comportamiento que nadie recuerda del todo, y poder**  
**demostrar que se reprodujo**.

Todo lo que sigue sale de ejecutar una migración completa. Cada regla lleva la evidencia que la  
produjo, generalizada: no hace falta conocer la aplicación piloto para aplicarla.

> Convenciones: 📘 normativo · 🧪 verificado ejecutando · ⚖️ decisión propia · 🔇 falla sin error visible

---

## 6.1 No se porta código: se porta comportamiento

📘 El entregable de una migración no es "el mismo código en otro framework". Es **un servicio que**  
**responde lo mismo** a quien ya lo consume. El código es el medio.

De ahí se deriva el orden de las fuentes de verdad, y es importante respetarlo:

| Orden | Fuente | Por qué |
| --- | --- | --- |
| 1   | **Ejecutar el legado** | Es lo único que dice qué hace de verdad, hoy, con los datos reales |
| 2   | **Leer su código** | Explica el porqué y revela las ramas que los datos de prueba no alcanzan |
| 3   | La documentación existente | Suele describir lo que se quiso hacer, no lo que quedó |
| —   | **El nombre de las cosas** | ❌ Nunca |

🧪 El último renglón no es retórico. En el piloto, un archivo con extensión `.ppk` —convención de una  
herramienta concreta— se cargaba en realidad con el lector de **otro formato**. Portarlo guiándose por  
la extensión producía un fallo al cargar un archivo que hoy funciona. Lo delató leer el código tres  
líneas más abajo.

**Regla:** ante cualquier discrepancia entre cómo se llama algo y qué hace, gana lo que hace.

---

## 6.2 Caracterizar antes de portar

Antes de escribir la primera línea del servicio nuevo, **capturar la salida del legado** ejecutándolo  
contra una base conocida.

Esa captura es la especificación. No un documento: un archivo con respuestas reales.

### Cómo

1. Un arnés mínimo que invoque cada operación del legado y guarde la respuesta tal cual.
2. Ejecutarlo contra la base de prueba, con todos los códigos o identificadores disponibles.
3. Versionar **el arnés**, no la captura: la captura puede llevar datos reales.

### Por qué no basta con leer el código

🧪 En el piloto, varias operaciones de consulta se derivaron de la captura y no de la lectura. Lo que  
el código sugería y lo que el servicio respondía no coincidían, por tres motivos que se repiten:

- **Código muerto que parece vivo.** Una rama que nunca se ejecuta porque la consulta que la  
  alimentaba está comentada. Leyéndola, se porta una lógica que en producción nunca corrió.
- **Capturas de excepción amplias** que convierten un fallo en una respuesta normal. El código dice  
  que calcula algo; en ejecución devuelve vacío.
- **Valores por defecto de configuración** que ya no existen en el runtime destino.

⚖️ **Decisión:** si la captura y el código se contradicen, **manda la captura**, y la contradicción  
se documenta. Es lo que los consumidores reciben hoy.

---

## 6.3 El comparador: la práctica que más devuelve

📘 Levantar **los dos servicios a la vez**, apuntando a la misma base, e invocar cada operación en  
ambos comparando respuesta contra respuesta.

Es la inversión de mayor retorno de toda la migración. En el piloto costó alrededor de un día y  
encontró diferencias que ninguna prueba unitaria habría detectado, porque las pruebas unitarias  
comprueban lo que alguien pensó comprobar.

### Dos reglas que cuestan tiempo aprender

**Los dos vivos, no contra una captura guardada.** 🔇 Una captura envejece: la base cambia, se agregan  
registros, y el comparador empieza a reportar diferencias que no existen. En el piloto, una corrida  
contra la captura reportó 2 diferencias y 36 coincidencias; contra el servicio vivo, 42 coincidencias  
y 0 diferencias. **Las diferencias eran de la captura, no del código.** Si se ofrecen los dos modos,  
dejar clarísimo cuál verifica de verdad.

**Comparar también el transporte.** Invocar el gestor del legado directamente salta la serialización,  
las cabeceras y el formato del sobre. Comparar los dos servicios **por su protocolo real** ejercita lo  
que el consumidor realmente recibe.

### Qué hace falta

- Un modo de ejecución sin interacción, que imprima un resumen y deje un informe con los valores.
- Un conteo explícito: coincidencias, diferencias, omitidas. Las omitidas importan: una operación que  
  no se comparó no está verificada, aunque el resumen salga en verde.
- El informe **no se versiona**: lleva datos reales.

---

## 6.4 Las desviaciones deliberadas

Toda migración encuentra defectos en el legado. La decisión no es técnica:

📘 **Por defecto se conserva el defecto.** Alguien puede depender de él, y una migración no es el  
momento de descubrir quién.

Se corrige solo cuando el defecto produce pérdida de datos o un riesgo de seguridad, y entonces se  
anota como cambio incompatible.

### Cómo se documenta una desviación

Tres cosas, siempre las tres:

1. **Un comentario en el punto exacto** donde el código se aparta, con qué hacía el legado, qué hace  
  ahora y por qué.
2. **Una prueba** que fije la nueva conducta y cite el origen.
3. **Una línea en el documento de equivalencia** de esa migración, para que exista fuera del código.

🧪 Ejemplos reales, generalizados — todos salieron de leer el legado línea a línea, ninguno de las  
pruebas:

| Lo que trae el legado | Qué hacer |
| --- | --- |
| Dos mensajes distintos según qué falle, que alguien unificó al portar | Conservar los dos: unificarlos reporta un fallo como si fuera otro |
| Un espacio doble antes de los dos puntos en un mensaje | Conservarlo. Es texto que el consumidor recibe |
| Un código de resultado que invita a reintentar una operación ya aplicada | ⚖️ Caso de corregir: el reintento duplica datos |
| Mensajes asimétricos entre operaciones hermanas | Conservar la asimetría, y anotarla para que nadie la "arregle" después |

---

## 6.5 Los fallos silenciosos son parte del contrato

🔇 El patrón más peligroso del código heredado: **un error que no produce error**.

Las dos formas que aparecen una y otra vez:

```
catch (...) { return entrada; }        // devuelve lo que recibió, como si hubiera funcionado
if (!existe(archivo)) { usarOtraVia(); } // cae a un camino alterno sin avisar
```

La primera convierte una clave incorrecta en "descifrado correcto". La segunda convierte una ruta mal  
escrita en "esta conexión usa otro método".

📘 **Se conservan** —los consumidores cuentan con ellos— **y se marcan en el código** con una nota  
visible, para que quien lea después sepa que el silencio es deliberado y no un descuido.

Y se registran como riesgo: son candidatos a corregir en una fase posterior, con aviso.

### El filtro de excepciones también miente

🧪 Un detalle que cuesta encontrar: al portar un `catch` hay que comprobar **qué tipos atrapa de**  
**verdad en el runtime nuevo**. Una librería de terceros puede lanzar su propia jerarquía de  
excepciones que **no hereda** de la del framework. Atrapar solo la del framework deja escapar el  
fallo, y un valor que el legado devolvía sin más revienta.

En el piloto esto se encontró comparando contra la implementación de otro equipo, no con pruebas.

---

## 6.6 Lo que el compilador no avisa

🧪 Hay API que **compilan sin advertencia y fallan en ejecución** en el runtime destino. Son el origen  
más común de un bloqueante tardío.

| Síntoma | Qué ocurre |
| --- | --- |
| Un algoritmo de cifrado con parámetros fuera del rango soportado | Compila; lanza al instanciarlo, porque el runtime delega en el proveedor del sistema |
| Lectura de configuración propia del framework anterior | El tipo no existe o devuelve nulo; falla al primer uso |
| Un cliente de protocolo marcado obsoleto | La sugerencia del aviso **no sirve** para ese protocolo |

📘 **Validar las librerías de terceros y de cifrado contra el runtime destino antes de estimar**, no  
durante la implementación. Un _spike_ de dos horas evita descubrir en la semana seis que una  
dependencia no tiene reemplazo.

⚖️ Y guardar ese spike: si vive en una carpeta temporal, se pierde, y la siguiente migración vuelve a  
preguntárselo.

---

## 6.7 Enumerar lo que los datos de prueba NO ejercitan

Esta es la que más se olvida, y la que convierte un "todo en verde" en una falsa tranquilidad.

📘 Al terminar el inventario, **construir la matriz de funcionalidades contra los datos disponibles** y  
escribir explícitamente las casillas vacías.

Ejemplo del piloto, con nueve registros de prueba:

| Funcionalidad | Registros que la ejercitan |
| --- | --- |
| Compresión | 6 de 9 |
| Cifrado de archivos | **0** |
| Copia de respaldo | **0** |
| Modo binario | **0** |
| Un protocolo de los dos soportados | **0** |
| Autenticación por clave | **0** |

Cinco de seis caminos **no se pueden verificar con datos reales**. Eso no se arregla escribiendo más  
pruebas unitarias: se arregla sabiéndolo, diciéndolo en el informe, y consiguiendo datos o un ambiente  
que los ejercite.

🧪 En el piloto, dos defectos reales aparecieron justamente en caminos de cobertura cero, encontrados  
leyendo el legado, no ejecutándolo.

---

## 6.8 El estado compartido no aparece en las pruebas

🔇 Un recurso mutable guardado en un campo estático —un contexto de base de datos, una conexión, un  
cliente— funciona perfectamente en desarrollo y falla **de forma intermitente** bajo carga, con un  
mensaje que no apunta a la causa.

Las pruebas no lo detectan: corren con una petición a la vez.

📘 **Comprobación obligatoria al portar**, y también sobre el legado antes de migrarlo:

```bash
# Campos estáticos que retienen algo vivo. Las constantes no cuentan.
grep -rn "static readonly\|private static" --include=*.cs src/ \
  | grep -viE "const |static class|static [A-Za-z<>]+ [A-Z][a-zA-Z]*\("
```

Lo que se busca: contextos de datos, conexiones, clientes de protocolo, cachés escribibles. Lo que es  
inofensivo: constantes, cadenas, expresiones regulares compiladas, fábricas sin estado.

⚖️ En la arquitectura destino esto se evita por diseño: todos los adapters se registran con ciclo de  
vida por petición. Conviene decirlo en el informe, porque es un beneficio concreto de la migración y  
no solo una preferencia de estilo.

---

## 6.9 El servicio tiene que arrancar

📘 **La configuración que solo necesita una parte del servicio no puede impedir que arranque.**

Es fácil equivocarse: exigir una clave al **registrar** los componentes hace que falte un valor y el  
proceso muera antes de escuchar, tumbando también las operaciones que no la necesitan.

| Dónde se exige | Qué pasa si falta |
| --- | --- |
| Al registrar | ❌ El servicio entero no levanta |
| Al construir el componente que la usa | ✅ Levanta; falla solo la operación que la necesita, con un mensaje que dice qué falta |

🧪 Comprobado al provocarlo: hacer obligatorias dos claves al registrar dejó el servicio sin arrancar,  
incluidas las consultas que no usaban ninguna de las dos.

La otra mitad de la regla: **la configuración se enlaza en un solo lugar**, no se lee dispersa por el  
código.

### Y tiene que decir qué es

📘 Exponer **la versión y el commit** del compilado que está corriendo. Sin eso, saber qué hay  
desplegado en cada ambiente obliga a mirar fechas de archivos o a confiar en una bitácora que nadie  
mantiene.

La versión la calcula el pipeline; basta con publicarla.

---

## 6.10 Lo que la migración debe dejar escrito

Una migración termina cuando existe esto, no cuando el código compila:

| Artefacto | Para qué |
| --- | --- |
| **Inventario de operaciones** del legado, con su equivalente y su estado | Saber qué falta |
| **Matriz de cobertura** con las casillas vacías explícitas | Saber qué no está verificado |
| **Lista de desviaciones deliberadas**, cada una con su motivo | Que nadie las "corrija" |
| **Lista de fallos silenciosos conservados** | Candidatos a corregir después, con aviso |
| **El arnés y el comparador**, versionados y con instrucciones | Que la siguiente persona pueda repetir la verificación |
| **Los spikes de viabilidad** | Que la siguiente migración no vuelva a preguntárselo |
| **Bloqueantes abiertos**, con qué se necesita para cerrarlos y de quién | Que no se pierdan al cambiar de fase |

---

## Resultado esperado de este capítulo

- Una captura del comportamiento del legado, obtenida ejecutándolo.
- Un comparador que corra los dos servicios vivos y reporte coincidencias, diferencias y omitidas.
- Cada desviación del legado documentada en el código, en una prueba y en el documento de  
  equivalencia.
- La matriz de cobertura con sus casillas vacías escritas.
- El servicio arranca sin la configuración que no necesita para arrancar, e informa su versión.

---

## Para un agente que migre otra aplicación

Este capítulo es autocontenido a propósito: aplica sin conocer la aplicación piloto. El orden de  
trabajo es el de la guía —capítulos 1 a 5 para montar, este para portar— y las reglas de aquí se  
aplican en cada rebanada, no al final.

Dos advertencias sobre cómo usarlo:

- **Las cifras de los ejemplos son del piloto.** Sirven para mostrar la forma del problema, no como  
  valor esperado. La matriz de cobertura de otra aplicación será distinta; lo que se replica es  
  construirla.
- **Ninguna regla de aquí sustituye a leer el legado.** El comparador verifica lo que los datos  
  alcanzan; los caminos de cobertura cero solo se descubren leyendo.