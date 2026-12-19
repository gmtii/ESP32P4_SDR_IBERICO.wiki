# Comandos del puerto serie

Se escriben en el puerto serie y se envían con **Enter**. Funcionan por el UART0 y por el USB-JTAG (`/dev/ttyACM0`).

## Diagnóstico

| Comando | Qué muestra |
|---|---|
| `cpu` | Carga de cada tarea y núcleo. Marca las pilas que han caído en RTC RAM (lenta) |
| `mem` | Memoria libre: interna, DMA, PSRAM y bloque más grande |
| `tx` | Estado del transmisor (armado, PTT, TUNE, potencia, nota) |
| `band` | Decodificador de bandas: expansores presentes, frecuencia, banda y palabra enviada a 0x20 y 0x21 |
| `gps` | Fix, satélites, posición, locator y UTC |
| `gps raw` / `gps raw off` | Saca o deja de sacar las tramas NMEA tal cual llegan |
| `compass` | Estado del compás HMC5883L |
| `compass raw` / `compass raw off` | Lecturas crudas del compás |
| `utc` | Hora UTC, su origen (NTP, GPS…) y tramas de sincronización |
| `web` | Estado del servidor web de la microSD |
| `ota` | Firmware en marcha, partición y estado de la actualización |
| `backup ?` | Copias de seguridad que hay en la microSD |
| `bat` | Batería (solo Tab5) |
| `dmrbench` | Banco de pruebas de coste del demodulador DMR |
| `ambebench` | Banco de pruebas del codificador AMBE+2 (solo con transmisión DMR compilada) |

## Acciones

| Comando | Qué hace |
|---|---|
| `txarm` / `txarm off` | Arma o desarma el transmisor |
| `tune` / `tune off` | Portadora de ajuste |
| `ptt` / `ptt off` | PTT |
| `txsrc tone` / `txsrc 2tone` / `txsrc mic` | Fuente de audio de TX |
| `txpwr <dB>` | Potencia (−89…0) |
| `micgain <dB>` / `comp <dB>` | Ganancia de micro y compresión |
| `mic` | Nivel del micrófono |
| `rec on` / `rec off` / `rec act` / `rec cont` / `rec min <n>` | Grabador |
| `shot` / `shot <s>` | Captura de pantalla a la microSD, ahora o dentro de s segundos |
| `sd eject` / `sd mount` | Expulsar o montar la microSD |
| `web on` / `web off` | Servidor web de la microSD |
| `backup` / `restore yes` | Copia de seguridad / restaurar la más reciente (reinicia) |
| `ota sd yes` / `ota url <url>` / `ota url yes` | Actualizar desde la microSD o desde una URL |
| `compass cal` / `compass set …` / `compass normal` / `compass reversed` | Calibración y orientación del compás |
| `aiskey <clave>` / `aiskey -` | Clave de aisstream.io |
| `usbguard` | Rearma el driver USB del RTL-SDR si se bloqueó tras fallos de enumeración |

## Para depurar reinicios

- Lanza `cpu` y `mem` justo antes de la operación que suele fallar. Poca memoria libre o una tarea al 100 % indican un fallo de software inminente.
- En el arranque siguiente al reinicio, busca la primera línea `rst:0x…`: dice el motivo.
  - `POWERON` o `BROWN_OUT`: caída de alimentación (eléctrico).
  - `*_WDT`, `PANIC` o `SW_CPU`: software. Debería haber un volcado (`Guru Meditation`, `Backtrace`) justo antes.