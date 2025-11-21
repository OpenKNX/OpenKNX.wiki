# Benennung von Gruppenkommunikationsobjekten (KO)

## Generelles Ziel:
- Die Spalte 'Name' (ComObjectRef Text-Attribute) sollte über das Modul hinweg eindeutig sein
- Die Spalte 'Name' (ComObjectRef Text-Attribute) sollte eine Kanalkennung/Namen und eine Semantische Beschreibung beinhalten
- Die Spalte 'Objekt Funktion' (ComObjectRef FunctionText-Attribute) enthält sollte das Modul, die Kanalnummer, Ein-/Ausgang und technische Informationen enthalten

## Pattern

Abhängig ob ein Modul die Benennung Kanälen und/oder einzelnen Gruppenobjekten vorsieht, werden andere Pattern angewandt.

### Beispiel für die Nennung eines Kanals:

Kanalbezeichnung: „Wohnzimmer" (ausgefüllt):

|Name                    |Objektfunktion                            |
|------------------------|------------------------------------------|
|Wohnzimmer: Auf/Ab      |Jalousie 1: Eingang, Schritt, 0=Auf, 1=Ab |
|Wohnzimmer: Position    |Jalousie 1: Eingang, Prozent              |

Kanalbezeichnung: „" (nicht ausgefüllt)

|Name                    |Objektfunktion                            |
|------------------------|------------------------------------------|
|Jalousie 1: Auf/Ab      |Jalousie 1: Eingang, Schritt, 0=Auf, 1=Ab |
|Jalousie 1: Position    |Jalousie 1: Eingang, Prozent              |

```XML
<ComObjectRef Text="{{0: Jalousie %C%: Auf/Ab}}"   FunctionText="Jalousie %C%: Eingang, Schritt, 0=Auf, 1=Ab" [...] />
<ComObjectRef Text="{{0: Jalousie %C%: Position}}" FunctionText="Jalousie %C%: Eingang, Prozent"              [...] />                      
``

Kanalebene: „Hauptzähler"

Hauptzähler: Wirkarbeit, kw/h                   SmartMeter 1:  kw/h
Hauptzähler: Wirkarbeit, kw/T                   SmartMeter 1:  kw/T
Hauptzähler: Einspeisung


Logik:

Kanalbezeichnung: „XXXX"
Eingang1: „Wohnzimmer: Helligkeit"
Eingang1: „Wohnzimmer: Temperatur"



Wohnzimmer: Helligkeit                               Logik 1: Eingang 1
Wohnzimmer: Temperatur                          Logik 1: Eingang 2

Wohnzimmer: Helligkeit                               Funktion 1: Eingang 1
Wohnzimmer: Temperatur                          Funktion 1: Eingang 2

Kanalbezeichnung: „XXXX"
Eingang1: „"
Eingang1: „"
  

Log 1: Eingang 1                                               Log 1: Eingang 1
Log 1: Eingang 2                                              Log 1: Eingang 2


Globale KO's:

Temperatur                                                                  JAL: Eingang
Temperatur  Status                                                      JAL: Ausgang



Uhrzeit                                               Allgemein: Eingang
Diagnose                                           Allgemein: Ein-/Ausgang