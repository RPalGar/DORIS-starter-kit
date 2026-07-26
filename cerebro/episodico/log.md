# Episódico — log de patrones

Registro cronológico, append-only, de patrones de interacción **sin destino
declarado**. Lo gestiona la skill `episodico` en los checkpoints de sesión.

**Regla que no se negocia:** nunca el contenido literal, solo el patrón que
revela. Una línea por patrón. Cuando un patrón se consolide al núcleo o a un
proyecto, se marca con `consolidado_a: [ruta]`.

Formato sugerido:
```
AAAA-MM-DD | patrón observado (no el contenido) | consolidado_a: (vacío hasta que se consolide)
```

---

*(vacío — se puebla solo en los checkpoints)*
