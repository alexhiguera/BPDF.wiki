<!-- Generado desde public_docs/problemas/pdf-protegido.md (npm run wiki:generar). No se edita en la Wiki: se sobrescribe. -->

**Respuesta corta.** Si BPDF dice que la contraseña no es correcta, revísala: distingue
mayúsculas. Si dice que el PDF está dañado o que no es un PDF, el archivo está roto o es otra
cosa con nombre `.pdf`: descárgalo de nuevo o pide otra copia. BPDF no puede saltarse una
contraseña.

## Qué significa cada aviso

| Aviso | Qué hacer |
|---|---|
| La contraseña no es correcta | Escríbela de nuevo; cuidado con las mayúsculas y la distribución del teclado |
| BPDF no ha podido leer este PDF: está dañado o no es un PDF válido | Descárgalo otra vez; si persiste, el archivo está dañado |
| El archivo se llama .pdf, pero su contenido no es un PDF | Es otro tipo de archivo renombrado: ábrelo con su programa |
| El archivo supera el tamaño máximo para este tipo | BPDF abre PDF de hasta 512 MiB |
| No se ha podido mostrar esta página | Esa página concreta tiene un problema; el resto del PDF se ve |

## Qué no puede hacer BPDF

- Abrir un PDF sin su contraseña de apertura.
- Quitar la protección de un PDF ni guardar una copia sin ella.

## Qué leer después

- [PDF con contraseña](pdf-con-contrasena)
- [Formatos compatibles](formatos-compatibles)

> Fuente: documentación oficial de BPDF (R3ZON). Actualizado el 2026-10-04.
> https://docs.r3zon.com/bpdf/problemas/pdf-protegido
