# Convención de títulos de PR y mensajes de commit

# Convención de títulos de PR y mensajes de commit

> **Estado: PROPUESTA** — para discutir en reunión de equipo (03-09-2026). No adoptada todavía.

## Por qué importa más de lo que parece

La estrategia de merge acordada es **squash** para `feature/*` → `develop`. Eso significa que  
**el título del PR se convierte en el commit que queda en** `develop` — no es una etiqueta que se  
descarta al fusionar, es el historial del proyecto.

Sin convención, `develop` termina con una mezcla de _"cambios varios"_, _"fix"_, _"ajustes pedidos por  
Juan"_ y _"WIP"_. Con convención, el `git log` de `develop` se lee como el registro de lo que se hizo.

## Situación actual

La KB (`kb-azure-devops-logiciel`) **no define** convención de títulos de PR, mensajes de commit ni  
etiquetas. No hay estándar interno que respetar, así que se puede adoptar uno.

## Propuesta: Conventional Commits para el título del PR

Estándar público y ampliamente adoptado ([conventionalcommits.org](https://www.conventionalcommits.org/es/)),  
así que quien entre nuevo al equipo probablemente ya lo conoce.

```
<tipo>(<alcance opcional>): <descripción en imperativo>
```

### Tipos

| Tipo | Cuándo |
| --- | --- |
| `feat` | Funcionalidad nueva |
| `fix` | Corrección de un defecto |
| `refactor` | Cambio interno sin alterar comportamiento |
| `test` | Solo pruebas |
| `docs` | Solo documentación |
| `build` | Dependencias, empaquetado, `Directory.Build.props` |
| `ci` | Pipelines, agentes, políticas de rama |
| `chore` | Mantenimiento que no entra en las anteriores |

### Alcance sugerido para este portafolio

La capa o componente: `core`, `infrastructure`, `api`, `pipeline`, `docs`.

### Ruptura de contrato

Un `!` antes de los dos puntos marca que **rompe compatibilidad**:

```
feat(api)!: reemplazar contrato SOAP por REST/JSON
```

Esto importa concretamente aquí: hay dos rupturas en el horizonte — el corte SOAP → REST, y cualquier  
cambio a la firma pública de `LogiFTP.Bll`, que consumen **4 aplicaciones externas**.

### Ejemplos con los PRs reales de este proyecto

```
feat(core): agregar Contracts y los 8 puertos del esqueleto de arquitectura
ci(pipeline): endurecer analisis de calidad y seguridad
fix(pipeline): corregir ruta de busqueda de los resultados de pruebas
docs: documentar prerrequisitos reales del agente self-hosted
```

## Propuesta sobre etiquetas: ninguna

**Recomendación: no adoptar etiquetas.** Se evaluó `breaking-change` y no se sostiene:

1. **El** `!` **del título ya lo marca**, y queda en el **historial de git**. Las etiquetas de PR de Azure  
  DevOps viven solo en el registro del PR y no viajan al historial.
2. **Depende de que alguien se acuerde de ponerla.** Una etiqueta olvidada es peor que no tenerla:  
  genera confianza falsa — _"no tiene la etiqueta, entonces no rompió nada"_ cuando simplemente nadie  
  la puso.
3. **El caso de uso que la justificaba casi no ocurre.** Cuando hace falta saber qué rompió  
  compatibilidad, nadie revisa la lista de PRs: se va a las notas de liberación, los tags o el  
  historial. Y ahí `git log --grep="!:"` funciona sin depender de la memoria de nadie.

Además, lo que se suele etiquetar ya está implícito en otro lado: el nombre de la rama dice el tipo, y  
el work item vinculado dice a qué corresponde.

Si en el futuro aparece un filtrado que se necesite de verdad y no se pueda resolver con el historial,  
ahí se agrega **esa** etiqueta, con ese motivo concreto.

## Beneficio adicional a evaluar después

GitVersion — que ya usan — puede leer los mensajes de commit para decidir el incremento de versión.  
Con esta convención adoptada, un `feat` podría subir MINOR y un `fix` el PATCH automáticamente, en vez  
de depender del nombre de la rama. **No evaluarlo ahora**: tiene sentido revisarlo después de la primera  
liberación real, cuando `next-version` se retire y GitVersion calcule desde tags.

## Lo que NO cambia

Las buenas prácticas de commits de [5.5](../01-metodo/05-flujo-de-trabajo-diario.md#55-buenas-pr%C3%A1cticas-de-commits)  
siguen vigentes y son complementarias: esta convención aporta el **prefijo legible por máquina**,  
mientras que 5.5 aporta el **porqué legible por humanos** en el cuerpo del mensaje.

---

## Decisión pendiente

- [ ] ¿Se adopta Conventional Commits para títulos de PR?
- [ ] ¿Aplica a todo el portafolio o solo a los proyectos migrados a .NET 10?

_(La pregunta de etiquetas quedó resuelta al analizarla: no se adoptan. Ver la sección de arriba.)_