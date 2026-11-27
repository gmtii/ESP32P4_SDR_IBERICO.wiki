# LR2021 como fuente de I/Q: conexionado

Un módulo con el transceptor **Semtech LR2021** (Waveshare **Core2021-LF** o
**Core2021-XF**) conectado por SPI sirve de receptor SDR: aparece como la
fuente **"LR2021 (SPI)"** en *MENU → SYSTEM → I/Q SOURCE*.

El método (captura de I/Q en bruto con el comando sin documentar `0x0290`) es
de [SAMS0N1TE/lr2021-sdr](https://github.com/SAMS0N1TE/lr2021-sdr) (MIT).

## El módulo Core2021

Vista de la serigrafía (cara de los pads):

| Izquierda | Derecha |
|---|---|
| LORA_ANT | 2.4G_ANT |
| GND | GND |
| CS | DIO11 |
| CLK | DIO8 |
| MOSI | DIO7 |
| MISO | NC |
| RESET | GND |
| BUSY | 3.3V |

- **LORA_ANT** es la antena de sub-GHz, la que usa el receptor. La 2.4G_ANT
  no se usa (la versión -LF ni la monta).
- **DIO7, DIO8 y DIO11 quedan sin conectar.** El módulo no tiene
  conmutador de RF, y el firmware consulta el estado por SPI, sin IRQ.
- **Alimentación de 3,3 V.** Para recibir consume poco y basta el 3,3 V de
  la placa.

## Guition JC1060P470CIWY (v1 / v2): conector JP1

El JP1 ("Expand IO") es la tira de 2×13 pines de la placa.

| Core2021 | GPIO del P4 | Pin del JP1 |
|---|---|---|
| 3.3V | — | **1** (o 3) |
| GND | — | **5** (o 6) |
| CLK | GPIO32 | **19** |
| MOSI | GPIO33 | **21** |
| MISO | GPIO4 | **13** |
| CS | GPIO20 | **17** |
| BUSY | GPIO5 | **15** |
| RESET | GPIO2 | **9** |

> **El RESET ocupa el GPIO2, que era el segundo conmutador de antena (ANT2).**
> Con el LR2021 activado, el chip ANT de la pantalla principal se queda con un
> solo conmutador (GPIO1). El PTT externo (GPIO3) no cambia.

## M5Stack Tab5: pads "Stamp"

En la Tab5, al quitar la tapa trasera, hay una zona de pads pensada para
módulos de radio (LoRaWAN, NB-IoT...). Los nombres son los del esquema de M5Stack.

| Core2021 | Pad de la Tab5 | Nombre en el esquema |
|---|---|---|
| 3.3V | **3.3V** | |
| GND | **GND** | |
| CLK | **G5** | SPI SCK del M5-Bus |
| MOSI | **G18** | SPI MOSI del M5-Bus |
| MISO | **G19** | SPI MISO del M5-Bus |
| CS | **G33** | `MOD_SPI_CS_G33` |
| BUSY | **G6** | `xMOD_RX_GPIO6` (entrada al P4) |
| RESET | **G46** | `STD_GPIO46` |

> **No uses G31 ni G32**, aunque estén en la misma zona: son el **bus I2C
> interno** de la Tab5 (táctil, códec de audio, expansores de E/S, reloj,
> batería). Usarlos para el LR2021 deja la tablet sin pantalla táctil ni audio.

> G5, G18 y G19 son también el SPI del conector M5-Bus. Si se enchufa otro
> módulo SPI ahí, compartiría el bus con el LR2021; no hay conflicto mientras
> use otro CS.

## Consejos de montaje

- **Cables cortos.** El SPI va a 16 MHz; con cables dupont de más de unos
  15 cm pueden aparecer errores. Si pasa, se baja en menuconfig
  (`SDR_LR2021_SPI_KHZ`, 10 MHz funciona siempre).
- **Antena en LORA_ANT**, adaptada a la banda que se vaya a escuchar.
- **Calibración de frecuencia.** Los Core2021 llevan cristal de 32 MHz, no
  TCXO; cada módulo tiene su error (uno medido: −37 ppm). Se corrige con el
  ajuste de ppm del menú.

## Firmware

| Placa | Ya activado en |
|---|---|
| JC1060 v2 | `sdkconfig.jc1060v2` |
| M5Stack Tab5 | `sdkconfig.m5tab5` |
| JC1060 v1 | no: añadir `CONFIG_SDR_LR2021=y` (y `# CONFIG_SPI_MASTER_ISR_IN_IRAM is not set`) a `sdkconfig.jc1060v1` |

Las opciones están en *menuconfig → SDR: I/Q source → Semtech LR2021*. Los
pines de las tablas de arriba son los valores por defecto de cada placa, y se
pueden cambiar ahí.

**Comprobación al arrancar** (log serie, etiqueta `lr2021`):

```
lr2021: SPI2 16000 kHz: SCK 32 MOSI 33 MISO 4 NSS 20 BUSY 5 NRESET 2, ...
lr2021: LR2021 ROM 1.24
lr2021: standby, LDO, calibrated: errors 0x0000, status 0x0601
```

- Si sale `no LR2021 answered … check the wiring and 3V3`, revisar el
  cableado. Lo más típico: MOSI y MISO cruzados, o la alimentación.
- Con la fuente elegida, cada 10 s sale una línea `lr2021_src:` con las
  muestras por segundo (deben ser unas **192 000**) y las pérdidas de FIFO.

## Qué se puede esperar

| | |
|---|---|
| Rango | 100 MHz – 1 GHz (banda LF del chip; por debajo de 150 MHz recibe sin calibración de imagen) |
| Muestras | I/Q de 8 bits a 192 kS/s: WFM con 192 kHz de ancho, el resto de modos a 48 kS/s |
| Ganancia | pasos 1–13 (control RF GAIN) o AGC del chip (AUTO) |
| Modos | todos los del SDR salvo ADS-B (necesita 2 MS/s en bruto, y 1090 MHz queda fuera de la banda LF) |
| CPU | la lectura del SPI ocupa ~25–35 % de un núcleo (núcleo 1) |

Con 8 bits el rango dinámico es menor que con una RTL-SDR o una Pluto: con
señales fuertes cerca conviene bajar el paso de ganancia.
