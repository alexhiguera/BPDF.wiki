<!-- Generado desde public_docs/guias/markdown/exportar-a-pdf.md (npm run wiki:generar). No se edita en la Wiki: se sobrescribe. -->

**Respuesta corta.** Con el Markdown abierto, pulsa **Guardar como…**, elige **PDF (.pdf)** y
los colores (**Claro** u **Oscuro**) y pulsa **Guardar**. BPDF prepara el documento, con
fórmulas, diagramas e imágenes, y abre el diálogo de impresión del navegador: ahí eliges
**Guardar como PDF**. Todo ocurre en tu dispositivo.

## Cómo exportar un Markdown a PDF, paso a paso

1. Abre o crea el Markdown. Da igual el modo: **Lectura**, **Edición** o **Dividido**.
2. Pulsa **Guardar como…**.
3. En **Formato**, elige **PDF (.pdf)**.
4. En **Colores del PDF**, elige **Claro** u **Oscuro**.
5. Pulsa **Guardar**. Verás «Preparando PDF…» un momento.
6. En el diálogo de impresión, elige **Guardar como PDF** como destino, el tamaño de papel
   que quieras y guarda.

## Qué tener en cuenta

- El PDF lleva **solo tu documento**: sin cabeceras, pies ni nada de BPDF.
- Se exporta el texto **tal como está en ese momento**, aunque no lo hayas guardado.
- El nombre del archivo lo propone el navegador (normalmente «BPDF»): escríbelo en su
  diálogo. BPDF no pone el nombre del documento en el título de la página, por privacidad.
- **Claro** u **Oscuro** solo cambia el PDF, no BPDF, y no se recuerda.

## Lo que no es evidente

- **El texto del PDF se puede seleccionar y buscar**, y las fórmulas y los diagramas se ven
  nítidos a cualquier zoom: no es una captura de pantalla.
- **Los enlaces a internet siguen funcionando** en el PDF que genera Chrome o Edge; en otros
  navegadores depende de cómo imprimen.
- **El papel lo eliges tú** en el diálogo (A4, Carta…): BPDF no fija ninguno.
- **Las imágenes de internet tampoco salen en el PDF**: BPDF no las descarga nunca.

## Preguntas frecuentes sobre exportar a PDF

### ¿Se sube el documento a algún servicio para convertirlo?

No. El PDF lo genera tu propio navegador al imprimir; BPDF no tiene servidor.

### ¿Por qué tengo que elegir «Guardar como PDF» en el diálogo?

Porque BPDF usa la impresión del navegador para crear el PDF: así no necesita ninguna
herramienta externa y el resultado conserva texto, fórmulas y enlaces.

## Qué leer después

- [Editar un Markdown](editar-un-markdown)
- [Fórmulas](formulas) y [diagramas](diagramas)
- [Límites conocidos](limites-conocidos)

> Fuente: documentación oficial de BPDF (R3ZON). Actualizado el 2026-10-04.
> https://docs.r3zon.com/bpdf/guias/markdown/exportar-a-pdf
