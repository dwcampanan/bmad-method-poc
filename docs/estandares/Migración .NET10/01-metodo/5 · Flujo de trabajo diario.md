# 5 · Flujo de trabajo diario

# 5 · Flujo de trabajo diario

Cómo se trabaja cada tarea una vez que el esqueleto y el pipeline están en pie.

---

## 5.1 El ciclo de una tarea

```bash
# 1. Partir siempre de develop actualizado
git checkout develop
git pull

# 2. Rama por tarea (el nombre debe cumplir el patrón configurado)
git checkout -b feature/subir-archivo-usecase

# 3. Trabajar, con commits pequeños y mensajes que digan el porqué
git add .
git commit -m "SubirArchivoUseCase: orquestación sin dependencia de FTP/SFTP concreto"

# 4. Verificar en local ANTES de subir
dotnet build
dotnet test

# 5. Subir y abrir el Pull Request hacia develop
git push -u origin feature/subir-archivo-usecase
```

En Azure DevOps: **Repos → Pull requests → New pull request** (`feature/…` → `develop`), vinculando el work  
item de la tarea.

> **Vincular el work item** hace que el PR quede trazable contra el cronograma. Si activaste  
> _"Check for linked work items"_ en las políticas, es obligatorio.

## 5.2 Qué versión produce tu rama

Sin crear ningún tag, el pipeline calcula automáticamente:

| Rama | Versión |
| --- | --- |
| `feature/<nombre>` | `4.1.0-<nombre>.N` (nota el MINOR, ver versionamiento §5) |
| `develop` | `4.0.0-alpha.N` |
| `release/4.0.0` | `4.0.0-beta.N` |
| `main` sin tag | `4.0.0-N` |
| `main` con tag `4.0.0` | `4.0.0` |

El sufijo **es** la declaración de que no está liberado. Detalle completo en  
[versionamiento](../02-estandares/versionamiento.md).

### Verificar la versión antes de pushear

```bash
dotnet tool install --global GitVersion.Tool --version 6.3.*
dotnet-gitversion <ruta-del-repo>
```

Devuelve el JSON completo de variables. Útil cuando algo no calza con lo esperado.

## 5.3 Cortar una entrega

```bash
# La versión COMPLETA en el nombre — release/4.0, con dos componentes, no se reconoce
git checkout -b release/4.0.0 develop
git push -u origin release/4.0.0
```

A partir de ahí la rama produce `4.0.0-beta.N`. Se estabiliza ahí (solo correcciones, no funcionalidad nueva),  
y cuando pasa certificación:

```bash
# Merge a main vía PR (2 revisores), y recién entonces:
git tag 4.0.0
git push origin 4.0.0
```

**El tag es lo que convierte la release candidate en release.** Después de la primera liberación, retira  
`next-version` de `GitVersion.yml`: GitVersion ya calcula desde tags reales.

## 5.4 Corrección urgente en producción

```bash
git checkout -b hotfix/4.0.1 main     # nace de main, no de develop
# ... corregir ...
git push -u origin hotfix/4.0.1
```

Produce `4.0.1-beta.N`. Al terminar, merge **a** `main` **y también a** `develop`, para que la corrección no se  
pierda en la siguiente entrega.

---

## 5.5 Buenas prácticas de commits

Este trabajo lo va a leer alguien dentro de seis meses intentando entender por qué algo está así.

- **Un commit, un cambio con sentido propio.** No mezcles el port de una clase con el ajuste de un pipeline.
- **El mensaje explica el porqué, no el qué.** El diff ya dice qué cambió.
- **No commitees pasos intermedios de tu propio proceso.** Si tuviste que corregir tres veces la misma  
  configuración hasta que funcionó, eso es un commit, no tres.
- **Nada de credenciales, cadenas de conexión ni claves.** Revisa `git status` antes de un `git add`  
  amplio.

## 5.6 Antes de pedir revisión

- [ ] dotnet build sin advertencias
- [ ] dotnet test todo verde, incluidas las reglas de arquitectura
- [ ] El PR está vinculado a su work item
- [ ] La rama cumple el patrón de nombres
- [ ] Los archivos nuevos están en la capa correcta (no metiste infraestructura en Core)

## 5.7 El PR de principio a fin

### Quién revisa y qué mira

La revisión no es "leer el diff por encima". El revisor confirma:

1. **La capa correcta** — que nada de infraestructura se filtró a `Core` (la prueba de arquitectura  
  lo detecta, pero conviene verlo antes de que falle el build)
2. **Que los puertos sigan siendo puertos** — interfaces en `Core/Abstractions`, implementaciones afuera
3. **Que haya pruebas del comportamiento nuevo**, no solo que compile
4. **Que el build de validación esté verde** — si está rojo, la revisión ni empieza

### Qué NO debe hacer el revisor

No aprobar su propio código. Si el autor y el revisor son la misma persona, no hubo revisión — por eso  
la política _"Prohibit the most recent pusher from approving their own changes"_ (§3.4) existe.

### Completar el PR

En **Complete** de Azure DevOps, la configuración importa:

| Opción | Qué usar | Por qué |
| --- | --- | --- |
| **Merge type** | **Squash commit** para `feature/*` → `develop` | Deja `develop` con **un commit por tarea**, legible y trazable contra el work item. Los commits intermedios de tu proceso no aportan a nadie en seis meses |
|     | **Merge (no fast-forward)** para `release/*` y `hotfix/*` → `main` | Ahí sí interesa preservar el histórico de la estabilización, y el commit de merge es lo que se taggea |
| **Delete source branch** | ✅ **Siempre marcado** | Ver abajo |
| **Complete linked work items** | ✅ Marcado | Cierra la tarea del cronograma automáticamente |

### Sí, borra la rama

Las ramas `feature/*` son **efímeras por diseño** — solo `main` y `develop` son permanentes (§3.3).  
Dejarlas vivas "como ejemplo" o "por si acaso" llena el repo de ramas muertas que nadie sabe si  
están integradas o no.

**Lo que queda como registro durable es el PR**, no la rama: Azure DevOps conserva el diff completo,  
los comentarios, quién aprobó y cuándo, incluso después de borrar la rama. Si necesitas mostrarle a  
alguien cómo se integró algo, le compartes el PR.

Y si más adelante hiciera falta recuperar el trabajo original sin squash, el commit sigue alcanzable  
por su SHA — borrar la rama borra la _etiqueta_, no los commits.

---

**Anterior:** [4 · Ejecución paso a paso](04-ejecucion-paso-a-paso.md) ·  
**Volver al** [índice](../README.md)