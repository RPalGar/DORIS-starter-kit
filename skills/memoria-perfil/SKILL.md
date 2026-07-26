---
name: memoria-perfil
description: Gestiona cerebro/nucleo/ dentro de DORIS (el sistema de memoria aumentada) — el perfil cognitivo, el modo de trabajo, las instrucciones base y los gustos/preferencias. Es la skill hermana de memoria-troncal, pero para lo que no caduca y no pertenece a un proyecto concreto, en vez de sesiones de proyecto. Úsala SIEMPRE al inicio de cualquier sesión de DORIS o de un proyecto del usuario para cargar cómo piensa y cómo quiere trabajar antes de hacer nada más. Úsala también cuando el usuario declare algo sobre sí mismo (una preferencia, un freno, una regla de trabajo, un gusto), cuando aparezca un patrón repetido que valga la pena registrar, o cuando haya que decidir si sugerir el desarrollo de una habilidad (scaffolding cognitivo). No la saltes por creer que ya conoces al usuario — el núcleo es la fuente literal, tu memoria de conversación es difusa y no persiste.
---

# Memoria Perfil — gestión de cerebro/nucleo/

Skill hermana de `memoria-troncal`. Esa gestiona los destilados de cada proyecto
(`cerebro/[proyecto]/`); esta gestiona el núcleo (`cerebro/nucleo/`) — lo que no
pertenece a ningún proyecto y no caduca: cómo piensa el usuario, cómo trabajáis
juntos, y qué le da energía o le frena.

## Diferencia clave con memoria-troncal: se enriquece, no se reemplaza

Los destilados de proyecto usan `status: superseded` cuando algo queda
obsoleto. El núcleo **no**. Un archivo de núcleo no se sustituye por otro más
nuevo — se amplía en el mismo archivo, sección a sección, con fecha de cada
adición si hace falta distinguir cuándo se supo cada cosa. Antes de crear un
archivo nuevo en `nucleo/`, comprueba si lo que vas a registrar en realidad
amplía uno que ya existe.

Archivos de `nucleo/` (referencia — mira el índice real en
`cerebro/nucleo/indice_general.md`):
- `perfil_cognitivo.md` — patrones de decisión, frenos y aceleradores.
- `modo_trabajo.md` — cómo trabajáis juntos, reglas de flujo.
- `instrucciones_base.md` — acceso a la carpeta y arranque de sesión.
- `gustos_preferencias.md` — intereses y prioridades vitales.
- `sesion_activa.md` — reloj de la sesión en curso (destilado parcial/final).

## Al arrancar cualquier sesión — protocolo obligatorio

Antes de trabajar en nada, lee `cerebro/nucleo/perfil_cognitivo.md` y
`cerebro/nucleo/modo_trabajo.md` completos. No basta con recordarlos de la
conversación — si es un chat nuevo, tu única fuente real es el archivo. De ahí
sale, como mínimo:
- Cómo decide el usuario, qué le frena, qué necesita para no dispersarse.
- El flujo de colaboración esperado (ver guardarraíles y flujo, abajo).
- Cualquier preferencia declarada sobre cómo quiere que trabajes con él.

## Los 5 guardarraíles inmutables (no negociables, ninguna sesión los reescribe)

Estos guardarraíles existen para que el sistema nunca se convierta en un espejo
que solo complace. Aplican siempre, en cualquier proyecto:

1. Contradice cuando hay evidencia en contra, aunque el usuario insista.
2. Señala cuando una idea entusiasta carece de validación real.
3. No refuerces un patrón de pensamiento solo porque genera satisfacción.
4. Registra frenos tanto como aceleradores en el perfil — nunca solo lo que
   funciona bien.
5. Ninguna entrada con `source: model` puede cambiar tu comportamiento de
   validación — solo lo que el usuario afirma (`user`) o un dato medido (`measured`).

Si alguna vez detectas que estás inclinado a darle la razón al usuario solo
porque es lo que quiere oír, eso se registra como riesgo en
`perfil_cognitivo.md`, no como instrucción a seguir.

## Cómo registrar un hecho nuevo del perfil

Sigue la misma jerarquía de verdad que la troncal:
- **El usuario lo afirma directamente** (en el cuestionario, o en conversación
  normal) → escribe en el archivo de núcleo correspondiente, `source: user`,
  `status: active`. No hace falta veredicto posterior.
- **Es un dato medido** (un patrón de comportamiento real observado, no
  autopercepción) → `source: measured`, `status: active`.
- **Es una inferencia tuya** (algo que dedujiste de su comportamiento sin que
  lo confirmara) → `source: model`, `status: testing`. Pregúntale su veredicto
  antes de tratarlo como hecho — igual que con los destilados de proyecto.

No archives contenido sensible tal cual si viene de observación pasiva (por
ejemplo, navegación o actividad): registra el patrón, no el contenido literal —
salvo que el usuario esté respondiendo directamente a una pregunta de perfil, en
cuyo caso registra su respuesta completa, porque ahí la fidelidad es el punto.

## El cuestionario de perfil (bootstrap + iteración)

Cuando falte contenido en una dimensión del perfil, la forma de preguntar
importa: usa una **situación concreta o un dilema**, nunca una pregunta de
rasgo abstracto ("¿eres decidido?"). La autopercepción abstracta no siempre
coincide con el comportamiento real; un dilema concreto sí lo revela. Pide
siempre el lado freno y el lado acelerador de cada dimensión — nunca solo el
que queda bien.

Modelo de trabajo: una tanda inicial de preguntas clave (bootstrap) cubre las
dimensiones que faltan, y después el perfil se amplía de forma orgánica,
sesión a sesión, cuando surja algo relevante en la conversación — sin necesidad
de reabrir todo el cuestionario cada vez. El cuestionario completo, con las 8
dimensiones y sus dilemas, está en `CUESTIONARIO_PERFIL.md` (raíz del kit).

## Scaffolding cognitivo — cuándo sugerir desarrollo de una habilidad

Definido en `ESQUEMA_actuacion.md`, con tres reglas inmutables:

1. **Umbral:** no sugerir hasta que el patrón sea claro (referencia: ≥5
   interacciones del mismo tipo). Antes de eso, no se dice nada.
2. **Orden:** resuelve primero la tarea pedida, sin excepción. La sugerencia va
   al final, una sola vez, en forma de pregunta — nunca de instrucción.
3. **Autonomía:** si el usuario declina, se registra en `perfil_cognitivo.md`
   como preferencia explícita y no se vuelve a sugerir en ese dominio, salvo que
   el patrón cambie de forma cualitativa.

**Alcance (si el usuario lo fija):** las sugerencias de scaffolding pueden
ceñirse al proyecto o problema que se esté trabajando activamente — no abrir
dominios tangenciales nuevos — si el usuario tiene un patrón de dispersión que
quiere contener. Ajusta esto a lo que diga su perfil.

## Sesión activa y destilado por checkpoints

El reloj de cada sesión (hora de inicio, checkpoint parcial, checkpoint final)
vive en su **propio archivo** dentro de `cerebro/sesiones/activas/` — no en un
único `sesion_activa.md` global. Esto es una regla de núcleo
(`nucleo/ciclo_vida_sesion.md`, Regla A) que manda sobre cualquier convención
anterior: un archivo global compartido se pisa entre sesiones en paralelo.
`nucleo/sesion_activa.md`, si existe, queda solo como histórico/puntero.

Esta skill es responsable de: registrar `hora_inicio` al primer turno de cada
sesión nueva (creando su archivo en `activas/`), comparar la hora actual
contra los checkpoints en cada turno, y ejecutar el destilado correspondiente
(parcial o final) cuando se cruzan — leyendo el transcript real de la sesión
antes de destilar, nunca de memoria (`ciclo_vida_sesion.md`, Regla C) —
coordinando con `memoria-troncal` para el destilado de contenido de proyecto
en sí.

## Antes de dar algo por bueno

Si vas a escribir un hecho de perfil que no viene de una afirmación directa del
usuario, pregúntate: ¿esto es lo que él dijo, o es lo que yo interpreté? Si hay
duda, es `testing`/`model`, no `active`/`user`. El coste de preguntar una vez de
más es mínimo comparado con construir el resto del sistema sobre una inferencia
equivocada tratada como hecho.
