---
title: "RedCheck, hablando"
description: "RedCheck ya tiene un servidor MCP, así que Claude, ChatGPT o Gemini pueden usar tu agenda. Por qué es una capa fina sobre la API, cómo inicia sesión cada usuario con OAuth, qué token recibe un asistente y el primer inicio de sesión real que decía que había caducado."
date: 2026-12-07
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Construyendo RedCheck"
  part: 23
  arc: "Trabajando con agentes"
topics: [ai, backend]
---

Casi toda mi planificación no empieza en RedCheck. Empieza en un chat.
"Tengo tres exámenes en dos semanas y una práctica para el jueves;
ayúdame a repartirlo." El asistente me da un buen plan, y luego lo paso
a RedCheck a mano, tarea a tarea.

Ese último paso no debería existir. Desde el 7 de diciembre, Claude,
ChatGPT y Gemini pueden usar RedCheck directamente, a través de un
servidor MCP en `mcp.redcheckapp.com`. Puedes preguntar qué tienes
vencido, convertir en tareas una lista que dictas, planificar el día con
SmartCheck AI, tomar notas o mover cosas por el calendario, hablando.

## Una capa fina

MCP (Model Context Protocol) es la forma estándar de que un asistente
llame a herramientas de otro servicio. Un servidor MCP declara sus
herramientas, el asistente decide cuándo llamarlas y el servidor hace el
trabajo.

La primera decisión fue lo que el servidor no iba a hacer. Nunca toca la
base de datos. Cada herramienta es una llamada a la misma API REST que
usa la app web. Así que quién es dueño de qué, las validaciones y las
reglas especiales de las cuentas demo se quedan en el backend, escritas
una sola vez. Si el servidor MCP tuviera su propio camino hasta los
datos, cada regla necesitaría una segunda copia, y las copias acabarían
siendo distintas. Acababa de dedicar un post a lo que pasa cuando la
lógica se copia ([parte 18](/blog/redcheck-routine-days/)).

Antes de escribir ninguna herramienta, le pedí a un agente un inventario
de cada endpoint del backend, como una investigación de solo lectura.
Salieron dos cosas.

**Los errores no servían.** Casi todos los errores que lanzaban los
servicios, desde "tarea no encontrada" hasta "esta asignatura ya
existe", llegaban al cliente como un 500 genérico. Una persona puede
encogerse de hombros ante "algo ha ido mal"; un asistente necesita saber
si ha pedido algo incorrecto o si el servidor está caído. Así que el
backend tiene ahora un gestor de errores global que responde en un
formato estándar (el `ProblemDetail` del RFC 9457), con errores por
campo cuando falla una validación. Un recurso que no existe y uno que es
de otro usuario devuelven el mismo 404, para que nadie pueda saber que
existe una tarea ajena. El servidor MCP le pasa al asistente el mensaje
del backend, y nunca el cuerpo de un 5xx, que podría contener detalles
internos.

De rebote, la página de registro por fin dice el motivo real cuando
falla. Antes, cualquier fallo decía que tu email ya estaba registrado,
aunque fuera el nombre de usuario, o el servidor estuviera caído.

**La API tenía formas con las que un asistente tropezaría.** Las
ediciones sustituyen el objeto entero, así que "cambia la fecha límite"
borraría todos los campos que el asistente no mandara. Las herramientas
de edición del servidor leen el objeto actual, cambian solo lo que se ha
pedido y lo devuelven. Las tareas cuelgan de su asignatura en la API,
así que cada listado devuelve los dos ids juntos. Y las asignaturas se
pueden nombrar en vez de buscarlas; un nombre desconocido es un error
que lista las que existen, y nunca se crea una asignatura sin querer.

## Lo que ofrece

Treinta y nueve herramientas entre tareas, asignaturas, rutinas, el
calendario, notas, la papelera y SmartCheck AI. Cada una lleva las
pistas de MCP (solo lectura, destructiva, idempotente), para que un
asistente pueda preguntar antes de borrar. Borrar una tarea la manda a
la papelera; borrar una nota es permanente, y está marcado como
destructivo.

También hay unos cuantos prompts, puntos de partida ya hechos como
"planifica mi día", "vaciar la cabeza", "fin del día" y "repaso
semanal", y un recurso con una guía que explica cómo funciona RedCheck,
para que el asistente no tenga que adivinar que una rutina es una
plantilla y no una tarea.

## Iniciar sesión

La primera versión cogía un token de su configuración. Eso me vale a mí
en mi portátil, y a nadie más. Para añadir RedCheck a Claude.ai o a
ChatGPT, cada persona tiene que iniciar sesión con su propia cuenta. Eso
es OAuth, y ahí se fue casi todo el trabajo.

La especificación de MCP describe el flujo, y el servidor lo sigue. Es
su propio servidor de autorización. Un cliente que se conecta sin token
recibe un 401 que apunta a los metadatos del servidor, se registra solo
y manda al usuario a una página de login de RedCheck. El usuario entra
(con contraseña o con Google), ve qué se le pide y lo permite. El
cliente recibe un código, lo canjea con PKCE y obtiene un token.

Lo interesante es qué token.

## No es el token de la app web

La sesión de la app web es un JWT que dura 24 horas y abre todo lo que
el usuario puede hacer. No es lo que quieres darle a un asistente
durante meses. Así que el backend tiene ahora un segundo tipo de token,
hecho solo para esto.

- **Dura 90 días**, y no hay tokens de refresco. Cuando caduca, el
  asistente te pide que vuelvas a iniciar sesión.
- **Solo se guarda su hash.** El token en claro se devuelve una vez, al
  cliente, y no se escribe en ningún sitio por mi parte.
- **Abre menos.** No llega a los ajustes de la cuenta, a la contraseña,
  a las rutas de administración ni a los endpoints de tokens, así que un
  token filtrado no puede crear más tokens ni borrar la cuenta.
- **Lo puedes revocar.** Ajustes tiene una sección nueva, "Apps
  conectadas", con cada app, cuándo se conectó, cuándo se usó por última
  vez y cuándo caduca, y un botón para revocarla. El servidor guarda en
  caché la comprobación de cada token 60 segundos, así que una
  revocación surte efecto en menos de un minuto.
- **La demo es de solo lectura.** Las cuentas demo las comparte todo el
  que prueba RedCheck. A través de MCP pueden leer pero no escribir,
  para que un asistente no pueda destrozar la demo a todos los demás.

El JWT de la web solo vive lo que dura el inicio de sesión, en memoria y
asociado a la petición pendiente, y nunca se escribe en ningún sitio.

## "Este inicio de sesión ha caducado"

El primer inicio de sesión real desde Claude.ai funcionó. Claude listó
las herramientas y podía leer mis tareas. Y el navegador decía "Este
inicio de sesión ha caducado".

El log lo explicaba. El formulario de consentimiento se había enviado
dos veces. El primer envío aprobó el inicio de sesión y redirigió a
Claude con el código. El segundo encontró el inicio de sesión ya usado y
enseñó la página de caducado. Un doble clic, una recarga o el botón de
atrás hacen eso, y la página parecía un fallo cuando la conexión había
funcionado.

Peor aún, con un doble clic rápido, el navegador puede descartar la
primera respuesta. Entonces la redirección con el código se pierde, y la
conexión falla de verdad.

Ahora un inicio de sesión terminado se recuerda diez minutos (su id, su
redirección y su código; nunca el token). Un envío repetido mientras el
código no se ha usado vuelve a redirigir al mismo sitio. Una vez
canjeado el código, enseña una página de "hecho" en vez de un error.

## Que se encuentre

Una funcionalidad que nadie encuentra no existe. La primera versión
mencionaba el servidor en una línea al final de Ajustes, y "añade un
conector con esta URL" no le dice nada a la mayoría de la gente.

![La guía "Use RedCheck from your AI" de RedCheck: la URL del conector con un botón para copiarla, pestañas para Claude, ChatGPT y Gemini, y cuatro pasos numerados para Claude.](./connect-modal.webp "La guía dentro de la app. Todos los asistentes tienen los mismos cuatro pasos.")

Ahora hay una guía con los pasos para cada asistente, a la que se llega
desde la barra lateral, la paleta de comandos, el último paso del
onboarding y una tarjeta en el dashboard que se esconde sola cuando ya
has conectado algo. La landing tiene una página pública, `/connect`, con
los mismos pasos, una URL que le puedes mandar a alguien.

![La sección Connected apps de los Ajustes de RedCheck en modo oscuro, sin apps conectadas todavía, con la URL del conector y un botón "How to connect".](./connected-apps.webp "Ajustes, Apps conectadas. Donde le quitas el acceso a un asistente.")

## Lo que me llevo

- Mantén fino el servidor MCP. Cada regla que reimplementa es una regla
  que puede desviarse.
- Los asistentes leen los mensajes de error. Haz que digan qué ha
  pasado y qué hacer.
- No le des a un asistente tu sesión. Dale un token hecho para él; más
  largo, más limitado y revocable.
- Los usuarios reales hacen doble clic. Un formulario que solo se puede
  enviar una vez tiene que sobrevivir a que lo envíen dos.

Si usas Claude, ChatGPT o Gemini, los pasos están en
[redcheckapp.com/connect](https://redcheckapp.com/connect).
