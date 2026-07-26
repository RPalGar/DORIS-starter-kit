# Log de sesiones

Registro append-only de toda la actividad sobre `cerebro/sesiones/`. Lo gestiona
la skill `memoria-troncal`. Una línea por cambio, ISO 8601.

Formato:
```
AAAA-MM-DDThh:mm:ssZ | CREATE   | archivo.md | status=... source=...
AAAA-MM-DDThh:mm:ssZ | VERDICT  | archivo.md | testing->active (user)
AAAA-MM-DDThh:mm:ssZ | SUPERSEDE| archivo.md | superseded_by otro.md
```

---

*(vacío — se puebla al guardar tu primera sesión)*
