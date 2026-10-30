# Cómo reportar fallos

Un buen informe incluye tres cosas: el **log de arranque**, el **log del momento del fallo** y la salida de los comandos **`cpu`** y **`mem`**.

## 1. Conectar la consola serie

| Parámetro | Valor |
|---|---|
| Velocidad | 115200 baudios, 8N1, sin control de flujo |
| Puerto recomendado | UART0 (GPIO 37/38), la consola principal |
| Alternativa | USB-Serial-JTAG: también recibe el log de la aplicación y acepta comandos |

Captura siempre a un archivo, ya que tras un fallo grave la placa se reinicia al instante.

**Linux:**

```bash
picocom -b 115200 --logfile fallo.log /dev/ttyUSB0
```

El puerto puede llamarse `/dev/ttyACM0`. Para salir, pulsa `Ctrl-A` y luego `Ctrl-X`.

**Windows:** en PuTTY, elige *Serial* y 115200, y en *Session > Logging* marca *All session output* e indica un archivo.

Tambien podemos usar la captura de la salida serial que sale en el flasheador web.

## 2. Capturar el log de arranque

1. Abre el terminal con la captura a archivo activada.
2. Pulsa el botón de reset de la placa.
3. Espera a que aparezca la interfaz y deja correr unos 30 segundos.

Conviene comprobar estas líneas:

| Línea | Qué indica |
|---|---|
| `app_init: App version:` y `ELF file SHA256:` | Versión exacta del firmware |
| `MAIN: heap @ <fase> internal DMA free ... largest ...` | Memoria interna libre en cada fase del arranque |
| Líneas `E (...)` | Errores |
| Líneas `W (...)` | Avisos |
| `no mem for RX DMA buffers` | Ethernet no ha podido arrancar por falta de RAM interna |

## 3. Capturar el fallo en funcionamiento

1. Deja la captura activa desde el arranque.
2. Reproduce el fallo y anota los pasos: modo, frecuencia, receptor y conexión (Wi-Fi o Ethernet).
3. Lanza `mem` y `cpu` mientras ocurre el problema.
4. Lanza `mem` y `cpu` también en estado normal, para poder comparar.

Si la placa se reinicia sola, busca `Guru Meditation Error` y `Backtrace:`. Envía **todo el bloque**, desde unas 50 líneas antes hasta el reinicio. Las direcciones del backtrace solo sirven junto con el firmware exacto, por eso importa la versión. Si lo has compilado tú, adjunta también el archivo `.elf`.

## 4. Comandos de diagnóstico

Escribe el comando en minúsculas y pulsa Enter. Puede que no veas lo que escribes, porque la consola no hace eco. La respuesta aparece en el log con la etiqueta `UART_CMD`, y un comando mal escrito devuelve `Comando desconocido`.

### `mem`: uso de memoria

```text
UART_CMD: mem (bytes):
UART_CMD:   internal      free   120000  min    95000  largest    60000
UART_CMD:   internal DMA  free    90000  min    70000  largest    50000
UART_CMD:   RTC RAM       free     8000  min     2000  largest     6000
UART_CMD:   PSRAM         free 25000000  min 24000000  largest 20000000
```

*Los números son solo ilustrativos.*

| Columna | Significado |
|---|---|
| `free` | Memoria libre ahora |
| `min` | Mínimo histórico desde el arranque |
| `largest` | Mayor bloque contiguo disponible |

| Memoria | Uso |
|---|---|
| `internal` | RAM interna total |
| `internal DMA` | La que necesitan Ethernet, TLS y los drivers de USB y SD |
| `RTC RAM` | Interna pero lenta; aquí acaba lo que no cabe en el resto del heap |
| `PSRAM` | Memoria externa, grande pero más lenta |

Tres señales que conviene mirar:

- **`min` muy bajo:** la memoria se agotó en algún momento, aunque `free` parezca normal ahora.
- **`free` que baja con el tiempo:** posible fuga de memoria. Lanza `mem` varias veces, separadas unos minutos.
- **`largest` mucho menor que `free`:** memoria fragmentada. Ethernet necesita unos 42 KB en bloques de 1,5 KB.

### `cpu`: carga de proceso

Mide durante 2 segundos, así que espera a que termine antes de escribir otra cosa.

```text
UART_CMD: cpu over 2000 ms (% of one core):
UART_CMD:   IDLE1            core 1  prio  0   55.0 %  stack 0x4ff20000
UART_CMD:   sdrTask          core 1  prio 10   40.0 %  stack 0x4ff30000
UART_CMD:   taskLVGL         core 0  prio  4   25.0 %  stack 0x50108000 (RTC RAM: slow)
UART_CMD:   pinned to core 0: 100 %, core 1: 100 %, unpinned: 2 % (IDLE tasks included)
```

*Los números son solo ilustrativos.*

- **Porcentaje:** es sobre un solo núcleo, así que 100 % equivale a un núcleo entero.
- **`IDLE0` / `IDLE1`:** tiempo libre de cada núcleo. Si se acercan a 0 %, ese núcleo está saturado, lo que suele notarse en cortes de audio o pantalla lenta.
- **`core *`:** tarea sin núcleo fijo.
- **`(RTC RAM: slow)`:** la pila de esa tarea está en memoria lenta. Inclúyelo siempre en el informe.
- **Última línea:** incluye las tareas IDLE, así que un valor cercano a 100 % es normal.
- **Tareas listadas:** solo aparecen las que están en marcha y figuran en la lista interna del comando.

### Otros comandos útiles

| Comando | Uso |
|---|---|
| `utc` | Muestra el reloj, su origen y las estadísticas de sincronización (útil en fallos de FT8) |
| `tx` | Muestra el estado de transmisión |
| `usbguard` | Borra el bloqueo USB tras varios fallos seguidos al enumerar el dispositivo; después pulsa reset |

⚠️ No uses `tune`, `ptt` ni `txarm` para diagnosticar si no quieres transmitir.

## 5. Plantilla del informe

```markdown
**Resumen:** qué falla, en una frase

**Firmware:** línea "App version" (y "ELF file SHA256")
**Placa:** modelo y versión
**Receptor/SDR:** RTL-SDR, Pluto, HL2...
**Conexión:** Wi-Fi / Ethernet / USB
**Modo y frecuencia:**

**Pasos para reproducirlo:**
1.
2.
3.

**Resultado esperado:**
**Resultado obtenido:**
**Frecuencia del fallo:** siempre / a veces / una sola vez
**Último firmware en que funcionaba:**

**Adjuntos:**
- [ ] Log completo desde el arranque
- [ ] `mem` y `cpu` en estado normal
- [ ] `mem` y `cpu` durante el fallo
- [ ] Bloque del Guru Meditation, si lo hay
- [ ] Foto o vídeo, si el fallo es visual
```

Adjunta el log como archivo, sin recortarlo. Antes de publicarlo, revisa que no contenga contraseñas, claves de API, nombres de red ni direcciones IP que prefieras no compartir.
