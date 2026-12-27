# El prompt

Cópialo completo, cambia lo que está entre `[corchetes]` y pégalo en Claude Code, abierto en una carpeta vacía.

**Necesitas:** [Node.js](https://nodejs.org) 20 o superior, Google Chrome, [ffmpeg](https://ffmpeg.org/download.html) y tu logo en PNG con fondo transparente. Si quieres salir en el video, también una toma tuya; el prompt explica cómo grabarla. Si te falta algún programa, el prompt le pide a la IA que te ayude a instalarlo. **Sale:** un storyboard, tres variantes para escoger y, con tu aprobación, un video MP4 vertical.

```text
Haz un video vertical en el que una persona explica, mirando a la cámara, un problema de mi cliente y cómo lo resuelvo. Está sentada en una sala con luz de lámpara. Las palabras que dice aparecen en letras 3D enormes, una fuerte por frase, encima de su cabeza o alrededor de ella, y mis pantallas flotan en la misma sala.

MIS DATOS
- Marca: [nombre]. Logo: [logo.png con fondo transparente, claro]. Cuenta: [@micuenta]
- La persona: [toma.mp4, grabada como dice «CÓMO ME GRABO»]. Si no la tengo, usa un avatar.
- A quién le hablo: [dueños de negocios que venden por mensajes]
- El problema, en dos frases: [no te faltan clientes. Se te pierden.]
- Los cuatro sitios donde se le pierden: [WhatsApp, Instagram, un Excel, un cuaderno]
- Lo que hago: [juntamos todo en un solo lugar]
- Tres cosas que se ven en mi producto: [quién te escribió, en qué va, cuándo te toca llamarlo]
- Lo que hace solo: [la IA contesta y te aparta la cita]
- Palabra para comentar: [ORDEN]
- Qué recibe quien la comenta: [y te envío la información]
- Cliente de ejemplo, inventado: [Valentina Rojas]
- Voz: [no / la mía, de la grabación / la mía, en un audio aparte]. Efectos de sonido: [sí / no]. Colores: [los míos, o los de aquí]
- Duración: [38 segundos sin voz; con mi voz, lo que yo tarde]. 1080x1920, 30 cuadros por segundo.
Con esos datos escribe el guion completo, de 70 a 80 palabras, y muéstramelo con el storyboard. Lo que se ve en las pantallas tiene que existir en mi producto. Si algo no existe, avísame.

ANTES DE EMPEZAR
- Revisa si tengo Node.js 20 o superior, Google Chrome o Chromium, y ffmpeg con libx264. Si falta algo, muéstrame una sola lista: qué es, para qué sirve, cuánto pesa y si cuesta. Instálalo solo cuando te diga que sí (winget en Windows, Homebrew en Mac, el gestor de paquetes en Linux).
- Con mi permiso, instala en esta carpeta puppeteer-core y three y guarda en fuentes/ las letras en woff2, con licencia abierta. El video no debe depender de internet.
- Todo tiene que correr igual en Windows, Mac y Linux: arma las rutas con path.join y busca Chrome donde lo pone cada sistema.
- Si falta un dato de MIS DATOS, pregúntamelo en un solo mensaje. No inventes cifras, clientes, testimonios, funciones ni resultados. Lo que sea de ejemplo, dímelo.

CÓMO ME GRABO (dámelo como lista aparte si todavía no tengo la toma)
- Celular vertical en trípode, a la altura de los ojos y a metro y medio. Cámara trasera, 4K a 30 cuadros, enfoque y exposición bloqueados. No se mueve ni hace zoom: los acercamientos se hacen después.
- Sentado o sentada en el centro, en un sofá o una silla sin brazos, de la cabeza a los pies, con las manos siempre dentro del cuadro y aire arriba y a los lados.
- Una luz grande y suave a la izquierda de la cámara, un poco alta. Si se puede, otra pequeña atrás a la derecha, para separar el pelo del fondo.
- Pared lisa a un metro o más de la espalda, de otro color que la ropa y el pelo. La tela verde ayuda, pero no es obligatoria. Ropa lisa y oscura, sin rayas ni logos, y sin verde si la tela es verde.
- Micrófono de solapa, cuarto sin eco y la mirada en el lente.
- Tres tomas completas sin mover nada, una extra de cada frase clave y, al final, cinco segundos en silencio.
- Gestos: una mano arriba en el primer sitio donde se pierden los clientes y la otra en el segundo, porque ahí se posa cada icono; señalar arriba en «quién te escribió» y en «la cita»; señalar abajo con las dos en «Comenta». En lo demás, manos sobre la rodilla.

LA PERSONA ES UNA CAPA QUE SE CAMBIA
- Guárdala como una carpeta de cuadros con fondo transparente (WebP o PNG, 30 por segundo) y un capa.json con, para cada cuadro, dónde están el centro de la cabeza y su radio, los ojos, la boca, los hombros y las manos.
- El avatar y la grabación salen en ese mismo formato. Cambiar uno por otro es cambiar una ruta en datos.js: letras, iconos y cámara leen las posiciones del capa.json, nunca números escritos a mano.
- Suaviza esas posiciones para que nada tiemble con la persona, y rellena las que falten con las vecinas.
- Para quitar el fondo: con tela verde, el filtro chromakey de ffmpeg, con el verde medido en un cuadro. Sin tela, propón una herramienta de recorte que corra en mi computador; antes de instalarla dime cuánto pesa y qué permite su licencia. Revisa pelo, dedos y gafas a tamaño real.
- Con mi grabación, transcríbela con el segundo de cada palabra, dame el texto para corregirlo y mueve letras, cámara y pantallas para que cada palabra se vea cuando la digo. Si mi voz se queda en el video, la imagen de la persona nunca se estira ni se acelera.
- La sala pone la sombra de contacto sobre el sofá. Si me grabo de pie o de lado, vuelve a dibujarla.

SI NO HAY GRABACIÓN: EL AVATAR
Un personaje propio de vinilo mate, hecho con código y sentado en el sofá: cabeza grande, gafas, pelo con volumen, suéter verde tejido, manos con cinco dedos y el pulgar del lado correcto (con la palma hacia la cámara y los dedos arriba, los dos pulgares apuntan hacia el cuerpo; revísalo en cada gesto). Boca que se mueve con las sílabas del guion, parpadeo cada 1 a 3 s, respiración y miradas cortas a los lados. Los gestos son los de la grabación y cada mano tarda 0,4 a 0,5 s en llegar. No se parece a nadie real ni a un personaje conocido. Dímelo claro: es un puesto guardado para una persona.

LA SALA Y LA LUZ
- Un sofá rojo vino de lado a lado, dos cojines crema, cortina marrón de pliegues hondos, pared cálida y una mesa redonda baja que asoma abajo a la derecha.
- Una sola luz que manda: lámpara cálida, grande y suave, desde la izquierda. Un borde de luz a la derecha separa a la persona del fondo.
- El tercio de arriba, donde van las letras, se oscurece un 50 %. Es lo que les da contraste.
- La sala se dibuja una vez en alta calidad y se guarda como imagen. En cada cuadro solo cambian la persona, las letras y las pantallas. Haz la sala más grande que el cuadro, para poder acercarse sin que se vea el borde.

LAS LETRAS
- Archivo condensada y gruesa, en 3D, con canto y orilla redondeada. A su ancho NATURAL: dale el ancho o la altura, jamás los dos. En nuestra primera versión las estirábamos para llenar el espacio; quedaron aplastadas y hubo que rehacerlas todas.
- Una sola palabra fuerte por línea, dorada y tan ancha como quepa, hasta 866 px. Las de apoyo, blancas, encima o debajo, con mayúsculas de 95 a 142 px de alto.
- Van ENCIMA de la cabeza, entre los 330 y los 670 px de alto, centradas en x = 502. En las escenas 4 y 7 la persona se corre y las letras van al lado; en los arcos, rodean la cabeza sin tocarla. La cabeza no tapa ninguna letra: si una palabra no cabe arriba, baja la cámara o corre a la persona. Mide el espacio con el capa.json, en todos los cuadros.
- El dorado va de naranja abajo a amarillo arriba, con una franja de brillo ancha que cruza una sola vez en 0,9 s. Si brilla sin parar, cansa y no se lee.
- Entran letra por letra desde abajo, una cada 0,016 a 0,045 s, cada una en 0,3 s con un solo rebote. Salen todas juntas en 0,15 s.
- Echan una sombra suave sobre la persona, el sofá y la cortina. Sin ella parecen pegadas encima.

LAS ESCENAS (sin voz; con voz mandan mis tiempos)
Entre paréntesis, dónde queda la cabeza (x, y) y su radio, en píxeles.
1. 0,0-1,6 · «Te / lo / digo» en escalera hacia la cámara, cada palabra más grande (92, 130 y 212 px). Persona y sala empiezan borrosas y se enfocan. (540, 905, 118)
2. 1,6-4,6 · «mirándote a los / OJOS», con un marco de puntos alrededor de la palabra; luego «no te faltan / clientes». (600, 960, 132)
3. 4,6-6,4 · Acercamiento. «Se te / PIERDEN» en arco sobre la cabeza; al final las letras se sueltan y caen, y dos tarjetas de clientes se escapan a los lados. (500, 985, 212)
4. 6,4-10,6 · La persona se corre a la derecha. «Tienes buen» y un cuadro dorado con «producto», que gira y se vuelve una estrella con «anuncios» debajo de «pagas»; luego «y te escriben». (700, 790, 134)
5. 10,6-14,0 · «Pero uno quedó en / WHATSAPP» y «otro en / INSTAGRAM». Un icono se posa en cada mano y la sigue. (502, 925, 134)
6. 14,0-17,5 · Plano abierto. «otro en un / EXCEL» y «y otro en un / CUADERNO», con una tira de hoja de cálculo y otra de cuaderno, a mano, detrás de la cabeza. (502, 880, 116)
7. 17,5-19,4 · «Ahí se / ENFRÍA / la venta», en un bloque inclinado. La palabra pierde el dorado y queda fría. Termina con un destello suave de 0,13 s. (730, 965, 138)
8. 19,4-20,9 · «En / [MARCA]» en arco sobre la cabeza, de cerca. (502, 1010, 226)
9. 20,9-23,2 · «juntamos todo en / UN SOLO / LUGAR», y un trazo de luz lo subraya. (502, 955, 142)
10. 23,2-25,0 · La persona baja y le deja sitio a la pantalla. «QUIÉN / te escribió» y la ficha del cliente, que se escribe sola. (502, 1335, 150)
11. 25,0-27,0 · «en qué VA»: un tablero de dos columnas y la tarjeta del cliente que pasa de una a otra en 0,5 s. (502, 1330, 132)
12. 27,0-29,2 · «y cuándo te toca / LLAMARLO»: la tarea de hoy, delante del pecho, que se marca «Hecha». (502, 850, 128)
13. 29,2-31,0 · «LA IA / CONTESTA». Fondo casi negro; la cara queda en dos recortes con borde blanco, los ojos (580 x 182) y la boca (510 x 138), y debajo, un mensaje y su respuesta con el rótulo «Asistente virtual».
14. 31,0-33,4 · «y te aparta la CITA»: cuatro fichas doradas, un cursor que las recorre y la cita que se abre. Si alguien la debe confirmar, dice «Por confirmar». (502, 1235, 132)
15. 33,4-34,9 · «Tú / CIERRAS». Solo la persona y las letras. (502, 1010, 176)
16. 34,9-38,5 · «Comenta / [ORDEN] / [y te envío la información]», una placa oscura de 760 x 296 con mi logo y mi cuenta delante del pecho, y la persona señala hacia abajo. La sala baja al 42 % de luz. Completo antes de los 36,0 s y quieto hasta el final. (502, 1010, 140)
El nuestro dura 29,9 s porque lleva el ritmo de una voz que habla. Mudo cuesta leer algunas frases; por eso aquí hay más aire.

CÁMARA Y PANTALLAS
- La cámara no se queda quieta: en cada escena se acerca un 5 % muy despacio. Entre escenas llega en 0,3 a 0,4 s, frenando; a los planos abiertos y a «Tú cierras» entra en corte seco. Mover la cámara es mover juntas sala, persona y mesa, cada una con su profundidad.
- Orden de capas: sala, letras y tiras de atrás, persona, mesa, letras y pantallas de adelante. Solo las tiras de la escena 6 y los adornos van detrás de la persona; las palabras que hay que leer, nunca.
- Pantallas de unos 850 px de ancho, crema #FFF9EC con esquinas redondas, sombra y texto casi negro. Lo que importa, a 56 px o más. Una pantalla por escena y una sola cosa que cambia en ella.
- Mientras manda una pantalla, la sala se desenfoca de 7 a 20 px. La persona, menos.
- El mismo cliente de ejemplo en la ficha, el tablero, la tarea y la cita, con la misma hora.

QUE SE LEA, POR ENCIMA DE CUALQUIER EFECTO
- Tamaños mínimos en 1080 de ancho: frase 72 px, palabra suelta 150 px, texto de apoyo 56 px, llamada a comentar 66 px; peso 600 o más.
- Contraste mínimo con el fondo, medido en el peor cuadro: 4,5:1 en frases grandes y 7:1 en texto de apoyo.
- Cada frase queda entera y quieta 0,3 s por palabra, y nunca menos de 1 s. Mídelo con código, desde que termina de entrar hasta que empieza a salir. La escena se puede mover; la frase, no.
- En vertical, todo lo importante va entre los 270 y los 1440 px de alto y entre los 64 y los 940 px de ancho: el resto lo tapan los botones de la aplicación. Nada cruza por encima de un texto mientras se lee.
- Deja aire alrededor de cada letra en máscaras y recortes: las tildes, la ñ, la «g» y el «¿» son lo primero que se corta.
- El cierre queda completo y quieto al menos 2,5 s: logo, «Comenta», la palabra, qué recibe quien comenta y mi cuenta. Un cierre que solo dice «comenta la palabra» queda a medias.

CÓMO SE DIBUJA
- Una página con un solo lienzo <canvas> del tamaño final y una función dibuja(t) que pinta el segundo t completo, sin depender del cuadro anterior. El mismo t da siempre la misma imagen, en cualquier orden.
- Prohibido Math.random, Date, setTimeout y las animaciones de CSS. Para el azar, una función con semilla.
- Tres archivos: datos.js (textos, colores, logo y tiempos), efectos.js (piezas que se repiten) y escenas.js. Cambiar una frase no debe tocar el dibujo.
- Espera a que carguen letras e imágenes antes del primer cuadro. Lo que no cambia se dibuja una vez y se reutiliza.
- La persona se lee por cuadros, no reproduciendo el video: adelantar un <video> no siempre cae en el cuadro exacto.
- three.js para las letras y las capas, con cámara de verdad para que haya profundidad. Un brillo suave solo en el dorado y las esquinas apenas oscuras.
- Precarga los cuadros de la persona por grupos y suelta los que ya pasaron: 900 a tamaño completo no caben en memoria.
- Desenfoque de movimiento: una pasada por cada 5 px que se mueva lo más rápido, repartidas en medio cuadro, entre 6 y 40, y promedia. Una palabra que ya llegó no se desenfoca.

CÓMO SE EXPORTA
- Un servidor local de Node en 127.0.0.1 y puppeteer-core abren Chrome sin ventana. No captures la pantalla: es lo más lento.
- La página pide dibuja(i/30) y codifica cada cuadro ahí mismo con VideoEncoder (WebCodecs): avc1.640029, 40 Mb/s variables, por procesador, formato annexb y un cuadro clave al empezar cada parte. Espera cuando haya más de 2 cuadros en cola y manda los trozos a Node en orden, con fetch.
- Trabaja por partes de 60 cuadros, cada una en su archivo. Si Chrome se cierra, ábrelo y sigue en la parte que falta.
- ffmpeg une las partes en orden (con -r 30 antes de la entrada, porque el H.264 suelto no trae tiempos) y deja el MP4: H.264 yuv420p, -crf 18, etiquetas bt709, 30 cuadros por segundo, faststart, sin audio, salvo mi voz o los efectos si los pedí.
- Compara un cuadro del MP4 con el mismo cuadro del lienzo. Si un color plano cambia más de 3 niveles de 255, o si Chrome no trae H.264, manda cada cuadro como PNG a ffmpeg con scale=out_color_matrix=bt709:out_range=tv.

TRES PASOS, SIN SALTAR NINGUNO
Primero escribe en una frase el propósito: quién mira, qué se lleva y qué hace después. Una escena que no le sirva a esa frase, sobra.
1. STORYBOARD. Dibuja con el mismo código del video un cuadro final por escena, a tamaño real, y júntalos en una hoja con el segundo, el texto y qué pasa. Muéstramela y detente hasta que la apruebe.
2. VARIANTES. Con el storyboard aprobado, dibuja las escenas 2, 3, 11 y 16 en tres versiones que se distingan de verdad: A, sala vino con letras doradas, como aquí; B y C, con otro lugar (un estudio de noche, un taller, una cocina de día), otra luz, otra letra gruesa y mis colores. Ponlas lado a lado, con letra (A, B, C…). Puedes recomendar una; elijo yo, o te pido combinar.
3. VIDEO. Solo con el storyboard y la variante aprobados. Antes del final, saca un borrador a la mitad del tamaño para revisar el movimiento. Cada versión lleva número nuevo (video_v1.mp4, video_v2.mp4); nunca reemplaces una anterior.
El video va mudo, aunque la toma traiga sonido: el texto en pantalla lleva la frase completa. Si pido voz, deja la de mi grabación, limpia y en su sitio. Si te doy la voz en un audio aparte, transcríbela con el segundo de cada palabra y haz que todo el video, también la boca del avatar, siga esos tiempos. Música, solo si la pido.
Si pido efectos de sonido:
- Mira el video mudo y anota cada cosa que el ojo sigue, con su segundo exacto: esa es la lista. El nuestro lleva 67 en 28 segundos.
- Cada sonido es el de lo que se ve: un disparo de cámara para el icono de fotos, un bolígrafo para el cuaderno, hielo para «ENFRÍA», monedas para las letras que caen. Lo que es pantalla suena a pantalla: clic, tecleo, aviso.
- Usa grabaciones reales con licencia libre; dime de dónde sale cada una. Nada de tonos sintéticos, platillos ni ruido de fondo continuo, que suena a estática.
- Dos sonidos seguidos nunca son de la misma familia y ninguna grabación se repite. Los clics conservan su brillo. Si algo se mueve, no dejes más de 0,9 s sin sonido.
- El golpe cae en el cuadro del contacto. Mi voz siempre va por encima, y en la llamada final, ya quieta, no entra nada nuevo.
- Voz y efectos juntos quedan en -14 LUFS, con pico por debajo de -2 dB. Con avatar, dime al entregar qué archivos cambio para ponerme yo.

ANTES DE MOSTRARME ALGO
Mira tus propias imágenes; no respondas de memoria. Con un solo «no», corrige y vuelve a mirar.
1. A 200 px de ancho, ¿leo todas las frases sin esfuerzo? ¿Ninguna está tapada, cortada o montada sobre otra?
2. ¿Cada frase cumple tamaño, contraste, tiempo y zona segura, medidos?
3. ¿Hay un color que manda y puedo señalar de dónde viene la luz? ¿Las sombras le hacen caso?
4. ¿Alguien que no conoce la marca entiende sin sonido qué es y qué hacer?
5. ¿Ningún cuadro parece plantilla, diapositiva o calcomanía?
Con el video hecho, además:
6. Saca 6 cuadros por segundo y míralos todos. Mira de a uno los 6 anteriores y los 6 posteriores a cada corte: busca saltos, bordes sin pintar y destellos que no pusiste.
7. Dibuja el mismo segundo dos veces, con otros en medio: deben salir idénticos.
8. Comprueba con ffprobe tamaño, duración, 30 cuadros por segundo y que no haya audio, salvo el que pedí.
9. ¿La cabeza, el pelo o una mano tapan alguna letra, en cualquier cuadro? ¿Alguna letra se ve aplastada o estirada junto a la misma letra en la fuente original?
10. ¿La persona parece sentada ahí, con sombra y con la misma luz de la sala? ¿Los iconos siguen sus manos sin temblar? Si es una grabación, ¿el borde del pelo y los dedos salen limpios?
Al entregar, dime qué revisaste y qué quedó sin resolver.

LÍMITES
Usa solo mis imágenes, mi grabación y lo que dibujes con código. Puedes escribir el nombre de otra aplicación si lo digo en el guion, pero dibuja un icono propio: no copies su logo ni su pantalla. No clones ni inventes mi voz o mi cara sin preguntarme. Nada de generadores de video, plantillas ni cuadros de videos ajenos. Ningún dato de un cliente real.
```
