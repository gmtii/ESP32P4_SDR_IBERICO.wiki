# Guía básica de uso

Receptor SDR autónomo con pantalla táctil basado en ESP32-P4: recibe y decodifica sin ordenador. Con una radio compatible también transmite.

La interfaz está en inglés, así que esta guía usa los nombres tal como aparecen en pantalla. Algunas funciones dependen de la placa y de la radio conectada; lo que no esté disponible aparece desactivado.

## Radios compatibles

| Radio | Conexión | Transmite |
|---|---|---|
| RTL-SDR | USB | No |
| MSi2500 | USB | No |
| PlutoSDR / LibreSDR | USB o Ethernet | Sí |
| Hermes-Lite 2 (HPSDR) | Ethernet o Wi-Fi | Sí |

La radio se elige en **Menú → SYSTEM → I/Q SOURCE**. Al cambiarla, el receptor se reinicia.

## Pantalla principal

- **Frecuencia (VFO):** tócala para escribir la frecuencia con el teclado.
- **Modo:** toca el indicador de modo para elegir USB, LSB, AM, SAM, SAM-L, SAM-U, NFM o WFM.
- **BANDS:** salta a una banda.
- **MEM:** abre las memorias.
- **Reloj:** tócalo para poner la hora.
- **Espectro y cascada:** arrastra el espectro para sintonizar.
- **Encoder:** gíralo para sintonizar. La M5Stack Tab5 no lleva encoder y se maneja solo por el táctil.

### Botones de acceso rápido

| Botón | Función |
|---|---|
| **FILTER** | Ancho del filtro de audio (CW, 1.8k, 2.3k, 2.7k, VAR) |
| **AGC** | Control automático de ganancia del audio (OFF, CONST, LONG, SLOW, MED, FAST) |
| **NR** | Reducción de ruido (OFF, SPECTRAL, LMS, NOTCH) |
| **STEP** | Paso de sintonía |
| **VOL** | Volumen. Mantén pulsado para silenciar al instante |
| **RF GAIN** | Ganancia de la radio (0 a 49) |
| **DIG** | Modos digitales (FT8, DMR, AIS, ADS-B, TETRA, SCAN) |
| **ANT** | Conmutadores de antena externos (solo JC1060) |

### Conmutadores de antena (ANT)

Toca **ANT** y activa o desactiva **SWITCH 1** (GPIO 1) y **SWITCH 2** (GPIO 2) por separado. El botón muestra cuál está activo: `--`, `1`, `2` o `1+2`. El estado se guarda y se recupera al arrancar. Mientras transmites no se puede cambiar.

### Controles externos en el JP1 (solo JC1060)

| Pin JP1 | GPIO | Función |
|---|---|---|
| 7 / 9 | 1 / 2 | Conmutadores de antena 1 y 2 |
| 11 | 3 | PTT IN: a masa = transmitir |
| 13 / 15 | 4 / 5 | Encoder de volumen, A / B |
| 17 | 20 | Pulsador del encoder multifunción |
| 19 / 21 | 32 / 33 | Encoder multifunción, A / B |
| 10 / 12 | 47 / 46 | Encoder de sintonía, A / B |
| 14 | 45 | PTT OUT |
| 1, 3, 18 / 5, 6, 16 | — | 3,3 V / masa |

Los encoders y el pulsador cierran a masa; pon una resistencia de 10 kΩ a 3,3 V en cada línea. El encoder de volumen, el multifunción y PTT OUT se activan en **Menú → SYSTEM → JP1** y se aplican al reiniciar (botón **RESTART NOW**). Vienen desactivados. Si un pin lo usa otra función en ese firmware (por ejemplo, el LR2021), la opción aparece bloqueada con el motivo.

En la misma pestaña, **I2C EXPANDERS** activa o desactiva el decodificador de bandas: los dos PCF8575 (0x20 y 0x21) en el I2C del JP1 (pines 23 y 25). Viene activado. Apagado, el firmware no busca los expansores ni les escribe, y el transmisor no espera a sus relés. También se aplica al reiniciar. Debajo indica si cada expansor se ha encontrado.

**Encoder multifunción.** Una pulsación abre una franja sobre la cascada con RX GAIN, FILTER LOW, FILTER HIGH, SQUELCH NFM, SQUELCH AM, TX DRIVE y MIC GAIN. Girar cambia el valor al momento. Otra pulsación pasa a la siguiente opción, y tocar una casilla la selecciona. Mantener pulsado cierra la franja, que también se cierra sola a los 8 s. Las opciones que no aplican en el modo actual aparecen apagadas y se saltan. Mover un borde del filtro lo pasa a **VAR**. Sin encoder multifunción, la franja se abre manteniendo pulsado el botón de menú (☰), y entonces el encoder de sintonía ajusta el valor.

**PTT OUT** se activa al transmitir (TUNE o PTT, de cualquier origen), 50 ms antes de que salga RF, y se suelta 30 ms después de que termine. Conéctalo siempre a través de un transistor, nunca directo al amplificador, con una resistencia a masa en la base o puerta: durante el arranque el pin queda al aire. Comparte el GPIO 45 con el GPS: con PTT OUT activado, el GPS no arranca.

## Primeros pasos

1. Conecta la radio y la antena, y enciende.
2. Si la radio no es la que aparece, elígela en **SYSTEM → I/Q SOURCE**.
3. Pon tu locator y tu indicativo en **Menú → HAM**. Los mapas y las distancias los usan como referencia.
4. Sintoniza y elige el modo.
5. Ajusta **RF GAIN** de menos a más: empieza por un valor medio (20 a 30) y súbelo solo si hace falta. Demasiada ganancia satura el receptor y empeora la recepción.

## Menú

| Pestaña | Contenido |
|---|---|
| **MODE** | Modo, filtro y paso de sintonía |
| **AUDIO** | Volumen, AGC y reducción de ruido |
| **RF** | Ganancia, AGC del sintonizador, corrección de frecuencia y desplazamiento (offset) para conversores |
| **DISPLAY** | Brillo, espectro, cascada y paleta de colores |
| **APPS** | Modos digitales y clave de aisstream.io |
| **TX** | Transmisión |
| **HAM** | Locator, indicativo y enlace QO-100 |
| **SYSTEM** | Radio, red (DHCP o IP fija), Wi-Fi, tarjeta SD y estado del sistema |

## Modos digitales

Se abren con **DIG** o desde **Menú → APPS**. Solo funciona uno a la vez, y al salir vuelves a la frecuencia anterior.

### FT8
Decodifica en la frecuencia FT8 de la banda actual y muestra la cascada y la lista de mensajes con SNR y distancia. Necesita la hora aproximada: si el reloj va mal, ponla con **TIME** y el receptor se ajusta solo con las señales que recibe.

### DMR
Sintoniza una frecuencia DMR. Muestra código de color, grupo, identificador, alias y posiciones GPS en mapa. Toca la tarjeta de un slot para escuchar solo ese slot; vuelve a tocarla para regresar a automático.

La voz depende de cómo se haya compilado el firmware.

### AIS (barcos)
Sintoniza solo 162,000 MHz y recibe los dos canales. Muestra un radar, una lista de barcos y un mapa.

- Toca el radar para cambiar el alcance (AUTO, 2 a 100 NM).
- **MAP** abre el mapa. Arrástralo, usa **−** y **+** para el zoom, y toca un barco para centrarte en él. **HOME** vuelve a la vista inicial, **CLEAR** borra las estelas y **CLOSE** cierra.
- La ganancia del AIS siempre es manual. Si no recibe nada, prueba a bajar **RF GAIN**.

**AIS por internet (NET):** añade barcos de aisstream.io a los que recibes por radio.

1. Consigue una clave gratuita en [aisstream.io](https://aisstream.io) e introdúcela en **APPS**, o por el puerto serie con `aiskey <clave>`.
2. Con red activa, pulsa **NET** en el panel de AIS.
3. Con el mapa abierto, la consulta sigue a la zona que estás viendo. Al cerrarlo, vuelve a tu locator.

Los barcos de internet aparecen marcados con `*`. Una zona nueva tarda unos minutos en llenarse, porque solo llega lo que los barcos transmiten a partir de ese momento.

### ADS-B (aviones)
Recibe en 1090 MHz. Muestra lista y mapa con los aviones coloreados por altitud. Por radio necesita una RTL-SDR, y el audio queda desactivado.

### TETRA
Sintoniza una portadora TETRA. Muestra datos de la celda, llamadas y mensajes SDS.

### SCAN
Barre un rango completo y dibuja su espectro. Toca una señal para escucharla. Necesita una RTL-SDR y el audio queda desactivado.

## Memorias

Toca **MEM** para abrir las memorias. Desde ahí puedes guardar la frecuencia y el modo, ponerles nombre (**LABEL**), sobrescribirlas (**OVERWRITE**), borrarlas (**DELETE**) y excluirlas del escaneo de memorias (**SKIP**).

## Mapas

- **Sin conexión:** el firmware incluye un mapa básico del Mediterráneo occidental, el Atlántico junto a la Península y la costa africana, y un mapa detallado de Canarias. El mapa regional sirve para ver costas enteras, no puertos.
- **Tarjeta SD:** las cuadrículas de mapa en `/sdcard/maps/` tienen más detalle, con carreteras y poblaciones.
- **OSM:** con conexión, el botón OSM del mapa muestra teselas de internet.

## Transmisión

Solo con PlutoSDR, LibreSDR o Hermes-Lite 2.

> **Importante:** conecta siempre una antena o una carga antes de transmitir. La radio no lleva filtros a la salida: usa un filtro antes de cualquier amplificador. Transmite solo en frecuencias y con potencias que tu licencia permita.

1. Ve a **Menú → TX** y activa **TX ENABLE**. Se desactiva en cada arranque, y al activarlo aparece el botón **PTT** en la pantalla principal.
2. Ajusta **TX POWER**. Empieza bajo.
3. Elige **AUDIO SOURCE**. Con micrófono, ajusta **MIC GAIN** para que la voz normal llegue a unos −12 dBFS.
4. Pulsa **PTT**. En modo **HOLD** transmite mientras lo mantienes pulsado; en **TOGGLE**, un toque activa y otro desactiva.

Transmite en el modo de recepción (USB, LSB, AM o NFM). **TUNE** emite una portadora para ajustes. Por seguridad, TUNE se apaga solo a los 60 s y PTT a los 5 min.

**SPLIT** permite transmitir en otra frecuencia; mientras se transmite, el VFO la muestra en rojo. Con la Hermes-Lite 2 usa Ethernet para transmitir: por Wi-Fi la señal puede cortarse.

## Red

- **Ethernet:** las placas JC1060 llevan conector RJ45. Se configura en **SYSTEM** con DHCP o IP fija.
- **Wi-Fi:** se configura en **SYSTEM**.
- **PlutoSDR por red:** indica su IP en **SYSTEM**.

## Puerto serie

Algunos comandos útiles:

| Comando | Función |
|---|---|
| `aiskey <clave>` | Guarda la clave de aisstream.io (`aiskey -` la borra) |
| `tx` | Muestra el estado del transmisor |
| `mem` | Muestra la memoria libre |
| `cpu` | Muestra la carga de cada tarea |

## Problemas frecuentes

| Problema | Qué probar |
|---|---|
| Señal débil o sin decodificar | Revisa antena y frecuencia, y ajusta **RF GAIN**; a veces ayuda bajarla |
| Audio distorsionado o espectro lleno de señales falsas | Baja **RF GAIN** |
| No aparece un modo digital | Esa radio no lo admite; ADS-B por radio y SCAN necesitan RTL-SDR |
| La radio no aparece | Comprueba el cable y la selección en **SYSTEM → I/Q SOURCE** |
| FT8 no decodifica | Comprueba la hora y que estés en la banda y en USB |
| Sin barcos de internet | Comprueba la clave, la red y que **NET** esté activado |
| El mapa no muestra carreteras ni detalle | Añade cuadrículas a la SD o usa OSM |
