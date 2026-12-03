# 0009. Todos los derechos reservados en los repositorios

- **Fecha:** 2026-11-29
- **Estado:** aceptada

## Contexto

Los tres repositorios son públicos y sus README decían «Pendiente de definir. Hasta entonces, todos los derechos reservados». Había que decidir si se daba permiso a otros para reutilizar el código o si se dejaba escrito que no.

## Decisión

El código y la documentación de Society, Society-TypeScript y Society-Kotlin quedan con todos los derechos reservados. Los titulares son Juanma Fernández, Víctor Pagola y Pablo Jiménez. Se publican solo para consulta: nadie puede copiarlos, modificarlos, distribuirlos ni usarlos en otros proyectos sin autorización por escrito de los tres.

El aviso está en el `LICENSE` de cada repositorio. Incluye también el nombre, el logotipo y la mascota (ver [Marca](../marca/README.md)). Los recursos de terceros, como las fuentes DynaPuff y Nunito, conservan su propia licencia.

## Alternativas consideradas

- **AGPL-3.0:** deja reutilizar el código y obliga a publicar las versiones modificadas que se ofrezcan por red. Se descartó porque abre el código a otros cuando todavía no sabemos qué haremos con Society después del TFG.
- **MIT y Apache-2.0:** permiten que cualquiera use el código, también en productos cerrados. Se descartaron por el mismo motivo.

## Consecuencias

- Conservamos todas las opciones para explotar Society después del TFG.
- El código se puede ver en GitHub, y las condiciones de GitHub permiten hacer *fork* dentro de la plataforma, pero no reutilizarlo.
- No se aceptan contribuciones de fuera del equipo sin un acuerdo previo.
- GitHub no reconoce el aviso como una licencia estándar y no la muestra en la barra lateral.
- En Society-TypeScript, los `package.json` llevan `"license": "UNLICENSED"`, el valor de npm para software propietario.
