* Actualizar WIFI de placa.

EN EL PROCESO PERDEREMOS LA CONFIGURACIÓN DE MEMORIAS, MODOS, ETC.

Hay que flashear los bin del fichero adjunto según esto:

<img width="1080" height="1920" alt="image" src="https://github.com/user-attachments/assets/59c29087-1294-4eaf-8bc4-e5dc0473b3ed" />

En el log de la consola debe salir algo como:

`=== ESP32-C6 Firmware Updater ===
Target: 2.11.6
Resetting C6...
C6 ready (1000ms)
Current: 2.3.2
Firmware: /esp32c6-v2.11.6.bin (1191424 bytes)
OTA begin...
65536 / 1191424 bytes (6%)
..
1191424 / 1191424 bytes (100%)


Resetting C6...

..

=== ESP32-C6 Firmware Updater ===
Target: 2.11.6
Resetting C6...
C6 ready (1000ms)
Current: 2.11.6
Already up to date. Nothing to do.`

Tras la actualización hay que cargar un firmware FULL desde 0x0.


[c6_updater.zip](https://github.com/user-attachments/files/33873358/c6_updater.zip)
