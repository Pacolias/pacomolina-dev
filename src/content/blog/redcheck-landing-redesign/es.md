---
title: "El bolígrafo rojo"
description: "La landing de RedCheck parecía la de cualquier startup de IA. Una dirección de diseño escrita, casi toda una lista de cosas que no hacer nunca, una reconstrucción alrededor de una sola marca a mano y las mismas reglas aplicadas al texto y a los agentes que lo escriben."
date: 2026-12-13
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Construyendo RedCheck"
  part: 24
  arc: "Trabajando con agentes"
topics: [frontend, ai]
---

En la [parte 12](/blog/redcheck-landing/), RedCheck estrenó puerta de
entrada. Funcionaba, y en diciembre ya no podía ni mirarla. El titular
decía "Your day, organized by Artificial Intelligence", con las dos
últimas palabras en rojo. Debajo, una ventana falsa de macOS repetía
cada ocho segundos una IA ordenando tareas sobre rotar claves de
servidor y credenciales de AWS. Para una agenda pensada para
estudiantes.

Alrededor estaba el kit completo. Inter, la fuente por defecto de medio
internet. Brillos rojos y verdes difuminados en el fondo, una cuadrícula,
partículas que seguían el scroll, una barra de progreso de lectura,
tarjetas redondeadas con sombras suaves y flechas en todos los botones.
Nada estaba mal. Nada era RedCheck tampoco. Cambias el logo y servía
para vender cualquier cosa con "IA" en el nombre.

## Primero, escribir la dirección

Antes de cambiar un píxel, escribí cómo debería verse RedCheck, en una
sección que los dos repos web (la app y la landing) comparten palabra
por palabra. Un cambio en uno exige el mismo en el otro.

La parte positiva es corta. RedCheck es el tick rojo del bolígrafo de
un profesor sobre una mesa oscura. Rojo y verde de marca, blanco y dos
tonos oscuros, y ningún otro color salvo que los datos lo necesiten.
Fraunces para los titulares, en grande; Atkinson Hyperlegible Next para
todo lo demás. Esquinas rectas o con un radio pequeño, según la
jerarquía. Y un solo elemento memorable, el tick dibujado como un trazo
de bolígrafo, donde va toda la audacia. El resto, tranquilo.

La parte larga es una lista de cosas que no hacer nunca:

- guiones largos, comillas angulares y comillas tipográficas;
- emojis como iconos o decoración;
- flechas en botones o enlaces;
- etiquetas en MAYÚSCULAS encima de los títulos;
- números delante de cosas que no son una secuencia;
- una sola palabra destacada en un titular;
- la misma tarjeta redondeada con sombra suave para todo;
- aparecer deslizando hacia arriba en cada sección;
- líneas de "etiqueta: explicación" en los textos.

Casi toda esa lista describe la landing antigua. También describe cómo
es por defecto una interfaz generada, y esa es la idea. Los agentes
escriben ya casi todo el código de RedCheck
([parte 19](/blog/redcheck-harness/)), y un agente a su aire tira
exactamente de esas cosas. La lista existe para poder señalar una línea
en vez de discutir de gustos.

## Una sola marca

El nuevo hero es una lista de tareas sobre papel pautado, con un poco de
grano. Un bolígrafo rojo tacha la primera tarea, palabra por palabra, y
dibuja un tick al lado. Es lo único de la página que se mueve solo.

![La landing de RedCheck en junio y en diciembre. Junio: una página oscura con "Your day, organized by Artificial Intelligence" en una sans gruesa, las dos últimas palabras en rojo, y una ventana falsa de app. Diciembre: una página clara con "Your day, in the right order." en una serif grande, y una lista pautada donde la primera tarea está tachada en rojo con un tick a mano.](./landing-before-now.webp "Junio y diciembre.")

La primera versión de ese hero era limpia y plana; un fondo liso, un
tick fino, la misma serif para el titular y para las tareas. Después de
compararla con las referencias (webs con tipografía segura, mucho
contraste y marcas hechas a mano), ganó una superficie, un trazo más
entintado y un contraste claro entre la serif del titular y la sans de
las tareas. Las casillas desaparecieron. En papel no marcas una casilla;
tachas la línea.

El tachón llevó más vueltas que nada. Una raya dibujada sobre una frase
entera se rompe cuando la frase salta de línea en un móvil, así que el
bolígrafo ahora tacha cada palabra por separado y sigue al texto a
cualquier ancho. Tenía que apoyarse en las líneas del pautado, a media
altura de las palabras, y el tick tenía que caer junto a la última.
Detalles que son obvios cuando están mal.

## Una libreta, no una plantilla

El resto de la página se convirtió en bandas de una misma libreta.
Secciones a todo el ancho que cambian de tono de golpe en vez de una
columna de tarjetas. Las funcionalidades pasaron a ser diapositivas, de
una en una, con su nombre, una frase y una captura enmarcada, que
avanzan solas con la línea del bolígrafo debajo como barra de progreso.
También se pasan deslizando o arrastrando. El ejemplo del chat con la
IA se reproduce en una ventanita, en bucle. La historia del fundador se
fue a su propia página, Sobre RedCheck.

![La landing de RedCheck en un móvil en modo claro: el logotipo y un botón de menú de dos líneas, "Your day, in the right order." en una serif grande, el botón verde "Try the demo" y la lista pautada con "Networks lab" tachado en rojo.](./landing-phone.webp "En el móvil, las tareas tienen nombres más cortos.")

Conectar un asistente ([parte 23](/blog/redcheck-mcp/)) pasó a ser la
primera diapositiva, y `/connect` tuvo su propia página con las mismas
bandas; eliges tu asistente y el bolígrafo dibuja una línea debajo.

127 commits en seis días, y casi todos tienen una spec commiteada justo
antes. Una de esas specs tiene una frase de la que no estoy orgulloso.
Una parte anterior se había dado por terminada sin que nadie mirara la
página, mientras el servidor de desarrollo servía estilos viejos. Desde
entonces, una captura forma parte del trabajo. Nada está hecho hasta que
se ha visto, en el ancho del móvil y del ordenador, en los dos temas.

## Las mismas reglas para las palabras

La lista de lo que no hacer no es solo visual. Los textos de la app y de
la landing tenían los mismos tics; guiones largos, comillas angulares en
los textos en español, flechas en las rutas de menú (`Ajustes → Apps
conectadas`) y párrafos donde bastaba una frase.

Así que los dos pasaron por una limpieza de textos. Sin guiones largos,
solo comillas dobles rectas, las rutas de menú en palabras ("Abre
Ajustes y ve a Apps conectadas") y nada de más de 160 caracteres fuera
de las páginas legales. Un test en cada repo revisa cada texto, así que
uno nuevo no puede volver a traerlos.

La primera limpieza me enseñó algo. Cambió casi todos los guiones largos
por dos puntos, y el resultado sonaba igual de mecánico. Dos puntos
detrás de cada etiqueta son el mismo tic con otro carácter. Una segunda
pasada reescribió esos textos con un punto, una coma o un punto y coma,
o simplemente los reescribió para que sonaran a escritos por una
persona.

## Y para los agentes

La regla que dura es la que está en la puerta. El harness rechaza ahora
cualquier escritura, mensaje de commit o pull request que añada una
flecha, un guion largo, un emoji o unas comillas que no sean las dobles
rectas. Los dos puntos en la prosa están racionados en vez de
prohibidos; cada texto puede añadir unos dos puntos de "etiqueta:
explicación", más otros por cada punto y coma que añada. Un agente que
escribe un guion largo recibe una denegación que dice qué carácter, y
qué usar en su lugar.

Es una regla rara para una herramienta de seguridad, y es de las más
útiles. Una dirección de diseño en un documento es un deseo. En la
puerta, es la forma en que se escriben los próximos mil textos.

## Lo que me llevo

- Escribe la dirección de diseño antes del diseño. La mayor parte será
  una lista de cosas a las que vas a decir que no.
- Gasta la audacia en un solo elemento. Todo lo demás está más tranquilo
  gracias a eso.
- Nada está hecho hasta que alguien lo ha mirado, en cada ancho y cada
  tema en los que sale.
- Cambiar un tic por otro no es arreglarlo. Unos dos puntos no son un
  guion mejor.
- Si los agentes escriben tus textos, pon tu estilo donde no puedan
  ignorarlo.

La nueva landing está en [redcheckapp.com](https://redcheckapp.com).
