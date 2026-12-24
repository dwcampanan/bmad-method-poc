# Pasarela de documentación hacia Docmost — diseño

# Pasarela de documentación hacia Docmost — diseño

**Estado:** 📋 Propuesta · **Fecha:** 26-10-2026

Un servicio propio que permite a un agente crear y actualizar documentos en Docmost bajo demanda,  
**sin recompilar Docmost, sin licencia Enterprise y sin que el servicio tenga más privilegios que  
quien lo llama**.

> Convenciones: 📘 normativo · 🧪 verificado ejecutando · ⚖️ decisión propia · 🔇 falla sin error visible

---

## 1 · Por qué hace falta

La API REST de Docmost es **función de pago**: su documentación dice _"The API is an enterprise  
feature"_ y exige licencia activa. La instalación es **Community autohospedada**, así que esa vía  
está cerrada.

Las alternativas y su veredicto:

| Opción | Veredicto |
| --- | --- |
| Escribir directo en la base de datos | ❌ Reimplementar a mano nodos del editor, índice de búsqueda, permisos y árbol. Se rompe en cada actualización |
| Activar la API saltando la comprobación de licencia | ❌ Prohibido por la licencia Enterprise |
| Un script que llame al núcleo como el cliente web | ⚠️ Sirve para una carga puntual; no para un flujo permanente |
| **Una pasarela propia delante de Docmost** | ✅ **Elegida** |

⚖️ La pasarela es un **adapter sobre una dependencia inestable**: el mismo patrón que la arquitectura  
de referencia aplica a cualquier sistema externo. Si Docmost cambia su contrato interno, cambia un  
archivo y el contrato que ve el agente no se mueve.

---

## 2 · El principio que lo gobierna

📘 **La pasarela no decide permisos: los delega.**

Actúa con la sesión del usuario que llama, y Docmost aplica sus permisos como siempre. La  
consecuencia es la que importa: **un error en nuestro código no puede conceder acceso que el usuario  
no tuviera**, porque no hay ninguna decisión de autorización que equivocar.

El diseño opuesto —una cuenta de servicio con permisos amplios más comprobaciones propias— convierte  
cada defecto en una escalada de privilegios. **Queda descartado explícitamente.**

> Si la pasarela necesita credenciales propias para funcionar, el diseño está mal.

---

## 3 · Lo que se midió

🧪 Verificado el 26-10-2026 contra `docmost/docmost:latest` levantado localmente, con dos usuarios y  
un espacio privado.

| Comprobación | Resultado |
| --- | --- |
| Un usuario ve espacios a los que no tiene acceso | ✅ No — ni aparecen en su listado |
| Un usuario escribe en un espacio ajeno | ✅ Rechazado con **404**, que no filtra ni la existencia |
| Cerrar sesión revoca del lado del servidor | ✅ Sí, 401 inmediato |
| Desactivar al usuario invalida su sesión | ✅ Sí, 401 inmediato |
| Cambiar la contraseña invalida las **otras** sesiones | ✅ Sí; solo sobrevive la que hizo el cambio |
| `pages/create` acepta Markdown | ✅ Con `format: "markdown"`; Docmost lo convierte él mismo |
| Duración de la sesión | 90 días por defecto (`JWT_TOKEN_EXPIRES_IN`) |
| Límite de intentos en el login | ✅ Presente en el controlador de autenticación |

**Consecuencia de diseño:** la pasarela **no necesita caducidad propia ni comprobar periódicamente  
que el usuario siga activo**. Docmost ya revoca por sí mismo, y el token muere con la sesión que  
envuelve. Eso es exactamente lo que se quiere.

---

## 4 · Arquitectura

Tres proyectos, según el estándar de la casa.

```
Pasarela.Core             Contratos, el puerto IRepositorioDocumentos y los casos de uso
Pasarela.Infrastructure   Adapter de Docmost · almacén de tokens · cifrado
Pasarela.Api              Endpoints y composition root
```

**El contrato interno de Docmost vive en un solo archivo**: el adapter. Es la pieza que se espera  
tener que ajustar entre versiones, y está aislada a propósito.

---

## 5 · Superficie

Mínima a propósito: superficie pequeña, brecha pequeña.

| Operación | Para qué |
| --- | --- |
| `POST /documents` | Crear o actualizar por ruta (_upsert_) |
| `GET /documents/{ruta}` | Leer lo publicado |
| `POST /tokens` | Dar de alta un token propio |
| `GET /tokens` | Listar los míos: nombre, creado, último uso. **Nunca el valor** |
| `DELETE /tokens/{id}` | Revocar |

Las tres de tokens exigen **sesión interactiva**: 📘 un token no puede crear otros tokens. Sin esa  
regla, un token filtrado se vuelve permanente.

---

## 6 · Modelo de datos

`tokens`

| Campo | Nota |
| --- | --- |
| `id`, `nombre`, `creado`, `expira`, `ultimo_uso` | Para que el usuario administre los suyos |
| `usuario_docmost_id` | De quién es |
| `hash_token` | 📘 **Solo el hash.** El valor se muestra una vez y no se guarda |
| `sesion_cifrada` | La sesión de Docmost, cifrada en reposo |

`documentos` — el mapa entre la bóveda y Docmost

| Campo | Nota |
| --- | --- |
| `ruta` | Clave. El título **no** sirve: cambia |
| `space_id`, `page_id` | Lo que devolvió Docmost |
| `hash_contenido` | Permite no reescribir lo que no cambió |

**Nunca se guardan:** contraseñas, el token en claro, ni el contenido de las páginas.

---

## 7 · Los dos flujos

### Alta de un token

⚖️ **No se pide la contraseña: se pide la sesión.** El usuario copia su propia cookie `authToken`  
desde el navegador y la pega una sola vez.

Por qué: en Community no hay MFA ni SSO —son módulos Enterprise—, así que **la contraseña es la  
credencial completa**. Pedirla entrena a la gente a escribirla en otras aplicaciones y convierte a la  
pasarela en un objetivo. Con la sesión, la pasarela **nunca ve una contraseña**, y lo que guarda es  
revocable.

Costo: abrir las herramientas del navegador una vez. Si más adelante incomoda, agregar el login por  
contraseña es un añadido, no un rediseño.

### Publicación

```
Agente → Authorization: Bearer <token>
       → se busca por hash y se descifra la sesión
       → se llama a Docmost CON esa sesión, con format: "markdown"
       → Docmost aplica los permisos del usuario y convierte el contenido
```

Si el usuario no tiene acceso, Docmost responde 404 y la pasarela lo reenvía tal cual.

---

## 8 · Riesgos aceptados

| Riesgo | Por qué se acepta | Qué lo acota |
| --- | --- | --- |
| El token equivale a la sesión del usuario mientras viva | Es inherente a cualquier token personal | Vencimiento corto por defecto, revocación, registro de último uso |
| La clave de cifrado es el secreto crítico | Hace falta para guardar sesiones | Fuera de la base, en el almacén de secretos, con rotación |
| El contrato interno de Docmost no está documentado | Es el precio de no pagar la licencia | Aislado en un archivo. Si cambia, **falla con error claro**: no se degrada en silencio |

🔇 Lo que **no** es un riesgo aceptado: que la pasarela pueda corromper datos. No escribe en la base  
de Docmost; todo pasa por su capa de servicios.

---

## 9 · Fuera de alcance

- Sincronización en ambos sentidos. Es publicación, no sincronización.
- Adjuntos e imágenes en la primera versión.
- Resolución de conflictos: ⚖️ **gana quien escribe último**. Para documentos sueltos bajo demanda  
  es aceptable; si esto creciera a publicar la bóveda entera, hay que revisarlo.

---

## 10 · Antes de construir

- [ ] Confirmar que pages/update se comporta como pages/create — se asumió, no se verificó
- [ ] Decidir dónde se despliega y cómo alcanza a Docmost
- [ ] Confirmar el vencimiento por defecto de los tokens: se propone 30 días, no los 90 de lasesión
- [ ] Revisión de seguridad por quien corresponda: este documento es un análisis técnico, no unaaprobación

---

## Lo que este diseño deliberadamente no hace

No implementa autenticación propia de usuarios, ni autorización, ni caducidad de sesiones, ni  
conversión de formato. **Todo eso ya existe en Docmost y está verificado que funciona.** Cada pieza  
que no se reimplementa es una pieza que no puede tener un defecto.