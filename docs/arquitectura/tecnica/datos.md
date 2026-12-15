# Datos (Postgres con Prisma)

| Tabla | Qué guarda |
|---|---|
| `perfil_usuario` | Cuenta: email, versión y fecha de aceptación de los términos |
| `restaurante` | El local (uno por cuenta): origen GOOGLE o MANUAL, `google_place_id` único, datos básicos confirmados por el dueño, estado del alta |
| `canal` | Web, Instagram y teléfono del local, con su fuente |
| `analisis` · `paso_analisis` | Estado del análisis y de cada uno de sus 5 pasos (con duraciones para el tiempo restante) |
| `ficha_marca` | Identidad del local: descripción, tonos, colores, letras, rasgos únicos; origen por campo y versión |
| `oportunidad` · `campana` | Propuestas de campaña con señales, fuente y confianza; campañas creadas, desde una oportunidad (una como mucho) o a medida |
| `pieza` · `diapositiva` · `pieza_recurso` | Carruseles e historias (de una campaña o sueltas), con su pie, hashtags y texto alternativo; sus diapositivas, con su estado, función, texto, *prompt* de la imagen y cambios usados; y su estado de publicación |
| `recurso` · `referencia_estetica` | Fotos (reales y generadas) y referencias de estilo. Cada fila guarda la ruta del archivo en Storage (buckets privados `recursos` y `referencias`); las del catálogo del equipo no tienen local. `recurso` guarda además las medidas, el peso y el `sha256`, único por local |
| `cuenta_social` · `oauth_estado` | Cuenta de Instagram conectada, una por local (token cifrado y caducidad), y cada conexión en marcha con su `state` de un solo uso, que caduca a los 10 minutos |
| `trabajo` · `trabajo_generacion` | Cola de trabajos (tipo, estado, fase, intentos) y registro de cada llamada a la IA |

- Nombres en castellano y `snake_case`. Relaciones, `@unique`, índices y enumeraciones en [`schema.prisma`](https://github.com/Ju4nmaFd3z/Society-TypeScript/blob/main/api/prisma/schema.prisma).
- **Las 17 tablas están creadas** desde la migración `modelo_completo` (SOCIETY-85). Los estados son tipos `enum` de Postgres (`estado_alta`, `estado_analisis`, `estado_paso`, `estado_trabajo`, `estado_oportunidad`, `estado_pieza`, `estado_campana` y `estado_cuenta_social`): la base de datos no deja guardar un estado que no existe. La migración `plan_pieza` (SOCIETY-86) añade `estado_diapositiva` y los textos que escribe el trabajo `PLAN_PIEZA`.
- **Al borrar** un local se borra todo lo suyo (`onDelete: Cascade`). Al borrar un análisis o una campaña, sus oportunidades y piezas se quedan sin él (`SetNull`).
- El `seed` (`npx prisma db seed`) carga el catálogo de referencias del equipo y el local ficticio de la demo «Bar El Boquerón Dorado» (D-37): usuario, restaurante, Instagram, ficha, análisis con sus 5 pasos y 3 oportunidades. Se puede repetir sin duplicar nada.
- **`prisma migrate reset` no se usa contra Supabase:** borra todos los datos y lo que no está en las migraciones (`activar-trabajos.sql`).
- `perfil_usuario` lo crea la API en `/auth/registro`, con el mismo `id` que el usuario de Supabase Auth. Pendiente de confirmar en equipo: sustituye al *trigger* que se planteó cuando la API era una Edge Function.
- Valoración, reseñas y fotos de Google **nunca se guardan**: se piden en vivo.
- **Quién ve qué:** la API filtra cada consulta por el usuario del JWT (`owner_id = userId`). RLS queda activado en todas las tablas, también en `_prisma_migrations`, y sin políticas. Así nadie puede leer ni modificar Postgres con la clave pública de Supabase. Prisma se conecta como propietario de las tablas y no le afecta.

## Dos conexiones a la base de datos

| Variable | Conexión de Supabase | La usa |
|---|---|---|
| `DATABASE_URL` | *Transaction pooler*, puerto 6543, con `?pgbouncer=true` | La API en marcha (en Vercel cada petición puede abrir una conexión nueva) |
| `DIRECT_URL` | *Session pooler*, puerto 5432 | El CLI de Prisma para las migraciones |
