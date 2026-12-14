---
title: "Hojas hacia atrás"
description: "RedCheck ya permite volver a días pasados como en una agenda de papel. Por qué un día pasado tiene que ser una foto guardada y no una consulta, cómo hacerla inmutable por construcción y el fallo de zona horaria que destapó."
date: 2026-12-06
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Construyendo RedCheck"
  part: 20
  arc: "Trabajando con agentes"
topics: [backend, frontend]
---

En mi agenda de papel siempre podía volver al martes pasado y ver cómo
había acabado el día: lo que taché, lo que pasé a la página siguiente,
lo que ya iba tarde. RedCheck nació como una copia de esa libreta
([parte 1](/blog/redcheck-before-first-commit/)), pero solo enseñaba el
día de hoy. El de ayer desaparecía.

La petición era fácil de decir. Enséñame cualquier día pasado tal y
como estaba al terminar, con las tareas completadas marcadas, las
pendientes sin marcar y las vencidas en rojo. Y que nada de eso pueda
cambiar. Solo hoy se puede editar.

## Una consulta no es una foto

La versión obvia es una consulta. Coges las tareas del usuario, filtras
por fechas y las pintas como habrían estado ese día. RedCheck tiene las
fechas para hacerlo; cuándo se asignó, se completó y se borró cada
tarea.

No se sostiene. Los títulos, las fechas límite y las asignaturas se
editan después, así que el martes pasado enseñaría los títulos de esta
mañana. Desmarcar una tarea borra su fecha de completado, así que una
tarea que terminaste el martes y reabriste el viernes desaparecería del
martes. Y la papelera se vacía sola; una tarea borrada se elimina para
siempre a las 24 horas, así que el pasado iría perdiendo filas poco a
poco.

Un día pasado tiene que ser una foto. Hecha una vez, guardada, y a
partir de ahí solo leída.

## Snapshots

Cada noche a las 00:00:30, justo después del generador de rutinas, un
proceso recorre a todos los usuarios con al menos una tarea y guarda una
snapshot del día que acaba de terminar. La snapshot es el dashboard tal
y como se habría servido a las 23:59:59, congelado en un documento JSON;
cada asignatura con su nombre, y cada tarea con su título, descripción,
prioridad, fecha límite y un estado. `COMPLETED` si se completó ese día,
`OVERDUE` si seguía pendiente con la fecha límite ya pasada, `PENDING`
en cualquier otro caso. Y un pequeño resumen con los recuentos.

Todo lo que se muestra se copia, nunca se referencia. Si mañana cambias
el nombre de una asignatura, no cambia en las snapshots de la semana
pasada, y esa es justo la idea.

La snapshot en vivo reutiliza el propio código del dashboard para montar
la lista. Es a propósito. Si la snapshot tuviera su propia lógica,
tarde o temprano no coincidiría con lo que el usuario vio de verdad ese
día.

## Inmutable por construcción

"Nunca actualizamos snapshots" es una convención, y las convenciones las
rompe el siguiente que escribe una consulta masiva cómoda, o el
siguiente agente. Quería que fuera difícil romperla sin querer.

- **La entidad no se puede actualizar.** Está marcada como `@Immutable`
  en Hibernate, y cada columna es `updatable = false`.
- **El repositorio no puede borrar.** Extiende el `Repository` básico
  de Spring Data, no `JpaRepository`, y solo declara búsquedas y una
  inserción. No hay `delete`, ni un `save` que sobrescriba, ni una
  consulta masiva que usar mal.
- **Crear dos veces no hace nada.** Hay una clave única por usuario y
  fecha, y guardar una snapshot de un día que ya tiene una no hace nada.
  Nunca sobrescribe, sea en vivo o no.
- **La API es de solo lectura.** `GET /tasks/history` devuelve la
  primera y la última fecha; `GET /tasks/history/{date}` devuelve un
  día. Cualquier otro método recibe un `405`.

La única forma de que una snapshot desaparezca es borrar la cuenta, con
un borrado en cascada a nivel de base de datos.

## Los días que nadie fotografió

La funcionalidad salió en diciembre, pero la gente tenía meses de tareas
de antes. Dejar todo eso en blanco no me parecía bien, así que al
arrancar el backend reconstruye cada día que falta, desde la primera
tarea de cada usuario hasta ayer, con el enfoque de consulta que acababa
de descartar.

No es una contradicción, siempre que diga lo que es. Un día reconstruido
se guarda exactamente igual que uno en vivo, igual de inmutable, pero
marcado como `RECONSTRUCTED`. La consulta tiene cuidado con lo que puede
saber. Una tarea cuenta si ya existía al final del día, no se había
borrado todavía y no se había completado un día anterior. Una tarea
completada después aparece como estaba esa noche, pendiente o vencida.
Las asignaturas solo aparecen si tenían alguna tarea ese día, porque no
tienen fecha de creación con la que reconstruirlas.

La misma puesta al día se ejecuta después de cada proceso nocturno, así
que una noche que el proceso no corrió (un despliegue en mal momento, un
fallo) se rellena al día siguiente, marcada como reconstruida. Los días
sin tareas tienen una snapshot vacía, para que el frontend pueda ir día
a día sin huecos.

## ¿Qué medianoche?

Escribir "el día que acaba de terminar" me hizo preguntarme qué día. La
respuesta daba vergüenza. Producción nunca había tenido una zona horaria
configurada. La JVM corría en UTC, así que cada "hoy", cada "fin del
día" y cada tarea programada iban en hora UTC. Los usuarios de RedCheck
están en España. El generador de rutinas de medianoche llevaba desde el
lanzamiento ejecutándose a la una o a las dos de la mañana, según la
época del año.

Nadie se dio cuenta porque nada visible dependía de la hora exacta. Una
snapshot de "el día" sí habría dependido.

Ahora el backend fija `Europe/Madrid` como zona horaria por defecto en
un solo sitio, lo primero en `main`, antes de que arranque Spring, así
que vale en cualquier entorno sin depender de Docker ni de compose. Las
tareas programadas pasaron a la medianoche de verdad. Las fechas límite,
que llegan del navegador en hora local, ahora se comparan también con la
hora local, así que la comprobación de vencidas es correcta alrededor de
medianoche por primera vez.

Las marcas de tiempo antiguas se escribieron como hora UTC y no las
convertí. El único efecto es que los días reconstruidos pueden
desviarse una o dos horas alrededor de medianoche, y esos días ya dicen
que son aproximaciones.

## Pasar hojas en la app

En el frontend, el historial vive en el mismo panel de Tareas que hoy,
no en una página aparte. Encima de la lista hay una cabecera con la
fecha y `‹` y `›`. Al ir hacia atrás, la lista de hoy se cambia por la
snapshot, y el estado de hoy (un formulario abierto, una búsqueda) sigue
ahí al volver.

![El panel de Tareas de RedCheck en un día pasado: "Saturday, Dec 12" entre dos flechas, "Read only" y "Back to today" encima de la lista, una tarea completada marcada y tachada, dos tareas pendientes y una vencida en rojo abajo.](./past-day.webp "Un día pasado. Nada en él es un botón.")

El día pasado también es de solo lectura por construcción. Sus
componentes no pintan ningún control que cambie nada; las casillas son
elementos normales, no botones. Ni siquiera importan una función que
pueda escribir. Lo único interactivo son las flechas, el selector de
fecha y "Volver a hoy".

Se puede pasar de día con las flechas, con `←` y `→` en el teclado o con
un deslizamiento horizontal en el móvil, que hace un pequeño paso de
página. El día va en la URL, así que recargar lo mantiene y el botón de
atrás vuelve a hoy de una vez. El día anterior se pide en segundo plano
mientras miras el actual, así que volver atrás parece instantáneo.

La primera versión usaba el selector de fecha nativo del navegador para
saltar a un día. No encajaba con la app y algunos navegadores lo
colocaban medio fuera de la pantalla, así que lo cambié por un pequeño
calendario dibujado por la propia app, limitado a los días que tienen
snapshot. El "ir a fecha" de la agenda usa ahora el mismo.

![El navegador de días con el calendario abierto en diciembre de 2026: el 7 seleccionado en rojo, hoy, el 14, con borde, los días siguientes en gris y un enlace "Today".](./day-picker.webp "Saltar a una fecha. Los días futuros no se pueden elegir.")

Tras una semana de uso real quité texto, no añadí. El primer aviso
decía "Así terminó tu día" con una línea de resumen debajo. Ahora dice
"Solo lectura" y "Volver a hoy", y la lista habla por sí sola.

## Lo que me llevo

- Si el pasado importa, guárdalo. Reconstruir la historia a partir de
  datos vivos te da la versión de hoy del día de ayer.
- Haz que la inmutabilidad sea una propiedad del código, no una
  promesa. Un repositorio sin método de borrado no se puede usar mal.
- Una aproximación está bien si lleva la etiqueta de aproximación.
- Revisa la zona horaria de tu servidor antes de construir nada que
  diga "hoy".
