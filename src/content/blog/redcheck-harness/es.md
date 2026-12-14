---
title: "Fuera del modelo"
description: "Antes de dejar que los agentes trabajaran en RedCheck de noche, construí un harness que revisa cada llamada a una herramienta contra un contrato firmado por una persona. Specs, contratos, una puerta que falla cerrada y lo que encontró la primera noche."
date: 2026-12-05
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Construyendo RedCheck"
  part: 19
  arc: "Trabajando con agentes"
topics: [ai, devops]
---

Durante casi toda la vida de RedCheck, yo escribía el código y un
asistente me ayudaba. En diciembre la balanza ya se había dado la
vuelta; los agentes escribían la mayor parte y yo revisaba. El siguiente
paso era evidente y daba un poco de miedo. Quería que trabajaran de
noche, mientras dormía, en tareas pequeñas que yo hubiera elegido
durante el día.

El problema es la confianza. Decirle a un modelo "toca solo estos
ficheros" en un prompt es una petición, no una garantía. Una sesión
larga se desvía, un agente confundido "arregla" un test borrándolo, y
un comando encadenado con `;` puede esconder una segunda acción que
nunca leíste. Si algo sale mal a las tres de la mañana, quiero saber
que no podía salir mal desde el principio.

Así que, antes de la primera noche, construí `redcheck-harness`. La idea
central viene de [Yema](https://github.com/gonzalezpazmonica/yema);
dejar las reglas fuera del modelo, en un sitio con el que el modelo no
puede discutir.

## Specs y contratos

Dos documentos, con dos trabajos distintos.

**Una spec dice qué construir.** Es Markdown en el repo de trabajo,
commiteado antes de empezar, con cuatro secciones; contexto, requisitos,
criterios de aceptación y lo que queda fuera. Los criterios de
aceptación son una tabla que el harness lee, y cada fila tiene un
comando que tiene que pasar.

**Un contrato dice qué puede hacer el agente para construirla.** Es
JSON: qué rutas puede escribir, qué comandos puede ejecutar, hasta
cuándo, cuántas acciones puede gastar y qué postcondiciones tienen que
pasar para dar el trabajo por terminado. El contrato guarda además el
SHA-256 de la spec. Si alguien edita la spec después de escribir el
contrato, el harness se niega a activarlo o comprobarlo hasta que exista
una versión nueva del contrato. Nadie puede mover la portería en
silencio, en ninguna dirección.

La regla que más importa es quién activa un contrato. Un agente puede
redactar un borrador a partir de una spec. Solo una persona puede
activarlo, escribiendo su id en una terminal. El agente nunca aprueba ni
amplía sus propios permisos.

## La puerta

Un modelo no puede tocar tus ficheros. Solo pide herramientas, y es el
programa que lo rodea (Claude Code, Codex, OpenCode) el que las ejecuta.
Los tres pueden lanzar un hook antes de cada llamada. Mi hook es la
puerta; lee la llamada, la compara con el contrato activo y responde
permitir o denegar, con un motivo que el modelo lee.

```mermaid
flowchart TD
    A("El modelo pide<br/>una herramienta")
    B("Agente<br/>(Claude Code, Codex, OpenCode)")
    C("Puerta")
    D("Contrato activo")
    E("Permitir o denegar,<br/>con un motivo")
    F("Registro de evidencias")
    A --> B
    B --> C
    D --> C
    C --> E
    C --> F
```

Falla cerrada. Sin contrato, solo lectura. Ante cualquier error o
ambigüedad, deniega. Algunas de las reglas con las que acabó:

- **Los comandos se leen como los lee la shell.** Los operadores fuera
  de comillas (`;`, `&&`, `|`, `>`), `$` y las comillas invertidas se
  deniegan, porque pueden esconder una acción que la puerta nunca ve.
  La única excepción es `cd <repo> && <comando>`.
- **Los comandos tienen que estar en el contrato**, con argumentos
  permitidos detrás. `npm run test` no abre la puerta a `npx vitest run`.
- **Los mensajes de commit siguen `tipo: qué cambió`.** Cualquier otra
  cosa se deniega, con el formato en el motivo.
- **Los push tienen una sola forma**, `git push -u origin <rama>`. Sin
  force, sin tags, sin borrar, y nunca la rama principal. De noche, solo
  ramas `agent/...`.
- **La puerta nunca deja que un agente cambie el propio harness.** El
  repo del harness no está conectado a su propio hook.

Cada decisión va a un registro de evidencias, una línea JSON por
llamada, y cada línea lleva el hash de la anterior. Si cambias o borras
una línea, la cadena se rompe y `harness evidence` lo dice. Leer es
gratis; cada escritura o comando gasta presupuesto del contrato, así que
un agente en bucle se queda sin presupuesto en vez de seguir para
siempre.

## De día y de noche

De día estoy delante. Una sesión interactiva, el contrato activo y,
cuando el agente cree que ha terminado, `harness check` ejecuta todas
las postcondiciones sobre el último commit y saca un informe.

De noche no estoy. Antes de acostarme apruebo un plan; una lista de
tareas, cada una con su spec y un tiempo máximo. El bucle nocturno
arranca un agente nuevo por tarea, guarda su estado en ficheros para
poder seguir después de un fallo, y da a cada tarea su propia rama
`agent/night-*`. No se mergea ni se sube nada a main. Por la mañana,
`harness review` me pasea por cada rama; mergear, borrar o saltar.

## La primera noche

La primera prueba fue aburrida a propósito. Dos ficheros de utilidades
del frontend no tenían tests, así que escribí dos specs que pedían tests
y nada más. El contrato solo dejaba al agente escribir ficheros de test.

Tardó dos minutos y catorce segundos. Dos tareas, dos ramas, las dos
postcondiciones en verde en ambas, y 12 de las 80 acciones que permitía
el contrato. La puerta denegó tres cosas; dos veces un comando
encadenado y una vez un comando que no estaba en la lista. Cada vez, el
agente leyó el motivo, ejecutó los comandos uno a uno y siguió.

![Una terminal ejecutando "python3 -m harness evidence C-0004": 23 decisiones, 20 permitidas, 3 denegadas, cadena intacta, 12 efectos usados, los tres comandos denegados con sus motivos y dos postcondiciones en verde.](./gate-evidence.webp "La evidencia de la primera noche.")

La línea más útil no estaba en los tests. Los dos agentes escribieron,
en su resumen para la mañana, que `npx tsc -b --noEmit` fallaba en la
página de login; una prop `locale` que el tipo del botón de Google no
acepta. Quedaba fuera de la spec, así que ninguno la tocó. El build de
producción de RedCheck no comprueba tipos, así que nada lo había cazado
en meses. Ese mismo botón me ocupó una tarde entera al día siguiente
([parte 22](/blog/redcheck-google-button/)).

## Lo que cambió en mi forma de trabajar

Desde esa noche, cada cambio en cada repo de RedCheck empieza con una
spec. Se ve en el historial de git; casi cada commit `feat:` o `fix:`
tiene justo antes un `docs: add ... spec`. En los nueve días siguientes
al 5 de diciembre, la puerta tomó 4.437 decisiones en casi cien
contratos, y denegó 145.

Casi todas las denegaciones son de las aburridas y útiles. El grupo más
grande es un agente intentando escribir antes de que yo hubiera activado
nada. Otras son un comando que el contrato no tenía, un contrato que se
había quedado sin presupuesto, un mensaje de commit con la forma
equivocada o un contrato cuya hora de inicio aún no había llegado. Cada
una es un momento en el que el agente tuvo que pararse a preguntar en
vez de improvisar.

Algunas reglas salieron de verlo trabajar, no de planificarlo:

- **El agente conoce el contrato.** Al principio aprendía las reglas
  denegación a denegación. Ahora un segundo hook le da un resumen del
  contrato activo al empezar la sesión. Solo informa; la que decide
  sigue siendo la puerta.
- **La memoria solo crece.** Los agentes pueden dejar notas para la
  siguiente sesión, pero solo como ficheros nuevos en una bandeja fuera
  del repo. La revisión de la mañana propone una pequeña pull request
  con ellas, y solo lo que yo mergeo cuenta como revisado.
- **Opus planifica, Sonnet teclea.** Con Claude Code, la sesión va en
  Opus, que puede pasar a un modelo más barato el código que ya ha
  decidido. El informe de la noche enseña el coste por modelo.
- **Nada de tics tipográficos.** Los agentes no pueden añadir guiones
  largos, flechas, emojis ni comillas tipográficas a nada que escriban,
  y los dos puntos en la prosa están racionados. Esa regla tiene su
  propia historia ([parte 24](/blog/redcheck-landing-redesign/)).

## Lo que no puede hacer

La puerta ve llamadas, no lo que pasa dentro de ellas. Si un contrato
permite `npm run test`, los tests pueden hacer lo que hagan los tests.
Por eso va junto al sandbox del propio agente en vez de sustituirlo, y
por eso el README lo dice en su primera pantalla.

Tampoco hace buenas las specs. Una spec vaga con un contrato holgado da
un trabajo vago, solo que con un registro de auditoría perfecto. El
harness movió mi esfuerzo de teclear código a escribir specs, y esa
resultó ser la mitad más difícil y más útil.

## Lo que me llevo

- Una regla en un prompt es una petición. Una regla en un hook es una
  regla.
- Falla cerrado. El día que no estás mirando es el día que aparece el
  caso ambiguo.
- El agente nunca debería aprobar sus propios permisos, aunque sea él
  quien los escriba.
- Lee las notas del agente, no solo su diff. El mejor hallazgo de la
  primera noche estaba fuera de la tarea.

El harness es open source, como el resto de RedCheck, y sigue siendo un
proyecto de aprendizaje. Cada pieza existe porque quería entender qué
hace de verdad un harness.
