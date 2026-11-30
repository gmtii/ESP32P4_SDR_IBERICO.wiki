# microSD, servidor web, copias de seguridad y actualizaciones (OTA)

Esta guía explica cómo sacar ficheros de la microSD sin quitarla, cómo guardar y recuperar la configuración, y cómo actualizar el firmware sin cable.

La interfaz está en inglés, así que se usan los nombres tal como aparecen en pantalla. Casi todo está en **Menú → SYSTEM**.

## La microSD

El receptor guarda en la tarjeta:

| Carpeta | Contenido |
|---|---|
| `LOG/` | Registros de TETRA, DMR, AIS y FT8, un fichero por día |
| `SHOT/` | Capturas de pantalla (BMP), una carpeta por día |
| `BACKUP/` | Copias de seguridad de la configuración |
| `FIRMWARE/` | Firmware para actualizar (la creas tú) |

### Quitar y poner la tarjeta

No saques la tarjeta sin más: puede estar escribiendo un log, una captura o una copia, y el fichero quedaría dañado.

1. **Menú → SYSTEM**, sección **MICROSD LOG**, pulsa **EJECT**.
2. Espera a que la línea de estado diga **EJECTED: it can be removed now**.
3. Saca la tarjeta.

Mientras está expulsada, nada vuelve a montarla por su cuenta: ni los logs, ni las capturas, ni la web. Para volver a usarla, métela y pulsa **MOUNT**. Activar el log también la monta.

## Servidor web

Desde el navegador del ordenador o del móvil puedes ver, descargar y borrar los ficheros de la microSD. También puedes hacer copias de seguridad y actualizar el firmware.

### Activarlo

1. La radio tiene que estar conectada a la Wi-Fi (**Menú → SYSTEM → WI-FI**).
2. **Menú → SYSTEM → MICROSD ON THE WEB**: pon **ON**. Se guarda y se mantiene al reiniciar.
3. Debajo aparece la dirección, por ejemplo **Open http://192.168.1.50/ in a browser on the same network**.
4. Abre esa dirección en un equipo de la **misma red**.

> **No tiene contraseña.** Cualquiera en tu red puede ver, descargar y borrar los ficheros, incluidas las copias de seguridad, que llevan la contraseña de la Wi-Fi. Úsalo solo en la red de casa y apágalo cuando no lo necesites.

### Qué se puede hacer

- **Navegar** por las carpetas pinchando en su nombre (**↑ up** para subir).
- **Ver** un fichero pinchando en su nombre: las capturas se abren en el navegador y los logs se leen como texto.
- **Descargar** con **download**.
- **Borrar** con **delete** (pide confirmación). En una carpeta borra los ficheros que contiene; si tiene subcarpetas, hay que vaciarlas antes.

Los nombres salen en formato corto (8 caracteres y extensión, en mayúsculas). Un fichero copiado desde el ordenador con nombre largo aparece abreviado, por ejemplo `JC1060~1.BIN`.

Las fechas aparecen en UTC. Si se crearon antes de que la radio tuviera hora (sin red ni GPS), salen con fecha de 1980.

## Copias de seguridad de la configuración

Una copia guarda **memorias, bandas, ajustes, indicativo, locator, configuración de DMR, Wi-Fi** y el resto de la configuración en un fichero `BACKUP/BAKnnnnn.NVS`. Cada copia lleva el número siguiente.

### Hacer una copia

Elige cualquiera de estas formas:

- **Menú → SYSTEM → SETTINGS BACKUP ON THE MICROSD → BACKUP NOW**.
- En la web, botón **backup settings now** de la página principal.

La línea de estado confirma el resultado, por ejemplo *Saved BACKUP/BAK00003.NVS, 28 keys*.

Es un fichero de texto: puedes descargarlo y guardarlo en el ordenador.

### Restaurar

1. **Menú → SYSTEM → RESTORE NEWEST**.
2. El botón cambia a **TAP AGAIN: RESTORE AND RESTART**. Púlsalo otra vez para confirmar.
3. La radio sustituye toda la configuración por la de la copia y **se reinicia**.

Se restaura siempre **la copia más reciente** (el número más alto). Para volver a una anterior, borra antes las más nuevas desde la web.

Si el fichero está dañado, no se cambia nada y se avisa.

> La copia contiene en claro la contraseña de la Wi-Fi y la clave de aisstream.io. No la compartas.

## Actualizar el firmware (OTA)

### Qué fichero usar

Cada versión publica dos ficheros por placa:

- `..._full.bin`: instalación completa por cable. **Borra la configuración.**
- `..._app.bin`: **este es el de la OTA.** Conserva la configuración.

El nombre dice para qué placa es:

```
jc1060v2_p4v1_20261130_575542f_app.bin
│        │    │        │
│        │    │        └ versión del código
│        │    └ fecha
│        └ revisión del chip ESP32-P4 (p4v1 o p4v3)
└ placa y pantalla (jc1060v1, jc1060v2, jc4880, m5tab5)
```

Si tu radio lleva el módulo LR2021, usa los ficheros que incluyen `_lr2021` (por ejemplo `jc1060v2_p4v1_lr2021_..._app.bin`).

No hace falta preocuparse por equivocarse: **la radio rechaza un fichero de otra placa** o de otra variante, un `full.bin` y el firmware que ya tiene instalado. En esos casos no escribe nada.

En **Menú → SYSTEM → FIRMWARE UPDATE** se ve qué versión está instalada y para qué placa es (por ejemplo *Running jc1060v2_p4v1, ...*).

### Tres formas de actualizar

**A. Desde el navegador**

1. Abre la web de la radio y despliega **firmware update (OTA)**.
2. Elige el `..._app.bin` y pulsa **update**.
3. Espera: primero *sending NN %* y luego *Updated ... restarting*. Tarda entre 1 y 2 minutos.

**B. Desde la microSD**

1. Crea en la tarjeta una carpeta `FIRMWARE` y copia dentro el `..._app.bin`.
2. Mete la tarjeta y, si estaba expulsada, pulsa **MOUNT**.
3. **Menú → SYSTEM → UPDATE FROM MICROSD**, y otra vez para confirmar.

Si hay varios ficheros, usa el más reciente que sea para tu placa.

**C. Desde una URL**

1. **Menú → SYSTEM → URL: ...** y escribe la dirección del fichero (`http://` o `https://`). También puedes escribirla en la web, junto a **update from URL**.
2. **UPDATE FROM URL**, y otra vez para confirmar.

Si escribes `{board}` en la URL, la radio lo sustituye por su placa. Así una misma dirección sirve para todas, por ejemplo `https://servidor/firmware/{board}_app.bin`.

### Qué pasa al actualizar

1. La radio escribe la versión nueva sin borrar la anterior.
2. Al terminar se reinicia con la nueva. Mientras se escribe pueden notarse cortes de audio o parpadeos de pantalla: es normal.
3. La versión nueva queda **en prueba**: si funciona **30 segundos**, se da por buena.
4. Si se cuelga o se reinicia antes de ese tiempo, al siguiente arranque **vuelve sola a la versión anterior**.

No apagues la radio mientras se escribe. Si se corta la luz a mitad, la versión anterior sigue intacta y arranca igual.

## Primera instalación con OTA (una sola vez)

Las versiones con OTA usan una organización de la memoria distinta. **La primera vez** hay que instalar por cable el `..._full.bin`, y eso **borra la configuración**. Para no perderla:

1. Con la versión antigua aún instalada, haz una copia de seguridad (**BACKUP NOW**). Si tu versión no tiene ese botón, sigue [GUIA_BACKUP.md](GUIA_BACKUP.md).
2. Graba el `..._full.bin` en la dirección `0x0` (ver *Instrucciones para flashear* en el wiki).
3. Con la misma microSD puesta, restaura con **RESTORE NEWEST**. La Wi-Fi vuelve con la copia.

A partir de ahí, todas las actualizaciones pueden hacerse por OTA.

> Si alguna vez grabas el `..._app.bin` por cable, ahora va en la dirección **`0x20000`**, no en `0x10000` como antes.

## Puerto serie

Los mismos controles, escritos por el puerto serie USB:

| Comando | Qué hace |
|---|---|
| `web on` / `web off` / `web` | Enciende o apaga el servidor web, o muestra la dirección |
| `sd eject` / `sd mount` | Expulsa o monta la microSD |
| `backup` / `backup ?` | Hace una copia / muestra la última y la más reciente |
| `restore yes` | Restaura la copia más reciente y reinicia |
| `ota` | Versión instalada y estado de la actualización |
| `ota sd yes` | Actualiza desde `FIRMWARE/` |
| `ota url <dirección>` / `ota url yes` | Guarda la URL / actualiza desde ella |
| `shot` | Captura de pantalla |

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| La web no abre | La radio y el equipo deben estar en la misma red. Comprueba la dirección en **SYSTEM** y que **MICROSD ON THE WEB** esté en **ON** |
| La web dice *no microSD card* | La tarjeta no está o está expulsada: métela y pulsa **MOUNT** |
| *Wrong board: the image is for ...* | El fichero es de otra placa o de otra variante (con o sin LR2021). Descarga el de la tuya |
| *use the ..._app.bin, not the full.bin* | Has elegido el `full.bin`; la OTA usa el `app.bin` |
| *No board tag: a firmware older than OTA support* | Ese firmware es anterior a la OTA: instálalo por cable |
| *No OTA slot* | La radio tiene la organización de memoria antigua: haz la primera instalación por cable |
| *... is the one running: nothing to do* | Ya tienes esa versión instalada |
| *Download failed: HTTP 404* | La URL no existe; revísala, y también `{board}` |
| Tras actualizar arranca la versión anterior | La nueva no llegó a funcionar 30 s y la radio volvió atrás. Avisa en el grupo con el log |
| *BAK... has an error: nothing changed* | La copia está dañada; prueba con una anterior borrando las más nuevas |
