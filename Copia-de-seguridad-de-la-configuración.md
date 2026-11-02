# Copia de seguridad de la configuración

Las memorias, la configuración y el resto de ajustes del receptor se guardan en la flash interna de la placa, en la partición **NVS**. Esta guía explica cómo copiarla a un ordenador y cómo devolverla a la placa, por ejemplo antes de una instalación completa del firmware.

## Qué se guarda y qué no

Se guarda en la partición NVS:

- Configuración general: radio (I/Q SOURCE), corrección ppm, frecuencias, squelch, antena, PTT, mapa, log en SD y zona horaria.
- Memorias (**MEM**) y la pila de bandas (**BANDS**).
- Red: Ethernet, IP y credenciales Wi-Fi.
- Ajustes de FT8 (locator) y el estado de la interfaz.

**No** está en la NVS lo que hay en la microSD: los logs (`LOG/`) y los mapas. Para guardarlos, copia la tarjeta en un ordenador.

> **Importante:** la instalación **completa** del flasheador web (`full.bin`) **borra la NVS**, y con ella todas las memorias y ajustes. La **actualización** (`app.bin`) no los toca. Haz una copia antes de una instalación completa.

## 1. Instalar esptool

`esptool` es la herramienta oficial de Espressif para leer y escribir la flash. Necesita Python 3.

### Windows

1. Instala Python desde <https://www.python.org/downloads/>. En la primera pantalla del instalador marca **Add python.exe to PATH**.
2. Abre **Símbolo del sistema** (`cmd`) o **PowerShell** y ejecuta:

   ```bat
   python -m pip install --upgrade esptool
   ```

3. Comprueba que funciona:

   ```bat
   python -m esptool version
   ```

### Linux

1. Instala Python y pip con el gestor de paquetes. En Debian/Ubuntu:

   ```bash
   sudo apt install python3 python3-pip python3-venv
   ```

2. Instala esptool en un entorno virtual. Las distribuciones recientes no dejan usar `pip` sobre el Python del sistema:

   ```bash
   python3 -m venv ~/esptool-venv
   ~/esptool-venv/bin/pip install --upgrade esptool
   ```

   Después, cada vez que abras una terminal nueva, actívalo con `source ~/esptool-venv/bin/activate`.

3. Da permiso a tu usuario para usar el puerto serie (cierra la sesión y vuelve a entrar después):

   ```bash
   sudo usermod -aG dialout $USER
   ```

4. Comprueba que funciona:

   ```bash
   python -m esptool version
   ```

> Si ya tienes ESP-IDF instalado, esptool viene incluido: puedes usarlo desde su entorno.

## 2. Encontrar el puerto de la placa

Conecta la placa al ordenador con el cable USB.

- **Windows:** abre el **Administrador de dispositivos** y mira en **Puertos (COM y LPT)**. Aparece como `COM3`, `COM5` o similar. Si no aparece ningún puerto nuevo al conectar, prueba con otro cable: muchos cables USB solo cargan y no llevan datos.
- **Linux:** ejecuta `ls /dev/ttyACM* /dev/ttyUSB*`. Suele ser `/dev/ttyACM0` o `/dev/ttyUSB0`.

En los comandos de abajo, cambia `PUERTO` por el tuyo (`COM5`, `/dev/ttyACM0`...).

Si esptool no consigue conectar, pon la placa en modo descarga: mantén pulsado **BOOT**, pulsa y suelta **RESET** y después suelta **BOOT**.

## 3. Hacer la copia de seguridad

La partición NVS empieza en la dirección `0x9000` y ocupa `0x6000` bytes (24 KB). Es la misma en todas las placas.

```bash
python -m esptool --chip esp32p4 -p PUERTO read_flash 0x9000 0x6000 nvs_backup.bin
```

Esto crea el archivo `nvs_backup.bin` en la carpeta actual. Guárdalo en lugar seguro y ponle un nombre que diga la fecha y la versión del firmware, por ejemplo `nvs_2026-11-02_jc1060v2.bin`.

Pulsa **RESET** en la placa para que vuelva a arrancar con normalidad.

> **El archivo contiene la contraseña Wi-Fi sin cifrar.** No lo compartas.

### Copia completa de la flash (opcional)

Para guardar la placa entera (firmware, configuración y todo lo demás) en un solo archivo de 16 MB:

```bash
python -m esptool --chip esp32p4 -p PUERTO read_flash 0 ALL flash_completa.bin
```

Tarda varios minutos. Para restaurarla, usa `write_flash 0 flash_completa.bin`.

## 4. Restaurar la copia

```bash
python -m esptool --chip esp32p4 -p PUERTO write_flash 0x9000 nvs_backup.bin
```

Al terminar, pulsa **RESET**. La placa arranca con las memorias y los ajustes de la copia.

Para restaurar después de una instalación completa del firmware, el orden es:

1. Instala el firmware con el flasheador web (instalación completa).
2. Restaura la NVS con el comando de arriba.
3. Pulsa **RESET**.

### Si la copia no se carga

La configuración y las memorias se guardan con un número de versión. Si un firmware nuevo cambia el formato, la copia de una versión anterior se descarta al arrancar y el receptor usa los valores por defecto. No se estropea nada, pero hay que volver a configurar. Por eso conviene restaurar sobre la **misma versión** de firmware con la que se hizo la copia, o sobre una cercana.

## 5. Ver el contenido de la copia (opcional)

Con ESP-IDF instalado, puedes listar en texto lo que hay dentro del archivo:

```bash
python $IDF_PATH/components/nvs_flash/nvs_partition_tool/nvs_tool.py nvs_backup.bin
```

## Nota sobre las versiones de esptool

Los comandos de esta guía (`read_flash`, `write_flash`) funcionan en todas las versiones. Desde esptool 5 también se pueden escribir con guion (`read-flash`, `write-flash`); con guion bajo funcionan igual, aunque esptool puede mostrar un aviso.
