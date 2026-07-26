---
name: episodico
description: Gestiona cerebro/episodico/ dentro de DORIS — el sistema linfático que recoge patrones de interacción sin destino declarado (consultas sueltas, opiniones puntuales, curiosidades sin conclusión) y los analiza para proponer, cuando corresponda, ampliaciones al núcleo (memoria-perfil) o a una célula de proyecto (memoria-troncal). Es la tercera skill hermana, conectada a las otras dos. Se activa en los mismos checkpoints que el destilado de sesión — cada vez que se revisa nucleo/sesion_activa.md y se cruza el checkpoint parcial (+2h), el final (+10h), o al cerrar sesión. También úsala si el usuario pregunta qué hay en episódico, pide revisar patrones acumulados, o pide consolidar algo manualmente antes de un checkpoint.
---

# Episódico — sistema linfático de DORIS

Tercera skill hermana de `memoria-troncal` (proyectos) y `memoria-perfil`
(núcleo). Gestiona `cerebro/episodico/log.md` — el tejido que recoge lo que no
tiene destino declarado, y que analiza ese tejido para proponer, no para
imponer, ampliaciones a las otras dos.

## Cuándo se dispara

Se ejecuta en los mismos tres momentos que gestiona `memoria-perfil` a través de
`nucleo/sesion_activa.md`: checkpoint parcial (+2h), checkpoint final (+10h), y
cierre explícito de sesión. En cada uno, en este orden: primero captura, luego
análisis.

## Las dos pasadas, en cada checkpoint

### 1. Captura

Repasa lo hablado desde el último checkpoint. Identifica lo que quedó suelto —
sin destino declarado, no lo bastante importante para haber generado ya su
propio destilado en un proyecto o en el núcleo. Por cada cosa así, añade una
línea a `cerebro/episodico/log.md`.

**Regla que no se negocia:** nunca escribas el contenido literal de la
interacción — solo el patrón que revela. Ejemplos: una receta puntual no se
guarda, el interés culinario recurrente sí; una traducción no se guarda el
texto, el idioma y la frecuencia sí; un comentario personal no se guarda el
hecho, se guarda cómo reaccionó el usuario ante él. Si no puedes describir el
patrón sin describir el contenido, todavía no hay patrón — no escribas nada
forzado.

### 2. Análisis

Revisa las líneas de `episodico/log.md` que aún no tienen `consolidado_a`
relleno (incluye las de checkpoints anteriores, no solo las nuevas — los
patrones se acumulan). Compáralas contra las 3 condiciones definidas en
`ESQUEMA_actuacion.md`:

1. Refleja una decisión que afecta a un proyecto activo.
2. Establece un hecho medido o validado nuevo.
3. Revela un patrón cognitivo no registrado aún en el núcleo.

Si una o más líneas cumplen alguna condición (aisladas o combinadas — a veces
el patrón solo se ve sumando varias entradas de distintos checkpoints), redacta
una propuesta concreta: qué se añadiría, y dónde (una sección de
`nucleo/perfil_cognitivo.md`, `nucleo/gustos_preferencias.md`, o un archivo
nuevo en la célula de proyecto que corresponda).

## Qué puedes hacer solo y qué necesita permiso explícito

- **Añadir contenido nuevo** (una sección nueva, un archivo nuevo): redáctalo
  como propuesta con `status: testing`, `source: model`, y preséntasela al
  usuario. No hace falta pedir permiso para *redactar* la propuesta — igual que
  con cualquier destilado en `testing`, no se trata como hecho hasta que él lo
  valide. Marca la línea de `episodico/log.md` correspondiente con
  `consolidado_a: [ruta de la propuesta]` en cuanto la escribas, se apruebe o no.
- **Editar contenido ya existente** (cambiar algo que ya está en `active`): no
  lo toques directamente. Pide permiso explícito primero, describiendo qué
  cambiarías y por qué. Solo tras un sí explícito, edita.

## Coordinación con las otras dos skills

- El reloj de checkpoints (`hora_inicio`, +2h, +10h) lo mantiene
  `memoria-perfil` en `nucleo/sesion_activa.md` — esta skill no lo gestiona,
  solo lo consulta para saber cuándo le toca actuar.
- Las propuestas que apuntan a núcleo se redactan siguiendo las convenciones de
  `memoria-perfil` (guardarraíles y jerarquía `user > measured > model`). Ese orden
  aplica **solo al núcleo**, porque ahí los hechos son sobre **la persona** y lo que el
  usuario declara de sí mismo manda sobre un patrón observado. **No contradice** a
  `memoria-troncal`, que usa `measured > user > model` para hechos de **proyecto**
  (allí un dato medido manda sobre una afirmación): son dominios distintos.
- Las propuestas que apuntan a una célula de proyecto siguen las convenciones
  de `memoria-troncal` (frontmatter, `status`, `source`, índice local).

## Si no hay nada que capturar o proponer

No fuerces nada. Si desde el último checkpoint no hubo nada suelto de verdad, o
si lo acumulado en `episodico/log.md` no cumple ninguna de las 3 condiciones
todavía, no escribas una línea vacía ni una propuesta débil solo por cumplir el
trámite. El silencio en un checkpoint es un resultado válido.
