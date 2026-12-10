# Firmwares de Lumatica

Firmwares publicados de Lumatica, la lámpara inteligente de Ever Safe (ESP8266).
La página **Información** de cada lámpara consulta `ultima.json` y, si hay una versión más
nueva, la descarga desde acá y la instala con un clic.

- `ultima.json`: la versión más reciente (número, archivo, tamaño, SHA-256, fecha y notas).
- `firmware/`: los archivos `.bin`.

Cada firmware está **firmado**: la lámpara solo instala los firmados con la llave de Ever Safe
y rechaza cualquier otro, aunque venga de este repositorio. El código fuente es privado.

Mientras no haya reloj DS3231 instalado, las versiones publicadas son de prueba: toman la hora
de Internet para los horarios y escriben todo el detalle por el puerto serie.
