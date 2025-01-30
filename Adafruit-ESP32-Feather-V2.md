# Adafruit ESP32 Feather V2 
Das Board ist ein Standard-Development Board mit 8MB Flash und 2 MB PSRAM.
Für IP Only Geräte kann das Board betrieben mit einem USB Netzteil ohne Zubehör betrieben werden.

[Adafruit ESP32 Feather V2 - 8MB Flash + 2 MB PSRAM](https://www.adafruit.com/product/5400)

## Verwendung mit KNX-TP (das grüne Kabel)

Mit ein wenig Lötarbeiten kann das Board mit dem KNX Bus verbunden werden.

### Bauteilliste
-  [NanoBCU](https://github.com/OpenKNX/OpenKNX/wiki/NanoBCU) Bezugsquelle: [https://muster.ing-dom.de](https://muster.ing-dom.de/Busankoppler/NanoBCU-Standard.html)
- USB Netzteil (Notwendig, das der Strom der NanoBCU nicht ausreichend ist)

Am Besten verlötet man die NanoBCU wie im Foto mit einer 6 poligen Pfostenleiste.

| [[media/devices/adafruit_feather_v2/Adafruit-Feather-V2-1.jpg]] | [[media/devices/adafruit_feather_v2/Adafruit-Feather-V2-2.jpg]] | [[media/devices/adafruit_feather_v2/Adafruit-Feather-V2-3.jpg]] |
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

[[media/devices/adafruit_feather_v2/Adafruit-Feather-V2-adafruit_products_Adafruit_ESP32_Feather_V2_Pinout.jpg]]

Die KNX Klemme kann mit Doppelseitigem Klebeband ebenfalls auf dem Board plaziert werden und mit einem Stück Installationsdraht mit den GND und KNX Pin der NanoBCU verlötet werden.


Bezugsquellen (Beispiele):

- [Adafruit](https://www.adafruit.com/product/5400)
- [Amazon](https://www.amazon.de/s?k=%22adafruit+esp32+feather+v2%22&__mk_de_DE=ÅMÅŽÕÑ&crid=2ORWC3EFWGS5D&sprefix=adafruit+esp32+feather+v2%22%2Caps%2C102&ref=nb_sb_noss_2)
- [berrybase](https://www.berrybase.at/adafruit-esp32-feather-v2)


## Anwendungen

- [OAM-SmartHomeBridge](https://github.com/OpenKNX/OAM-SmartHomeBridge)
- [OAM-Sonos](https://github.com/OpenKNX/OAM-Sonos)
- [OAM-InternetServices](https://github.com/OpenKNX/OAM-InternetServices)