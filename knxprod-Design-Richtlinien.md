# Allgemeine Guidleines

für ein einheitliches Look & Feel zwischen den verschiedenen OpenKNX Modulen gibt es folgende Richtlinien:
- Kanalunabhängige, "allgmeine" Einstellungen im Modul werden unter dem ersten Menüpunkt "Allgemein" mit dem Zahnrad-Symbol "cog-outline"
- Dokumentation / Beschreibung / Hilfe erfolgt optional im zweiten Menüpunkt mit dem Namen "Dokumentation" mit dem "i" Symbol "information-outline"


# Benennung von Gruppenkommunikationsobjekten (KO)

Diese Richtlinien sind dazu gedacht, ein möglichst einheitliches Bild über Modulgrenzen hinweg zu erzeugen.
In einzelnen Fällen kann der Entwickler wenn es für die Funktion sinnvoll erscheint, von den Bennungsregeln abweichen.

## Generelles Ziel:
- Die Spalte 'Name' (ComObjectRef Text-Attribute) sollte über die Anwendung hinweg eindeutig sein
- Die Spalte 'Name' (ComObjectRef FunctionText-Attribute) sollte eine Kanalkennung/Namen und eine semantische Beschreibung beinhalten
- Die Spalte 'Objekt Funktion' (ComObjectRef FunctionText-Attribute)sollte das Modul, die Kanalnummer, Ein-/Ausgang und technische Informationen enthalten

Name: `<Eindeutige Kanalkennung>: <Semantik>`

Objektfunktion: `<Modul> <Kanalnummer>: <Eingang|Ausgang|Ein-/Ausgang> [, <Attribute> ...]`

Hinweis: Statt des Modulnamen kann auch eine Typenbezeichnung verwendet werden, wenn innerhalb des Moduls verschieden Type verwendet werden (z.B. Tonquelle, Sonoslautsprecher)

## Pattern

Abhängig davon ob ein Modul die Benennung Kanälen und/oder einzelnen Gruppenobjekten vorsieht, werden verschiedene Pattern angewandt.

### Beispiel für die Benennung eines Kanals:

Kanalbezeichnung: „" (nicht ausgefüllt)

|Name                    |Objektfunktion                             |
|------------------------|-------------------------------------------|
|Jalousie 1: Auf/Ab      |Jalousie 1: Eingang, Schritt, Auf=0 / Ab=1 |
|Jalousie 1: Position    |Jalousie 1: Eingang, Prozent               |

Kanalbezeichnung: „Wohnzimmer" (ausgefüllt):

|Name                    |Objektfunktion                             |
|------------------------|-------------------------------------------|
|Wohnzimmer: Auf/Ab      |Jalousie 1: Eingang, Schritt, Auf=0 / Ab=1 |
|Wohnzimmer: Position    |Jalousie 1: Eingang, Prozent               |

Definition im XML:

```XML
<ComObjectRef Text="{{0: Jalousie %C%}}: Auf/Ab"   FunctionText="Jalousie %C%: Eingang, Schritt, Auf=0 / Ab=1" [...] />
<ComObjectRef Text="{{0: Jalousie %C%}}: Position" FunctionText="Jalousie %C%: Eingang, Prozent"               [...] />                      
```

### Beispiel für die Nennung eines KO's:

Eingang 1: "Küche: Fenster groß offen" (ausgefüllt)

Eingang 2: "Küche: Fenster klein offen" (ausgefüllt)

Hinweis: ist auch einen Kanalbezeichnung vorhanden, wird diese ignoriert

|Name                       |Objektfunktion                            |
|---------------------------|------------------------------------------|
|Küche: Fenster groß offen  | Logik 1: Eingang 1, 1 Bit                |
|Küche: Fenster klein offen | Logik 1: Eingang 2, 1 Bit                |

Eingang 1: "" (nicht ausgefüllt)

Eingang 2: "" (nicht ausgefüllt)

Hinweis: ist auch einen Kanalbezeichnung vorhanden, wird diese ignoriert

|Name                       |Objektfunktion                            |
|---------------------------|------------------------------------------|
|Logik 1: Eingang 1         | Logik 1: Eingang 1, 1 Bit                |
|Logik 1: Eingang 2         | Logik 1: Eingang 2, 1 Bit                |

Definition im XML:

```XML
<ComObjectRef Text="{{0: Logik %C%: Eingang 1}}" FunctionText="Logik %C%: Eingang 1, 1 Bit" [...] />
<ComObjectRef Text="{{0: Logik %C%: Eingang 2}}" FunctionText="Logik %C%: Eingang 2, 1 Bit" [...] />                      
```

### Globale KO's

|Name                       |Objektfunktion                            |
|---------------------------|------------------------------------------|
|Temperatur                 | Jalousie: Eingang, °C                    |
|Helligkeit                 | Jalousie: Eingang, Lux                   |


Definition im XML:

```XML
<ComObjectRef Text="Temperatur" FunctionText="Jalousie: Eingang, °C " [...] />
<ComObjectRef Text="Helligkeit" FunctionText="Jalousie: Eingang, Lux" [...] />                      
```

Hinweis: Für die globalen KO's in Common, wird 'Allgemein' als Typenbezeichnung verwendet.
Z.B:
|Name                       |Objektfunktion                            |
|---------------------------|------------------------------------------|
|Uhrzeit                    | Allgemein: Eingang                       |
|Diagnose                   | Allgemein: Ein- / Ausgang                |

## Benennung generischer Gruppenobjekte

```
Funktion %C%: Eingang, 1 Bit                         
Funktion %C%: Eingang, 0-255                         
Funktion %C%: Eingang, Prozent                       
Funktion %C%: Eingang, -128 - +127                   
Funktion %C%: Eingang, 0-65.535                      
Funktion %C%: Eingang, -32.768 - +32.767             
Funktion %C%: Eingang, 2-Byte, Gleitkommawert        
Funktion %C%: Eingang, 4-Byte, Wert vorzeichenlos    
Funktion %C%: Eingang, 4-Byte, Wert vorzeichenbehaftet
Funktion %C%: Eingang, 4-Byte, Gleitkommawert        
Funktion %C%: Eingang, 14-Byte, Zeichenfolge         
```

## Beschreibungsattribute

Werden in der Objektfunktion die Möglichen Werte ausgewählt ist das Empfohlene Format:

`<Name>=<Wert> / <Name>=<Wert> / <Name>=<Wert> ...`  

Beispiele:

|Name                        |Objektfunktion                               |
|----------------------------|---------------------------------------------|
|Wohnzimmer: Auf/Ab          |Jalousie 1: Eingang, Schritt, Auf=0 / Ab=1   |
|Küche Klimaanlage: Modus    |Klima 1: Eingang, Kühlen=1 / Heizen=2 / Aus=3|
|Bad Bewegungsmelder: Sperre |BWM 1: Eingang, Entsperrt=0 / Sperre=1       |

## Schreibweisen

- Stopp wird mit doppelten "p" geschieben, entsprechen der gültigen deutschen Rechtschreibung (Ein Einfachs "p" gilt als veraltet)

