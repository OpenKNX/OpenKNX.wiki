OpenKNX verwendet für die Standard-MCU "RP2040" den Arduino-Pico Core: https://github.com/earlephilhower/arduino-pico
Die Doku dazu findet sich hier: https://arduino-pico.readthedocs.io/en/latest/

## Speicherort
Mit Plattform I/O unter Windows wird der core unter folgendem Pfad abgelegt:
`C:\Users\<Username>\.platformio\packages\framework-arduinopico`

## Vorkompiliertes pico-sdk
Der Arduino-Pico Core enthält das pico-sdk von Raspberry Pi. Es wird vorkompiliert im core geliefert, damit der Buildvorgang beschleunigt wird.

## Serial Debuggung im Core
Serial-Debug-Optionen können in der Arduino-IDE über das Menü ausgewählt werden. In PIO müssen dazu defines gesetzt werden:
```
build_flags = 
  -DDEBUG_RP2040_PORT=Serial
  -DDEBUG_RP2040_SPI
```
hiermit werden z.B. die Debug-Ausgaben für SPI aktiviert.