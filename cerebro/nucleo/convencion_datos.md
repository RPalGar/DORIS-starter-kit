---
type: config
title: Convención de datos v1.1 — cómo se registra y resuelve la verdad en DORIS
proyecto: nucleo
tags: [nucleo, config, convencion, modelo-datos, v1.1]
valid_from: TODO-FECHA-ISO
status: active
superseded_by: ""
source: user
---

# Convención de datos v1.1

> **¿Empiezas y esto te suena a chino? Puedes ignorarlo al principio.** El sistema
> funciona sin usar nada de esto: los campos de abajo son **opcionales** y solo se
> ponen "cuando aportan". Vuelve aquí cuando quieras afinar. Nada de esto es
> obligatorio para arrancar.

Esta convención separa tres cosas que suelen confundirse al guardar un dato, para que
la memoria no se equivoque al decidir qué es cierto ahora.

## Tres ejes (no mezclarlos en uno)

1. **Procedencia** — de dónde sale el dato (lo dijiste tú / lo infirió el asistente /
   viene de un documento). Es el origen, no la verdad.
2. **Validez temporal** — *cuándo el dato es cierto en la realidad* (`valido-desde` /
   `valido-hasta`) frente a *cuándo se registró* (la fecha de la sesión). Así un dato
   puede **caducar sin borrarse**.
3. **Estado** — `vigente` / `superado-por:<id>` / `retractado`.

## Metadatos por afirmación (opcionales, retrocompatibles)

Se mantiene el frontmatter del archivo y el prefijo de autoría `(U)/(A)/(UA)`. Solo
donde aporte, se añaden a un punto estos campos (si no se ponen, se heredan del
archivo):

`fuente:` · `derivado-de:` · `valido-desde:` / `valido-hasta:` · `ambito:` ·
`estado:` · `confianza:`

Ejemplo:
```
- "(U) Uso el proveedor X para facturar { ambito: facturacion, valido-hasta: '', estado: vigente, confianza: declarado-por-usuario }"
```

## Regla de oro: nunca borrar, invalidar con traza

Cuando un dato nuevo contradice a otro: se marca el viejo `estado: superado-por:<id>`
y se le pone `valido-hasta`. La historia se conserva; el estado actual queda limpio.

## Resolución de conflictos (orden)

1. **Especificidad / ámbito** — lo específico gana a lo general; ámbitos distintos no
   chocan.
2. **Evidencia** — gana lo que tiene una fuente verificable (`derivado-de`).
3. **Recencia** — a igualdad, el `valido-desde` más reciente.
4. **Fiabilidad de fuente** — último desempate: `medido > usuario > inferido`.

## Confianza: categórica, no un número

No se pide al asistente un número de confianza (los modelos se auto-sobrevaloran). Se
usa una escala anclada en la fuente: `declarado-por-usuario` > `medido` >
`inferido-corroborado` > `inferido-única-vez` > `especulado`.

## Auditabilidad sencilla

`cerebro/sesiones/log.md` se escribe **solo añadiendo** (nunca se borra ni edita una
línea): `timestamp | autor | acción | archivo | motivo`. Si guardas la carpeta en git,
cada commit ya te da quién/cuándo/qué cambió gratis.

## Lo que NO entra aquí (para equipos/empresa, más adelante)

Permisos por rol, aislamiento entre clientes, borrado verificable con caducidad,
consentimiento y trazabilidad de accesos. Todo eso es para cuando el sistema se use en
un equipo con datos sensibles; para uso personal no hace falta.
