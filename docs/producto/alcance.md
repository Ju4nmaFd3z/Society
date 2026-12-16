# Alcance del MVP

Qué entra en la versión que se presenta como TFG, con qué prioridad y con qué límites.

## Prioridades

- **P0:** se construye sí o sí.
- **P1:** se construye si sobra tiempo. Si no, se oculta el acceso.
- **P2:** queda fuera del MVP. El acceso aparece como «Próximamente», desactivado.

## Pantallas

| Prioridad | Pantallas |
| --- | --- |
| P0 | 01 Inicio, 01A Acceso, 02 Empezamos, 02M Alta manual, 03 Análisis, 04 Así te ve Internet, 05 Home, 06 Crear contenido, 07 Elección de estilo, 08 Fotos del local, 09 Contenido creado, 09P Publicar contenido, 11 Campaña propuesta, 13 Perfil |
| P1 | 12 Campaña a medida, 15 Calendario |
| P2 | 10 Notificaciones, 14 Estadísticas |

Dentro de pantallas P0 también hay piezas P1: el enlace «¿Olvidaste tu contraseña?» de 01A, el paso de Instagram del análisis en 03 (se omite si no está conectado) y el enlace «Eliminar cuenta» de 13.

La fuente de estas prioridades es el [flujo de navegación](../diseno/flujo-de-navegacion/README.md) y la decisión D-18 de los [diagramas](../arquitectura/diagramas/README.md).

## Límites

- Un local por cuenta, y cada local de Google solo puede darse de alta una vez (D-13).
- Como máximo 40 imágenes generadas al día por local (D-32).
- La Home no muestra cifras sin fuente (D-11).
- Sin notificaciones push en el MVP.
- La demo usa un local ficticio con imágenes del equipo (D-37).
- Presupuesto de 0 € en servicios, salvo lo que cueste generar imágenes con Nano Banana 3, que paga el equipo. Ver [Servicios](../arquitectura/tecnica/servicios.md).
