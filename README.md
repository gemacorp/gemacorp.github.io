# Gema Corp

[Gema](https://gemacorp.github.io/) es la corporación oficial fundada por
[George Cordova Perez](https://github.com/george-net-dev) y Maikel.
El nombre proviene de las primeras 2 letras de nuestros nombres:
**Ge**orge + **Ma**ikel = **Gema**.

## JFiles

JFiles es una **aplicación Android (`.apk`)** estilo navaja suiza que cubre áreas como:

### JF (AI like)

Los JF son el núcleo de JFiles y su motor de arranque. Su objetivo es tomar una
carpeta completa (ej. `MyProject/`) y convertirla en un `.json` portable que la IA
puede entender para:

- Ver la estructura del proyecto
- Señalar errores
- Generar un `.json` con contenido (ficheros) para agilizar el trabajo

Un JF está compuesto generalmente por:

- `"jf"`: versión del formato
- `"name"`: nombre del JF
- `"numbered"`: `true` para IA, `false` en caso contrario
- `"files"`: array de archivos

#### Diferencias entre JF, unpck y ZIP

| Propiedad | JF | unpck | ZIP |
| :-- | :--: | :--: | :--: |
| Lectura por IA | Perfecta | Perfecta | Imposible |
| Natividad Android (`.apk`) | Perfecta | — | Limitada |
| Formato | JSON portable | JSON / Script Python | Binario |
| Compresión | Media | Baja | Alta |
| Reconstrucción por IA | Sí | Parcial | No |
| Edición manual | Fácil | Fácil | Imposible |
| Automatización (DSL) | Sí (`.fj`) | No | No |
| Multiplataforma | Android + Web (parcial) | Sí (Python) | Sí |

> **Nota sobre unpck**: unpck es un script en Python de terceros (no propiedad de Gema Corp). Se incluye únicamente como referencia comparativa.

### Funciones (Automatización)

Las funciones (`.fj`) son un lenguaje (DSL) que permite recibir datos de:

- **Servicios propios**: JForms, XFire, Workspace
- **Servicios externos**: Firebase
- **Fuentes locales**: ficheros, WiFi, Bluetooth

### JForms

JForms es un creador de formularios que proporciona una facilidad de uso. Su flujo es:

1. Creas el JForm con los campos necesarios
2. La app revisa si el GitHub Action está activo; si no, continúa con el paso 3
3. Añade a Firebase RTDB `forms/$id/`
4. Dispara GitHub Actions
5. Espera los estados de `forms/$id/state` y cambia el texto
6. Termina en `"state": "finalished"` y hace polling cada 3s a `https://gemacorp.github.io/forms/$id`; si devuelve 200:
7. Marca en la app "Formulario creado" y proporciona la URL y la Vista Previa

## Instalación

Descarga el APK desde GitHub Release/release.apk.

## Licencia

**Propietaria — Todos los derechos reservados.**

© Gema Corp. Queda **prohibida** la copia, reproducción, distribución, modificación, publicación o uso comercial del contenido de este proyecto (código, formato JF, DSL `.fj`, documentación y recursos) sin autorización previa y por escrito de Gema Corp.

El uso de la aplicación se limita a fines personales y de evaluación. Cualquier uso no autorizado constituye una infracción de los derechos de autor.
