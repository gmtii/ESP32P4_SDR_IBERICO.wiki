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