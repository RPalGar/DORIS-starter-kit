---
type: estado
title: Registro vivo de la sesión de trabajo en curso
proyecto: nucleo
tags: [nucleo, sesion, destilacion, estado]
valid_from: TODO-FECHA-ISO
status: active
superseded_by: ""
source: user
---

# Sesión activa

Este archivo se sobrescribe en cada sesión de trabajo. Guarda el ancla temporal
desde la que se calculan los destilados parciales (cada 2h) y el final (10h).

## Registro actual — (vacío hasta tu primera sesión)

- **hora_inicio:** —
- **checkpoint_parcial_siguiente:** —
- **checkpoint_final:** —
- **destilado_final_hecho:** no
- **proyecto:** —

## Comportamiento esperado

1. En cada turno, comparar la hora local actual contra los checkpoints de arriba.
2. Si se cruza `checkpoint_parcial_siguiente`: ejecutar destilado parcial,
   actualizar `último_destilado_parcial` y recalcular el siguiente (+2h).
3. Si se cruza `checkpoint_final`: ejecutar destilado final, marcar
   `destilado_final_hecho: sí`, y archivar/limpiar este registro.
4. Si una sesión nueva empieza y este archivo sigue con `destilado_final_hecho: no`
   y el `checkpoint_final` ya pasado: destilar automáticamente al arrancar, antes
   de continuar con trabajo nuevo. Luego reiniciar con el nuevo `hora_inicio`.

## Histórico de sesiones cerradas

*(Se va rellenando abajo, una entrada por sesión cerrada.)*
