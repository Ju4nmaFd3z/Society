# Secretos y despliegue

## Secretos

| Secreto | Dónde vive |
|---|---|
| `DATABASE_URL` y `DIRECT_URL` (ver [Datos](datos.md#dos-conexiones-a-la-base-de-datos)) | Variables de Vercel de la API y `.env` local |
| `SUPABASE_URL` (solo `https://<proyecto>.supabase.co`) y `SUPABASE_SECRET_KEY` | API |
| `GOOGLE_PLACES_API_KEY` (restringida a Places API (New) y con cuota diaria) | API |
| `GEMINI_API_KEY` | API (worker) |
| `HF_API_KEY_ID`, `HF_API_KEY_SECRET` y secreto del *webhook* de Higgsfield | API (worker) |
| `IG_APP_ID`, `IG_APP_SECRET`, `IG_CONFIG_ID` e `IG_REDIRECT_URI` (ver [App de Meta](#app-de-meta)) | API |
| `IG_TOKEN_KEY` (cifrado AES-256-GCM de los tokens de Instagram, SOCIETY-92) | API |
| `TRABAJOS_SECRETO` (Supabase → `/trabajos`) | Vault de Supabase y variables de Vercel |
| URL de la API | App (`BuildConfig`) y panel (`environment.ts`): no es secreta |

Ningún secreto se sube a los repositorios: cada parte tiene su `.env.example` con los nombres de las variables y sin valores. Casi todos los valores de Supabase se copian del panel del proyecto, al que tiene acceso todo el equipo. La contraseña de la base de datos se comparte una sola vez con un enlace que caduca.

## Despliegue

| Pieza | Dónde |
|---|---|
| Base de datos, Auth, Storage, webhooks y `pg_cron` | Un proyecto de Supabase en Frankfurt (plan gratuito; se pausa tras una semana sin uso) |
| API Express + worker | Proyecto de Vercel con raíz en `api/`: <https://society-api-xi.vercel.app/api/v1/salud> |
| Panel web | Proyecto de Vercel con raíz en `web/` |
| App Android | APK en el móvil de la demo |
| Desarrollo | `npm run dev` en `api/` contra el proyecto de Supabase · `npm run db:migrar` para aplicar migraciones · `ng serve` en `web/` |

Vercel detecta Express sin configuración: despliega `api/src/app.ts`, que exporta la app. Cada fusión en `main` despliega de nuevo.

Vercel solo compila los archivos que se importan, directa o indirectamente, desde `app.ts`. Por eso los tipos que amplían Express (`src/types/express.ts`) se importan en `app.ts`: si no, la build de Vercel falla aunque `npm run typecheck` pase en local.

## App de Meta

La API usa la app de Meta para conectar la cuenta de Instagram del local y publicar (ver [API externas](apis-externas.md)). Se creó en Meta for Developers el 10 de diciembre de 2026 (SOCIETY-79):

| Ajuste | Valor |
|---|---|
| App | Society, identificador `1525896252790055`, administrada por Juanma |
| Correo de contacto | get.society.app@gmail.com |
| Portfolio empresarial | Society App (Meta exige uno para la API de Instagram) |
| Caso de uso | Administrar mensajes y contenido en Instagram, con *API setup with Unified login* |
| Configuración de inicio de sesión | «API de Instagram (inicio de sesión unificado)», identificador `1800980951013215` |
| Permisos de la configuración | `instagram_basic`, `instagram_content_publish`, `instagram_manage_comments`, `instagram_manage_messages`, `ads_read` y `ads_management` (los de la plantilla de Meta) |
| URL de redirección | `https://society-api-xi.vercel.app/api/v1/instagram/callback` |
| Modo | Sin publicar, con acceso estándar: solo entran las cuentas con rol en la app |
| Cuenta de pruebas | [@boqueron.dorado.demo](https://www.instagram.com/boqueron.dorado.demo/), cuenta de empresa pública del local ficticio de la demo (D-37), con el rol *Evaluador de Instagram* |

Desde finales de 2026, Meta no deja usar *Instagram Login* en apps nuevas: la conexión va por el **inicio de sesión unificado** (Facebook Login for Business con un `config_id`). La URL de conexión es `https://www.facebook.com/dialog/oauth` con `client_id`, `config_id` y `redirect_uri`. El identificador y la clave secreta son los de *Configuración de la aplicación → Información básica*.

Las cuatro variables (`IG_APP_ID`, `IG_APP_SECRET`, `IG_CONFIG_ID` e `IG_REDIRECT_URI`) están en Vercel y en el `.env` de cada uno. La URL de redirección tiene que ser idéntica en Meta y en `IG_REDIRECT_URI`; si cambia el dominio de la API, hay que cambiarla en los dos sitios.

Sin revisión de la app (*App Review*), Meta no deja conectar cuentas que no tengan rol en la app. Para el MVP basta, porque la demo usa la cuenta de pruebas del equipo. El contrato y [API externas](apis-externas.md) todavía describen el flujo de *Instagram Login*; se adaptan antes de programar la conexión (SOCIETY-92).

## Supabase Auth

Configuración del proyecto (Authentication → Sign In / Providers), comprobada el 16 de noviembre de 2026:

| Ajuste | Valor | Por qué |
|---|---|---|
| Email y contraseña | Activado | Único método de acceso del MVP |
| Confirmar email | Desactivado | D-04: la cuenta queda lista al registrarse |
| Permitir registros nuevos (*Allow new users to sign up*) | **Desactivado** desde el 16 de noviembre de 2026 (temporal) | Registro cerrado mientras solo prueba el equipo |

### Registro cerrado temporalmente

Para que nadie ajeno al equipo cree una cuenta y use la búsqueda de Google a través de la API. Hay dos puertas:

1. **Supabase Auth directo:** ✅ cerrada. *Allow new users to sign up* está desactivado, así que no se puede crear una cuenta llamando a Supabase Auth sin pasar por la API.
2. **`POST /auth/registro` de la API:** ⚠️ **sigue abierta**. Crea los usuarios con la API de administrador (`auth.admin.createUser`), que ignora ese ajuste. Cerrarla necesita un cambio en la API.

Los usuarios que ya existen siguen pudiendo entrar y renovar la sesión. Si el equipo necesita una cuenta nueva mientras tanto, se crea desde el panel (Authentication → Users → *Add user*, marcando *Auto Confirm User*). Esa cuenta no tendrá fila en `perfil_usuario`, porque solo la crea `/auth/registro`.

**Para reabrir el registro:** volver a activar *Allow new users to sign up* y deshacer el cierre de la API.
