# Grabar el firmware ESP32-P4 SDR desde el navegador

Se usa el flasheador web oficial de Espressif (esptool-js). No hace falta instalar nada: basta **Chrome o Edge en un ordenador** y un **cable USB de datos**.

NOTA: El ESP32P4 es inmortal. No hay forma de 'brickearlo'.

## Ficheros

| Carpeta | Placa |
|---|---|
| `jc1060v1` | Guition JC1060P470CIWY 7" 1024x600, panel original (V1) |
| `jc1060v2` | Guition JC1060P470CIWY 7" 1024x600, panel nuevo 2026 (V2) |
| `jc1060v3` | Guition JC1060P470CIWY 7" 1024x600, panel de la v2 con el nuevo P4X (V3) |
| `jc4880` | Guition JC4880P443C 4,3" 800x480 |
| `m5tab5` | M5Stack Tab5 (vertical, 720x1280) |

Dentro de cada carpeta hay dos ficheros:

| Fichero | Dirección | Para qué |
|---|---|---|
| `esp32p4_bin_full.bin` | `0x0` | **Instalación nueva**: arranque, particiones y aplicación |
| `esp32p4_bin_app.bin` | `0x10000` | **Actualizar**: solo la aplicación, conserva los ajustes |

> Usa siempre los ficheros de **tu** placa. Si grabas los de otra, la pantalla saldrá mal o no arrancará.

## 1. Conectar

1. Abre <https://espressif.github.io/esptool-js/>.
2. Conecta la placa por USB.
3. En **Baudrate** elige `460800` y pulsa **Connect**.
4. Elige el puerto de la placa (algo como `USB JTAG/serial debug unit` o `ttyACM0`).
5. Debería detectar el chip como **ESP32-P4**.

**Si no aparece el puerto o no conecta:** mantén pulsado **BOOT**, pulsa y suelta **RESET**, suelta **BOOT** y vuelve a pulsar **Connect**.

## 2a. Instalación nueva (`esp32p4_bin_full.bin`)

1. *(Opcional, para empezar de cero)* Pulsa **Erase Flash**.
   ⚠️ Se pierden los ajustes, las memorias, la red y la clave de aisstream.io (`aiskey`).
2. En la tabla de ficheros deja **una sola fila**:
   - **Flash Address:** `0x0`
   - **File:** `esp32p4_bin_full.bin` de tu placa
3. Pulsa **Program** y espera al 100 %.

## 2b. Actualizar (`esp32p4_bin_app.bin`)

1. **No** pulses Erase Flash.
2. En la tabla de ficheros deja **una sola fila**:
   - **Flash Address:** `0x10000`
   - **File:** `esp32p4_bin_app.bin` de tu placa
3. Pulsa **Program** y espera al 100 %.

## 3. Arrancar

1. Pulsa **Disconnect**.
2. Pulsa **RESET** en la placa, o desconecta y vuelve a conectar el USB.

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| Se queda en *Connecting…* o da error de sincronización | Haz BOOT + RESET (paso 1) y prueba a `115200` baudios |
| El navegador no ve el puerto | Prueba otro cable (algunos solo cargan) u otro puerto USB |
| Se reinicia en bucle después de grabar `app.bin` | Tu placa tiene particiones de otra versión: haz una **instalación nueva** con `full.bin` |
| La pantalla sale mal o desplazada | Has grabado el firmware de otra placa (por ejemplo V1 en vez de V2) |
| Pantalla en negro | Has grabado grabado el firmware de otra placa (por ejemplo V3 en vez de V2) |

Si aún así no te arranca, obtén log según esto y lo reportas en el grupo: https://github.com/gmtii/ESP32P4_SDR_IBERICO/wiki/C%C3%B3mo-reportar-fallos-de-funcionamiento
