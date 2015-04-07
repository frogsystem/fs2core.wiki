**Achtung: Diese Version ist veraltet und wird nicht mehr unterstützt.**

Nach knapp einem Jahr Entwicklungszeit, steht ab sofort die inzwischen dritte Veröffentlichung des Frogsystem 2 hier zum Download bereit.

## Download
* [Installations- und Updatepaket (mit Assistent) [761 KB]](http://dl.frogsystem.de/frogsystem2_alix3_wizard.zip)  
MD5: 074c6b46d54b19d6f69b113a0ab13beb
* [Installations- und Updatepaket (ohne Assistent) [694 KB]](http://dl.frogsystem.de/frogsystem2_alix3_withoutwizard.zip)  
MD5: 953fdde9c98b7e5346ddd0591f338350 

### Voraussetzungen:
* PHP 4.3.0
* PHP FTP-Extension (nur für den Wizard)
* MySQL Datenbank ab Version 3

### Lizenz
Beide Versionen des Frogsystem 2.alix3 werden unter der Creative Commons Lizenz "Namensnennung-Weitergabe unter gleichen Bedingungen 2.0 Deutschland" veröffentlicht.
* Zusammenfassung der Lizenzbedingung in allgemein verständlicher Sprache: http://creativecommons.org/licenses/by-sa/2.0/de/
* vollständiger Lizenztext: url=http://creativecommons.org/licenses/by-sa/2.0/de/legalcode

### Neue Features:
* Design- & Komfortverbesserungen bei den meisten Seiten aus den Registern „Allgemein“ und „Inhalt“
* Versions-Anzeige im Admin-CP
* Copyright-Hinweis hinzugefügt
* Kategorie-System für Artikel hinzugefügt
* Kategorie-System für News überarbeitet
* „Formular springen“ wird in Browsern mit der Gecko-Engine (Mozilla) unterbunden
* Userbilder lassen sich jetzt über das Admin-CP ändern und löschen
* Passwortänderung im Profil verlangt jetzt die Eingabe des alten Passworts
* Kommentare werden ab sofort mit der IP-Adresse des Benutzer gespeichert
* Bei der Template-Bearbeitung wurde ein „Speichern & Neuladen“-Button hinzugefügt
* Die Ankündigung muss ab sofort erst freigeschaltet werden, bevor sie angezeigt wird
* Besuche und Seitenaufrufe werden ab sofort nur noch auf der Hauptseite und nicht mehr im Admin-CP gezählt
* Zugriffe von der Seite selbst werden nicht mehr als Referrer gespeichert
* Die Funktion der Referrer-Anzeige im Admin-CP wurde erweitert
* Es ist jetzt möglich bei den Umfrage-Ergebnissen die Balken-Breite für 100% der Antworten selbst zu wählen
* Artikel können ab sofort auch über „?go=articles&id=XYZ“ aufgerufen werden
* Die Startseite kann jetzt selbst gewählt werden
* Die „Wer-ist-online?“ Anzeige kann ab sofort zwischen Gästen und angemeldeten Usern unterscheiden
* „[FS]/index.php“ wurde gründlich entrümpelt

### Sicherheits-Updates
* Passwörter werden ab sofort zusätzlich mit einem sog. Salt gesichert

### Bug-Foxes
Ja, genau: Käfer-Füchse. Immerhin wird hier auch ein Froschanlage verwendet, da kann man auch mal über Käfer-Fuchse stoplern!
* News mit fehlender Datumsangabe werden nicht mehr mit dem Datum 1.1.1970 gespeichert
* Das Presseberichtformular wird bei fehlenden Angaben nicht mehr gelöscht
* Die Seitennavigation der Mitgliederliste wird jetzt korrekt dargestellt
* Ein Fehler wurde behoben, der es ermöglichte größere Bilder als eigentlich erlaubt hochzuladen
* Es ist ab sofort möglich, mehr als einen „realen Include“ zu verwenden
* Das Anti-Spam-Captcha aktualisiert sich nun bei jedem Seitenaufruf
* Ein Fehler wurde beseitigt, der Hits unter bestimmten Umständen doppelt zählte
* Sonderzeichen in Passwörtern werden jetzt korrekt gespeichert, so dass der Login damit wieder möglich ist
* Die Artikelvorschau funktioniert nun

**Bitte unbedingt die Installations- bzw. Updatehinweise beachten, und gefälligst auch im Wizard alle Texte durchlesen!**


### Notwendige Template-Anpassungen
Folgende Templates müssen nach der Installation / dem Update angepasst werden. Dies ist eine inoffizielle Liste, die keinen Anspruch auf Vollständigkeit erhebt. Grundsätzlich sollten alle Templates selbständig auf Veränderungen überprüft werden.

**Allgemein**
* index.php: {copyright} einfügen 
* Ankündigung: {meldung} durch {announcement_text} ersetzen
* Statistik

**Artikel**
* Autor
* Body

**User**
* Profil editieren: an Original Template anpassen
* Registrieren: input-Felder der beiden Passworteingaben haben neue Namen (name=) erhalten ("newpwd" bzw. "wdhpwd", siehe auch Original Template)

**Umfragen**
* Ergebnis Zeile: %-Zeichen hinter {bar_width} entfernen


Wie auch bei den entsprechenden Installations- bzw. Updateschritten erwähnt, sollten nicht die links angegebenen Template-Tags als Vorlage dienen, sondern das jeweilige Original-Template.