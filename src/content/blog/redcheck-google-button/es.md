---
title: "Un botón que no es mío"
description: "Iniciar sesión con Google volvió a RedCheck después de tres meses oculto. Luego hicieron falta cinco arreglos en una tarde para que un botón que vive en un iframe de Google siguiera el idioma y el tema de la app."
date: 2026-12-06
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Construyendo RedCheck"
  part: 22
  arc: "Trabajando con agentes"
topics: [frontend]
---

"Iniciar sesión con Google" salió en RedCheck el 10 de septiembre y se
ocultó ese mismo día. La pantalla de consentimiento del proyecto de
Google Cloud todavía declaraba los permisos de una idea antigua
(sincronizar con Google Calendar), así que Google la marcó como
"requiere verificación", y cada inicio de sesión real acababa en la
página de error de Google. Oculté toda la sección detrás de un flag
fijo en el código y dejé todo lo demás en su sitio; el endpoint del
backend, las variables de entorno y el botón.

El 6 de diciembre la pantalla de consentimiento dejó de pedir
verificación. El plan era un cambio de una línea; cambiar el flag. Me
llevó la tarde.

## Un aviso que ya me habían dado

El día anterior, la primera noche del harness
([parte 19](/blog/redcheck-harness/)) había dejado una nota en el
informe de la mañana. La comprobación de tipos fallaba en la página de
login; el código pasaba una prop `locale` al componente del botón de
Google, y ese componente no la acepta. Nada lo había detectado porque el
build de producción no comprueba tipos.

Así que el primer commit del día quitó la prop. Con ella se fue lo
único que intentaba, sin éxito, poner el idioma del botón.

## El idioma equivocado

Con el botón de vuelta, salía siempre en español, aunque RedCheck
estuviera en inglés. En la librería de React que uso, el idioma no va en
el botón. Va en el provider que carga el script de Google, que lo añade
a la URL del script. Y el provider memoriza su contexto sin el idioma
entre sus dependencias, así que cambiar la prop después no hace nada.
Hay que volver a montar el provider cuando cambia el idioma.

Mismo commit, segundo fallo. Al cambiar entre claro y oscuro, el botón
daba un salto. El tema es una de las opciones del botón, así que cada
cambio de tema lo vuelve a pintar y Google sustituye el iframe. Sin un
ancho fijo, el iframe nuevo se dimensiona según su contenido, y el
diseño se mueve mientras carga. Le puse un ancho fijo.

## El rebote

El diseño dejó de moverse, pero el botón seguía rebotando a la vista con
cada cambio de tema o de idioma. Todo lo demás de la tarjeta se quedaba
quieto; solo parpadeaba el botón de Google.

Una caja fija no puede esconder esto. Cada cambio hace que Google tire
el iframe y cargue uno nuevo desde sus servidores, y el momento en
blanco mientras carga es el rebote. La única forma de evitar el momento
en blanco es no recargar nunca el iframe.

Así que la página ahora pinta cuatro botones, una sola vez cada uno;
español e inglés, claro y oscuro, apilados en la misma caja. Un cambio
de tema o de idioma solo cambia cuál se ve, con CSS. No se recarga nada.
Eso me obligó a dejar el componente de botón de la librería y llamar
directamente a `renderButton` de Google, porque el componente toma el
idioma del provider, un idioma por provider.

## El logo

Ya estaba quieto y en el idioma correcto, y apareció otra cosa. La "G"
se veía más grande en modo claro que en modo oscuro.

Eso es diseño de Google, no un fallo. El estilo oscuro dibuja la G
dentro de un círculo blanco; el claro dibuja una G suelta, que es más
grande. El botón es un iframe de Google, así que la página no puede
cambiar el tamaño de nada de dentro.

La decisión rápida fue usar el estilo oscuro en los dos temas, para que
la G tuviera siempre el mismo tamaño. En modo claro quedaba mal; un
botón negro en una tarjeta blanca.

## Mi propio botón

Lo que yo quería de verdad no existía entre las opciones de Google; la G
dentro de su círculo blanco, en los dos temas, con el resto del botón
claro en modo claro y oscuro en modo oscuro.

Así que lo dibujé. El login de RedCheck enseña ahora su propio botón, y
el botón real de Google está justo encima, totalmente transparente. Ves
el mío; pulsas el de Google. El flujo de inicio de sesión no cambia
nada, y el backend nunca se enteró de nada.

![La tarjeta de login de RedCheck en modo claro y oscuro, una al lado de la otra. Bajo el botón Demo, "Continue with Google" en un botón claro a la izquierda y uno oscuro a la derecha, los dos con la misma G en un círculo blanco.](./login-light-dark.webp "El mismo botón en los dos temas. Lo que ves es mío; lo que pulsas es de Google.")

Tiene costes conocidos, y los escribí en la spec antes de hacerlo. Va
en contra de las guías de marca de Google para el botón. Y si el clic
sigue llegando al iframe invisible solo se puede comprobar en un
navegador real, a mano; ningún test unitario puede hacer clic a través
del iframe de Google.

## Por qué hicieron falta cinco intentos

Cada arreglo era correcto para el problema que tenía delante. El
problema era el orden. Fui arreglando el síntoma que veía (el idioma,
luego un salto, luego un rebote, luego un logo) sin dar un paso atrás
para preguntarme qué controlaba de verdad.

La respuesta era casi nada. El botón es un documento de otro origen
dentro de mi página. Puedo elegir entre tres estilos, unos cuantos
tamaños y un idioma, y ya está. Cada arreglo hasta el cuarto era una
negociación con ese iframe. El último dejó de negociar y se quedó solo
con la parte que no podía sustituir; el clic.

## Lo que me llevo

- Lee las notas del agente. La noche anterior había señalado este mismo
  botón.
- Cuando un componente no es tuyo, haz la lista de lo que controlas de
  verdad antes de arreglar nada. Con el botón de Google, es una lista
  corta.
- Una recarga que no ves venir es un rebote que no puedes esconder. Si
  el contenido viene del servidor de otro, píntalo una sola vez.
- Escribir un compromiso antes de aceptarlo lo convierte en una
  decisión en vez de en un accidente.

Ya se puede entrar a RedCheck con Google otra vez. En tu idioma, en tu
tema y sin que el botón salte.
