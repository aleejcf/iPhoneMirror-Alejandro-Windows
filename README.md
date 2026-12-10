# Propuesta de personalización de iPhoneMirror para Windows

Este repositorio reúne las mejoras propuestas por Alejandro para la aplicación de Windows, para que el equipo del proyecto original pueda revisarlas. El parche se basa en el código oficial de iPhoneMirror `v1.8.5-pre7`. No es una versión oficial ni pretende reemplazar el proyecto original.

## Archivos para revisión

- `iPhoneMirror-Alejandro-pre7.patch`: cambios de código fuente, sin DLL generadas ni scripts personales de empaquetado.
- `PULL_REQUEST_DRAFT.md`: borrador de la propuesta y estado de validación.
- `SHA256SUMS.txt`: suma SHA-256 del parche para comprobar su integridad.

El paquete Git completo está disponible en la carpeta local de entrega porque supera el límite habitual de carga por archivo de GitHub. El parche contiene el diff de código fuente para revisar las mejoras.

## Mejoras propuestas

Traducción al español de la aplicación y del administrador de controladores; recuperación de captura y reconexión de dispositivos; avisos sobre el estado del dispositivo; automatización de duplicación y cámara; imagen de “Ya vuelvo” para la cámara virtual; y exportación opcional de capturas JPEG, manteniendo PNG como predeterminado.

## Compilación y validación

Las comprobaciones de compilación del código administrado de WPF y del administrador de controladores finalizaron. La comprobación de WPF usó un payload temporal de puente: no valida el comportamiento del paquete instalado. La compilación nativa con MSVC y las pruebas con un iPhone o iPad siguen pendientes.

El instalador local usa el Core nativo oficial de pre7. La corrección local del reloj de audio no está incluida en ese DLL ni en el instalador hasta completar una compilación nativa. Se requiere validación en un dispositivo real antes de proponer esos cambios nativos al proyecto original.

Proyecto original: https://github.com/RayrenSX/iPhoneMirror
Licencia: GPL-3.0-only, sujeta a los avisos del proyecto original y de terceros.
