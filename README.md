# Firmwares de Lumatica

Firmwares publicados de Lumatica, la lámpara inteligente de Ever Safe.
La página **Información** de cada lámpara consulta `ultima.json` y, si hay una versión más
nueva, la descarga desde acá y la instala con un clic.

Hay una línea por placa, cada una con su archivo de la última versión (número, archivo, tamaño,
SHA-256, fecha y notas):

- `ultima.json`: Wemos D1 mini (ESP8266).
- `ultima-c6.json`: ESP32-C6.
- `ultima-c3.json`: ESP32-C3 Super Mini.
- `firmware/`: los archivos `.bin` (`lumatica-<v>.bin`, `lumatica-c6-<v>.bin`, `lumatica-c3-<v>.bin`).

Cada firmware está **firmado**: la lámpara solo instala los firmados con la llave de Ever Safe
y rechaza cualquier otro, aunque venga de este repositorio. El código fuente es privado.

Mientras no haya reloj DS3231 instalado, las versiones publicadas son de prueba: toman la hora
de Internet para los horarios y escriben todo el detalle por el puerto serie.
