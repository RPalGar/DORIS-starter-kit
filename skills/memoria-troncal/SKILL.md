---
name: memoria-troncal
description: Sistema central de memoria de sesiones en texto plano, OKF-compatible. ÚSALA SIEMPRE que el usuario diga "guarda la sesión", "archiva esto", "registra lo que hemos hecho", o al cerrar un trabajo relevante. ÚSALA TAMBIÉN al INICIO de cualquier trabajo sobre un proyecto conocido para consultar el histórico antes de empezar, y SIEMPRE que el usuario retome un tema que pueda tener sesiones previas abiertas. Esta es la pieza central por la que fluye toda la memoria; otras skills se conectan a ella filtrando los campos que necesitan. No la saltes por creer que recuerdas el contexto — tu memoria interna es difusa y diferida, esta es literal y fechada.
---

# Memoria Troncal

Memoria de sesiones persistente, en texto plano, que vive en `cerebro/sesiones/`.
Cada sesión es un archivo `.md` con frontmatter YAML (OKF-compatible) + cuerpo en markdown.

Esta skill hace **tres cosas y solo tres**:
1. **GUARDAR** una sesión con sus metadatos y su estado de validez.
2. **CAPTURAR EL VEREDICTO** de lo que quedó abierto (preguntando al usuario).
3. **CONSULTAR** el histórico de forma **determinista** (sin que tu criterio decida).

## Principio rector (no lo olvides nunca)

- **Tú no validas. El usuario o el dato medido validan.** Tu trabajo es *provocar* el
  veredicto preguntando, *escribir* el campo, y luego *obedecer* el campo. Nunca juzgues
  por tu cuenta si algo es válido.
- **Reciente ≠ válido.** Una sesión puede ser la más nueva y estar `failed`. La selección
  filtra primero por validez, y solo entre lo válido desempata por fecha.
- **Lo fallido NO se borra.** Se marca. Conservar el error evita repetirlo.
- **Determinismo.** La regla de selección se resuelve mirando campos, mecánicamente.
  El mismo histórico da siempre el mismo resultado, lo ejecute quien lo ejecute.
- **La fuente de un destilado es el transcript, no tu memoria de la conversación.**
  Antes de escribir un resumen de sesión, lee la transcripción real si tu plataforma
  te da acceso a ella — nunca destiles solo de lo que quede en tu contexto, que se
  degrada con la compactación (`nucleo/ciclo_vida_sesion.md`, Regla C). Si no hay
  transcript disponible, no se reconstruye contenido: se marca `estado: sin-destilar`.

---

## El frontmatter (el bus central de datos en bruto)

Cada archivo de sesión lleva exactamente estos campos. Las skills secundarias filtran
sobre ellos: una skill de un proyecto mira `proyecto: <su-proyecto>` y `source: measured`;
una de revisión mira `status: active` antiguos; etc. El troncal escribe todo en bruto;
cada sistema secundario toma su parte.

```yaml
---
type: sesion                    # OKF: tipo de concepto. Siempre "sesion" aquí.
title:                          # Frase corta y específica de qué se trató.
proyecto:                       # Identificador de la célula: el nombre de tu proyecto.
tags: []                        # Lista para búsqueda rápida. NO deciden validez.
valid_from:                     # ISO 8601. Fecha de la sesión. Ej: 2026-01-15T17:00:00Z
status:                         # active | testing | failed | superseded
superseded_by:                  # ruta a la sesión que la reemplaza, o "" si ninguna.
source:                         # user | model | measured  (jerarquía de verdad)
decisiones: []                  # Qué se decidió, en bruto.
pendientes: []                  # Qué quedó abierto. CLAVE para la captura de veredicto.
---
```

### Significado de `status`
- `active`   → validado y vigente. Se usa.
- `testing`  → propuesto/en prueba, sin veredicto aún. NO se da por bueno.
- `failed`   → se probó y no sirvió. NUNCA entra en la selección, aunque sea de hoy.
- `superseded` → reemplazado por otra sesión más nueva (ver `superseded_by`).

### Significado de `source` (la jerarquía de verdad, de mayor a menor)
- `measured` → lo dictó un dato real medido (una métrica, un resultado). La verdad más alta.
- `user`     → lo dictó el usuario. Verdad cuando no hay dato medible.
- `model`    → lo inferí yo. La más baja. SIEMPRE marcada como tal, nunca se asume verdad.

> **Ámbito de esta jerarquía (importante).** Este orden (`measured > user > model`) aplica a
> hechos de **proyecto/sesión** —resultados, métricas, decisiones técnicas—, donde un dato
> medido manda sobre una afirmación. En el **núcleo** (`memoria-perfil`) el orden se invierte
> a `user > measured > model`, porque allí los hechos son sobre **la persona**, y lo que el
> usuario declara de sí mismo manda sobre un patrón observado o inferido. **No es una
> contradicción: son dominios distintos.** Ante la duda, pregúntate si el hecho es sobre el
> mundo (troncal) o sobre la persona (núcleo).

Si dos sesiones del mismo `proyecto` se contradicen, se resuelve por el orden de la
**convención de datos v1.1** (`cerebro/nucleo/convencion_datos.md`): especificidad/ámbito
> evidencia > recencia (validez real) > fiabilidad de fuente (`measured > user > model`,
ahora como último desempate). Regla de oro: **nunca borrar, invalidar con traza**
(`estado: superado-por:<id>`).

---

## MODO 1 — GUARDAR

Se dispara con: "guarda la sesión", "archiva esto", "registra lo que hicimos", o al cerrar.

Pasos:
1. Resume lo trabajado en esta sesión (denso, sin relleno).
2. Determina `proyecto` y `tags`. Si hay varios proyectos en un mismo día, **un archivo
   por proyecto** — no los mezcles.
3. Fija `valid_from` con la fecha/hora actual en ISO 8601.
4. **Decide `status` y `source` así:**
   - Si es una propuesta tuya sin probar → `status: testing`, `source: model`.
   - Si el usuario afirmó algo como cierto → `status: active`, `source: user`.
   - Si hay un dato medido (resultado real) → `status: active`, `source: measured`.
   - Nunca pongas `active` a una inferencia tuya. Si dudas, `testing`.
5. **Comprueba si esta sesión reemplaza a una anterior** del mismo `proyecto`/tema.
   Si la reemplaza: abre la vieja, pon su `status: superseded` y su `superseded_by` con
   la ruta de la nueva. NO borres la vieja.
6. Nombra el archivo `AAAA-MM-DD_proyecto.md` (si hay varias del mismo proyecto el mismo
   día, añade sufijo: `AAAA-MM-DD_proyecto_2.md`).
7. Escribe en `cerebro/sesiones/`.
8. Registra una línea en `cerebro/sesiones/log.md` (ver formato abajo).

El cuerpo del archivo, bajo el frontmatter, va en prosa markdown: resumen, decisiones
explicadas, y enlaces a sesiones relacionadas con `[[AAAA-MM-DD_proyecto]]`.

---

## MODO 2 — CAPTURAR EL VEREDICTO (parte primordial de la validación)

Esto es lo que cierra el agujero de "probé algo, no funcionó, no te lo dije, lo diste por
bueno". Se ejecuta **al retomar un tema** que tenga sesiones previas con `pendientes` o
con `status: testing`.

Pasos:
1. Al empezar a trabajar un `proyecto`, busca sus sesiones (ver MODO 3).
2. Si encuentras sesiones con `status: testing` o con `pendientes` no resueltos,
   **PREGUNTA al usuario su estado actual**, una por una, breve:
   - "La última vez quedó en pruebas [X]. ¿Quedó validado, falló, o sigue en pruebas?"
3. Según la respuesta del usuario (NUNCA según tu criterio):
   - "funcionó / válido" → actualiza esa sesión a `status: active`, `source: user`.
   - "no sirvió / falló"  → actualiza a `status: failed`. Conserva el archivo.
   - "sigue en pruebas"   → déjalo en `testing`.
4. Registra el cambio en `log.md`.

No preguntes por todo en cada sesión: solo por lo que esté `testing` o tenga `pendientes`
abiertos en el proyecto que se está retomando. Lo ya `active`/`failed`/`superseded` no se
re-pregunta (salvo que el usuario lo saque).

---

## MODO 3 — CONSULTAR (determinista)

Se dispara al iniciar trabajo en un proyecto, o con "¿tenemos algo de esto?".

**Regla de selección determinista** (síguela al pie de la letra, no improvises):

1. Filtra los archivos de `cerebro/sesiones/` por `proyecto` y/o `tags` pedidos.
2. **Descarta** todo lo que tenga `status: failed` o `status: superseded`.
   (Lo `failed` puedes mencionarlo aparte como "esto ya se intentó y no sirvió", pero
   NO entra como conocimiento vigente.)
3. De lo que queda (`active` y `testing`):
   - Lo `active` es conocimiento vigente.
   - Lo `testing` se presenta como "pendiente de validar", no como hecho.
4. Si dos `active` del mismo tema se contradicen (orden de la convención de datos v1.1,
   ver `cerebro/nucleo/convencion_datos.md`): especificidad/ámbito > evidencia
   (`derivado-de`) > recencia (validez real) > fiabilidad de fuente;
   - a igualdad de todo, gana el de `source` más alto (`measured` > `user` > `model`);
   - a igualdad de `source`, gana el de `valid_from` más reciente.
5. Calcula el tiempo transcurrido: compara `valid_from` de la última sesión con la fecha
   de HOY (que ya tienes en contexto) e infórmalo ("la última vez fue hace X días").

Presenta el resultado al usuario: qué hay vigente, qué quedó en pruebas, qué falló, y
cuánto tiempo ha pasado.

---

## Formato de `log.md`

Una línea por cambio, append-only, ISO 8601:

```
2026-01-15T17:00:00Z | CREATE | 2026-01-15_proyecto-a.md | status=testing source=model
2026-01-15T17:05:00Z | VERDICT | 2026-01-10_proyecto-a.md | testing->failed (user)
2026-01-15T17:06:00Z | SUPERSEDE | 2026-01-01_proyecto-a.md | superseded_by 2026-01-15_proyecto-a.md
```

---

## Cómo se conectan las skills secundarias (diseño de sistema nervioso)

El troncal escribe TODO en bruto en el frontmatter. Una skill secundaria no reescribe el
troncal: **lee el bus y filtra su parte**. Ejemplos de cómo encajarían (sin construirlas
aún):
- Una skill de un proyecto con datos medibles filtraría `proyecto: <su-proyecto>` +
  `source: measured` para trabajar solo con resultados reales medidos.
- Una skill de revisión filtraría `status: active` con `valid_from` antiguo para señalar
  creencias que llevan tiempo sin revalidar (la "caducidad").
- Una skill de export OKF leería el frontmatter tal cual, porque ya es OKF-compatible.

Por eso el troncal nunca debe asumir la lógica de una secundaria: solo garantiza que el
dato en bruto, fechado y con su validez, esté limpio y completo para que cualquier
sistema posterior lo filtre.
