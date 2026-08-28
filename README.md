# PASE — Instaladores

Este repositorio existe **sólo para distribuir el instalador del COMANDA Print
Agent**, el programita que corre en la computadora del local y le habla a la
impresora térmica.

No hay código acá. El código vive en el repositorio privado `PASE`.

## Por qué es público

El agent se actualiza solo usando `electron-updater`. Antes buscaba las
versiones en el repo privado, al que no tiene permiso de entrar: recibía "no
existe" en cada chequeo y **ningún local se actualizó nunca**. Al estar acá, que
es público, puede consultar y bajar sin credenciales.

## Cómo instalar

Descargar el `.exe` del release más reciente en
[Releases](../../releases/latest) y ejecutarlo. De ahí en adelante el programa
se actualiza solo: chequea al arrancar y cada hora, e instala al cerrarse.

## Publicar una versión nueva

Desde el repo `PASE`, con **Node 22** (no 24 — `better-sqlite3` no compila):

```bash
cd packages/print-agent
node scripts/prepare-print-server.mjs
npx electron-builder --win --publish never
```

Después crear el release acá con el `.exe`, el `.blockmap` y **`latest.yml`**.
Sin `latest.yml` el agent no detecta la versión nueva — ya pasó con la v1.3.0.

Conviene subir también una copia llamada `COMANDA-Print-Agent-Setup.exe` (sin
número): es la URL fija que usa el botón "Descargar" dentro de la app.