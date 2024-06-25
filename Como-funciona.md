# Motivación de esta Librería

En primer lugar, es fundamental explicar la razón de ser de esta librería. La posibilidad de implementar diversos formatos, como `.sav`, resulta fascinante, ya que permite a cada equipo explotar su creatividad. Sin embargo, este enfoque trae consigo un problema significativo: la falta de compatibilidad entre distintos sistemas de archivos. Cuando se utiliza un formato en particular y se pretende migrar a otro sistema, se corre el riesgo de perder todo el progreso actual. Este proyecto nace con el objetivo de estandarizar los diversos formatos existentes, proporcionando así una solución para la portabilidad entre formatos.

# Proceso de Lectura de un Archivo .sav

Para leer un archivo `.sav`, la librería comienza por identificar, a través de una cabecera de 16 bytes que contiene caracteres ASCII, el driver apropiado que deberá utilizar. Una vez identificado el driver correspondiente, este ejecuta su método `readSavFile()`, permitiendo así la lectura del archivo.

