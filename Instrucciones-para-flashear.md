# Grabar el firmware ESP32-P4 SDR desde el navegador

Se usa el flasheador web oficial de Espressif (esptool-js). No hace falta instalar nada: basta **Chrome o Edge en un ordenador** y un **cable USB de datos**.

NOTA: El ESP32P4 es inmortal. No hay forma de 'brickearlo'.

## Ficheros

Cada fichero lleva en el nombre todo lo que hace falta para saber si es el tuyo:

```
<placa>_p4v<rev>_<fecha>_<commit>[_notetra]_full.bin
<placa>_p4v<rev>_<fecha>_<commit>[_notetra]_app.bin
```

Por ejemplo: `jc1060v2_p4v1_20261127_ca57cb1_full.bin`

| Parte del nombre | Qué significa |
|---|---|
| `<placa>` | La placa y su pantalla (tabla de abajo) |
| `p4v1` / `p4v3` | La revisión del chip ESP32-P4 de tu placa: `p4v1` para chips v1.x, `p4v3` para chips v3.x (el nuevo P4X) |
| `<fecha>` | Día de la compilación (`aaaammdd`) |
| `<commit>` | Versión exacta del código. Si acaba en `-dirty`, es una compilación de pruebas |
| `_notetra` | Versión sin el modo TETRA. Si no lo lleva, el TETRA está incluido |
| `_full` / `_app` | Instalación nueva o actualización (más abajo) |

| `<placa>` | Placa |
|---|---|
| `jc1060v1` | Guition JC1060P470CIWY 7" 1024x600, panel original (V1) |
| `jc1060v2` | Guition JC1060P470CIWY 7" 1024x600, panel nuevo 2026 (V2) |
| `jc4880` | Guition JC4880P443C 4,3" 800x480 |
| `m5tab5` | M5Stack Tab5 (vertical, 720x1280) |

> La antigua "V3" (panel de la V2 con el nuevo P4X) es ahora `jc1060v2_p4v3`.

| Fichero | Dirección | Para qué |
|---|---|---|
| `..._full.bin` | `0x0` | **Instalación nueva**: arranque, particiones y aplicación |
| `..._app.bin` | `0x10000` | **Actualizar**: solo la aplicación, conserva los ajustes |

> Usa siempre los ficheros de **tu** placa y de **tu** revisión de chip (`p4v1` o `p4v3`). Si grabas los de otra, la pantalla saldrá mal, se quedará en negro o se reiniciará en bucle.

## 1. Conectar

1. Abre <https://espressif.github.io/esptool-js/>.
2. Conecta la placa por USB.
3. En **Baudrate** elige `460800` y pulsa **Connect**.
4. Elige el puerto de la placa (algo como `USB JTAG/serial debug unit` o `ttyACM0`).
5. Debería detectar el chip como **ESP32-P4**. Mira en la consola la línea con la **revisión** del chip (por ejemplo `revision v1.0` o `revision v3.1`):
   - `v1.x` → ficheros `p4v1`
   - `v3.x` → ficheros `p4v3`

**Si no aparece el puerto o no conecta:** mantén pulsado **BOOT**, pulsa y suelta **RESET**, suelta **BOOT** y vuelve a pulsar **Connect**.

## 2a. Instalación nueva (`..._full.bin`)

1. *(Opcional, para empezar de cero)* Pulsa **Erase Flash**.
   ⚠️ Se pierden los ajustes, las memorias, la red y la clave de aisstream.io (`aiskey`).
2. En la tabla de ficheros deja **una sola fila**:
   - **Flash Address:** `0x0`
   - **File:** el `..._full.bin` de tu placa y tu revisión
3. Pulsa **Program** y espera al 100 %.

## 2b. Actualizar (`..._app.bin`)

1. **No** pulses Erase Flash.
2. En la tabla de ficheros deja **una sola fila**:
   - **Flash Address:** `0x10000`
   - **File:** el `..._app.bin` de tu placa y tu revisión
3. Pulsa **Program** y espera al 100 %.

## 3. Arrancar

1. Pulsa **Disconnect**.
2. Pulsa **RESET** en la placa, o desconecta y vuelve a conectar el USB.

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| Se queda en *Connecting…* o da error de sincronización | Haz BOOT + RESET (paso 1) y prueba a `115200` baudios |
| El navegador no ve el puerto | Prueba otro cable (algunos solo cargan) u otro puerto USB |
| Se reinicia en bucle después de grabar `..._app.bin` | Tu placa tiene particiones de otra versión: haz una **instalación nueva** con `..._full.bin` |
| Se reinicia en bucle o la pantalla queda en negro nada más grabar | Revisión de chip equivocada (`p4v1` en un chip v3.x o al revés): comprueba la revisión (paso 1) |
| La pantalla sale mal o desplazada | Has grabado el firmware de otra placa o panel (por ejemplo `jc1060v1` en vez de `jc1060v2`) |

Si aún así no te arranca, obtén log según esto y lo reportas en el grupo: https://github.com/gmtii/ESP32P4_SDR_IBERICO/wiki/C%C3%B3mo-reportar-fallos-de-funcionamiento
