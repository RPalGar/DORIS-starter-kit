---
type: config
title: Ruta base de cerebro/ y acceso a la carpeta de trabajo
proyecto: nucleo
tags: [nucleo, config, acceso, carpeta, instrucciones_base]
valid_from: TODO-FECHA-ISO
status: active
superseded_by: ""
source: user
---

# Instrucciones base — acceso a la carpeta del proyecto

## Ruta

La carpeta raíz de DORIS es la carpeta de trabajo que tienes conectada en
Cowork. **La ruta absoluta depende de tu máquina** — no la fijes a una sola.

- Rellena aquí tu(s) ruta(s) reales, p. ej.:
  - PC: `TODO: p. ej. D:\DORIS` o `C:\Users\<tú>\DORIS`
  - Portátil / nube: `TODO: la ruta que tenga la carpeta sincronizada`

**Regla de identificación, no de ruta fija:** la carpeta raíz de DORIS es
*aquella carpeta conectada en Cowork que contiene un subdirectorio `cerebro/`
con `nucleo/` dentro*. No dependas de la letra de unidad ni de la ruta literal —
usa la carpeta de trabajo que Cowork entrega conectada en el contexto inicial, y
confirma que existe `cerebro/nucleo/` dentro. Si hay varias conectadas, la de
DORIS es la que cumple esa condición.

```
<raíz DORIS>/cerebro/
```

## Instrucción para cualquier sesión nueva

En el caso normal, la carpeta de trabajo ya llega conectada desde el primer
turno y aparece como workspace en el contexto inicial. Cuando así sea, acceder
directamente con Read/Glob/Grep a `<raíz>/cerebro/...` sin preguntar.

### Rutina robusta de arranque (sin preguntar salvo último recurso)

1. **¿Hay una carpeta ya conectada que contenga `cerebro/nucleo/`?** Si sí, esa
   es la raíz de DORIS — úsala y salta al paso 3.
2. **Si no la hay, montarla sola** con `request_cowork_directory` probando tu
   lista ordenada de rutas candidatas (rellénala arriba), una a una, hasta que
   una funcione.
3. **Confirmar** que existe `cerebro/nucleo/perfil_cognitivo.md`. Si sí, sistema
   alcanzable → continuar con la carga del núcleo.
4. **Solo si TODAS las candidatas fallan**, pedir la ruta al usuario. Esto es la
   red de seguridad, no el flujo normal.

### Escollos a registrar (rellena con los tuyos)

- No montar una carpeta padre que solape una ubicación protegida del sistema;
  montar siempre la subcarpeta concreta de DORIS.
- El "Proyecto" de conocimiento sincronizado de la app (caché read-only) puede
  llegar **vacío** y **no** es el núcleo. El núcleo real solo vive en la carpeta
  de trabajo montada. Una caché vacía no significa "sistema cargado".

## Carga automática del núcleo al arrancar — sin preguntar

De aquí en adelante, la conexión a la carpeta y la carga del núcleo se hacen
automáticamente al inicio de cada sesión, sin preguntar:

1. Ejecutar la rutina robusta de arranque de arriba.
2. Leer completos `nucleo/perfil_cognitivo.md` y `nucleo/modo_trabajo.md`
   (protocolo obligatorio de la skill `memoria-perfil`).
3. Actualizar `nucleo/sesion_activa.md` (registrar `hora_inicio`).
4. Continuar con lo que pida el usuario, ya con el perfil cargado.

La confirmación de que el sistema está cargado se da como parte de la respuesta
al primer mensaje, no como una pregunta previa.

**Excepción de primera vez:** si el núcleo todavía tiene placeholders `TODO` o
`valid_from: TODO-FECHA` y `sesiones/` está vacío, el sistema NO está instalado.
No cargues como si lo estuviera — ejecuta el **Paso 0 (onboarding)** del
`ESQUEMA_actuacion.md`: enumera los pasos de instalación al usuario y guíale por
el cuestionario antes de nada.
