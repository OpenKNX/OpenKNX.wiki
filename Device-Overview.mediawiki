== OpenKNX Device ==
Ein OpenKNX Device ist eine komplette Hardware die eine OpenKNX Application ausführen kann.

== Übersicht ==
(ohne Anspruch auf Vollständigkeit)

=== Unterputz (UP) ===

{| class="wikitable" style="margin:auto"
|-
! Bild !! Name !! Status !! System !! Applications !! Quelle
|-
| rowspan="2" | [[media/devices/SEN-UP1-8xTH.thumb.jpg]]
| [[SEN-UP1-8xTH]]
| Public Beta
| [[OpenKNX-UP1|UP1]]
| [[SEN-UP1-8xTH]]
| [[Bezugsquelle-Ing-Dom|Ing-Dom]]
|-
| colspan="5" |KNX-TP1 Unterputz-Sensormodul mit 8 herausgeführten I2C-Kanälen, 3.3V und GND. Technisch sind 16 ESD-geschützte GPIOs mit optionalen PullUps auf den externen Klemmen verfügbar.
|}

=== Reiheneinbaugerät (REG) ===

{| class="wikitable" style="margin:auto"
|-
! Bild !! Name !! Status !! System !! Applications !! Quelle
|-
| rowspan="2" | [[media/devices/REG1-Base-V1.thumb.jpg]]
| [[REG1-Base]]
| Public Beta
| [[OpenKNX-REG1|REG1]]
| [https://github.com/OpenKNX/OAM-LogicModule LogicModule] (>= 3.1.3) ‎<br />
[https://github.com/OpenKNX/OAM-PresenceModule PresenceModule ] (>= 3.1.0)
| [[Bezugsquelle-Ing-Dom|Ing-Dom]]
|-
| colspan="5" |KNX-TP1 Reiheneinbaugerät für 35mm Hutschiene. Mit herausgeführtem I2C/UART-Kanal, 3.3V und GND. Ideale Basis für Applikationen mit keinem oder wenig IO-Bedarf.
|-
| rowspan="2" | [[media/devices/REG1-Base-IP.thumb.jpg]]
| [[REG1-Base-IP]]
| Public Beta
| [[OpenKNX-REG1|REG1]]
| [https://github.com/OpenKNX/OAM-LogicModule LogicModule]  (>= 3.1.3)<br />
[https://github.com/OpenKNX/OAM-PresenceModule PresenceModule] (>= 3.1.0)
| [[Bezugsquelle-Ing-Dom|Ing-Dom]]
|-
| colspan="5" |KNX-IP Reiheneinbaugerät für 35mm Hutschiene. Ideale Basis für Applikationen mit hohem Datenaufkommen und ohne IO-Bedarf. Auch für Anwendung abseits KNX anwendbar.
|-
| rowspan="2" | [[media/devices/REG1-Eth-V1.thumb.jpg]]
| [[REG1-Eth]]
| Public Beta
| [[OpenKNX-REG1|REG1]]
| [https://github.com/OpenKNX/OAM-IP-Router IP-Router]
| [[Bezugsquelle-Ing-Dom|Ing-Dom]]
|-
| colspan="5" |KNX-TP Reiheneinbaugerät für 35mm Hutschiene und REG1-App-Eth Erweiterung mit 10/100Base-T Ethernet. Komplett busversorgt. Ideale Basis für Interoperabilität zwischen KNX und IP-Welt.
|-
| rowspan="2" | [[media/devices/REG1-Dali.thumb.jpg]]
| [[REG1-Dali]]
| Closed Beta
| [[OpenKNX-REG1|REG1]]
| [https://github.com/OpenKNX/GW-REG1-Dali GW-REG1-Dali]
| [[Bezugsquelle-Ing-Dom|Ing-Dom]]
|-
| colspan="5" |KNX-TP Reiheneinbaugerät für 35mm Hutschiene und REG1-App-Dali Erweiterung für den Einsatz als KNX / Dali Gateway.
|}

=== SMART-MF Geräte ===

{| class="wikitable" style="margin:auto"
|-
! Bild !! Name !! Status !! System !! Applications !! Quelle
|-
| rowspan="2" |
| KNX-Sensormodul
| Public Beta
| RP2040 HW-Version 4.1
| ---
| [[Bezugsquelle-Smart-MF|Smart-MF (Masifi)]]
|-
| colspan="5" |Mit dem Sensormodul ist es möglich die Temperatur, Luftfeuchte, Luftdruck, VOC & CO2 in einem Raum zu bestimmen. Dank der Zwischenplatine kann das System auch noch mit weiteren Features erweitert werden. Dazu zählt z.B. ein Buzzer als Audio-Signal, oder ein ToF-Sensor zum Messen von Abständen, oder Füllständen. 
Dazu gibt es noch die Möglichkeit, bis zu 4 Binäreingänge (potentialfrei) für Taster und Fensterkontakten anzuschließen. 
|}

=== AB-SmartHouse Geräte ===

{| class="wikitable" style="margin:auto"
|-
! Bild !! Name !! Status !! System !! Applications !! Quelle
|-
| rowspan="2" |
| Fingerprint-Leser
| Release
| RP2040
| [https://github.com/OpenKNX/OAM-Fingerprint OAM-Fingerprint]
| [https://www.ab-smarthouse.com/produkt/openknx-fingerprint-leser/ AB-SmartHouse]
|-
| colspan="5" |Fingerprint-Leser für Zutrittskontrolle mit Synchronisationsmöglichkeit der Fingerdaten zwischen verschiedenen Lesegeräten über den Bus.
|-
| rowspan="2" |
| Präsenz-Multisensor
| Public Beta
| RP2040
| [https://github.com/OpenKNX/OAM-SensorModule OAM-SensorModule]
| [https://www.ab-smarthouse.com/produkt/openknx-praesenz-multisensor/ AB-SmartHouse]
|-
| colspan="5" |Präsenz-Sensor (24 Ghz) mit einem zusätzlichen Bewegungsmelder, aber auch weiteren, optionalen Sensoren für Helligkeit, Temperatur, Luftdruck, Luftfeuchte, VOC und CO2.
|-
| rowspan="2" |
| Präsenz-Sensor Kompakt MR16
| Public Beta
| RP2040
| [https://github.com/OpenKNX/OAM-SensorModule OAM-SensorModule]
| [https://www.ab-smarthouse.com/produkt/openknx-praesenz-sensor-kompakt-mr16/ AB-SmartHouse]
|-
| colspan="5" |Präsenz-Sensor (24 Ghz) mit optionalem Helligkeitssensor in kompaktem MR16-Spothaltergehäuse.
|-
| rowspan="2" |
| Schaltaktor 8-fach, 6 TE
| Public Beta
| RP2040
| [https://github.com/OpenKNX/OAM-SwitchActuator OAM-SwitchActuator]
| [https://www.ab-smarthouse.com/produkt/openknx-schaltaktor-8-fach/ AB-SmartHouse]
|-
| colspan="5" |8-fach Schaltaktor im 6 TE Schaltschrankgehäuse mit max. 20 A Schaltleistung pro Kanal.
|-
| rowspan="2" |
| Binär-Wanduhr
| Public Beta
| RP2040
| [https://github.com/OpenKNX/OAM-BinaryClock OAM-BinaryClock]
| [https://www.ab-smarthouse.com/produkt/openknx-wanduhr-binaer/ AB-SmartHouse]
|-
| colspan="5" |Große binäre Wanduhr, ca. 47 cm breit und 41 cm hoch.
|-
| rowspan="2" |
| Touch-Display (rund)
| In Entwicklung
| RP2040
| [https://github.com/OpenKNX/OAM-TouchRound OAM-TouchRound]
| [https://www.ab-smarthouse.com/produkt/openknx-touch-display/ AB-SmartHouse]
|-
| colspan="5" |Ein rundes Touch-Display mit parametrisierbaren Funktionen.
|}

 *1: geplant
