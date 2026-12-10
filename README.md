# Propuesta de personalización de iPhoneMirror para Windows

Este repositorio reúne mejoras propuestas por Alejandro para la aplicación de Windows, para revisión del equipo del proyecto original. El parche se basa en el código oficial de iPhoneMirror `v1.8.5-pre7`; no es una versión oficial ni pretende reemplazar el proyecto original.

## Archivos para revisión

- `iPhoneMirror-Alejandro-pre7.patch`: cambios de código fuente, sin DLL generadas ni scripts personales de empaquetado.
- `PULL_REQUEST_DRAFT.md`: borrador de la propuesta y estado de validación.
- `SHA256SUMS.txt`: suma SHA-256 del parche para comprobar su integridad.

El paquete Git completo está en la carpeta local de entrega porque supera el límite habitual de carga por archivo de GitHub. El parche contiene el diff de código fuente para revisar las mejoras.

## Mejoras propuestas

Traducción al español de la aplicación y del administrador de controladores; recuperación de captura y reconexión; avisos de estado del dispositivo; automatización de duplicación y cámara; imagen de «Ya vuelvo» para la cámara virtual; y exportación opcional de capturas JPEG, manteniendo PNG como predeterminado.

## Compilación y validación

La aplicación empaquetada inicia correctamente y la interfaz está en español. En la prueba real con un iPhone 8 Plus (iOS 16.7.16), el núcleo recibió video y audio, pero la decodificación falló con el error -2107 de FFmpeg. También apareció un fallo de orientación AirPlay (-2111). Por tanto, la captura todavía no se considera validada.

El instalador actualizado conserva el Core nativo oficial de pre7. Las correcciones del Core personalizado siguen en el parche fuente y no se incluyen en el instalador mientras se investiga el fallo de decodificación.

Proyecto original: https://github.com/RayrenSX/iPhoneMirror
Licencia: GPL-3.0-only, sujeta a los avisos del proyecto original y de terceros.
