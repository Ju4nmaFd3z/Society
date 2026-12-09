# API propia

**Base:** `https://society-api-xi.vercel.app/api/v1` · JSON en camelCase · fechas ISO 8601 en UTC. El código está en [`Society-TypeScript/api`](https://github.com/Ju4nmaFd3z/Society-TypeScript/tree/main/api) y el contrato en [`Society-TypeScript/contrato/openapi.yaml`](https://github.com/Ju4nmaFd3z/Society-TypeScript/blob/main/contrato/openapi.yaml).

El contrato (v1.0.0) tiene todas las rutas de esta tabla, con sus parámetros, cuerpos, respuestas y errores. Cada operación lleva `x-estado: hecha` si ya está programada y desplegada, o `x-estado: pendiente` si solo está diseñada. Cualquier cambio en la API se hace antes en el contrato, en una pull request que revisan Android y Angular.

| Método y ruta | Pantallas | Devuelve |
|---|---|---|
| `GET /salud` | — | `{ok: true}`. Comprueba que la API está en marcha. **Hecha** |
| `POST /auth/registro` · `POST /auth/acceso` · `POST /auth/refresco` | S01A | `{accessToken, refreshToken, expiraEn}` · 401 · 409 (email ya registrado) · 429. **Hechas** |
| `POST /auth/salir` | S13 | 204. Cierra la sesión en Supabase Auth |
| `POST /auth/recuperar` [P1] | S01A | 202 siempre, exista o no la cuenta |
| `GET /perfil` | S13 | email y términos aceptados |
| `GET /restaurantes/mio` | Arranque, S01A | `{restaurante \| null, altaEstado, analisisEnCursoId?}`. `altaEstado`: `SIN_LOCAL` (aún no tiene local) o el `alta_estado` del local: `CREADO` · `ANALIZANDO` · `PENDIENTE_CONFIRMAR` · `COMPLETADA`. `analisisEnCursoId` solo aparece si hay un análisis `EN_COLA` o `EN_CURSO`. **Hecha** |
| `GET /places/search?q=&pageToken=` | S02 | `{resultados[], nextPageToken?}` (no se guarda). Cada resultado trae hasta 5 `fotos` `{name, atribuciones[]}` para el carrusel de la tarjeta. **Hecha** |
| `GET /places/photo?name=&maxWidthPx=` | S02 | `{photoUri}`. Los autores vienen en `fotos[].atribuciones` de la búsqueda. **Hecha** |
| `POST /restaurantes` | S02, S02M | 201 · 409 `DUPLICADO`. Desde Google lee los datos con Place Details; a mano, guarda los del formulario. **Hecha** |
| `POST /restaurantes/{id}/analisis` | S02, S02M, S03 | 202 `{analisisId}`. Crea el análisis con sus 5 pasos, lo encola como trabajo `ANALISIS` y pone el alta en `ANALIZANDO`; si ya hay uno sin terminar, devuelve ese. 404 si el local no es del usuario. **Hecha**; los pasos se programan en SOCIETY-68 y 69 |
| `GET /analisis/{id}` · `POST /analisis/{id}/cancelar` | S03 | estado, pasos y `tiempoRestanteSeg`. **Hecha** |
| `GET /restaurantes/{id}/ficha` · `PATCH /restaurantes/{id}/ficha` | S04, S07 | ficha con origen por campo y `version`. **Hecha** |
| `GET /restaurantes/{id}/resumen-google` | S04, S05 | valoración y reseñas en vivo. **Hecha** |
| `GET /restaurantes/{id}/oportunidades?estado=` · `GET /oportunidades/{id}` · `PATCH /oportunidades/{id}` | S05, S11 | oportunidades con señales, fuente y confianza; por defecto las `NUEVA` y `GUARDADA`. El PATCH solo admite `GUARDADA` o `DESCARTADA`, y da 409 si ya es `CONVERTIDA`. **Hecha** |
| `POST /campanas` · `GET /campanas` · `GET /campanas/{id}` | S11, S06, S12 | campaña + idea sugerida. Desde una oportunidad, 201; a medida [P1], 202 con el trabajo `PLAN_CAMPANA` |
| `GET /referencias-esteticas` · `POST /referencias-esteticas` | S05, S07 | primero las referencias propias y después el catálogo del equipo, con URL firmadas de 1 h. **Hecha** |
| `POST /recursos/subida` | S07, S08 | `{urlSubida, storagePath, caducaEn}`: URL firmada de 2 h (Supabase no deja cambiarlo) a la carpeta del usuario, `{userId}/{uuid}.jpg`. **Hecha** |
| `GET /recursos` · `POST /recursos` | S08 | fotos del local. Si el `sha256` ya existe, el POST borra la copia y devuelve 200 con la que había. **Hecha** |
| `POST /piezas` · `GET /piezas` · `GET /piezas/{id}` · `PATCH /piezas/{id}` | S05, S08, S09, S09P, S15 | `POST`: 201 `{id, estado}`, **hecha**. Pieza con diapositivas y `tiempoRestanteSeg`. El PATCH guarda pie, hashtags y texto alternativo y aprueba la pieza |
| `POST /piezas/{id}/generar` | S08 | 202 `{id, estado}` · 409 si ya se generó · 429 (40 imágenes en 24 horas). **Hecha** |
| `POST /piezas/{id}/diapositivas/{n}/regenerar` | S09 | 202 · 429 (3 cambios por diapositiva o 40 imágenes al día) |
| `POST /piezas/{id}/publicar-instagram` · `POST /piezas/{id}/marcar-publicada` | S09P | 202 · 409 `INSTAGRAM_NO_CONECTADO` o `INSTAGRAM_CADUCADO` · 200 al marcarla publicada a mano |
| `POST /instagram/conexiones` · `GET /instagram/callback` · `GET /instagram/cuenta` · `DELETE /instagram/cuenta` | S04, S09P, S13 | URL de autorización · redirección a la app o al panel · estado de la cuenta, sin el token · 204 |

**Rutas privadas:** todas menos `/salud` y `/auth/*` llevan el *middleware* `requiereAuth`. Exige `Authorization: Bearer <accessToken>`, valida el token con Supabase Auth y deja el id del usuario en `req.userId`, que se usa para filtrar cada consulta (`owner_id = userId`). Sin token o con uno no válido responde 401 `SESION_CADUCADA`; si Supabase no responde, 503 `PROVEEDOR_NO_DISPONIBLE`. `GET /instagram/callback` también es pública: la abre el navegador cuando Instagram devuelve al usuario.

**Sesión:** el `accessToken` dura 1 h. Cuando caduca, el cliente llama a `/auth/refresco` con el `refreshToken` y recibe dos tokens nuevos; el usado deja de valer. Si el refresco da 401, el cliente vuelve a S01A.

**Listados** (`GET /piezas`, `GET /recursos`, `GET /campanas`): búsqueda, filtros, orden y paginación en el backend con Prisma. Responden `{datos[], total, pagina, tamano}`, con `tamano` de 1 a 50 (20 por defecto). No piden `restauranteId`: cada usuario tiene un solo local (D-13) y la API lo saca del token, igual que en `POST /piezas`. Ejemplo: `GET /piezas?q=&estado=&formato=&campanaId=&orden=creada_desc&pagina=1&tamano=20`. La Home pide `tamano=5` y el calendario [P1] filtra con `desde` y `hasta`.

**Transacciones** (`prisma.$transaction`): crear una pieza con sus fotos y su trabajo, y pasar una pieza a PUBLICANDO con su trabajo.

Rutas internas (las llaman Supabase o Higgsfield, nunca los clientes): `POST /trabajos/ejecutar`, `POST /trabajos/barrido`, `POST /webhooks/higgsfield`.

## Errores

Todas las respuestas de error tienen el formato `{"error": {"code", "message", "retryable"}}`. Los códigos son los mismos que traducen Android y la web a `ErrorSociety`:

| `code` | HTTP | Cuándo |
|---|---|---|
| `VALIDACION` | 400 | Datos de entrada no válidos o JSON mal formado |
| `SESION_CADUCADA` | 401 | JWT ausente, caducado o no válido |
| `CREDENCIALES_INCORRECTAS` | 401 | Email o contraseña incorrectos en `/auth/acceso`. A diferencia de `SESION_CADUCADA`, el cliente no intenta renovar la sesión |
| `NO_ENCONTRADO` | 404 | No existe el recurso o la ruta |
| `DUPLICADO` | 409 | El recurso ya existe (por ejemplo, el local ya está dado de alta) |
| `CONFLICTO` | 409 | El recurso cambió o no está en un estado que lo permita (ficha con otra `version`, oportunidad con campaña, pieza sin aprobar) |
| `INSTAGRAM_NO_CONECTADO` | 409 | Se intenta publicar sin una cuenta de Instagram conectada |
| `INSTAGRAM_CADUCADO` | 409 | El token de Instagram caducó o se revocó: hay que volver a conectar |
| `LIMITE_ALCANZADO` | 429 | Demasiadas peticiones o límite de cambios o imágenes |
| `MODERACION` | 422 | La IA ha bloqueado el contenido |
| `PROVEEDOR_NO_DISPONIBLE` | 503 | Google, Gemini, Higgsfield o Instagram no responden (`retryable: true`) |
| `INTERNO` | 500 | Error inesperado de la API; no se dan detalles al cliente |

En el código, cualquier capa lanza `new ErrorApi(status, code, mensaje)` y un único *middleware* de errores construye la respuesta.
