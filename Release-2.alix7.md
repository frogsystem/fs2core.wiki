Das Frogsystem 2.alix7 macht das FS2 Multiclient fähig. Das Update enthält daher vor allem größere Umstrukturierungen unter der Haube, aber auch einige kleinere neue Features.

## Download
* [Frogsystem 2.alix7 [1.214 KB]](https://github.com/mrgrain/Frogsystem-2/releases/download/v2.0.0-alix7/frogsystem2.alix7.zip)  
MD5: bd7bf2ddc5f6c96399605cbfa50d7144  
SHA1: 3eff0f1873feca211fafafd971e329260b5c8123

### Installation und Update von v2.alix6(b)
Einfach den Ordner /fs2installer aus dem Archiv auf deinen Webspace hochladen und die entsprechende URL aufrufen. Eine ausführlichere Anleitung, auch für die halbautomatische Installation, findest du in der Datei readme.txt

### Update von v2.alix5
Das Update mit dem Assistenten durchführen. Im Frogsystem gibt es ab Version 2.alix6 ein neues System für die Inhaltsbilder. Dazu müssen einmalig alle alten Bilder importiert werden.
Rufe im Admin-CP den Menü-Punkt "Inhalt->Inhaltsbilder->importieren" auf. Hier alle (benötigten) Bilder auswählen und dann die Auswahl importieren. Achtung: Je nach Menge der Inhaltsbilder kann das eine Weile dauern. Bei sehr vielen Bildern, sollten evtl. nicht alle auf einmal importiert werden.

### Voraussetzungen
* PHP 5.3.0 und höher
* MySQL Datenbank ab Version 5

### Lizenz
Das Frogsystem 2.alix7 wird unter der Creative Commons Lizenz "Namensnennung-Weitergabe unter gleichen Bedingungen 3.0 Deutschland" veröffentlicht.
* Zusammenfassung der Lizenzbedingung in allgemein verständlicher Sprache: http://creativecommons.org/licenses/by-sa/3.0/de/
* vollständiger Lizenztext: http://creativecommons.org/licenses/by-sa/3.0/de/legalcode

Der vollständige und gültige Lizenzvertrag zur Nutzung der Software befindet sich in der Datei "lizenz.txt". Mit dem Beginn einer Installation bzw. eines Updates der Software, sowie der Nutzung oder Weitergabe
der Software an Dritte, gilt der Lizenzvertrag als gelesen, verstanden und angenommen. 

## Changelog
**Features**
* Das Frogsystem 2 ist jetzt Multiclient fähig, d.h. eine Quellinstallation kann für mehrere Satelliten-Seiten genutzt werden
* Styleauswahl erlaubt den Besuchern den Webseiten-Style selbst zu wählen
* Benutzeroberfläche für das Social Meta Tags Plugin
* Neue Version für den HTML-Editor (Codemirror 4)
* Der HTML-Editor verfügt jetzt über einen Vollbild-Modus, Undo-/Redo-Buttons, zuschaltbare automatische Zeilenumbrüche und über eine verbesserte Darstellung des Original-Templates
* Feeds, Bildbetrachter, Captcha und Videoplayer sind unter neuen URLs erreichbar
* Styles können ab sofort CSS- und JS-Dateien enthalten, die nicht über die Weboberfläche bearbeitbar sind (gedacht für Bibliotheken)
* jQuery ist nicht mehr Bestandteil des Cores und muss ab sofort vom jeweiligen Style mitgeliefert werden
* Neues Config-System erlaubt unterschiedliche Konfigurationen für verschiedene Umgebungen (dev, stage, production, etc.)
* Alle vom Benutzer veränderbaren (Medien-)Dateien liegen jetzt im Ordner 'media'
* Keine Unterstützung mehr für PHP < 5.3.0

**Bug-Fixes**
* Einige Sprachtexte wurden ergänzt und korrigiert
* jQuery aktualisiert 

**Sicherheit**
* Config-Dateien (mit sensiblen Zugangsdaten) können jetzt an einem sicheren Ort auf dem Webserver gespeichert werden
