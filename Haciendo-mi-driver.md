# Preguntas frecuentes

## ¿Cual es la finalidad de un driver?

La finalidad del driver es actuar de intermediario entre el formato utilizado en su archivo `.sav` y las aplicaciones que utilizen la librería.

## ¿Cómo la librería sabe que driver usar?

Todos los archivos `.sav` compatibles deben tener una cabecera(Header) de 16 bytes codificados en ASCII los cuales sirven de identificador del formato utilizado para en el archivo.

## ¿Qué hace un driver?

Cuando una aplicación llame a la librería, está leerá la cabecera(Header) del archivo solicitado y identificará que driver debe utilizar y le enviará unicamente el contenido relevante del archivo (El resto del contenido, menos la cabecera) para que este pueda decodificarlo en las clases de las librerías y entregar un arreglo de discos estandarizados para su lectura desde otra aplicación. De esta manera se garantiza que los diversos formatos compatibles con este sistema sean compatibles entre si.