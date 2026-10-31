* Actualizar WIFI de placa.

# EN EL PROCESO PERDEREMOS LA CONFIGURACIÓN DE MEMORIAS, MODOS, ETC. AL FINAL DE ESTA PÁGINA ESTÁ EL ZIP CON LOS FICHEROS NECESARIOS.

Hay que flashear los bin del fichero adjunto según esto:

`* 0x2000 bootloader.bin
* 0x8000 partitions.bin
* 0x10000 firmware.bin
* 0x310000 littlefs.bin`

En el log de la consola debe salir algo como:


***


`=== ESP32-C6 Firmware Updater ===
Target: 2.11.6
Resetting C6...
C6 ready (1000ms)
Current: 2.3.2
Firmware: /esp32c6-v2.11.6.bin (1191424 bytes)
OTA begin...
65536 / 1191424 bytes (6%)

.. ( aqui va subiendo hasta el 100%)

1191424 / 1191424 bytes (100%)
Resetting C6...

..

Aquí habrá terminado el flasheo y se ve a reiniciar solo:


***


=== ESP32-C6 Firmware Updater ===
Target: 2.11.6
Resetting C6...
C6 ready (1000ms)
**Current: 2.11.6**
Already up to date. Nothing to do.`


***


Esto significa que ya está en la versión correcta. Tras la actualización tendremos **firmware wifi 2.11.6** y ahora hay que cargar un firmware **esp32p4_sdr_full.bin desde 0x0** para restaurar el boot, partitions y firmware.


[c6_updater.zip](https://github.com/user-attachments/files/33873358/c6_updater.zip)
