# Estado del proyecto

Última actualización: 4 de diciembre de 2026.

## Hecho

- Equipo de tres personas: Juanma Fernández, Víctor Pagola y Pablo Jiménez, con rotación semanal de carriles (backend, web y Android).
- Arquitectura definida: dos clientes, la app Android y el panel web Angular, sobre un único backend Node.js con Express y Prisma. Ver [Arquitectura](arquitectura/README.md) y la decisión [0003](decisiones/0003-backend-unico-node.md).
- Diagramas de flujo general y de detalle de cada pantalla. Ver [Diagramas](arquitectura/diagramas/README.md).
- Planificación en Jira: épicas, historias de usuario, tareas y diez sprints semanales, uno por hito. La documentación del proyecto, centralizada en Notion. Ver la decisión [0004](decisiones/0004-jira-y-notion.md).
- Proyecto organizado en un repositorio por tecnología, más este repositorio general. Ver [Repositorios](arquitectura/repositorios.md).
- Identidad visual definida: logotipo, mascota y vídeo de identidad de 20 s. Se adopta la estética de cristal. Ver la decisión [0005](decisiones/0005-estetica-de-cristal.md).
- Perfil de Instagram creado: [@society.app](https://www.instagram.com/society.app/).
- Proyecto Android creado, con la estructura de carpetas y el esqueleto de la pantalla de búsqueda de locales, en [Society-Kotlin](https://github.com/Ju4nmaFd3z/Society-Kotlin).
- Flujo de navegación y especificación de la pantalla [02. Empezamos](diseno/pantallas/02-empezamos.md).
- Navegación montada en Society-Kotlin, con una ruta por pantalla del diseño (15 en total) y los enlaces del [flujo](diseno/flujo-de-navegacion/README.md). Salvo [02. Empezamos](diseno/pantallas/02-empezamos.md), todas las pantallas son de cartón piedra.
- Notas de las 15 pantallas en [Pantallas](diseno/pantallas/README.md).
- Pantalla [02. Empezamos](diseno/pantallas/02-empezamos.md) en Society-Kotlin con la API de Society: busca con `/places/search`, carga más páginas, muestra la foto de cada local con su autor y, con el modal M02, da de alta el local y pasa a 03. El alta va contra la API real (`POST /restaurantes` y `POST /restaurantes/{id}/analisis`).
- Pantalla [02M. Alta manual](diseno/pantallas/02m-alta-manual.md) en Society-Kotlin: formulario con las validaciones del contrato y sus errores por campo, que da de alta el local a mano y pasa a 03. Usa la misma alta que 02, contra la API real.
- Proyecto de Supabase creado en Frankfurt, con todo el equipo invitado.
- API Express con TypeScript desplegada en Vercel, organizada en rutas, controladores y servicios, con un formato de error común. Responde en [`/api/v1/salud`](https://society-api-xi.vercel.app/api/v1/salud) (hito H1). Código en [Society-TypeScript](https://github.com/Ju4nmaFd3z/Society-TypeScript/tree/main/api).
- Prisma conectado a Supabase, con la primera migración (`perfil_usuario` y `restaurante`) y RLS en todas las tablas.
- Proyecto Angular creado en Society-TypeScript (`web/`) y primera versión del contrato OpenAPI, con las rutas de Places.
- [Arquitectura técnica](arquitectura/tecnica/README.md) y [diagramas](arquitectura/diagramas/README.md) actualizados a la API Express con Prisma.
- Panel web desplegado en [society-web-gamma.vercel.app](https://society-web-gamma.vercel.app), y API con sus variables de entorno cargadas en Vercel (hito H1).
- Regla de una rama por issue de Jira en todos los repositorios. Ver la decisión [0006](decisiones/0006-una-rama-por-issue-de-jira.md).
- Esqueleto de Android con una carpeta por pantalla y la navegación de las pantallas 02 y 03 en [Society-Kotlin](https://github.com/Ju4nmaFd3z/Society-Kotlin).
- Diseño visual de la app terminado en el [archivo de Figma definitivo](diseno/README.md), con su [sistema de diseño](diseno/sistema-de-diseno.md) y la decisión [0007](decisiones/0007-diseno-definitivo.md). El contenido y los estados de todas las pantallas están en [Pantallas](diseno/pantallas/README.md).
- [Prototipo](diseno/prototipo.md) navegable en Figma para iPhone 16 Pro, con scroll real, modales como pantallas, secuencias animadas (análisis, generación y publicación) y todas las pantallas y estados conectados. Revisión final del archivo de diseño: sin restos del diseño anterior y con los datos de ejemplo coherentes en todo el recorrido.
- Panel web con Tailwind CSS: el tema de cristal del diseño definitivo, los colores y las fuentes de la marca, y el layout del panel con barra lateral, cabecera y páginas vacías. Código en [Society-TypeScript](https://github.com/Ju4nmaFd3z/Society-TypeScript/tree/main/web).
- Componentes reutilizables del panel web (botones, campos, casilla, chips, etiquetas, tarjetas de cristal y estados cargando, vacío y error), con una página de [catálogo](https://society-web-gamma.vercel.app/catalogo) (hito H3).
- Router del panel web con todas las rutas, los guards de sesión y de alta, y la pantalla [01A. Acceso](diseno/pantallas/01a-acceso.md) con validaciones (hito H3). Salvo el acceso, las vistas eran entonces páginas vacías.
- Contrato OpenAPI v1.0.0 completo (SOCIETY-76, hito H6): todas las rutas de la [API propia](arquitectura/tecnica/api-propia.md), con sus parámetros, cuerpos, respuestas y errores. Cada operación dice si ya está programada (`x-estado: hecha`) o solo diseñada (`x-estado: pendiente`), y lo programado coincide con el código. Código en [Society-TypeScript](https://github.com/Ju4nmaFd3z/Society-TypeScript/tree/main/contrato).
- Autenticación en la API con Supabase Auth: registro, acceso y renovación de la sesión (`/auth/registro`, `/auth/acceso` y `/auth/refresco`), y el *middleware* `requiereAuth` que protege las rutas privadas. Ver [API propia](arquitectura/tecnica/api-propia.md). Código en [Society-TypeScript](https://github.com/Ju4nmaFd3z/Society-TypeScript/tree/main/api).
- Búsqueda de locales en la API, `GET /places/search`, protegida por token: llama a Google Places y devuelve los campos de la tarjeta, paginados con `pageToken` y con hasta 5 fotos por local, cada una con sus autores. `GET /places/photo` devuelve la URL de una foto. Ver la decisión [0008](decisiones/0008-atribuciones-de-fotos-en-la-busqueda.md).
- `GET /restaurantes/mio` en la API, protegida por token: dice si el usuario tiene local y en qué punto del alta está, para que la app elija la primera pantalla. Con ella llega la tabla `canal` (web, Instagram y teléfono del local), preparada para el alta.
- Capa de red de Android con Retrofit, Gson y Hilt en [Society-Kotlin](https://github.com/Ju4nmaFd3z/Society-Kotlin): una `SocietyApi`, un DataSource y un repositorio, con la URL de la API en `API_BASE`. Al arrancar, la app llama a `/salud` y escribe el resultado en el log.
- Fuentes de la marca en Android: DynaPuff y Nunito, aplicadas en `Type.kt`.
- Acceso en Android: las pantallas 01 Bienvenida y 01A Acceso con la API de Society (crear cuenta e iniciar sesión), la sesión guardada en el móvil y el arranque, que con `GET /restaurantes/mio` lleva a cada usuario a la pantalla de su punto del alta. `AuthInterceptor` añade el token a cada petición y, si caduca, lo renueva una vez. Código en [Society-Kotlin](https://github.com/Ju4nmaFd3z/Society-Kotlin).
- Tema de cristal de Android: los colores de la interfaz, el esquema de Material y los componentes `TarjetaCristal`, `BotonCristal` y `BotonVolver`, en [Society-Kotlin](https://github.com/Ju4nmaFd3z/Society-Kotlin). `TarjetaCristal` se usa en 01 Bienvenida y `BotonVolver` en 01A Acceso.
- ERP Odoo del Proyecto Intermodular con los datos ficticios de Society y los cuatro bloques del curso cubiertos: operaciones (inventario, compras, contabilidad, empleados y proyectos), ventas (CRM, ventas, facturación, TPV, firma electrónica y alquiler), productividad (conversaciones, marketing social y por correo, partes de horas, documentos, planificación, ausencias y reclutamiento) y sitios web (sitio web, comercio electrónico, chat en vivo, blog, foro, eventos, eLearning y encuestas). Ver [Odoo](odoo.md).
- Prueba de Nano Banana Pro en la API de Higgsfield.
- Sprint 1 · Arranque (hitos H1 y H2), cerrado el 12 de noviembre, con la primera rotación de carriles preparada.
- Sprint 2 · Acceso (hito H3), cerrado el 20 de noviembre con todas sus tareas hechas: acceso y sesión en la app y en la web, router y componentes de Angular, autenticación en la API y búsqueda con Places.
- Vistas web del alta, [02. Empezamos](diseno/pantallas/02-empezamos.md) y [02M. Alta manual](diseno/pantallas/02m-alta-manual.md), con datos simulados. Código en [Society-TypeScript](https://github.com/Ju4nmaFd3z/Society-TypeScript/tree/main/web).
- `POST /restaurantes` en la API: da de alta el local en `CREADO`, desde Google (lee los datos con Place Details y guarda la web y el teléfono como canales) o a mano. Valida el cuerpo con zod y responde 409 `DUPLICADO` si el usuario ya tiene local o el local de Google es de otra cuenta. Ver [API propia](arquitectura/tecnica/api-propia.md).
- Cola de trabajos y *worker* en la API: la tabla `trabajo`, las rutas internas `/trabajos/ejecutar` y `/trabajos/barrido`, y el aviso desde Supabase al insertar un trabajo y cada minuto. En producción desde el 27 de noviembre. Ver [Trabajos largos](arquitectura/tecnica/trabajos-largos.md).
- `POST /restaurantes/{id}/analisis` en la API: crea el análisis con sus 5 pasos, lo encola para el *worker* y pone el alta en `ANALIZANDO`. `GET /restaurantes/mio` devuelve ya `analisisEnCursoId`. Los pasos del análisis se programan en el sprint 4.
- Sprint 3 · Alta del local (hito H4), cerrado el 29 de noviembre.
- `GET /analisis/{id}` y `POST /analisis/{id}/cancelar` en la API: el estado del análisis con sus pasos y el tiempo restante estimado con la mediana de los últimos análisis (D-19), y la cancelación, que devuelve el alta a `CREADO`.
- `GET` y `PATCH /restaurantes/{id}/ficha` en la API: la ficha de 04 con el origen de cada campo y su `version`, la edición de nombre, descripción, tonos y frase, y la confirmación, que deja el alta en `COMPLETADA`. `GET /restaurantes/{id}/resumen-google` da la valoración y el número de reseñas en vivo. Ver [API propia](arquitectura/tecnica/api-propia.md).
- Acceso real en el panel web: [01A. Acceso](diseno/pantallas/01a-acceso.md) crea la cuenta e inicia sesión con la API (`/auth/registro` y `/auth/acceso`) y guarda el token en el navegador. Un interceptor lo añade a cada petición y los guards preguntan a `GET /restaurantes/mio` por el alta. La API admite CORS para el panel. Código en [Society-TypeScript](https://github.com/Ju4nmaFd3z/Society-TypeScript/tree/main/web).
- Base de los servicios tipados del panel web: los tipos de la API salen del contrato OpenAPI, `errorInterceptor` convierte los errores en `ErrorSociety` con su código, y `AuthApi` y `RestauranteApi` separan las llamadas de los componentes (SOCIETY-71). El alta del panel pasó después a la API real (SOCIETY-99).
- Fondos y mascota de Android como en el Figma: el grafiti de 01 y 01A, la plantilla `PantallaAlta` con la hoja de cristal para el alta, el mismo margen en todos los móviles y las mascotas sin el fondo verde. Código en [Society-Kotlin](https://github.com/Ju4nmaFd3z/Society-Kotlin).
- Pantalla [03. Análisis](diseno/pantallas/03-analisis.md) en Android: sigue el análisis con sus cinco pasos, la barra de progreso y el tiempo restante, lo cancela con el modal M03 y, si falla, ofrece reintentar o seguir a mano. Usa `GET /analisis/{id}` y `POST /analisis/{id}/cancelar`, ya en la API. Código en [Society-Kotlin](https://github.com/Ju4nmaFd3z/Society-Kotlin).
- Pantalla [04. Así te ve internet](diseno/pantallas/04-asi-te-ve-internet.md) en Android: la ficha del local con el origen de cada bloque, la valoración de Google en vivo, la edición de nombre, descripción, tonos y frase con el modal M04 y la confirmación, que termina el alta y lleva a 05 vaciando la pila. Usa `GET` y `PATCH /restaurantes/{id}/ficha` y `GET /restaurantes/{id}/resumen-google`. Código en [Society-Kotlin](https://github.com/Ju4nmaFd3z/Society-Kotlin).
- Alta real y pantalla [03. Análisis](diseno/pantallas/03-analisis.md) en el panel web: busca y crea el local con la API, lanza el análisis y lo sigue con `GET /analisis/{id}` cada 3 segundos, con los pasos, el progreso, el tiempo restante, la cancelación y «Reanudar análisis». Al terminar va a `/ficha`, que en el panel sigue simulada. Código en [Society-TypeScript](https://github.com/Ju4nmaFd3z/Society-TypeScript/tree/main/web).
- Sprint 4 · Análisis (hito H5), cerrado el 6 de diciembre con todas sus tareas hechas. El paso 5 con Gemini (SOCIETY-69) se fusionó el 9 de diciembre (PR #36 de Society-TypeScript).
- Licencia: todos los derechos reservados en los tres repositorios, con el aviso en `LICENSE`. Ver la decisión [0009](decisiones/0009-licencia-de-los-repositorios.md).
- Documentación de producto: [visión](producto/vision.md) con lo que aporta Society y cómo funciona, y [alcance del MVP](producto/alcance.md) con las prioridades de cada pantalla.

## En curso

- Sprint 5 · Home y crear (hito H6), del 6 al 9 de diciembre: el contrato REST completo, los endpoints de oportunidades, referencias y recursos, la app de Meta, `POST /piezas`, la Home y el asistente de contenido en Android, y las vistas web S05 a S07. Hechos: el contrato completo (SOCIETY-76), `POST /piezas` con `POST /piezas/{id}/generar` (SOCIETY-78) y las rutas de oportunidades, referencias estéticas y recursos con la subida firmada a Storage (SOCIETY-77). En curso: la Home en Android (SOCIETY-80) y las vistas web S05 a S07 (SOCIETY-82).

## Pendiente

- Completar el modelo de datos con Prisma (el resto de tablas) y el seed con el local ficticio de la demo.
- Confirmar en equipo dos decisiones de datos: un restaurante por usuario (D-13) y que `perfil_usuario` lo cree la API al registrarse (el registro ya lo hace así).
- Cerrar en la API (`POST /auth/registro`) el registro de cuentas nuevas. En Supabase ya está cerrado desde el 16 de noviembre. Ver [Supabase Auth](arquitectura/tecnica/secretos-y-despliegue.md#supabase-auth).
