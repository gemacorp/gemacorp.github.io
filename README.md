# Gema Corp / JFiles

**Gema Corp** es un ecosistema creado por George y Maikel (Ge + Ma = Gema). La idea es simple: **funcionar donde otros no**, sin VPS obligatorio, sin tarjeta internacional obligatoria, con conexión intermitente y offline-first.

La base es GitHub Pages + Firebase + Cloudflare Worker.

## Módulos

- **WorkSpace**: publica páginas en `gemacorp.github.io/<nombre>` con router, `access.xml` y `workspace.js`.
- **JForms**: formularios declarativos que guardan en Firebase y alimentan el Excel Virtual.
- **Excel Virtual**: tabla en Firebase RTDB con columnas, filas y fórmulas simples. Exportación a `.xlsx` en Pro.
- **XFire**: administración de Firebase Realtime Database desde Android.
- **Funciones (`.fj`)**: DSL embebido en Android para automatización local: HTTP, Firebase, Excel, Regex, Listas y triggers del sistema operativo.
- **Cloudflare Worker (fase 2)**: `403` real según `access.xml` y API declarativa.

## Estado

- **Creando**: WorkSpace, JForms, Excel Virtual, XFire, Funciones ( Casi listo ).
- **Planeado**: Cloudflare Worker (fase 2).

## Filosofía

Offline-first. Sin dependencias que no puedas pagar. Funciona con lo que hay: GitHub Pages, Firebase y un Worker gratuito.
