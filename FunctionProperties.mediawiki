=== FunctionProperties ===
Für die Verwendung von FunctionProperties haben wir uns geeinigt, dass wir alle Module auf den ObjectIndex=0xA0 (160) gelegt werden.  
Die PropertyId gibt dann ein Modul an.  
Das erste byte der Daten kann dann als Kommando ausgewertet werden.  
Ausgenommen davon sind das FileTransferModule, sowie das Dali-GW.  

{| class="wikitable" style="margin:auto"
|-
! PropertyId !! Name !! Description
<!-- ############################## ObjectIndex 0x00 (0) ############################## -->
|-
! colspan="5" |ObjectIndex 0x00 (0)

|-
| 242
| Infrared
| Kommandos für das IR-Modul (wird umgezogen)



|-
! colspan="3" |

<!-- ############################## ObjectIndex 0x9F (159) ############################## -->
|-
! colspan="5" |ObjectIndex 0x9F (159)

|-
| 0
| Format
| Formatiere LittleFS (deprecated)

|-
| 1
| Exists
| Prüft ob ein Verzeichnis/Datei existiert

|-
| 2
| Rename
| Verzeichnis/Datei umbenennen

|-
| 40
| FileUpload
| Datei hochladen

|-
| 41
| FileDownload
| Datei herunterladen

|-
| 42
| FileDelete
| Datei löschen

|-
| 43
| FileInfo
| Datei Infos (Größe, CRC)

|-
| 80
| DirList
| Verzeichnis auflisten ein Ordner pro Anfrage

|-
| 81
| DirCreate
| Verzeichnis erstellen

|-
| 82
| DirDelete
| Verzeichnis löschen

|-
| 90
| Cancel
| Verzeichnis/Datei hoch-/runterladen abbrechen

|-
| 100
| ModuleVersion
| Liefert die Version des FileTransferModule

|-
| 101
| FwUpdate
| Führe Update aus

|-
! colspan="3" |

<!-- ############################## ObjectIndex 0xA0 (160) ############################## -->
|-
! colspan="5" |ObjectIndex 0xA0 (160)


|-
| X
| blabla
| Hier kommen dann andere Module hin


|-
! colspan="3" |

<!-- ############################## ObjectIndex 0xA4 (164) ############################## -->
|-
! colspan="5" |ObjectIndex 0xA4 (164)

|-
| 2
| handleType
| Lese EVG DeviceType

|-
| 3
| handleScan
| Scanne den Dali Bus

|-
| 4
| handleAssign
| Gebe einem EVG eine Kurzadresse

|-
| 5
| handleAddress
| Gebe unadressierten EVGs automatisch eine Kurzadresse

|-
| 10
| handleEvgWrite
| Schreibe Einstellungen in das EVG

|-
| 11
| handleEvgRead
| Lese Einstellungen aus dem EVG

|}