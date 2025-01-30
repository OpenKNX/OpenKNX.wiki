The board is ready to use for KNX-IP only application.


- [Adafruit ESP32 Feather V2 - 8MB Flash + 2 MB PSRAM](https://www.adafruit.com/product/5400)
- [NanoBCU](https://github.com/OpenKNX/OpenKNX/wiki/NanoBCU) Bezugsquelle: [https://muster.ing-dom.de](https://muster.ing-dom.de/Busankoppler/NanoBCU-Standard.html)
- USB Netzteil (Notwendig, das der Strom der NanoBCU nicht ausreichend ist)

Am Besten verlötet man die NanoBCU wie im Foto mit einer 6 poligen Pfostenleiste.


| ![ESP32 FeatherV2 Aufbau - Ansicht 2](doc/pic/FeatherV2-2.jpg) | ![ESP32 FeatherV2 Aufbau - Ansicht 1](doc/pic/FeatherV2-1.jpg) | ![ESP32 FeatherV2 Aufbau - Ansicht 3](doc/pic/FeatherV2-3.jpg) |
|-|-|-|

Dabei müssen folgende Pins verlötet werden:

| NanoBCU | ESP32           |
|---------|-----------------|
| KNX     | NC              |
| GND     | GND             | 
| SAV     | GPIO26 (A0)     |
| RX      | GPIO25 (A1)     |
| TX      | GPIO34 (A2)     |
| 5V      | nicht verbinden |

![ESP32 Feahter V2 Pinout](doc/pic/adafruit_products_Adafruit_ESP32_Feather_V2_Pinout.jpg)

Die KNX Klemme kann mit Doppelseitigem Klebeband ebenfalls auf dem Board plaziert werden und mit einem Stück Installationsdraht mit den GND und KNX Pin der NanoBCU verlötet werden.

Andere ESP32 Hardware kann benutzt werden, die Firmeware muss dafür aber selber angepasst werden. Achtung: bei Boards ohne PSRAM dürfen maximal 50 Kanäle definiert werden.

For using with KNX-TP a BCU will be needed.
Click [here](https://github.com/OpenKNX/OAM-SmartHomeBridge?tab=readme-ov-file#hw) for a description how to connect the board with the NanoBCU

The board can be used with the following applications:

- [OAM-SmartHomeBridge](https://github.com/OpenKNX/OAM-SmartHomeBridge)
- [OAM-Sonos](https://github.com/OpenKNX/OAM-Sonos)
- [OAM-InternetServices](https://github.com/OpenKNX/OAM-InternetServices)

Bezugsquellen (Beispiele):

- [Adafruit](https://www.adafruit.com/product/5400)
- [Amazon](https://www.amazon.de/s?k=%22adafruit+esp32+feather+v2%22&__mk_de_DE=ÅMÅŽÕÑ&crid=2ORWC3EFWGS5D&sprefix=adafruit+esp32+feather+v2%22%2Caps%2C102&ref=nb_sb_noss_2)
- [berrybase](https://www.berrybase.at/adafruit-esp32-feather-v2)