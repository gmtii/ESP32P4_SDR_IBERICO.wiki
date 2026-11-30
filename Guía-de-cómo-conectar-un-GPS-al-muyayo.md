# Conectar un GPS

Con un módulo GPS, la radio se pone en hora sola y puede calcular su locator. También muestra los satélites que ve.

Solo hacen falta **tres cables** y no hay que configurar nada en el firmware.

Funciona en la **Guition JC1060P470CIWY (v1 y v2)**, con y sin LR2021.

## Qué módulo sirve

Sirve cualquier módulo que envíe **NMEA por serie a 9600 baudios**, por ejemplo:

- u-blox 6, 7 u 8 (NEO-6M, NEO-7M, NEO-M8N...). El probado es un u-blox 7.
- ATGM336H, BN-180, BN-220 y similares.

La radio **no envía nada al módulo**: solo escucha lo que dice. No hace falta conectar el **RX** del módulo, y tampoco se usa la señal **PPS**.

> Usa un módulo que funcione a **3,3 V** o que lleve regulador. La salida TX del módulo debe ser de 3,3 V. Los módulos habituales cumplen las dos cosas; no conectes uno de lógica de 5 V.

## Conexión al JP1

El JP1 es la tira de 2×13 pines de la placa, marcada como *Expand IO*.

| Módulo GPS | Pin del JP1 | Señal de la placa |
|---|---|---|
| **VCC** | **1** (o 3) | 3,3 V |
| **GND** | **5** (o 6) | Masa |
| **TX** | **14** | GPIO45 |
| RX | sin conectar | — |
| PPS | sin conectar | — |

Pon la antena del GPS **con vista al cielo**: junto a una ventana como mínimo, mejor fuera. Dentro de casa puede no conseguir posición.

Si no hay ningún GPS conectado, no pasa nada: la radio funciona igual.

## Comprobar que funciona

Ve a **Menú → HAM**. Al final está la sección **GPS (NMEA ON GPIO45)**, con una línea de estado que se actualiza sola:

| Mensaje | Qué significa |
|---|---|
| *No NMEA on GPIO45: wiring, power, 9600 baud?* | No llega nada: revisa los cables y la alimentación |
| *Receiving, no fix yet: N satellites in view.* | El módulo funciona, pero aún busca satélites |
| *3D fix, 9 satellites: IN80dk, ...* | Posición correcta |

La primera vez puede tardar **de 1 a 15 minutos** en conseguir posición, sobre todo si el módulo llevaba tiempo apagado. Después tarda segundos. Muchos módulos tienen un LED que parpadea cuando ya tienen posición.

### Pantalla de satélites

Pulsa **SATELLITES / POSITION**. Se abre una pantalla con:

- **Mapa del cielo**: dónde está cada satélite. El centro es la vertical y el borde, el horizonte.
- **Barras de señal** (SNR en dB-Hz): en verde los usados en la posición, en amarillo los que sigue y en gris los que no tienen señal.
- **Datos**: hora UTC, latitud, longitud, locator, altitud, velocidad, número de satélites, precisión (DOP) y frases NMEA recibidas.

Las letras indican el sistema de cada satélite: **G** GPS, **S** SBAS, **R** GLONASS, **E** Galileo, **C** BeiDou y **J** QZSS.

Ciérrala con **CLOSE**.

## Opciones

Las dos opciones están en **Menú → HAM**, debajo del estado del GPS. Se guardan y se mantienen al reiniciar.

### Poner en hora

**GPS: SET THE CLOCK**. Viene en **ON**.

- La radio se pone en hora con el primer fix y luego solo corrige si se desvía más de un segundo.
- Tienen preferencia la hora de Internet (NTP) y la del programa del PC. Por eso, con Wi-Fi conectada, el GPS queda de reserva.
- Sin red, el GPS es la mejor fuente: mejor que la hora de AIS, TETRA o RDS. Así FT8 decodifica bien en portable.

La pantalla de satélites indica qué fuente usa el reloj (*Clock source*).

### Locator automático

**GPS: OWN LOCATOR FROM THE POSITION**. Viene en **OFF**.

- Con **ON**, el locator de la estación (6 caracteres) sigue a la posición del GPS.
- Solo cambia cuando lleva **10 segundos seguidos** en una cuadrícula nueva, para que no salte en el borde entre dos.
- El locator sirve de centro de los mapas y de referencia de las distancias de FT8, DMR, AIS y TETRA.

Déjalo en **OFF** si prefieres fijar el locator a mano en **LOCATOR**.

## Puerto serie

| Comando | Qué hace |
|---|---|
| `gps` | Estado: posición, satélites, locator y hora |
| `gps raw` / `gps raw off` | Muestra / deja de mostrar las frases NMEA tal como llegan |
| `gps view` / `gps close` | Abre / cierra la pantalla de satélites |

`gps raw` es lo más rápido para saber si llega algo del módulo.

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| *No NMEA on GPIO45* | Revisa que el **TX** del módulo vaya al pin **14**, que tenga alimentación y GND común. Si el módulo trabaja a otra velocidad, ponlo a 9600 baudios (u-center en los u-blox) |
| Con `gps raw` salen caracteres raros | El módulo no está a 9600 baudios |
| Ve satélites pero nunca consigue posición | Poca vista del cielo: saca la antena fuera o junto a la ventana y espera unos minutos |
| La hora no cambia con el GPS | Con Wi-Fi manda la hora de Internet; con **SET THE CLOCK** en **OFF** el GPS no la toca |
| El locator no cambia | **OWN LOCATOR FROM THE POSITION** está en **OFF**, o aún no hay posición |
