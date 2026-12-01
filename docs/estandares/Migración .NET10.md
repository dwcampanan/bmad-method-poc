# Migración .NET10

# Migración a .NET 10 — Documentación

> **¿Primera vez aquí?** → [**Empezar aquí**](Migraci%C3%B3n%20.NET10/0%20%C2%B7%20Empezar%20aqu%C3%AD.md). Dice qué leer y cuándo.  
> Son **14 minutos** hasta poder tomar una tarea, no las dos horas que ocupa todo esto.

---

## Cómo está organizada

**Lo numerado es la documentación. Lo que no lleva número queda fuera.**

|     | Qué contiene | Cómo se usa |
| --- | --- | --- |
| [**00**](Migraci%C3%B3n%20.NET10/0%20%C2%B7%20Empezar%20aqu%C3%AD.md) | La puerta de entrada | Se lee primero |
| [**01 · Método**](Migraci%C3%B3n%20.NET10/01-metodo.md) | Cómo se migra, de principio a fin | **La ruta.** Cada capítulo, cuando llegas a ese momento |
| [**02 · Estándares**](Migraci%C3%B3n%20.NET10/02-estandares.md) | Lo que todo proyecto debe cumplir | **Se cumple.** Se consulta cuando aparece la duda |
| [**03 · Propuestas**](03-propuestas/) | Lo que aún no es norma | Se discute. **No obliga todavía** |
| [**04 · Servicios**](Migraci%C3%B3n%20.NET10/04-servicios.md) | Diseños de lo que se construye desde cero | Por servicio |
| [**05 · Referencia**](Migraci%C3%B3n%20.NET10/05-referencia.md) | Glosario y los estándares de arquitectura | Se busca, no se lee |
| `bitacoras/` | Estado de cada migración en curso | ⛔ **Fuera de la documentación** |

---

## 01 · Método

**Audiencia:** desarrolladores. **Aplica a:** cualquier aplicación del portafolio.

El proceso completo. Es replicable: donde hay algo específico de una aplicación concreta va marcado  
como ejemplo.

| Capítulo | Contenido | Min |
| --- | --- | --- |
| [1 · Diagnóstico y alcance](01-metodo/01-diagnostico-y-alcance.md) | Qué migrar, de qué depende, qué se extrae y qué debe coexistir | 4   |
| [2 · Arquitectura destino](01-metodo/02-arquitectura-destino.md) | Cómo se mapea el código anterior a Core / Infrastructure / Api | 4   |
| [3 · Montar el proyecto](01-metodo/03-montar-el-proyecto.md) | Proyecto, ramas, políticas y pipeline. **Solo quien lo monta** | 13  |
| [4 · Ejecución paso a paso](01-metodo/04-ejecucion-paso-a-paso.md) | Los comandos reales, del clone al primer PR | 5   |
| [5 · Flujo de trabajo diario](01-metodo/05-flujo-de-trabajo-diario.md) | Cómo se trabaja cada tarea | 5   |
| [6 · Portar el comportamiento](01-metodo/06-portar-el-comportamiento.md) | Caracterizar, comparar, documentar desviaciones y qué dejar escrito | 11  |

---

## 02 · Estándares

**Audiencia:** cualquiera que escriba código del portafolio. 📘 **Son normativos: se cumplen.**

| Documento | Responde a |
| --- | --- |
| [Mínimo de calidad exigible](02-estandares/minimo-de-calidad.md) | ¿Qué debe cumplir todo proyecto? ¿Qué bloquea el merge y qué solo informa? |
| [Versionamiento](02-estandares/versionamiento.md) | ¿Qué número lleva cada build? ¿Cuándo se crea un tag? ¿Por qué 4.0 y no 1.0? |
| [Análisis de calidad de código](02-estandares/analisis-de-codigo.md) | ¿Cómo se conecta el análisis a un proyecto nuevo? ¿Cómo se prueba sin esperar al pipeline? |

---

## 03 · Propuestas

📋 **Todavía no obligan.** Están escritas, falta acordarlas. Mientras sigan aquí son material de  
discusión: no las cites como si fueran norma.

| Documento | Propone |
| --- | --- |
| [Esquema de pruebas](03-propuestas/esquema-de-pruebas.md) | Seis niveles de prueba, cuáles bloquean el merge, y por qué caracterización y equivalencia no son lo mismo |
| [Convención de commits y PR](03-propuestas/convencion-de-commits-y-pr.md) | Cómo se titulan los PR, si con _squash_ ese título es el historial de `develop` |
| [Componente de secretos](03-propuestas/componente-de-secretos.md) | Cómo se guardan las claves si algunos servidores no tienen salida a internet. Vía paralela |

> Una propuesta que lleva meses sin resolverse **se aprueba o se retira**. Dejarla aquí  
> indefinidamente confunde a quien llega, porque no distingue la norma de la idea.

---

## 04 · Servicios propios

**Audiencia:** quien construye o revisa un servicio nuevo. No son migraciones: se construyen desde  
cero con el mismo estándar.

| Servicio | Estado |
| --- | --- |
| [Pasarela hacia Docmost](04-servicios/pasarela-docmost.md) | 📋 Propuesta — permite a un agente publicar documentación sin licencia de pago y sin privilegios propios |

---

## 05 · Referencia

Se busca, no se lee.

| Documento | Aporta |
| --- | --- |
| [Glosario](05-referencia/glosario.md) | Qué significa cada término. Los demás documentos enlazan aquí en vez de repetir la definición |
| [REF_Clean_Architecture_NET_logiciel](05-referencia/REF_Clean_Architecture_NET_logiciel.pdf) | Estructura Core / Infrastructure / Api, regla de dependencia, puertos y adapters |
| [REF_Observabilidad_NET_logiciel](05-referencia/REF_Observabilidad_NET_logiciel.pdf) | Serilog, OpenTelemetry, correlación por `trace.id` y `outcome` |

Los dos PDF son **copias sin modificar** de estándares que gestiona el equipo de arquitectura. Están  
aquí para que el árbol quede autocontenido; su contenido sigue siendo responsabilidad de ese equipo.

| Fuente | Estado en esta documentación |
| --- | --- |
| Clean Architecture | **Aplicado desde el día 1** — capítulos 2, 4 y 6 |
| Observabilidad | **Solo referenciado.** Se crea el stub desde ya; conectarlo se hace cuando el proyecto lo necesite |
| KB `kb-azure-devops-logiciel` | **Aplicado desde el día 1** — capítulo 3. No copiado a este árbol |

---

## `bitacoras/` — fuera de la documentación

⛔ Guarda el estado, los bloqueantes y el inventario de cada aplicación en curso.

**No se publica, no se entrega a quien se incorpora y no se lee para aprender el proceso.** Son  
avances fechados y cifras que envejecen: describen un caso, no el método. No lleva número  
precisamente para que eso quede claro.

| Aplicación | Estado |
| --- | --- |
| [LogiFTP](bitacoras/logiftp/README.md) | 🟡 En curso |

---

## Convenciones

- 📘 **Normativo** — respaldado por un estándar o documentación oficial
- 🧪 **Verificado** — comprobado ejecutando la herramienta; no está documentado en ninguna fuente
- ⚖️ **Decisión** — criterio propio ante alternativas válidas, con el porqué explícito
- 📋 **Propuesta** — escrito, no acordado todavía
- 🔇 — falla **sin producir error visible**