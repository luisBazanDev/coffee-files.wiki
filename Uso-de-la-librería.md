# Introducción

En está sección veras como usar la librería y cargar archivos .sav compatibles.

# Leer archivos

El proceso de leer un archivo inicia desde tu aplicación extrayendo un objeto de la clase `FileInputStream`, esto para poder invocar a la librería. Este método devolverá un arreglo de `Disk`. **Nota:** La ídea de esto no es usar los elementos tal cual, sino recorrer este arreglo y llevarlo a tu sistema de archivo mediante los getters.

```java
try {
  Disk[] disks = SavReaderUtil.readSavFile(fileInputStream);
} catch (InvalidFormatFile e) {
  e.printStackTrace();
}
```