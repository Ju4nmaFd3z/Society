# API externas

| API | Para qué | Quién la llama | Llamadas principales | Autenticación | Coste y plan | Estado |
|---|---|---|---|---|---|---|
| **Google Places API (New)** | Buscar el local, leer sus datos públicos y su foto | API (búsqueda, fotos) y worker (detalles) | `POST places.googleapis.com/v1/places:searchText` · `GET /v1/places/{id}` · `GET /v1/{photo}/media` | Clave de API en el servidor (`X-Goog-Api-Key`) y `X-Goog-FieldMask` obligatoria | Gratis hasta 1.000 llamadas al mes por tipo (Enterprise); **exige cuenta de facturación con tarjeta** | Aprobada |
| **Gemini API** (`gemini-3.8-flash`) | Análisis, ficha de marca, oportunidades, plan de cada pieza, pie y hashtags (texto y visión) | Worker | SDK `@google/genai`, salida JSON con esquema | Clave de API en el servidor | Capa gratuita, solo para pruebas del equipo | Aprobada |
| **Nano Banana 3** (API de Gemini, Google AI Studio) | Imagen de cada diapositiva a partir de la foto real del local | Worker | `POST generativelanguage.googleapis.com/v1beta/models/<modelo>:generateContent` con la foto y el *prompt*; la imagen llega en la misma respuesta | La misma clave que Gemini (`GEMINI_API_KEY`); el modelo, en `GEMINI_IMAGEN_MODELO` | Coste por imagen por comprobar (lo paga el equipo) | Aprobada (D-39). Sustituye a Higgsfield desde el 13 de diciembre |
| **Instagram API with Instagram Login** (Meta) | Conectar la cuenta profesional y publicar carruseles e historias | API (OAuth) y worker (publicar, renovar) | `instagram.com/oauth/authorize` · `POST api.instagram.com/oauth/access_token` · `GET graph.instagram.com/access_token` · `POST /{ig-id}/media` · `POST /{ig-id}/media_publish` · `GET refresh_access_token` | OAuth del propietario; token de 60 días cifrado en el servidor | Gratis. Con acceso estándar, solo cuentas con rol en la app (cuenta de pruebas del equipo) | Aprobada |
| **Web del local** (HTTP GET) | Texto, enlaces a redes, colores y letras de la web del local | Worker | `GET` a la URL (10 s, 2 MB, respetando `robots.txt`) | — | Gratis | Aprobada |
| **Supabase Auth y Storage** | Cuentas y URL firmadas de subida y descarga | Solo la API (supabase-js en el servidor) | `signUp` · `signInWithPassword` · `refreshSession` · `createSignedUploadUrl` · `createSignedUrl` | Clave secreta (`sb_secret_…`) en el servidor | Gratuito | Aprobada |

**Respaldo sin IA de imagen:** si Nano Banana 3 sigue fallando tras los reintentos, se acaba la cuota o la imagen no cumple sus normas, el worker compone la diapositiva con una **plantilla**: la foto real recortada a 4:5 o 9:16 con el texto en una franja oscura, con `sharp` y la letra Nunito (D-35).

**Descartadas:**
- Google Business Profile: el foco es Instagram.
- TikTok.
- *Scraping* de Google, Instagram o TikTok.
- Claude: se eligió Gemini por su capa gratuita.
- Higgsfield (Nano Banana Pro): sustituido por Nano Banana 3 en la API de Gemini (D-39), que usa la misma clave y responde sin *webhook*.
- Firebase Cloud Messaging: no hay notificaciones en el MVP.
- Supabase Edge Functions y SDK de Supabase en los clientes: sustituidos por la API Express (decisión [0003](../../decisiones/0003-backend-unico-node.md)).
