# 0009. Licencia AGPL-3.0 en los repositorios

- **Fecha:** 2026-11-28
- **Estado:** aceptada

## Contexto

Los tres repositorios son públicos y sus README decían «Pendiente de definir. Hasta entonces, todos los derechos reservados». Sin licencia, nadie puede reutilizar el código, pero tampoco queda claro qué queremos permitir. Society es un SaaS: la API se ejecuta en Vercel y los usuarios la usan por red, sin recibir nunca el programa.

## Decisión

El código y la documentación de Society, Society-TypeScript y Society-Kotlin se publican con la licencia GNU Affero General Public License v3.0 (`AGPL-3.0-only`). Los titulares son Juanma Fernández, Víctor Pagola y Pablo Jiménez.

La licencia no cubre el nombre, el logotipo ni la mascota de Society, que siguen con todos los derechos reservados (ver [Marca](../marca/README.md)). Los recursos de terceros, como las fuentes DynaPuff y Nunito, conservan su propia licencia.

## Alternativas consideradas

- **Todos los derechos reservados:** protege más, pero el código no sirve para que otros aprendan de él ni admite contribuciones.
- **MIT:** corta y muy conocida, pero permite que cualquiera cierre el código en un producto propio, también un competidor de Society.
- **Apache-2.0:** igual de permisiva que MIT, con patentes y marcas tratadas en el texto; tiene el mismo problema que MIT.
- **GPL-3.0:** obliga a compartir el código al distribuir el programa, pero no cubre el uso por red, que es el caso de la API.
- **CC BY 4.0 para la documentación:** se descartó para tener una sola licencia en los tres repositorios.

## Consecuencias

- Cualquiera puede usar, estudiar y modificar el código. Si ofrece una versión modificada como servicio en red, tiene que publicar su código con la misma licencia.
- Como titulares, los tres podemos seguir explotando Society, incluso con otra licencia, si estamos de acuerdo los tres.
- Las contribuciones de fuera llegan con la misma licencia.
- Algunas empresas evitan reutilizar código AGPL.
- Cada repositorio tiene el texto oficial en `LICENSE`, la sección «Licencia» en su README y, en TypeScript, el campo `license` en los `package.json`.
