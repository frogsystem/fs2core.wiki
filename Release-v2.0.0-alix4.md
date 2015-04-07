Drei Monate sind seit Alix3 vergangen und schon kommt Alix4 zu euch! Der Schwerpunkt lag v.a. auf einer verbesserten User/Rechte-Verwaltung und dem neuen Video-Player-Feature.
Viel Spaß damit!

## Download
* [Installationspaket (vom 01.01.09) [605 KB]](http://dl.frogsystem.de/frogsystem2.alix4_install_20090101.zip)  
MD5: 0001aefe792e02230202bf20025973e4
* [Updatepaket (vom 01.01.09) [436 KB]](http://dl.frogsystem.de/frogsystem2.alix4_update_20090101.zip)  
MD5: be069ae171e2aa9418d81a6140aa5a9a
* [Bug-Fix-Paket (für die vorherige, fehlerhafte Veröffentlichung) [29 KB]](http://dl.frogsystem.de/frogsystem2.alix4_bugfix_20090101.zip)  
MD5: 89c96eaafaac4afef7989b953df81200

### Installation
Die Änderungen des Bug-Fix-Paket sind in den hier verfügbaren Installations- und Updatepaketen enthalten.
Zur Unterscheidung tragen diese die Erweiterung "_20090101" im Namen und beinhalten die Datei "update_20090101.txt".
Bitte unbedingt die Installations- bzw. Updatehinweise beachten, und gefälligst auch im Wizard alle Texte durchlesen! ;)

Zur Installation der Bug-Fixes, einfach die Ordnerstruktur auf den Server laden. Evtl. modifizierte Dateien sind vorher zu sichern und anschließend anzupassen.

### Voraussetzungen
* PHP 4.3.0
* MySQL Datenbank ab Version 3

### Lizenz
Beide Versionen des Frogsystem 2.alix4 werden unter der Creative Commons Lizenz "Namensnennung-Weitergabe unter gleichen Bedingungen 3.0 Deutschland" veröffentlicht.
* Zusammenfassung der Lizenzbedingung in allgemein verständlicher Sprache: http://creativecommons.org/licenses/by-sa/3.0/de/
* vollständiger Lizenztext: url=http://creativecommons.org/licenses/by-sa/2.0/de/legalcode
Die vollständigen Lizenzinformationen des Frogsystem2.alix4 sind in den einzelnen Paketen enthalten.

## Changelog
**Features**
* **Der Support des Community Map Features wurde mit dieser Version eingestellt.**
* Modular aufgebautes Admin-CP (interessant für AddOns, die jetzt leichter integriert werden können)
* Menü-Startseiten, die einen schnellen Überblick über die einzelnen Navigations-Menüs geben
* Erweiterte Kontaktinformationen im User-Profil (Messenger, Homepage), noch nicht vollständig implementiert
* Aufteilung der bisherigen Administratoren in einen Super-Administrator, Administratoren (mit allen Rechten) und normalen Mitarbeitern
* Mitarbeiter-Gruppen, inkl. Rechtevergabe, Hervorhebungen und Gruppensymbolen
* Verbesserung der Benutzer-Seiten im Admin-CP, unter Einbeziehung der neuen Features
* Flash-Videoplayer zur Wiedergabe eigener Videos
* Video Datenbank mit Einbindung eigener Videos, vereinfachter Einbindung von YouTube- und MyVideo-Videos, und HTML-Einbindung anderer externer Videos
* Bei den Templates werden jetzt standardmäßig die Templates das aktiven Designs zur Bearbeitung geladen
* News können jetzt unveröffentlicht gespeichert werden
* Das Kommentarsystem kann nun für einzelne News deaktiviert werden
* Kommentare können ab sofort auch für einen bestimmten Benutzer-Status freigeschaltet werden
* Bei der Ansicht der News/Artikel in der Bearbeiten-Liste kann jetzt zwischen drei Darstellungsarten gewählt werden
* Die Zahl der pro Seite dargestellten News/Artikel in der Bearbeiten-Liste kann jetzt frei festgelegt werden
* Im Newsarchiv können die News eines Monats oder zu einem Stichwort ab sofort auch über GET-Variablen aufgerufen werden (ermöglicht z.B. das Aufrufen der Suche von anderen Seiten aus)
* Headlines können jetzt auf eine maximale Zeichenzahl beschränkt werden
* Einige Konfigurationsmöglichkeiten wurden sinnvoller auf die verschiedenen Konfigurationsseiten verteilt
* Anführungszeichen im Seitentitel und in den Meta-Daten der Seite werden ab sofort korrekt dargestellt
* Besucher werden jetzt noch konsequenter tageweise gezählt, d.h. ab 0 Uhr wird ein Besucher auch wieder als "neu" betrachtet
* E-Mails können nun auch im HTML-Format versendet werden
* Die 404 & 403 Fehlerseiten liefern jetzt auch einen entsprechenden HTML-Header

**Sicherheit-Updates**
* Einige wenige unsichere Datenbank-Abfragen wurden korrigiert

**Bug-Foxes**
* Ein Fehler in der Mitgliederliste wurde behoben, der bei der Sortierung nach Artikeln auftrat
* Die Sortier- und Filterfunktion der Bearbeiten-Liste von News/Artikeln funktioniert nun korrekt
* E-Mails bei der Registrierung oder einer Passwortänderung über das Admin-CP werden nun auch tatsächlich gesendet

**Bug Fix Paket**
* Fehler: Die Kategorie beim Bearbeiten von Artikeln wurde falsch angezeigt
* Feature: Nach dem Bearbeiten von Artikeln wird sofort wieder die Übersicht angezeigt
* Fehler: Die Kategorie beim Bearbeiten von News wurde falsch angezeigt
* Fehler: Nach dem Bearbeiten einer News hat der Anzeige-Filter nach der Kategorie der bearbeiteten News gefiltert
* Fehler: Das Benutzer-Profil konnte nicht geändert werden
* Fehler: Headlines wurden bei Eingabe von -1 fälschlicherweise um 1 Zeichen gekürzt
* Fehler: Die Feeds waren nicht valide (d.h. funktionierten nicht)
* Fehler: Downloads funktionierten nicht
* Fehler: Eine PHP-Warnung bzgl. der Session-Verwaltung wurde ausgegeben
* Fehler: 3 Rückgabe-Texte bzgl. der Änderung von Passwörtern wurden nicht ausgegeben


### Notwendige Template-Anpassungen
Bei einem Update auf Alix4 müssen keine Templates angepasst werden!