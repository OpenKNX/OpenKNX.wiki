== Beschreibung ==

{|
|-
| Das REG1-Base ist das Grundgerät im [[OpenKNX-REG1]] System<br><br>
Es ist ein KNX-TP1 Reiheneinbaugerät für 35mm Hutschiene. Mit herausgeführtem I2C/UART-Kanal, 3.3V und GND.<br><br>Ideale Basis für Applikationen mit keinem oder wenig IO-Bedarf.
<br><br>Die Informationen hier gelten für das REG1-Base V1, für die ältere V0 Version siehe [[REG1-Base-V0]]
| [[media/devices/REG1-Base-V1.thumb.jpg]]
|}

== Komponenten ==

* [[REG1-Controller2040]] V1
* [[NanoBCU]] >= V02.00
* [[REG1-Front-Universal]] V1
* [[REG1-Case]] V1

== Applications ==

* [https://github.com/OpenKNX/OpenKNX/wiki/Produktinfo-Logikmodul LogicModule] (ab V3.1.3) - Logikmodul mit 99 Kanälen
* [https://github.com/OpenKNX/OpenKNX/wiki/Produktinfo-Pr%C3%A4senzmodul PresenceModule] (in work) - 40 channel virtual presence, 99 channel logic module


== Verfügbarkeit ==

* Das KiCAD Projekt der REG1-Front-Universal ist unter der freien [https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.de CC-BY-NC-SA] verfügbar.
* Die Gehäusedaten sind unter der freien [https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.de CC-BY-NC-SA] verfügbar.
* Der [[REG1-Controller2040]], die [[NanoBCU]] sowie komplette SMD-bestückte Bausätze können erworben werden, siehe [[Bezugsquelle-Ing-Dom]]

=== Stückliste ===
* 1x REG1-Controller2040 V1, SMD teilbestückt
* 2x Wago 243-131 Lötstifte
* 1x Busklemme rot/grau
* 1x NanoBCU V2
* 1x Anschlussklemme 1x4 RM3.5 KF2EDGR-3.5-4P 
* 1x steckbare Schraubklemme 1x4 RM3.5 KF2EDGK-3.5-4P
* 1x FPC-Kabel 10polig RM0.5 gegenüber
* 1x REG1-Front-Universal V1
* Reg1_Case_Main_wIO_V01.00.stl
* Reg1_Case_Cover_wIO_noDebug_V01.00.stl
* REG1-Case-Front-Universal_V01.00.stl
* 4x Schraube DIN7982 2.2x6.5

== Aufbau ==


[[https://github.com/OpenKNX/OpenKNX-REG1/blob/main/doc/Pictures/Assembly-Reg1-Base-V1/REG1-Base-V1_kit.jpg|width=400px]]
<br>Diese Teile werden benötigt

[[https://github.com/OpenKNX/OpenKNX-REG1/blob/main/doc/Pictures/Assembly-Reg1-Base-V1/REG1-Base-V1_Assembly01.jpg|width=400px]]
<br>J100 - WAGO243-131 Lötstifte und J200 - Anschlkussklemme 1x4 RM3,5 wie abgebildet einlöten

[[https://github.com/OpenKNX/OpenKNX-REG1/blob/main/doc/Pictures/Assembly-Reg1-Base-V1/REG1-Base-V1_Assembly02.jpg|width=400px]] [[https://github.com/OpenKNX/OpenKNX-REG1/blob/main/doc/Pictures/Assembly-Reg1-Base-V1/REG1-Base-V1_Assembly03.jpg|width=400px]]
<br>NanoBCU V2 wie abgebildet in den Slot einlegen. Damit die BCU im exakten 90° Winkel eingelötet wird, kann die Frontabdeckung benutzt werden.

[[https://github.com/OpenKNX/OpenKNX-REG1/blob/main/doc/Pictures/Assembly-Reg1-Base-V1/REG1-Base-V1_Assembly04.jpg|width=400px]]
<br>Es wird empfohlen erst eine Verbindung zu löten und anschließend die Ausrichtung zu kontrollieren und ggf. nachzuarbeiten. Dann alle 14 Pads verlöten.

[[https://github.com/OpenKNX/OpenKNX-REG1/blob/main/doc/Pictures/Assembly-Reg1-Base-V1/REG1-Base-V1_Assembly05.jpg|width=400px]] [[https://github.com/OpenKNX/OpenKNX-REG1/blob/main/doc/Pictures/Assembly-Reg1-Base-V1/REG1-Base-V1_Assembly06.jpg|width=400px]]
<br>Das FPC-Kabel wie abgebildet mit Front und Controller verbinden. Die Stecker müssen entriegelt und anschließend wieder verriegelt werden. 

[[https://github.com/OpenKNX/OpenKNX-REG1/blob/main/doc/Pictures/Assembly-Reg1-Base-V1/REG1-Base-V1_Assembly07.jpg|width=400px]] [[https://github.com/OpenKNX/OpenKNX-REG1/blob/main/doc/Pictures/Assembly-Reg1-Base-V1/REG1-Base-V1_Assembly08.jpg|width=400px]]
<br>Front und Controller wie abgebildet in das Gehäuse einlegen, anschließend die Frontabdeckung einsetzen.

[[https://github.com/OpenKNX/OpenKNX-REG1/blob/main/doc/Pictures/Assembly-Reg1-Base-V1/REG1-Base-V1_Assembly09.jpg|width=400px]]
<br>Den Gehäusedeckel schließen und die Schrauben mit mit Gefühl anziehen.

Anschließend kann per USB eine kompatible Applikation geladen werden. KNX und USB dürfen nicht gleichzeitig ohne Isolator angeschlossen werden.
