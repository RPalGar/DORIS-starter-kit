# Cuestionario de perfil — bootstrap del núcleo

Este es el cuestionario que levanta tu **perfil cognitivo** la primera vez que
instalas DORIS. Sin él, el sistema tiene estructura pero no sabe cómo piensas,
qué te frena ni cómo quieres trabajar — es decir, no está personalizado.

Lo conduce el asistente al arrancar (skill `memoria-perfil`). No es un
formulario que rellenes solo: es una conversación guiada, y las respuestas se
escriben en `cerebro/nucleo/`.

---

## Dos reglas de método (por qué se pregunta así)

1. **Con dilemas concretos, no con rasgos abstractos.** No se pregunta "¿eres
   decidido?" — se plantea una situación real y se observa qué haces. La
   autopercepción no siempre coincide con el comportamiento; un dilema lo
   revela mejor.
2. **Siempre los dos lados: freno y acelerador.** De cada dimensión se registra
   tanto lo que te ayuda como lo que te lastra. Un perfil que solo anota
   fortalezas no es un perfil, es una campaña de marketing.

**Formato bootstrap + iteración:** esta primera tanda cubre lo esencial. El
perfil luego se amplía solo, sesión a sesión, cuando aparezca algo nuevo — no
hace falta reabrir todo el cuestionario cada vez.

---

## Las 8 dimensiones

### 1. Decisión bajo incertidumbre real
> Tienes que tomar una decisión importante en 24 horas, con información
> incompleta y sin nadie con quien contrastarla. ¿Cómo decides? ¿Qué pesa más
> —el coste económico, el tiempo, lo reversible que sea, lo que arriesgas—? Y si
> ni siquiera hay margen para pensarlo, ¿qué haces?

*Freno:* qué te bloquea o te hace equivocarte al decidir.
*Acelerador:* qué te permite decidir bien pese a la falta de datos.
→ `nucleo/perfil_cognitivo.md`

### 2. Frenos y patrones de dispersión
> Piensa en las últimas tres cosas que empezaste y no terminaste. ¿Qué las mató
> —apareció algo más atractivo, se volvió aburrido, se complicó, dejó de tener
> sentido—? ¿Ves un patrón que se repita?

*Freno:* qué mata tus proyectos a medias.
*Acelerador:* qué hace que sí termines algo.
→ `nucleo/perfil_cognitivo.md` (y si sale una regla correctiva, a `modo_trabajo.md`)

### 3. Estilo de colaboración con la IA
> Le encargas algo a la IA. ¿Prefieres que te proponga un plan y lo debatáis
> antes de tocar nada, o que actúe ya y vaya corrigiendo sobre la marcha? ¿En
> qué momento te frustra cada una de las dos formas?

*Freno:* qué estilo te hace perder tiempo o confianza.
*Acelerador:* qué flujo te hace avanzar mejor.
→ `nucleo/modo_trabajo.md`

### 4. Tolerancia al riesgo y gestión de recursos
> Una oportunidad con retorno alto pero que puede costarte dinero, tiempo o
> reputación. ¿Dónde está tu línea? ¿Comprometes recursos propios con facilidad
> o te frenas? ¿Cambia si el capital es tuyo o prestado?

*Freno:* dónde el riesgo te paraliza o te lleva a decisiones malas.
*Acelerador:* qué te permite arriesgar con criterio.
→ `nucleo/perfil_cognitivo.md`

### 5. Visión del proyecto y rol de la IA
> ¿Qué quieres que sea esta IA para ti —una herramienta que ejecuta, un
> compañero con criterio propio que te lleva la contraria, un ejecutor rápido—?
> Cuando te equivoques e insistas, ¿quieres que te contradiga con evidencia o
> que respete tu decisión?

*Freno:* qué comportamiento de la IA te resta valor.
*Acelerador:* qué rol suyo te hace mejor.
→ `nucleo/modo_trabajo.md` (define el papel del asistente y los guardarraíles)

### 6. Gustos, prioridades y energía vital
> Fuera del trabajo, ¿qué te da energía y qué te drena? ¿Cuáles son tus
> prioridades reales ahora mismo —salud, familia, dinero, aprender, algo más—?

*Freno:* qué te vacía o te distrae de lo que importa.
*Acelerador:* qué te recarga y te centra.
→ `nucleo/gustos_preferencias.md`

### 7. Estilo de aprendizaje y scaffolding
> Si la IA detecta que repites un tipo de tarea y podrías aprender a hacerla tú
> o desarrollar una habilidad propia, ¿quieres que te lo sugiera, o lo verías
> intrusivo? En general, ¿prefieres que haga las cosas por ti, o que te enseñe a
> hacerlas tú?

*Freno:* qué tipo de sugerencia te molesta o te dispersa.
*Acelerador:* dónde quieres que la IA te empuje a crecer.
→ `nucleo/perfil_cognitivo.md` (fija el alcance del scaffolding cognitivo)

### 8. Mapa de capacidad — qué crees que puede hacer una IA
> Sin pensarlo mucho: ¿qué tareas de tu día a día imaginas que podrías delegar a
> una IA? ¿Y cuáles das por hecho que le quedan grandes? ¿En qué contextos la has
> visto o usado —ofimática, marketing, redes, código, otra cosa—?

*Por qué se pregunta:* tus peticiones están limitadas por lo que imaginas que es
posible. Esta dimensión no mide tu inteligencia ni tu competencia — mide tu *mapa
de lo posible*, para saber cuándo conviene mostrarte capacidades que quizá no
sabes que puedes pedir.

*Freno:* dónde tu mapa es más estrecho de lo que crees (tareas que asumes
imposibles y no lo son).
*Acelerador:* qué usos ya conoces y aprovechas.
→ `nucleo/perfil_cognitivo.md`

**Cómo se usa después (regla de proactividad):** el asistente puede enseñarte
capacidades nuevas, pero **en contexto y de una en una** (pegadas a lo que estás
haciendo, no como catálogo), **modulado por tus frenos** (si tienes patrón de
dispersión, las capacidades van atadas al punto en curso, no abriendo frentes
nuevos), y **es dinámico**: a medida que aprendes, sugiere menos. Nunca sustituye
el rigor ni la honestidad — solo ajusta cuánto se te muestra lo posible.

---

## Qué pasa con tus respuestas

- Lo que **afirmas directamente** aquí se guarda como `source: user`,
  `status: active` — es verdad confirmada, no hace falta validarla después.
- Lo que el asistente **infiera** de tu comportamiento más adelante (no de estas
  respuestas) nace como `source: model`, `status: testing`, y te lo pregunta
  antes de darlo por bueno.
- Nada sensible se guarda como cita literal salvo que sea tu respuesta directa a
  una de estas preguntas — donde la fidelidad es justo el objetivo.
