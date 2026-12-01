# 0 · Empezar aquí

# 0 · Empezar aquí

**No leas todo.** Esta documentación son casi 20.000 palabras: hora y media de lectura seguida. Nadie  
la lee así, y no hace falta.

Esta página dice qué leer, cuándo, y qué puedes saltarte hasta que lo necesites.

---

## En 14 minutos puedes empezar a trabajar

Tres lecturas, en este orden:

| #   | Documento | Qué te deja | Minutos |
| --- | --- | --- | --- |
| 1   | Esta página | El mapa: qué existe y dónde está cada cosa | 5   |
| 2   | [Arquitectura destino](01-metodo/02-arquitectura-destino.md) | Dónde va cada pieza de código y por qué | 4   |
| 3   | [Flujo de trabajo diario](01-metodo/05-flujo-de-trabajo-diario.md) | Cómo se trabaja una tarea, de la rama al PR | 5   |

Con eso puedes tomar una tarea. El resto se lee **cuando aparece la necesidad**, no antes.

---

## Hay dos clases de documento, y se usan distinto

### 📍 La ruta — se lee una vez, en orden

Seis capítulos que siguen el trabajo de principio a fin. Son **42 minutos** en total, pero no se leen  
de corrido: cada uno se lee **cuando llegas a ese momento**.

| Capítulo | Cuándo te toca | Minutos |
| --- | --- | --- |
| [1 · Diagnóstico y alcance](01-metodo/01-diagnostico-y-alcance.md) | Antes de estimar nada | 4   |
| [2 · Arquitectura destino](01-metodo/02-arquitectura-destino.md) | Antes de escribir la primera clase | 4   |
| [3 · Proyecto en Azure DevOps](01-metodo/03-montar-el-proyecto.md) | Solo quien monta el proyecto, **una vez** | 13  |
| [4 · Ejecución paso a paso](01-metodo/04-ejecucion-paso-a-paso.md) | Al crear la solución | 5   |
| [5 · Flujo de trabajo diario](01-metodo/05-flujo-de-trabajo-diario.md) | Antes de tu primera tarea | 5   |
| [6 · Portar el comportamiento](01-metodo/06-portar-el-comportamiento.md) | Antes de portar la primera operación | 11  |

> El capítulo 3 es el más largo y el que **menos gente necesita**: lo lee quien crea el proyecto y el  
> pipeline. Si te incorporas a una migración ya montada, sáltatelo.

### 📚 La referencia — se consulta, no se lee

Documentos que responden preguntas concretas. **Nunca los leas por adelantado**: la tabla de abajo  
te lleva directo al que toca.

Van en tres carpetas, y la diferencia importa:

|     | Qué es | Peso |
| --- | --- | --- |
| `02-estandares/` | 📘 **Normativo.** Se cumple | Obliga |
| `03-propuestas/` | 📋 Escrito, **no acordado** todavía | No obliga |
| `05-referencia/` | Glosario y los PDF de arquitectura | Se busca |

---

## Las preguntas que te vas a hacer, y dónde está la respuesta

| Cuando te preguntes… | Ve a |
| --- | --- |
| ¿Qué número de versión sale de mi rama? ¿Por qué no es el que esperaba? | [Versionamiento](02-estandares/versionamiento.md) |
| El pipeline está en rojo y no cambié código | [Mínimo de calidad](02-estandares/minimo-de-calidad.md) — qué bloquea y por qué |
| ¿Cómo corro el análisis sin esperar al pipeline? | [Análisis de código](02-estandares/analisis-de-codigo.md) |
| ¿Qué pruebas tengo que escribir y cuáles bloquean el merge? | [Esquema de pruebas](03-propuestas/esquema-de-pruebas.md) |
| ¿Cómo titulo el PR? ¿Y el commit? | [Convención de commits y PR](03-propuestas/convencion-de-commits-y-pr.md) |
| ¿Dónde pongo una clave o una cadena de conexión? | [Componente de secretos](03-propuestas/componente-de-secretos.md) |
| ¿Qué significa esa palabra? | [Glosario](05-referencia/glosario.md) |
| ¿Cómo se estructura Core / Infrastructure / Api, al detalle? | [REF_Clean_Architecture](05-referencia/REF_Clean_Architecture_NET_logiciel.pdf) |

---

## La migración completa, en una página

Esto es todo el trabajo. Cada punto enlaza al capítulo que lo explica.

**Antes de estimar** → [cap. 1](01-metodo/01-diagnostico-y-alcance.md)

- [ ] Contar las operaciones reales del legado, contra el código y no contra la documentación
- [ ] Mapear quién lo consume y de qué depende
- [ ] Separar lo extraíble de lo que debe coexistir
- [ ] Validar las librerías de terceros contra el runtime destino — un spike de dos horas aquíevita un bloqueante en la semana seis

**Al montar** → [cap. 3](01-metodo/03-montar-el-proyecto.md) y [cap. 4](01-metodo/04-ejecucion-paso-a-paso.md)

- [ ] Proyecto, ramas y políticas
- [ ] Solución con los tres proyectos y las referencias en la dirección correcta
- [ ] Pipeline, con la versión calculada automáticamente
- [ ] La prueba de arquitectura que congela la regla de dependencia

**Antes de portar** → [cap. 6](01-metodo/06-portar-el-comportamiento.md)

- [ ] Capturar la salida del legado ejecutándolo, no leyéndolo
- [ ] Levantar el comparador: los dos servicios vivos contra la misma base
- [ ] Construir la matriz de cobertura y escribir las casillas vacías

**En cada tarea** → [cap. 5](01-metodo/05-flujo-de-trabajo-diario.md)

- [ ] Rama desde develop, commits pequeños, verificar en local antes de subir
- [ ] PR hacia develop con revisor
- [ ] Cada desviación del legado: comentada en el código, fijada en una prueba, anotada en eldocumento de equivalencia

**Antes de cerrar** → [cap. 6, sección 6.10](01-metodo/06-portar-el-comportamiento.md)

- [ ] Inventario de operaciones con su estado
- [ ] Lista de desviaciones y de fallos silenciosos conservados
- [ ] Arnés, comparador y spikes versionados
- [ ] Bloqueantes abiertos, con qué hace falta y de quién

---

## Lo que **no** necesitas el primer día

Para que no pierdas tiempo buscándolo:

- **El capítulo 3** si el proyecto ya existe
- **Versionamiento completo.** El número lo calcula el pipeline. Lee solo [qué versión produce tu   rama](01-metodo/05-flujo-de-trabajo-diario.md) y vuelve al documento largo cuando el número te sorprenda
- **Los dos PDF de referencia.** Son el estándar completo; los capítulos 2 y 6 ya traen lo aplicable
- **El esquema de pruebas** hasta que escribas tu primera prueba

---

## Si eres un agente

Esta documentación está pensada para que una migración se pueda repetir sin conocer las anteriores.

- **La ruta es el orden de trabajo**, capítulos 1 a 6. No es material de contexto: es el  
  procedimiento.
- **El capítulo 6 es el que importa** para portar con fidelidad, y es autocontenido.
- **Las cifras de los ejemplos vienen de una migración concreta.** Muestran la forma del problema, no  
  el valor esperado en otra aplicación.
- **La referencia se consulta por pregunta**, con la tabla de arriba. Cargarla entera gasta contexto  
  sin aportar.

---

## El estado de cada migración no está aquí, y es a propósito

Esta documentación es **cómo se hace**: las secciones 01, 02 y 04. Nada más.

Lo que lleva cada aplicación concreta —avance, bloqueantes, inventario— vive aparte, en  
`bitacoras/`, y **no forma parte de esta documentación**. Son bitácoras: avances fechados y  
cifras que envejecen. Si te incorporas a una migración en curso, tu equipo te dirá cuál es la tuya;  
pero no las leas para aprender el proceso, porque describen un caso, no el método.