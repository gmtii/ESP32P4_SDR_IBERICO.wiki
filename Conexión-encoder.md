# Conectar un encoder rotativo

El encoder sirve para sintonizar la frecuencia (VFO) girándolo. Funciona en las placas **Guition JC1060P470CIWY** (V1 y V2) y **JC4880P443C**. La **M5Stack Tab5 no admite encoder**: en ella se sintoniza solo con la pantalla táctil.

## Qué encoder sirve

Cualquier encoder mecánico de cuadratura (tipo **EC11**), ya sea:

- **Módulo con placa** (tipo **KY-040**), con pines `GND`, `+` (VCC), `CLK`, `DT` y `SW`.
- **Encoder suelto** de 3 patas: `A`, `C` (común) y `B`, más 2 patas del pulsador si lo tiene.

<img width="470" height="425" alt="image" src="https://github.com/user-attachments/assets/93db265c-4782-4306-afb8-312ff2eef810" />

> El pulsador (`SW`) **no se usa**: puedes dejarlo sin conectar.

## Conexiones

### Módulo KY-040 (o similar)

| Pin del módulo | Placa |
|---|---|
| `+` / `VCC` | **3V3** |
| `GND` | **GND** |
| `CLK` (A) | **GPIO47** |
| `DT` (B) | **GPIO46** |
| `SW` | sin conectar |

⚠️ Alimenta el módulo a **3,3 V**, nunca a 5 V: los pines del ESP32-P4 no aguantan 5 V.

### Encoder suelto (3 patas)

| Pata del encoder | Placa |
|---|---|
| `A` | **GPIO47** |
| `C` (común, la del centro) | **GND** |
| `B` | **GPIO46** |

No hace falta 3V3 ni resistencias: el firmware activa las resistencias de *pull-up* internas de GPIO46 y GPIO47.

```
        GPIO47   GND   GPIO46
           │      │      │
         ┌─┴──────┴──────┴─┐
         │   A    C    B   │   (vista desde las patas)
         │     encoder     │
         └─────────────────┘
```

## Comprobar

1. Conecta el encoder con la placa **apagada**.
2. Enciende la placa y gira el encoder: el VFO debe subir o bajar un paso por cada «clic».
3. El tamaño del paso es el que esté elegido en el botón de paso de la pantalla.

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| Gira al revés (sube cuando debería bajar) | Intercambia los cables de **GPIO46** y **GPIO47** |
| No hace nada | Revisa que `C` (o `GND` del módulo) va a GND, y que A/B no estén en otros pines |
| Salta pasos o va a tirones | Cables más cortos; si persiste, pon un condensador de **10 nF** entre cada pin (A y B) y GND |
| Avanza dos pasos por clic o solo uno de cada dos | Es propio del modelo de encoder (pulsos por clic); prueba con otro EC11 |
