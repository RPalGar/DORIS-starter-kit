---
type: perfil
title: Ciclo de vida de sesión — estado por sesión, reconciliación y regla anti-confabulación
proyecto: nucleo
tags: [nucleo, ciclo_vida, sesion, checkpoint, concurrencia, integridad, activo]
valid_from: TODO-FECHA-ISO
status: active
superseded_by: ""
source: user
---

# Ciclo de vida de sesión

Reglas que gobiernan cómo se abre, se mantiene y se cierra una sesión de trabajo.
Nacen de fallos reales detectados usando DORIS en producción: checkpoints que no se
disparan sin turno, sesiones sin cerrar, y un único archivo de estado global que
distintos procesos se pisaban entre sí.

> **Precedencia.** Estas reglas son de núcleo y por tanto **mandan sobre lo que digan
> las skills instaladas** si hubiera discrepancia (p. ej. una skill que aún hable de un
> `sesion_activa.md` único como fuente de verdad). El núcleo se carga al arrancar; es la
> fuente autoritativa.

---

## Regla A — Estado por sesión, no global

**El problema:** un único `nucleo/sesion_activa.md` que se sobrescribe. Con dos chats
en paralelo, dos proyectos o dos dispositivos, ambos compiten por el mismo estado:
condición de carrera y atribución errónea.

**La regla:** cada sesión tiene **su propio archivo** en:

```
cerebro/sesiones/activas/<AAAA-MM-DD>_<hhmm>_<proyecto>.md
```

- Se **crea** al primer turno de la sesión (nunca se sobrescribe otro).
- Dos chats en paralelo crean dos archivos distintos → la carrera desaparece por
  construcción.
- Al cerrar, el archivo se **archiva** (se mueve o se marca `estado: cerrada`) y su
  destilado va donde corresponda (célula de proyecto / `sesiones/`).

**Contenido mínimo del archivo de sesión:**

```yaml
---
id: AAAA-MM-DD_hhmm_proyecto
hora_inicio: AAAA-MM-DDThh:mm:ssZ
proyecto: nombre-del-proyecto
checkpoint_parcial: AAAA-MM-DDThh:mm:ssZ
checkpoint_final: AAAA-MM-DDThh:mm:ssZ
estado: abierta          # abierta | cerrada | abandonada | sin-destilar
destilado: no
---
```

`nucleo/sesion_activa.md` queda como **histórico y puntero**, no como fuente de verdad.

## Regla B — Reconciliación por tarea programada *(pendiente de implementar por defecto)*

**El problema:** los checkpoints solo se evalúan **si hay un turno**. Si te ausentas o
cierras la ventana, el checkpoint queda cruzado sin procesar y la sesión sin cerrar. Los
hooks de ciclo de vida no siempre están disponibles según la plataforma que uses.

**La regla, si tienes tareas programadas disponibles:** una tarea programada (cron) que
sí corre sin ti delante barre `cerebro/sesiones/activas/` y, para toda sesión con
`checkpoint_final` pasado y todavía `abierta`:

1. La marca `estado: abandonada` y `destilado: no`.
2. Registra el evento en `cerebro/sesiones/log.md` (append-only).
3. **No reconstruye contenido** (ver Regla C).

**Límite honesto:** esto no da determinismo total, solo evita que una sesión quede
colgada en silencio. El determinismo completo exige código.

## Regla C — La fuente del destilado es el TRANSCRIPT, no la memoria del asistente

**El fallo de diseño que esto corrige.** Es tentador que los destilados salgan de la
interpretación del asistente sobre lo que tiene en el contexto de la conversación — pero
ese contexto se degrada con la compactación, y ahí es exactamente donde una propuesta
del asistente puede convertirse en una afirmación atribuida a ti sin que nadie lo note.
Un sistema que se vende como "literal y fechado" pero que en realidad destila de memoria
difusa es **peor que no tener nada**: da crédito de registro verificado a algo que no lo
es.

**La regla:**

> **Antes de escribir un destilado, se LEE el transcript de la sesión.**
> No se destila de memoria ni de lo que quede en contexto.

Si tu plataforma da acceso al transcript de la sesión (algunas lo permiten por
herramienta), úsalo siempre antes de resumir.

**Si el transcript NO está disponible**, entonces sin excepciones:

> **No se reconstruye el contenido.**

Se registra solo lo verificable por otra vía (hora, proyecto, archivos tocados, commits,
artefactos) y se marca explícitamente:

```yaml
estado: sin-destilar
motivo: transcript no disponible
```

**Una laguna declarada vale más que un relato inventado**: la laguna se rellena luego;
el relato falso contamina la memoria y no se distingue del real.

## Regla D — Destilado incremental, no solo al cierre

**El problema:** la compactación de contexto hace que parte de la conversación deje de
estar literal en contexto. Un destilado hecho solo al final **no puede ser 100% fiel**.

**La regla:** se destila **sobre la marcha** —al cerrar cada bloque de trabajo con
sentido propio— y no únicamente en el checkpoint final. El cierre consolida e indexa,
no es el primer momento en que se escribe.

Corolario: si se detecta que hubo compactación, se declara en el destilado
(`fidelidad: parcial`) en lugar de dar por completo lo que ya no se puede verificar.

## Regla E — Anclaje: toda atribución lleva cita literal

**El problema (el más corrosivo).** Toda la jerarquía de verdad del sistema se apoya en
la **atribución**. Si una inferencia del asistente entra etiquetada como afirmación tuya
(`(U)` / `source: user`), el sistema se pudre por dentro **y parece sano**. No se puede
verificar mecánicamente si algo es verdad, pero **sí se puede verificar si está
anclado**.

**La regla:**

1. **Todo punto `(U)`** (afirmación o decisión atribuida al usuario) **lleva cita
   literal** — tus palabras, no una paráfrasis:
   ```yaml
   decisiones:
     - "(U) Se descarta esta opción | cita: \"no vamos a hacer eso\""
   ```
2. **Los puntos `(A)` no necesitan cita** (son del asistente; no hay riesgo de
   atribución). Los `(UA)` la llevan **para la parte del usuario**.
3. **Ante la duda de si algo lo dijiste tú o lo propuso el asistente → es `(A)`.** La
   duda nunca se resuelve a favor de `(U)`. Inflar tu autoría es el error grave;
   atribuirle al asistente algo tuyo es el error leve.
4. **El frontmatter declara la procedencia** para que la verificación sea posible
   después:
   ```yaml
   sesion_id: identificador-de-la-sesion
   transcript: leido | no-disponible | snapshot
   fidelidad: completa | parcial       # 'parcial' si hubo compactación
   ```

**Límite honesto:** esto verifica **anclaje, no interpretación**. Se puede citar con
exactitud y aun así concluir mal a partir de la cita. Y **no detecta omisiones**: lo que
no se escribió no deja rastro. Reduce mucho el riesgo y hace visible el resto; no lo
elimina.

---

## Regla F — Anclaje temporal: comprobar la hora, nunca inferirla

**El problema.** El asistente no tiene noción propia del tiempo: no sabe qué día es ni
cuánto tiempo real ha pasado salvo que lo compruebe. Cuando lo infiere, se equivoca —
sobre todo en conversaciones que abarcan varios días, donde puede arrastrar una fecha
errónea de un turno al siguiente. Un sistema de memoria cuyo valor central es *"literal
y fechado"* no puede permitirse fechas inventadas: una fecha mal puesta corrompe la
recencia, los checkpoints y el orden de resolución de conflictos.

**La regla:**

> **La fecha y la hora se COMPRUEBAN con el reloj del sistema, no se infieren.**

Momentos obligatorios de comprobación:
1. **Al arrancar** cada sesión (para `hora_inicio` y el nombre del archivo de sesión).
2. **Antes de escribir cualquier timestamp** (`valid_from`, destilados, checkpoints,
   logs).
3. **Al evaluar un checkpoint** o el tiempo transcurrido desde la última sesión.

Nunca copiar la fecha de "lo que se cree que es hoy" ni arrastrarla de un turno
anterior: entre turnos puede haber pasado tiempo real (horas o días) que el asistente no
percibe.

*(Aquí puedes anotar tus propias anclas temporales conocidas — por ejemplo, cuándo se
reinicia tu cuota de uso semanal, o tu zona horaria de referencia — para que el
asistente no las confunda con una anomalía.)*

## Regla G — Escritores automáticos nunca comparten archivo de log

**El problema.** Si tienes más de un proceso escribiendo en `sesiones/log.md` sin
coordinarse — la sesión en vivo y, por ejemplo, tareas programadas de destilado — el
append no es atómico entre procesos distintos: dos escrituras cercanas en el tiempo
pueden pisarse (una línea pierde su cabecera, o dos líneas de procesos distintos quedan
pegadas sin salto de línea). Es la misma clase de fallo que motiva la Regla A (archivo
global compartido → condición de carrera), aplicado ahora al log.

**La regla:** ningún proceso automático (tarea programada, cron) escribe **nunca**
directamente en `sesiones/log.md`. Cada uno tiene su **propio archivo exclusivo**:

```
cerebro/sesiones/log_<nombre-de-la-tarea>.md    # un único escritor = sin condición de carrera posible
```

`sesiones/log.md` queda reservado para eventos escritos por una **sesión en vivo**
(tú + el asistente). Sigue existiendo el riesgo residual, menor, de dos sesiones en
vivo en paralelo escribiendo a la vez — no se resuelve aquí (mismo límite ya asumido
abajo: sin código no hay determinismo estricto).

**Para reconstruir la vista cronológica completa** (p. ej. para una auditoría), hay que
leer todos los archivos de log y ordenar por timestamp — `sesiones/log.md` ya no basta
por sí solo si tienes tareas automáticas activas.

## Compromiso asumido (y por qué)

Sería posible trasladar estas mutaciones de estado a scripts con esquema, validación y
rollback. Es correcto en ingeniería y daría determinismo real, pero **cambiaría la
naturaleza de DORIS**: dejaría de ser texto plano portable y pasaría a ser software con
dependencias, instalación y mantenimiento.

**Decisión de diseño:** se adoptan las reglas A y C-G, que quitan la mayor parte del
dolor sin pagar ese precio. Se **asume y se declara** que DORIS sigue dependiendo de
disciplina operativa y no alcanza determinismo estricto sin código. Eso no se disimula:
se escribe aquí. Si algún día buscas uso corporativo con garantías, esa es la puerta a
cruzar — ver Parking de `ESQUEMA_actuacion.md`.
