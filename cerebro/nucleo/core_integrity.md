---
type: config
title: Manifiesto de integridad del núcleo core — checksums SHA-256
proyecto: nucleo
tags: [nucleo, config, integridad, seguridad, checksum, core, opcional]
valid_from: TODO-FECHA-ISO
status: active
superseded_by: ""
source: user
---

# Manifiesto de integridad (tripwire del núcleo) — capa opcional/avanzada

**No hace falta para el primer día.** DORIS funciona completo sin esto. Actívalo cuando
quieras una red de seguridad extra que detecte si `reglas_core.md` o
`convencion_datos.md` se alteraron en silencio (por error, por una sesión que se
confunde, o por contenido externo malicioso).

Huellas SHA-256 del **conjunto core protegido**. Medida proporcionada (no blockchain
completa): detecta cualquier alteración silenciosa de las reglas core. El anclaje de
confianza es **git** (commits, idealmente firmados): un cambio legítimo va acompañado
de la actualización de este manifiesto y su commit; un cambio sin actualizar el
manifiesto se detecta.

## Cómo se genera (la primera vez, al instalar)

En cuanto termines de personalizar `reglas_core.md` y `convencion_datos.md` (aunque sea
dejarlos tal cual vienen), calcula su SHA-256 y pégalo en la tabla de abajo:

```
cd <raíz DORIS>
sha256sum cerebro/nucleo/reglas_core.md cerebro/nucleo/convencion_datos.md
```

Pide a tu asistente que lo haga por ti la primera vez, si prefieres no tocar el
terminal — solo necesita ejecutar ese comando y escribir el resultado aquí debajo.

## Cómo se verifica (al arrancar, si activas esta capa)

Recalcular el SHA-256 de cada archivo listado y compararlo con el valor de abajo. Si
alguno **no coincide**: el asistente te avisa de inmediato y NO opera bajo reglas
potencialmente alteradas hasta que confirmes que el cambio es legítimo (y entonces se
regenera este manifiesto y se commitea).

## Checksums del core (SHA-256)

*(TODO — genera los tuyos con el comando de arriba tras instalar/personalizar)*

```
TODO-SHA256-AQUI  cerebro/nucleo/reglas_core.md
TODO-SHA256-AQUI  cerebro/nucleo/convencion_datos.md
```

Se protegen solo los archivos **estables** (cambian rara vez y a propósito).
`ESQUEMA_actuacion.md` queda fuera porque su Parking crece a menudo (daría falsas
alarmas); sus reglas constitucionales están consolidadas en `reglas_core.md`, que sí se
protege.

## Alcance y honestidad

- **Qué protege:** que las reglas core no se alteren en silencio. Un cambio deja rastro
  (checksum roto + git).
- **Qué NO da (por diseño, proporcionado a uso personal):** inmutabilidad fuerte tipo
  blockchain. Si alguien con control total de tu equipo reescribe los archivos Y este
  manifiesto Y tu historial de git local, podría encubrirlo. La defensa real contra eso
  es **anclar fuera**: commits firmados con tu clave + copia del repo en remoto (GitHub)
  que no controles solo tú desde la misma máquina. Eso sube el listón sin construir una
  cadena completa.
- **Cuándo se regenera:** cada vez que cambies legítimamente un archivo core →
  recalcular su SHA-256, actualizar esta tabla, y commitear (a ser posible firmado).
