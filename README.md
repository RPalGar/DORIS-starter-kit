# DORIS — Starter Kit

**DORIS es un sistema de memoria real para tu asistente de IA entre chats.** No
la memoria difusa del modelo, sino una carpeta de texto plano, fechada y
literal, que el asistente lee al arrancar cada sesión y va enriqueciendo con lo
que trabajáis. Este kit es DORIS **vacío**: la estructura, las reglas y las
skills, listas para que las llenes con lo tuyo.

---

## Qué hay en el kit

```
DORIS-starter-kit/
├── README.md                 ← esto
├── ESQUEMA_actuacion.md      ← protocolo de arranque, método por fases, guardarraíles
├── CUESTIONARIO_PERFIL.md    ← las 8 preguntas que personalizan el sistema
├── cerebro/                  ← tu memoria (empieza en plantilla/vacía)
│   ├── nucleo/               ← perfil, modo de trabajo, instrucciones, ciclo de vida
│   │                           de sesión, integridad del core (opcional)
│   ├── sesiones/             ← log + destilados de cada sesión
│   │   └── activas/          ← estado de sesiones abiertas, un archivo por sesión
│   ├── episodico/            ← patrones sueltos (privacidad por diseño)
│   └── recursos/             ← documentos externos íntegros
├── pendientes_destilado/     ← buzón para destilar en bloque
└── skills/                   ← las 5 skills-motor
    ├── memoria-troncal/      ← guarda/consulta sesiones (el corazón)
    ├── memoria-perfil/       ← gestiona el núcleo (quién eres, cómo trabajas)
    ├── agente-destilador/    ← procesa contenido en bloque
    ├── episodico/            ← captura patrones en los checkpoints
    └── auditor/              ← revisión adversarial de código/proyectos
```

Las cuatro primeras skills son **el motor de memoria** y trabajan juntas. La
`auditor` es independiente y opcional (útil, pero no imprescindible para la
memoria).

---

## Requisitos mínimos del asistente

DORIS no es solo la carpeta: necesita un asistente capaz de mantenerla. Antes de
instalar, comprueba que tu IA cumple:

- **Lectura Y escritura de archivos.** Imprescindible. Si solo lee, podrá
  consultar la memoria pero no mantenerla (ni destilar sesiones ni actualizar el
  núcleo) — el sistema se degrada a un archivo muerto.
- **Acceso a una carpeta local del equipo**, conectada de forma persistente
  (idealmente como "Proyecto", para que cada chat herede el acceso sin volver a
  pedir permiso).
- **Soporte de skills / instrucciones activas**, para que las 5 skills-motor se
  disparen solas. Sin esto, los `SKILL.md` sirven como instrucciones que el
  asistente lee, pero no se activan por su cuenta.
- **(Opcional) Tareas programadas**, solo para la parte automática (destilado sin
  disparo manual). No es necesario para el uso básico.

Acceso de solo lectura, o un asistente sin herramientas de archivo, **no basta**.

---

## Instalación (de cero)

### 1. Coloca la carpeta
Copia `cerebro/`, `ESQUEMA_actuacion.md`, `CUESTIONARIO_PERFIL.md` y
`pendientes_destilado/` a la carpeta donde quieras que viva DORIS en tu equipo
(p. ej. `D:\DORIS` o `C:\Users\<tú>\DORIS`).

### 2. Conéctala en Cowork **como Proyecto**
Crea un Proyecto de Cowork sobre esa carpeta (no chats sueltos). Así cada chat
nuevo hereda el acceso automáticamente. Luego edita
`cerebro/nucleo/instrucciones_base.md` y anota ahí tu ruta real como candidata de
arranque.

### 3. Instala las skills
Instala las skills de `skills/` en tu Cowork (Ajustes → Capacidades, o
empaquetándolas como `.skill`). Son de cuenta: se sincronizan entre tus máquinas.

### 4. Rellena tu perfil (el paso que lo hace tuyo)
Abre un chat y di: *"Vamos a hacer el cuestionario de perfil de DORIS"*. El
asistente te guiará por las **8 preguntas** de `CUESTIONARIO_PERFIL.md` y
escribirá tus respuestas en `cerebro/nucleo/`. Sin este paso, el sistema tiene
estructura pero no sabe cómo piensas.

### 5. (Opcional) Aprovecha tu historial previo
El asistente te ofrecerá incorporar tus conversaciones anteriores para enriquecer
el perfil y arrancar tus proyectos con contexto real. Es opt-in: te explicará
ventajas y limitaciones (depende de que tu plataforma pueda acceder al historial;
se guardan patrones, no contenido literal sensible; tú fijas el alcance). Si dices
que sí, se hace; si no, no se insiste.

### 6. Trabaja normal
A partir de ahí: al arrancar, el asistente carga el núcleo y la última sesión; al
cerrar, di *"guarda la sesión"* y se destila. Cada proyecto tuyo se convierte en
una célula dentro de `cerebro/`.

---

## Las 3 ideas que hacen que funcione

1. **Texto plano, fechado y con estado.** Cada sesión lleva `status`
   (active/testing/failed/superseded) y `source` (measured/user/model). El
   sistema decide qué es válido leyendo esos campos, no adivinando.
2. **El asistente no valida solo — tú validas.** Lo que el asistente infiere nace
   como `testing`/`model` y te lo pregunta antes de darlo por bueno. Lo fallido no
   se borra: se marca, para no repetirlo.
3. **Guardarraíles anti-espejo.** El sistema está diseñado para contradecirte con
   evidencia, no para complacerte. Si detecta que te gusta tener razón, lo
   registra como riesgo, no como instrucción.

---

## Personalizar más allá del arranque

- **Nombre del asistente:** DORIS es el nombre del *sistema*, no del asistente. Él
  puede elegir el suyo (o se lo pones tú) en `nucleo/modo_trabajo.md`.
- **Tus reglas de trabajo:** se amplían solas, sesión a sesión. El núcleo se
  enriquece, no se reemplaza.
- **Destilado automático:** cuando tengas volumen, puedes programar una tarea que
  vacíe `pendientes_destilado/` sola (todo lo automático nace `testing`).

---

## Novedades de la v1.1 (y para quien empieza: tranquila)

Esta versión incluye una **convención de datos v1.1** (`cerebro/nucleo/convencion_datos.md`)
que separa mejor tres cosas —de dónde sale un dato, desde cuándo es cierto, y si sigue
vigente— y afina cómo se resuelven contradicciones (regla de oro: *nunca borrar,
marcar como superado*). También fija el registro de cambios como **solo-añadir**
(append-only) para poder reconstruir quién cambió qué y cuándo.

**Si estás empezando en IA, no te agobies:** todo eso es **opcional**. El sistema
funciona perfectamente sin tocar ni un campo extra — instalas, haces el cuestionario y
trabajas. La convención está ahí para cuando quieras afinar, no para el primer día.

---

## Novedades de la v1.2

Tres piezas nuevas, nacidas de auditar el propio sistema en uso real y encontrar fallos
reales — con su causa y su solución, no solo detectados:

- **`cerebro/nucleo/ciclo_vida_sesion.md`** — reglas de cómo se abre, mantiene y cierra
  una sesión: cada sesión guarda su propio estado en `cerebro/sesiones/activas/` (no un
  archivo global que dos chats en paralelo puedan pisarse), los destilados se escriben
  leyendo el transcript real de la sesión (nunca de memoria degradada), toda afirmación
  atribuida a ti lleva cita literal, y la fecha/hora se comprueba con el reloj, nunca se
  infiere.
- **`cerebro/nucleo/reglas_core.md` + `core_integrity.md`** (opcional/avanzado) — un
  tripwire de checksums SHA-256 sobre las reglas más sensibles del sistema, para
  detectar si se alteraron en silencio. No hace falta para el primer día; actívalo
  cuando quieras esa capa extra de seguridad.

**Si estás empezando, tranquilo de nuevo:** ninguna de estas piezas es obligatoria para
que DORIS funcione. La de ciclo de vida de sesión conviene tenerla en cuenta pronto
(evita perder trabajo si abres dos chats a la vez); la de integridad es para cuando
quieras ir un paso más allá.

