<!-- Generado desde public_docs/problemas/un-markdown-grande-tarda.md (npm run wiki:generar). No se edita en la Wiki: se sobrescribe. -->

**Respuesta corta.** Es un límite conocido: un Markdown de alrededor de 1 MB tarda unos
segundos en mostrarse («Preparando el documento…»), y en **Dividido** la vista previa se pausa
mientras escribes. Escribe en **Edición** y mira el resultado en **Lectura**, o pulsa
**Actualizar la vista previa** cuando quieras verla.

## Qué está pasando

BPDF convierte todo el documento cada vez que lo muestra: un Markdown de cientos de páginas son
cientos de tablas, bloques de código o fórmulas que dibujar. Mientras escribes en **Dividido**,
rehacerlo todo con cada pausa te interrumpiría, así que BPDF deja la vista previa en pausa y te
lo dice.

## Cómo trabajar con un documento grande

- Escribe en **Edición**: el editor va fluido con documentos grandes.
- Cambia a **Lectura** o pulsa **Actualizar la vista previa** cuando quieras ver el resultado.
- Si puedes, divide el documento en varios archivos más pequeños.

## Qué lo empeora

- Muchas fórmulas o diagramas: cada uno se dibuja aparte.
- Un equipo o un navegador lentos. En pruebas con el motor de Safari, escribir en **Dividido**
  con un Markdown grande lleno de fórmulas fue especialmente lento.

> Fuente: documentación oficial de BPDF (R3ZON). Actualizado el 2026-10-04.
> https://docs.r3zon.com/bpdf/problemas/un-markdown-grande-tarda
