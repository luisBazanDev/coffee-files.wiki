# Introducción

En está sección veras como usar la librería y cargar archivos .sav compatibles.

## Leer archivos

```java
try {
  Disk[] disks = SavReaderUtil.readSavFile(fileInputStream);
} catch (InvalidFormatFile e) {
  e.printStackTrace();
}
```