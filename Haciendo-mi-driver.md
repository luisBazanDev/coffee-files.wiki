# Preguntas frecuentes

## ¿Cual es la finalidad de un driver?

La finalidad del driver es actuar de intermediario entre el formato utilizado en su archivo `.sav` y las aplicaciones que utilizen la librería.

## ¿Cómo la librería sabe que driver usar?

Todos los archivos `.sav` compatibles deben tener una cabecera(Header) de 16 bytes codificados en ASCII los cuales sirven de identificador del formato utilizado para en el archivo.

## ¿Qué hace un driver?

Cuando una aplicación llame a la librería, está leerá la cabecera(Header) del archivo solicitado y identificará que driver debe utilizar y le enviará unicamente el contenido relevante del archivo (El resto del contenido, menos la cabecera) para que este pueda decodificarlo en las clases de las librerías y entregar un arreglo de discos estandarizados para su lectura desde otra aplicación. De esta manera se garantiza que los diversos formatos compatibles con este sistema sean compatibles entre si.

# ¿Como hago mi driver?

Para hacer tu driver debes aportar tu código al proyecto, esto significa que debes hacer un aporte al open source, a continuación verás una guía resumida de como hacer esto.

## 1. Hacer un fork de este repositorio

Hacer un fork básicamente hacer un duplicado del repositorio a tu cuenta de github, esto con el fín de poder editar el código. A continuación te dejamos un tutorial sencillo de como hacerlo.
[Tutorial de como hacer un fork en github](https://docs.github.com/es/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#forking-a-repository)

## 2. Clonar el repositorio a local

Deberás clonar el repositorio creado a tu computadora para poder hacer las ediciones correspondientes al código fuente. A continuación te dejamos un tutorial sencillo de como hacerlo.
[Tutorial de como hacer el clon de tu proyecto](https://docs.github.com/es/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#cloning-your-forked-repository)

## 3. ...