# Aspectos esenciales
## ¿Qué es Git?
Git es una aplicación de control de versiones, permite almacenar tu trabajo en la nube, garantizando que puedas recuperar o revisar los cambios que vas guardando a medida que avanzas en tu trabajo.

## ¿Qué significa que sea un control de versiones?
Imagina que estas escribiendo un libro en tu casa, y cada vez que terminas una página lo escaneas y lo archivas. Una vez que completas el capítulo decides enviar una copia de todas las páginas archivadas a tu oficina. Ahora imagina que se pierden los documentos de tu casa, puedes ir a tu oficina y sacar una copia de todas las paginas y recuperar todas las páginas del capítulo.

Esto es Git cada vez que guardas una "página" estas haciendo lo que se llama un _commit_, archivando de forma local un cambio o un avance. Cuando terminas una funcionabilidad o bien simplemente quieres respaldar los avances, es cuando decides enviarla a la "oficina" llamado _repositorio_, haciendo lo que se llama un _push_, que es cuando enviamos todos los _commit_ -almacenados de forma local- al repositorio en línea. Ahora, cuando recuperamos las copias desde el _repositorio_ es cuando realizamos un _pull_.

## ¿Por qué hablamos de archivos locales y en línea?
Al realizar un _commit_ estamos creando un hito en el repositorio, pero este repositorio esta almacenado en la carpeta oculta _.git_, es decir, esta almacenado de forma local en nuestro equipo. Recién, una vez que realizamos un _push_ estamos creando los cambios en el repositorio en línea o la nube.
