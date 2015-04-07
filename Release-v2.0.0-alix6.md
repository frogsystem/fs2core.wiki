#Frogsystem 2.0.0-alix6

Mit dem Frogsystem 2.alix6 wurden einige weitreichende Änderungen im Hintergrund durchgeführt, die das System für die Zukunft besser aufstellen.

Die sichtbarsten Änderungen sind jedoch die neue Kommentarliste mit Spam-Erkennung, die Unterstützung für SEO-URLs, ein neuer Style im AdminCP und natürlich das neue Installations-Tool. 

## Download
* [Frogsystem 2.alix6 [1.317 KB]](http://dl.frogsystem.de/frogsystem2.alix6.zip)  
MD5: 54336110f4e19790eaba87ec6d14fe47  
SHA1: 0a076b4efcb7fabf10c2c0ab8fe5f49aa4fe18d9

### Installation
Einfach den Ordner /fs2installer aus dem Archiv auf deinen Webspace hochladen und die entsprechende URL aufrufen. Eine ausführlichere Anleitung, auch für die halbautomatische Installation, findest du in der Datei readme.txt

### Update
Nach einem Update müssen einmalig die Inhaltsbilder ein das neue System importiert werden. Rufe dazu im Admin-CP den Menüpunkt "Inhalt->Inhaltsbilder->importieren" auf. Hier dann alle (benötigten) Bilder auswählen und die Auswahl importieren. Achtung: Bei vielen Inhaltsbilder kann der Import eine Weile dauern, bei sehr vielen Bildern sollte nicht alle Bilder auf einmal importiert werden.

### Voraussetzungen
* PHP 5.1.0 und höher
* MySQL Datenbank ab Version 4

### Lizenz
Das Frogsystem 2.alix6 wird unter der Creative Commons Lizenz "Namensnennung-Weitergabe unter gleichen Bedingungen 3.0 Deutschland" veröffentlicht.
* Zusammenfassung der Lizenzbedingung in allgemein verständlicher Sprache: http://creativecommons.org/licenses/by-sa/3.0/de/
* vollständiger Lizenztext: http://creativecommons.org/licenses/by-sa/3.0/de/legalcode

Der vollständige und gültige Lizenzvertrag zur Nutzung der Software befindet sich in der Datei "lizenz.txt". Mit dem Beginn einer Installation bzw. eines Updates der Software, sowie der Nutzung oder Weitergabe
der Software an Dritte, gilt der Lizenzvertrag als gelesen, verstanden und angenommen. 

## Changelog
**Features**
* PHP 5.4 wird unterstützt
* SEO-URLs
* Verwendung kanonische URLs
* Neues Installations- & Update-Tool
* Bessere Feeds mit vielen Einstellungsmöglichkeiten (via Script)
* Applets können in Inhalten dargestellt werden (z.B. Umfrage innerhalb einer News)
* User: Passwort-Vergessen Funktion
* Downloads: Kommentar-System ist jetzt auch bei Downloads verfügbar
* Downloads: Applet für Top-Downloads
* Suche: Bessere Suchergebnisse
* Suche: Option zur Phonetische Suche
* FSCodes: [html] zur Verwendung von HTML in Inhalten
* FSCodes: [nohtml] fügt HTML-Code als normalen Text ein
* FSCodes: [nofscode] hinzugefügt, entspricht [noparse]
* FSCodes: [home] erzeugt interne Links entsprechen dem URL-Stil
* Style: Kleine Anpassungen am lightfrog-Style
* Style: CSS-Datei die ausschließlich bei deaktiviertem JavaScript eingebunden wird
* System: Neue bzw. erweiterte Template-Funktionen für Datum, URLs und Applets
* System: Überflüssige DB-Tabellen entfernt
* System: Rudimentäres System für Poor Men-Cronjobs
* System: Zeitzone für die Webseite kann/muss ausgewählt werden
* System: Konfigurierbarer Ladezeitpunkt für Applets
* Admin-CP: Verbesserter Style im Admin-CP
* Admin-CP: Colorpicker zur Farbauswahl (noch nicht überall)
* Admin-CP: stark erweiterte englische Übersetzung
* Admin-CP: viele kleine Arbeitserleichterungen
* News: Mehrere News/Kommentare gleichzeitig löschen
* News: Einfachere Verwaltung der Links (Javascript basiert)
* News: Filter/Suche nach Stichwort oder ID
* News: Autor wählbar durch Eingabe des Namens
* Kommentare: Liste mit lernender Spam-Erkennung
* Statistik: Referrer automatisch löschen
* User/Gruppen-Rechte: alle/keine-Auswahl
* Video-Player: Einstellung für Standardgröße
* Inhaltsbilder: Kategorien hinzugefügt
* Inhaltsbilder: Hinzufügen über Verzeichnis (z.B. FTP-Upload)
* MySQL: Tabellen-Wartung über Admin-CP

**Bug-Fixes**
* PHP-Fehlermeldungen deaktiviert
* sehr viele Notice- und Warning-Meldungen beseitigt
* jQuery aktualisiert
* Download-Mirrors werden wieder als Mirrors gespeichert

**Sicherheit**
* Besserer Schutz der Admin-Scripte
* neuer Datenbank-Treiber
* viele, viele Sicherheitslöcher gestopft
