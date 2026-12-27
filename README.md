<p align="center"><img src="img/portada.jpg" alt="Cuatro momentos: una persona sentada en un sofá rojo con palabras doradas enormes sobre la cabeza: ojos, enfría, un solo lugar y orden" width="900"></p>

# Una persona te lo explica

Alguien te mira a los ojos y te cuenta un problema que ya conoces. Cada palabra importante aparece en letras doradas enormes sobre su cabeza, y las pantallas de tu producto flotan en la misma sala.

Este es el prompt para que **Claude Code** te haga un video así contigo y con tu guion, o con un avatar mientras te grabas. No le pide el video a otra herramienta ni usa plantillas: la IA escribe el código de la sala, de las letras, de las pantallas y de cada cuadro.

### → [Abrir y copiar el prompt](prompt.md)

## Cómo se ve

**Una palabra fuerte por frase.** En arco, en una estrella, sobre una hoja de cuaderno. Siempre a su ancho natural y sin que la cabeza tape una letra.

<p align="center"><img src="img/letras.jpg" alt="La palabra pierden en arco sobre la cabeza, una estrella que dice anuncios, la palabra cuaderno sobre una hoja escrita a mano y la frase tú cierras" width="900"></p>

**Tu producto, en la misma sala.** Una pantalla por escena y una sola cosa que cambia en ella.

<p align="center"><img src="img/pantallas.jpg" alt="El nombre de la marca en arco, una tarea marcada como hecha, la cara en dos recortes sobre un chat y una cita por confirmar" width="900"></p>

Las imágenes salen de nuestro video terminado, de 29,9 segundos. La persona es un avatar hecho con código, no una grabación, y los nombres de clientes son inventados. Las escenas de las aplicaciones, la hoja de cálculo, la ficha y el tablero no aparecen aquí; el prompt las describe.

**Un sonido para cada cosa que pasa.** Si los pides: el bolígrafo en el cuaderno, la cámara en el icono de fotos, el hielo cuando la venta se enfría. Todo debajo de tu voz.

## Cómo grabarte

Lo esencial; el prompt trae la lista completa.

- **Celular vertical en trípode,** a la altura de los ojos y a metro y medio. Sin mover la cámara ni hacer zoom.
- **En el centro, de la cabeza a los pies,** en un sofá o una silla sin brazos y con las manos dentro del cuadro.
- **Una luz grande y suave** a la izquierda de la cámara. Pared lisa detrás y ropa oscura, sin rayas ni logos.
- **Mira siempre al lente** y haz tres tomas completas sin mover nada.

¿Todavía no quieres salir? El prompt hace un avatar que ocupa tu puesto. Cuando tengas la toma, la IA lo cambia por ti y acomoda las palabras a tu ritmo.

## Cómo usarlo

1. **Ten a mano** [Claude Code](https://claude.com/claude-code), [Node.js](https://nodejs.org) 20 o superior, Google Chrome y [ffmpeg](https://ffmpeg.org/download.html). Si falta algo, el prompt le pide a la IA que lo revise y te pregunte antes de instalarlo. Sirve en Windows, Mac y Linux.
2. **Crea una carpeta vacía** y pon ahí tu logo en PNG con fondo transparente y, si la tienes, tu toma.
3. **Abre Claude Code en esa carpeta** y elige el modelo más capaz de tu plan. Nosotros usamos Opus 5.6.
4. **Copia [el prompt](prompt.md)**, cambia lo que está entre `[corchetes]` y pégalo.
5. **Revisa el guion y el storyboard.** Si vas a grabarte, hazlo después de aprobar el guion.
6. **Elige una variante,** o pide combinar dos.
7. **Pide el video.** Sale en MP4 y sin audio. Si quieres tu voz o efectos de sonido, dilo en los datos del principio: el prompt ya explica cómo se hacen.

> **Antes de lanzarte:** el resultado cambia en cada intento y casi siempre hay que corregir algo. Nosotros terminamos el video con el avatar; el cambio por una persona real está explicado paso a paso, pero todavía no lo hemos probado con una grabación completa. Calcular el video puede tardar bastante según tu computador, y todo esto consume una parte de tu plan.

## Qué personalizar

| Campo | Qué poner |
|---|---|
| **El problema** | Dos frases cortas que tu cliente diría que son suyas. La segunda cambia lo que creía |
| **Los cuatro sitios** | Dónde se le pierden hoy las cosas: el correo, una libreta, la memoria de alguien |
| **Las tres pantallas** | Lo que tu producto muestra de verdad, siempre con el mismo cliente inventado |
| **La sala** | Un lugar que se parezca a tu marca: un taller, un consultorio, una cocina |
| **La palabra** | Corta y fácil de escribir. Es la que la gente va a comentar |
| **Qué recibe** | Lo que le llega a quien comenta: «y te envío la información». Sin eso, el cierre se queda a medias |

## Consejos

- **No dejes que estiren las letras.** En nuestra primera versión quedaron aplastadas para llenar el espacio y hubo que rehacerlas.
- **Mira el video en pequeño.** Si a tamaño de miniatura no lees la palabra dorada, hay demasiado texto.
- **Graba más aire del que crees** arriba de la cabeza y a los lados: ahí van las letras.
- **No digas «mejóralo».** Di qué viste y en qué segundo: «en el 12 el pelo tapa la O».

## De quién es cada cosa

La forma de este video, una persona que habla con palabras grandes a su alrededor, sigue una pieza de [@hypervisuals.in](https://www.instagram.com/reel/DhNBZDsSfpk/), y el mérito de ese video es suyo. El guion, el avatar, la sala y el código del nuestro son nuestros, y **este prompt también**: no es el que se usó para hacer aquella pieza. Aquí no hay imágenes ni archivos de ella.

Puedes usar el prompt para tus videos y los de tus clientes, con tu propia marca y tus propias tomas.

## Y ahora

Haz el tuyo y etiquétanos: queremos verlo. Y si prefieres que la IA trabaje dentro de tu negocio, no solo en tus videos, escríbenos por Instagram:

**[@bizzgrowth.co](https://www.instagram.com/bizzgrowth.co/)**

<p align="center"><sub>Hecho por BizzGrowth. Proyecto independiente, sin afiliación con Anthropic.</sub></p>
