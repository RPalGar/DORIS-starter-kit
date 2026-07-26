---
name: agente-destilador
description: Destila automáticamente lo que el usuario deposite en la carpeta "pendientes_destilado/" de DORIS, sin necesidad de que guíe el proceso paso a paso ni mantenga la conversación original abierta. Actívala cuando el usuario diga algo como "destila la carpeta de pendientes", "procesa lo que dejé pendiente", "destila esto" señalando un archivo, o cualquier variante que pida procesar contenido en bloque en vez de destilar la conversación en curso. Se apoya en las convenciones ya validadas de memoria-troncal (y memoria-perfil para lo que toque al núcleo) en vez de duplicarlas.
---

# Agente destilador — procesado en bloque

Esta skill permite que, en vez de guiar cada destilado dentro de una
conversación larga, el usuario deposite contenido en una carpeta y con una
frase corta dispare todo el proceso de una vez.

## Dónde vive la carpeta

`<raíz DORIS>/pendientes_destilado/` — ahí el usuario deja lo que quiere
procesar: exports de conversaciones, notas sueltas, texto pegado en un
`.md`/`.txt`, o documentos (PDF, imágenes, Excel...). Los archivos ya
procesados se mueven a su subcarpeta `procesados/`, nunca se borran.

## El proceso, una vez disparado

Para cada archivo nuevo en `pendientes_destilado/` (todo lo que no esté ya en
`procesados/`), lo primero es decidir si es **texto** (conversación, nota) o
**documento binario** (PDF, imagen, Excel...) — son dos caminos distintos.

### Si es texto: destilar como siempre

1. Léelo completo.
2. Identifica el proyecto/célula al que pertenece. Si es ambiguo — no lo
   adivines. Pregunta al usuario antes de seguir con ese archivo en concreto
   (el resto de archivos de la carpeta puedes seguir procesándolos mientras
   tanto).
3. No inventes una célula nueva por tu cuenta. Si el contenido no encaja en
   ninguna carpeta existente de `cerebro/`, es una decisión de arquitectura —
   pregúntale al usuario, no la crees sola.
4. Aplica el esquema validado, siguiendo las convenciones de `memoria-troncal`:
   frontmatter completo (`type`, `proyecto`, `tags`, `valid_from`, `status`,
   `source`, `superseded_by`, `decisiones`, `pendientes`), cuerpo en prosa con
   resumen, decisiones, estado y fuentes.
5. Determina `status`/`source` con la misma jerarquía de siempre: lo que el
   archivo registra como afirmado directamente por el usuario o como dato medido
   → `source: user`/`measured`, `status: active`. Lo que tú infieres al
   interpretar el archivo (no lo que dice literalmente) → `source: model`,
   `status: testing`, pendiente de veredicto.
6. Si el contenido no tiene destino claro de proyecto ni de núcleo —es una
   curiosidad suelta, una consulta puntual, algo sin conclusión— no lo fuerces
   en una célula. Ese es exactamente el caso de `cerebro/episodico/` — coordina
   con `episodico` en vez de inventarle un proyecto que no tiene.
7. Escribe el archivo destilado con la convención de nombres
   `AAAA-MM-DD_tema-corto.md` en la célula correspondiente.
8. Actualiza el índice local de esa célula y `nucleo/indice_general.md`.

### Si es documento binario: guardar íntegro, no destilar como prosa

Destilar un PDF o un Excel entero en prosa sería trabajo duplicado y perdería
el original: cuando ese documento se use de verdad en una sesión de trabajo,
lo que se extraiga de él se destilará entonces, en el proyecto que
corresponda — no aquí, y no ahora.

1. Mueve el archivo (sin modificarlo) a `cerebro/recursos/`.
2. Añade una línea a `cerebro/recursos/indice.md` con: nombre de archivo, tipo,
   proyecto asociado (o "general" si no es de uno concreto — pregunta al usuario
   si no está claro), tags, fecha de incorporación, y una descripción de una
   línea de qué es (usa las skills de PDF/Excel que tengas disponibles para
   extraer un resumen rápido si hace falta, sin generar un destilado completo).
3. Actualiza `nucleo/indice_general.md` para que `recursos/` quede reflejado.

### Para ambos casos, al terminar

- Mueve el archivo original a `pendientes_destilado/procesados/` (mantén el
  nombre, prefíjalo con la fecha de procesado si ayuda a ordenar). Nunca lo
  borres: el original es la fuente, el destilado es la interpretación.
- Registra una línea en `cerebro/sesiones/log.md` por cada archivo procesado.

## Regla de oro

Todo lo generado sin supervisión en vivo (automatizado, procesado en bloque)
nace en `status: testing` / `source: model` cuando implica interpretación tuya —
nunca se presenta como hecho validado hasta que el usuario lo confirma. Lo que
el archivo afirma literalmente del usuario sí puede nacer `active`/`user`.
