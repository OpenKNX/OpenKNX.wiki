work-in-progress

## Hintergrund

OpenKNX bietet ein Modulkonzept, dass es erlaubt, fertige Teilapplikationen (OpenKNX Function Modules, kurz OFM) in andere Applikationen zu integrieren und somit auf einfache Weise einen Mehrwert zu generieren.

Derzeit gibt es bereits Module, die einfach in andere Applikationen integrierbar sind:

* OFM-LogicModule - universelle Logik
* OFM-PresenceModule - virtueller Präsenzmelder
* OFM-FileTransferModule - erlaubt Applikationsupdate über den KNX-Bus sowie den Dateiaustausch mit dem onboard Speicher.
* OFM-VirtualButton - virtueller Taster
* OFM-BinaryInput - generischer Binäreingang

Die Liste ist nicht vollständig und es werden immer wieder Module ergänzt. Alle OFM haben die Gemeinsamkeit, dass sie nicht nur Implementierungen (Coding) ihrer Funktionalität bieten, sondern auch die entsprechende Parametrisierungsoberfläche für die ETS-Applikation.

Wird ein (oder mehrere) OFM von einer OpenKNX-Applikation (OAM - OpenKNX Application Module) verwendet, muss diese nicht nur dafür sorgen, dass entsprechendes Coding des OFM zur Prozessierung der Funktionalität aufgerufen werden muss, sondern dass auch in der ETS-Applikation des OAM die passende Parametrisierungsoberfläche zur Verfügung gestellt wird. 

Da ETS-Applikationen selbst kein Modularisierungskonzept bieten - es gibt nur genau ein großes XML, dass alle Daten enthalten muss - wird das Zusammenbauen der Applikation aus mehreren Teilen von einem Werkzeug unterstützt (OpenKNXproducer). 

Das OpenKNX-Toolset erlaubt dadurch auf einfache Weise das Zusammenbauen von Firmware (per include von Coding) und das Zusammenbauen von Applikationen (per include von Applikations-XML). Dieser Prozess erlaubt auch auf einfache Weise ein Update einer Applikation+Firmware, wenn sich eines der beteiligten Module geändert haben sollte.

## Problembeschreibung

Derzeit werden alle OFM einfach per include referenziert, ohne dass es eine Versionsprüfung gibt. Als das Team noch klein war und es kaum Module gab, war es einfach, alles in Sync zu halten und alle OFM-Nutzer zu informieren, dass sich was geändert hat. 

Im Folgenden wird eine Versionierung von OFM beschrieben, die es erlaubt, bereits zur Compilezeit (Firmware) bzw. durch den OpenKNXproducer (Applikation) darüber informiert zu werden, dass sich abhängige Teile geändert haben.

## Versionierung eines OFM 

Ein OFM muss für die Versionierung in src eine Datei zur Verfügung stellen, die eine Version des OFM enthält und das Coding bereitstellt, um die Überprüfung beim Bauen der Firmware zu realisieren. 

### Die Versionsdatei

Die Version eines OFM ist in der Datei library.json beschrieben. Dort gibt es einen Eintrag

    "version": "1.9.3",

Die Datei library.json ist eine Standard-Datei für platformio, in der nicht nur die Version, sondern auch Abhängigkeiten zu anderen Bibliotheken angegeben werden können. Ferner wird die Version aus der library.json auch auf der Konsole (Serial Monitor), in der ETS-Applikation (sofern vom Entwickler vorgesehen) und zukünftig auch im Diagnosemodus ausgegeben. Durch die Nutzung der Version für die OFM-Versionierung wird Mehrfachpflege vermieden.

Allerdings muss die Version so gebildet werden, dass sie der Versionierung in der ETS genügt. Folgendes gilt bei einer Version *x.y.z*:

* *x* ist die Major-Version und kann nur die Werte 0-15 annehmen
* *y* ist die Minor-Version und kann nur die Werte 0-15 annehmen
* *z* ist die Revision und kann jeden beliebigen Wert > 0 annehmen. *Z* wird nicht für die OFM-Versionierung herangezogen.

Die Version sollte sich spätestens bei einem Release ändern. Wurde nur C++ Coding geändert, reicht es, die Revision zu erhöhen. Falls aber auch etwas an der ETS-Applikation des OFM geändert wurde (XML-Files), muss mindestens die Minor-Version erhöht werden. Falls die Minor-Version den Wert 15 hat, muss diese auf 0 gesetzt werden und die Major-Version erhöht werden.

Auf diese Weise können (nur) 256 Versionen abgebildet werden. Außerdem führt jede Versionsänderung (Major/Minor, nicht Revision) zu einer Erhöhung der Version in **allen verwendenden Modulen**. Bitte also umsichtig mit Versionserhöhungen umgehen, also keine Testversionen als echte Versionen ausrollen.

Sobald die Major-Version von 15 auf 16 erhöht werden müsste, muss über das weitere Versionsverfahren innerhalb des OpenKNX-Teams diskutiert werden. 

### Der Versions-Header

Die Versionsüberprüfung zur Compilezeit erfolgt über eine Datei ModuleVersionCheck.h, die einfach in das OFM-Projekt eingebunden werden kann. Das Projekt OFM-VirtualButton würde somit die Datei

    src/ModuleVersionCheck.h

enthalten. 

Der Inhalt der Datei ist:

    #include "versions.h"

    //////////////////////////////////////////////////////////////
    // Change the following 3 lines and adopt to your module names
    ////////////////////////////////////////////////////////////// 
    #define ModuleVersion_ModuleName <PutYourModuleName>
    #define ModuleVersion_knxprod_h VALUE(XXX_ModuleVersion)
    #define ModuleVersion_versions_h MODULE_<PutYourModuleName>_ETS

    // ATTENTION: This file is evaluated during build, by OpenKNXproducer and some build scripts.
    // No changes needed behind this point

    #define VALUE_TO_STRING(x) #x
    #define VALUE(x) VALUE_TO_STRING(x)

    #if ModuleVersion_knxprod_h != ModuleVersion_version_h
        #pragma message "\n\n\nYou need to >>> INCREASE YOUR <<< ETS ApplicationVersion and manually synchronize op:verify of " ModuleVersion_ModuleName " to " VALUE(ModuleVersion_version_h) "\n\n(see https://github.com/OpenKNX/OpenKNX/wiki/Versionierung-von-Modulen-(OFM)#fehler-vom-compiler )\n\n\n"
        #pragma GCC error "\n\nETS Application Version problem (see next message)\n\n"
    #endif

Die ersten drei #define-Anweisungen sind für das jeweilige Modul anzupassen. Dabei sind

1. Name des Moduls, wird nur für die Fehlermeldung verwendet, falls Versionen nicht übereinstimmen.
2. Version des Moduls aus der knxprod.h-Datei, diese Version wird vom OpenKNXproducer generiert und besteht immer aus dem Modulpräfix, gefolgt von "ModuleVersion".
3. Version des Moduls aus der versions.h-Datei. Diese wird vom Prepare-Step während Firmware-Build-Prozesses generiert und enthält die Version, die in der library.json angegeben worden ist, konvertiert in den Nummernbereich der ETS. Der Name besteht immer aus "MODULE", gefolgt von Namen des Moduls, gefolgt von "ETS".

Das Coding nach "ATTENTION" sorgt nur für eine halbwegs menschenwürdige Fehlermeldung beim Build und einem Build-Abbruch und muss nicht angepasst werden. 

### Die Nutzung der Versionsdatei im OFM

Jedes OFM hat eine Klasse, die die Funktionalität des OFM repräsentiert, meist in einer Datei mit der Namenskonvention ***Modulname***Module.cpp (Hauptdatei). Im OFM-VirtualButton wäre das somit

    src/VirtualButtonModule.cpp

In dieser Datei muss die Versionsdatei per #include eingefügt werden. Wichtig ist dass das Include nach dem Include für OpenKNX.h ist, also:

    #include "OpenKNX.h"

    #include "ModuleVersionCheck.h"

(Die Leerzeile ist auch wichtig, sie verhindert, dass die Includereihenfolge beim Speichern automatisch umsortiert wird).

## Nutzung der Version des OFM im einem OAM

Ein OAM baut die ETS-Applikation aus den einzelnen OFM zusammen. Die ETS-Applikation muss immer eine neuere Version bekommen, wenn sich etwas an dieser Applikation ändert. Somit hat jede Änderung einer OFM-Applikation (Teilapplikation) direkt eine neue Version der OAM-Applikation zufolge. Mit der Versionierung wird das sichergestellt.


Um die Versionierung auf OAM Ebene zu aktivieren, muss in der XML-Hauptdatei (das ist die, die das op:define-Tag enthält, dass das OFM definiert), das op:define-Tag erweitert werden. Aus

    <op:define prefix="BTN" header="VirtualButtonModuleKnxprod.h" NumChannels="10" KoOffset="400" ModuleType="2" />

wird

    <op:define prefix="BTN" header="VirtualButtonModuleKnxprod.h" NumChannels="10" KoOffset="400" ModuleType="2">
        <op:verify File="../lib/OFM-VirtualButton/library.json" ModuleVersion="25" />
    </op:define>

Dabei bedeuten

* op:verify - neuer Tag, der OpenKNXproducer anweist, die Version eines benutzten OFM zu prüfen
* File - Dateiname (mit vollständigem - **relativen** - Pfad) der library.json-Datei, die den **version**-String enthält.
* Version - (optional) - Enthält die Version, mit der die OAM-Applikation das letzte mal compiliert wurde. Für den Fall, dass die Version in der .h-Datei und die hier angegebene nicht gleich sind, meldet der OpenKNXproducer einen Fehler. 
Für den Fall, dass die Version nicht angegeben wurde, wird immer die aktuellste Version angenommen und es gibt keine Fehlermeldung, sondern eine Warnung. Das ist ein Modus, der während der Entwicklung helfen kann, wenn man intensiv am UI arbeitet, an vielen Stellen ändert und nicht immer von Versionierungsfehlern tangiert werden will. **Das sollte man im produktiven Betrieb nicht nutzen**

* Regex - (optional) Falls in der library.json-Datei die Version über ein anderes Konstrukt definiert wird, kann hier ein Regex stehen, dass dieses Konstrukt findet. Der Default für Regex ist (Notation für ein xml-File):
  
        \s&quot;version&quot;:\s&quot;(\d{1,2}).(\d{1,2}).*&quot;,



> **WICHTIG:** Diese Funktionalität steht erst ab der Version 2.4.0 des OpenKNXproducer zur Verfügung.
### Zusammenfassung

Mit dem Einbinden eines passenden ModuleVersionCheck.h Files auf der OFM-Seite und der Erweiterung des **op:define**-Tags mit **op:verify** auf der OAM-Seite wird die Infrastruktur so erweitert, dass sowohl beim Bauen der Firmware (compilieren) wie auch beim Bauen der ETS-Applikation (OpenKNXproducer) Versionsunstimmigkeiten erkannt werden, die sonst zur Laufzeit zu unerwarteten Auswirkungen führen können.

## Vorgehen bei einer aus der Versionsprüfung resultierenden Fehlermeldung

Wenn man die Versionsprüfung nutzt, gibt es Fehler beim Compilieren oder vom OpenKNXproducer, falls Versionen nicht übereinstimmen.

### Fehler vom Compiler

Der Compiler meldet

        ETS Application Version problem (see next message)

        You need to >>> INCREASE YOUR <<< ETS ApplicationVersion and manually 
        synchronize op:verify of VirtualButton to ModuleVersion 25

        ( see https://github.com/OpenKNX/OpenKNX/wiki/Versionierung-von-Modulen-(OFM)#fehler-vom-compiler )

### Fehler vom OpenKNXproducer

Der OpenKNXproducer meldet

    You need to >>> INCREASE YOUR <<< ETS ApplicationVersion and manually synchronize op:verify of the BTN Module to ModuleVersion 25

### Notwendige Aktivitäten bei einem Versionsfehler

1. im OAM-Haupt-XML die Applikationsversion des OAM zwingend erhöhen, damit in der ETS eine neue Version geladen werden muss.
2. im OAM-Haupt-XML die ModuleVersion im op:verify-Tag auf die Version setzen, die in der Meldung angegeben wurde (im Beispiel 25)
3. Mit dem OpenKNXproducer eine neue ETS-Applikation bauen und anschließend das Projekt neu compilieren.

> **WICHTIG: Immer wenn im op:verify-Tag die ModuleVersion angepasst wird, muss gleichzeitig auch die ApplicationVersion der Applikation erhöht werden.**
## Wie funktioniert das Ganze?

Im Prinzip realisieren die obigen Ergänzungen eine 3-Punkte-Prüfung. 


Wenn der OpenKNXproducer innerhalb eines op:define einen op:verify-Tag findet, liest er zuerst das angegebene File (library.json) und holt sich daraus anhand des angegebenen Regex die version raus. Diese Version (Major/Minor) wird in die ETS-Repräsentation umgerechnet und in dem knxprod.h-File, dass der OpenKNXproducer für die Firmware generiert, wird ein Eintrag "#define ***Modulpräfix***_ModuleVersion ***gelesene Version***" generiert, in unserem Beispiel

    #define BTN_ModuleVersion 25

Beim Compilieren gibt es einen Prepare-Schritt, der aus der Version in der library.json
ein passendes #define MODULE_[Modulname]_ETS in der versions.h erzeugt.
Durch dieses Define kann beim Compilieren der Firmware die in dem ModuleVersionCheck.h-File enthaltene Prüfung funktionieren:

    #if ModuleVersion_knxprod_h != ModuleVersion_versions_h

Hat sich an *ModuleVersion_versions_h* was geändert, ohne dass der OpenKNXproducer gelaufen ist, ist in der knxprod.h noch ein *BTN_ModuleVersion* mit einem alten Wert enthalten und das Compilieren schlägt fehl. 

Somit muss man erst einmal den OpenKNXproducer laufen lassen, der dann einen neuen *BTN_ModuleVersion*-Eintrag generiert, der aber auch noch die neuste knxprod.h generiert und eine neue ETS-Applikation mit dem aktuellsten Stand baut.

Nachdem der OpenKNXproducer das library.json-File gelesen hat, vergleicht er den Wert auch mit dem Wert von ModuleVersion, der in dem op:verify-Tag angegeben ist. Wenn die Versionen unterschiedlich sind, bedeutet das (indirekter Schluss), dass die Applikationsversion des OAM nicht korrekt ist (weil sich ja das darunterliegende OFM geändert hat).

Bei einem Unterschied muss man manuell die Version anpassen, wobei man dabei auch immer die Applikationsversion des OAM erhöhen muss. Das ist auch der Grund, warum dieser Schritt manuell zu erfolgen hat.

