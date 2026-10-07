<!-- Generado desde public_docs/primeros-pasos/markdown-con-imagenes.md (npm run wiki:generar). No se edita en la Wiki: se sobrescribe. -->

**Respuesta corta.** Un navegador no deja a una web leer archivos que no le das. Para ver las
imágenes de un Markdown, pulsa **Abrir carpeta** y elige la carpeta del documento, o pulsa
**Abrir archivo** y selecciona el `.md` junto con sus imágenes. BPDF las muestra sin subir
nada.

## Qué necesitas antes de empezar

- Las imágenes en PNG, JPEG, GIF, WebP o SVG, de hasta 50 MiB cada una.
- Que las rutas del Markdown apunten a esas imágenes (por ejemplo, `![Plano](images/plano.png)`).

## Cómo abrir un Markdown con sus imágenes, paso a paso

1. Pulsa **Abrir carpeta** y elige la carpeta que contiene el `.md` y sus imágenes.
2. Si la carpeta tiene varios Markdown, elige cuál quieres leer en la lista que aparece.
3. Lee el documento: cada imagen aparece donde la pone el texto.

Si las imágenes están junto al `.md`, sin subcarpetas, también puedes pulsar **Abrir
archivo** y seleccionar a la vez el `.md` y las imágenes. Y puedes arrastrar la carpeta, o el
`.md` con sus imágenes, a la ventana.

## Qué tener en cuenta

- **Chrome pide confirmación** al elegir una carpeta y habla de «subir» archivos. Es su texto
  genérico: BPDF no sube nada, solo lee los archivos en tu navegador.
- «Abrir archivo» no ve subcarpetas: para `images/plano.png`, abre la carpeta.
- Una carpeta con más de 10 000 archivos no se abre. Las carpetas `.git` y `node_modules` no
  se recorren.

## Lo que no es evidente

- **Las mayúsculas cuentan:** `Logo.PNG` no es `logo.png`, igual que en la web.
- **Una ruta que sale de la carpeta elegida** (como `../fuera.png`) no se resuelve: BPDF solo
  usa los archivos que le das.
- **Si una imagen no aparece**, en su lugar hay un aviso que dice por qué
  ([Una imagen no aparece](una-imagen-no-aparece)).

## Qué leer después

- [Imágenes locales](imagenes-locales)
- [Problemas con carpetas y recursos](carpeta-y-recursos)

> Fuente: documentación oficial de BPDF (R3ZON). Actualizado el 2026-10-04.
> https://docs.r3zon.com/bpdf/primeros-pasos/markdown-con-imagenes
