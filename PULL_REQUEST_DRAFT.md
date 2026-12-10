# Borrador de solicitud de incorporación (PR)

## Título

Añadir traducción al español y mejoras de fiabilidad de captura

## Descripción

Esta propuesta traslada al código oficial de iPhoneMirror `v1.8.5-pre7` las personalizaciones de Alejandro para Windows, para que el equipo de mantenimiento pueda revisarlas.

Incluye:

- Traducción al español de la aplicación y del administrador de controladores.
- Duplicación automática y automatización de cámara, avisos sobre el estado del dispositivo e imagen de “Ya vuelvo” para la cámara virtual.
- Gestión de propiedad de la fuente de captura y reconexión, incluidas mejoras para recuperar el flujo de audio.
- Exportación opcional de capturas JPEG, sin cambiar PNG como formato predeterminado.
- Cambios relacionados en el código fuente de la aplicación y del núcleo nativo.

El parche no incluye DLL generadas ni scripts personales de empaquetado. Es una propuesta para revisión; requiere compilación nativa y validación con un dispositivo en el entorno de desarrollo de Windows del proyecto original.

## Validación y límites

- Las comprobaciones de compilación del código administrado de WPF y del administrador de controladores finalizaron.
- La comprobación de WPF usó un payload temporal de puente; no verifica el comportamiento del paquete instalado.
- La compilación nativa con MSVC y la validación con iPhone o iPad siguen pendientes.
- El instalador descargable usa el Core nativo oficial de pre7. La corrección local del reloj de audio sigue solo en el código fuente hasta compilarla correctamente con MSVC.
