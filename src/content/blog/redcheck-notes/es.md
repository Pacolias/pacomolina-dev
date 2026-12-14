---
title: "Markdown sin Markdown"
description: "Un usuario pidió notas libres en RedCheck. Primero salió un textarea sin más; luego Markdown, con un editor pensado para quien nunca ha escrito una línea, y checklists que se marcan mientras lees."
date: 2026-12-06
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Construyendo RedCheck"
  part: 21
  arc: "Trabajando con agentes"
topics: [frontend, backend]
---

En septiembre, un usuario de RedCheck envió una sugerencia desde el
formulario de feedback de Ajustes: un apartado para escribir notas,
"para que fuese aún más como una agenda". Su ejemplo era justo el tipo
de cosa que no encaja en ningún otro sitio: que no se le olvidara que
las prioridades de estudio de ese fin de semana eran Álgebra III y
Estocásticos.

![La sugerencia en el panel de desarrollador de RedCheck: un apartado para notas, "para que fuese aún más como una agenda", con el ejemplo de las prioridades del fin de semana y la idea de un icono debajo del mapa de calor. Debajo, los botones de estado, la caja de nota interna y una respuesta lista para enviar.](./feedback.webp "La sugerencia original, tal y como llegó a mi bandeja de feedback. El email del autor está difuminado.")

Tenía razón en que no tenía hueco. Las tareas tienen fecha límite y
asignatura. Los eventos tienen fecha. Nada en RedCheck guardaba texto
libre. En mi agenda de papel, ese trabajo lo hacían los márgenes.

## Primero, la versión aburrida

La mitad del backend fue pequeña a propósito. Una `Note` pertenece a un
usuario y tiene un contenido, de hasta 5.000 caracteres, y dos marcas de
tiempo. Sin asignatura, sin fecha, sin borrado lógico. Cuatro endpoints
(listar, crear, editar, borrar), todos limitados al usuario actual, y un
usuario nunca puede leer ni tocar la nota de otro. Usé los eventos del
calendario como plantilla para cada capa, así que no había nada nuevo
que revisar salvo el dominio.

La mitad del frontend fue un modal con una lista y un textarea, que se
abre desde un botón "Notas" bajo el mapa de actividad, donde lo había
pedido el usuario que lo sugirió. Salió el mismo día, y funcionaba.

Luego lo usé. Una nota con prioridades pide una checklist. Una nota con
tres apartados pide títulos. El texto plano valía para una línea y se
quedaba corto para todo lo demás.

## La respuesta obvia, y su problema

La respuesta obvia es Markdown. Es texto plano, así que el backend no
cambia nada. Es lo que cualquier desarrollador ya escribe. Y las notas
antiguas, escritas en texto plano, ya son Markdown válido.

El problema es el usuario. La mayoría de la gente que planifica su
semana en RedCheck no ha escrito `- [ ]` en su vida, y no debería
necesitarlo. Si el editor espera que sepan la sintaxis, dar formato es
una funcionalidad que solo puedo usar yo.

Así que el requisito pasó a ser este; las notas son Markdown, y
escribirlas no exige saber Markdown.

## Un editor que escribe la sintaxis por ti

![El editor de notas de RedCheck en modo claro: pestañas Write y Preview, un contador 220/5000 y un botón "?", una barra con negrita, cursiva, título, listas, checklist, enlace, cita, código y tabla, y debajo una nota en Markdown.](./note-editor.webp "El editor. La barra escribe la sintaxis; tú no tienes que hacerlo.")

- **Una barra de herramientas.** Negrita, cursiva, título, listas con
  viñetas y numeradas, checklist, enlace, cita, código y tabla. Cada
  botón envuelve la selección, o se aplica a la línea actual en los
  formatos de bloque, o inserta la sintaxis con el cursor en su sitio si
  no hay nada seleccionado. Pulsarlo otra vez sobre texto con formato lo
  quita, así que se comporta como el botón de un procesador de textos.
- **Atajos** para los tres más comunes; Ctrl o Cmd con B, I y K.
- **Listas que continúan.** Pulsa Enter dentro de un elemento de lista y
  el siguiente empieza solo; las numeradas cuentan hacia arriba y los
  nuevos elementos de checklist empiezan sin marcar. Pulsa Enter en un
  elemento vacío y la lista se acaba. Esto importa más que la barra. Es
  lo que hace que una lista se sienta como una lista y no como una
  sintaxis.
- **Una pestaña de vista previa** que enseña la nota tal y como va a
  quedar.
- **Una chuleta** detrás de un botón "?"; ocho líneas, la sintaxis a la
  izquierda y el resultado a la derecha. Se cierra con otro clic o con
  Escape, y ese Escape no cierra el modal entero.

La pila de deshacer fue una pequeña pelea. Cambiar el valor de un
textarea desde JavaScript borra el historial de deshacer del navegador,
así que un Ctrl+Z después de usar la barra no haría nada. El editor
inserta el texto con `document.execCommand("insertText")`, que el
navegador registra como si fuera tecleo, con una alternativa para los
navegadores que no lo admiten.

Toda la lógica de texto vive en funciones puras; aplicar un formato a
una selección, continuar una lista, marcar una casilla en una línea
concreta y sacar la primera línea de una nota sin sintaxis para la
lista. Son la parte más probada de la funcionalidad, porque es donde
viven los casos límite (una selección de varias líneas, quitar un
título, una lista numerada en el elemento 9).

## Lo importante es leer

Casi siempre, una nota se lee, no se escribe. Al abrir una ahora se ve
renderizada, con Editar y Borrar al lado.

![Una nota renderizada en modo oscuro titulada "Weekend priorities", con una palabra en negrita, una checklist con un elemento marcado en rojo y dos sin marcar, y una cita al final.](./note-rendered.webp "Una nota tal y como la lees. Las casillas funcionan.")

Las checklists son casillas de verdad. Marcar una mientras lees cambia
el `[ ]` de esa línea por `[x]` en el texto y guarda la nota en el
momento, sin abrir el editor. Si falla el guardado, la marca se deshace
y un aviso de error lo dice. La línea sale de las posiciones en el texto
original que da el parser de Markdown, así que marcar el tercer elemento
nunca toca el primero.

Ese fue el momento en que la funcionalidad dejó de ser "soporte de
Markdown" y se convirtió en una página de agenda. Escribe el viernes las
prioridades del fin de semana y táchalas el domingo.

## Lo que una nota no puede hacer

Una nota es algo que un usuario escribe y luego lee, y no debería poder
hacer nada más. Renderizar contenido de usuarios es justo donde eso es
fácil de hacer mal.

- **Nada de HTML.** El HTML dentro de una nota se enseña como texto,
  nunca se ejecuta.
- **Nada de enlaces peligrosos.** Los enlaces se abren en otra pestaña
  con `noopener noreferrer`, y las URL `javascript:` se descartan.
- **Nada de imágenes.** Una imagen en una nota enseña su texto
  alternativo en vez de cargarse. Una nota no puede traer contenido de
  fuera, ni avisar a un servidor de que alguien la ha abierto.

Las librerías de Markdown solo se cargan con el modal de notas, que ya
era diferido, así que nada de esto pesa en la primera carga del
dashboard.

## Dos autores, una nota

Unos días después, las notas tuvieron un segundo autor; los asistentes
de IA, a través del servidor MCP de RedCheck
([parte 23](/blog/redcheck-mcp/)). Eso planteó una pregunta que el
textarea nunca tuvo que responder. ¿Qué pasa si Claude edita una nota
mientras tú editas la misma en la app?

La API no tiene versiones, así que la herramienta MCP para editar una
nota exige el `updatedAt` que leyó, y se niega si la nota cambió entre
medias. El asistente tiene que volver a leerla en vez de pisar tu
edición.

## Lo que me llevo

- Saca primero la versión aburrida. El textarea me dijo cuál era la
  funcionalidad de verdad.
- Un formato solo es una funcionalidad si tus usuarios pueden usarlo.
  La barra y las listas que continúan son lo que hace usable Markdown
  para alguien que nunca ha oído hablar de él.
- Haz interactiva la lectura donde importa. Marcar una checklist sin
  abrir un editor es lo que convirtió las notas en una página de agenda.
- Renderizar texto de usuarios es una decisión de seguridad. Decide qué
  no puede hacer una nota antes de decidir cómo se ve.

Gracias al usuario que lo pidió. Si tienes la siguiente idea, el
formulario de feedback en Ajustes sigue siendo la forma más rápida de
llegar a mí.
