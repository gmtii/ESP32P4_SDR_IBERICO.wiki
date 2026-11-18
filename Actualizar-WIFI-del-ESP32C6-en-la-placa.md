NOTA: parece que en la web https://esp32-c6-firmware-update.github.io/ se puede hacer directamente. Gracias a Aitor por encontrarla.

⚠️ En este proceso, se pierden los ajustes, las memorias, la red y la clave de aisstream.io (aiskey) si la tuvieramos registrada en el SDR. Si quieres conservar la configuración mira el siguiente [enlace](https://github.com/gmtii/ESP32P4_SDR_IBERICO/wiki/Copia-de-seguridad-de-la-configuraci%C3%B3n).

La placa de fábrica viene con un firmware antiguo. Tendremos microcortes en el WIFI sobre todo muy notables cuando hagamos TX conectando el SDR por WIFI (HL2 o PlutoSDR ethernet). Para solucionar esto, hay que flashear los bin del fichero adjunto usando la misma web que figura en la página de flasheo de firmware (https://espressif.github.io/esptool-js/ o para ver el log de serial usar este flasheador https://www.espboards.dev/tools/program/ ), pero según las siguientes direcciones:

* 0x2000 bootloader.bin
* 0x8000 partitions.bin
* 0x10000 firmware.bin
* 0x310000 littlefs.bin <--- ⚠️⚠️⚠️ atención a esta dirección.

En el log de la consola debe salir algo como:


***


=== ESP32-C6 Firmware Updater ===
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
Already up to date. Nothing to do.


***


Esto significa que ya está en la versión correcta. Tras la actualización tendremos **firmware wifi 2.11.6** y ahora hay que cargar un firmware **esp32p4_sdr_full.bin desde 0x0** para restaurar el boot, partitions y firmware.


[c6_updater.zip](https://github.com/user-attachments/files/33873358/c6_updater.zip)
