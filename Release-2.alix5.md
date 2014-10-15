Viel Zeit ist inzwischen seit dem letzten Release ins Land gegangen... Deswegen freuen wir uns umso mehr euch endlich die neue Version Alix5 präsentieren zu können! Die größten Änderungen in dieser Version, sind das neue dateibasierte Style-System und die globale Suchfunktion. Außerdem wird das Frogsystem 2 ab sofort mit dem neuen Standard-Style "Lightfrog" ausgeliefert.

## Download
* [Installationspaket [958 KB]](http://dl.frogsystem.de/frogsystem2.alix5_install.zip)  
MD5: 45eb5cf47f10c95b85fb9fd28d863b57
* [Updatepaket [839 KB]](http://dl.frogsystem.de/frogsystem2.alix5_update.zip)  
MD5: 7640d177b55594cca03a1656a2995cd9

### Installation
Bitte die Installations- bzw. Updatehinweise beachten und den Anweisungen im Wizard folgen.

### Voraussetzungen
* PHP 5.0.0 und höher
* MySQL Datenbank ab Version 3

### Lizenz
Beide Versionen des Frogsystem 2.alix4 werden unter der Creative Commons Lizenz "Namensnennung-Weitergabe unter gleichen Bedingungen 3.0 Deutschland" veröffentlicht.
* Zusammenfassung der Lizenzbedingung in allgemein verständlicher Sprache: http://creativecommons.org/licenses/by-sa/3.0/de/
* vollständiger Lizenztext: url=http://creativecommons.org/licenses/by-sa/2.0/de/legalcode
Die vollständigen Lizenzinformationen des Frogsystem2.alix4 sind in den einzelnen Paketen enthalten.

## Changelog
**Features**
* Neues Style- und Template-System, das auf Dateien basiert
* Neuer Default-Style „Light Frog“
* Neuer HTML-Template-Editor mit Syntaxhervorhebung
* Neues CSS-Datei System, das beliebig viele CSS-Dateien pro Style erlaubt und das bisherige System ersetzt
* Neues Javascript-Datei System, das beliebig viele Javascript-Dateien pro Style erlaubt und das bisherige System ersetzt
* Neues Navigations-Template-System, das beliebig viele Navigations-Templates pro Style erlaubt und das bisher verwendete Template "main_menu" ersetzt
* Änderung der Syntax für Template-Definitionen (Template-Tags) von {*} zu {..*..} um bessere Kompatibilität mit Javascript zu gewährleisten
* Die erweiterten Kontaktinformationen im User-Profil (Messenger, Homepage) sind nun vollständig implementiert
* Weitere zusätzliche Informationen im User-Profil (Teamstatus, Gruppenmitgliedschaft, Benutzer-Rang)
* Automatische Weiterleitung (sog. "Refresh") nach Formulareingaben
* Ausgabe einer Fehlermeldung nach Anmeldung mit falschen Benutzerdaten
* Titel von Artikeln und News können im Browser-Seitentitel angezeigt werden
* Mehrere News können nun gleichzeitig gelöscht werden
* Das doppelte Absenden von Kommentaren wird nun verhindert (Weiterleitungs-Seite und Überprüfung auf Duplikate)
* Mehrere Kommentare können nun gleichzeitig gelöscht werden
* Applets werden eingeführt, dafür entfallen die sog. Echten Includes
* Globale Variablen werden eingeführt
* Schnipsel werden eingeführt, dafür entfallen die Seitenvariablen
* Neues flexibleres Text-System, dass v.a. beim Erstellen von AddOns das Arbeiten erleichtert (nicht vollständig implementiert, beide System laufen erstmal parallel)
* Das Captcha kann jetzt vollständig individualisiert werden
* Verwaltung für das Alias-System wurde hinzugefügt
* Erweiterung der Rechte-Verwaltung um Sub-Rechte
* Seitensuche für News, Artikel und Downloads mit einem Suchindex
* Mehr Standard-Größen im Wallpaper-System als Schnellauswahl

**Bug Foxes**
* Download-Kategorien mit gleichem Namen können jetzt direkt angelegt werden (ohne Umweg über nachträgliches Umbenennen)
* Im Auswahl-Filter der Downloads werden die Kategorien jetzt wie ebenfalls in der Sub-Kategorie-Struktur angezeigt
* Beim Bearbeiten von News-Links wird das Link-Ziel jetzt übernommen
* Die Statistik der Interaktiv-Startseite zeigt nun korrekte Daten
* Das De-/Aktivieren der Ankündigung funktioniert nun korrekt
* Fehler behoben, der unter bestimmten Umständen bei der Style-Ermittlung auftrat
* Fehlerhafte Darstellungen in der Shop-Verwaltung wurden behoben


## Änderungen am Style-System

Auf Grund der umfangreichen Änderungen am Style-System ist es nur bedingt möglich die Styles automatisch auf den Standard der aktuellen Version zu konvertieren. Diese Option wird während des Updates aber dennoch angeboten, um dem Webmaster einen Teil der Arbeit abzunehmen. Es wird dabei allerdings, je nach Style-Daten, sehr wahrscheinlich zu fehlerhaften Umwandlungen kommen, so dass Teile des Styles manuell überarbeiten oder neu erstellt müssen.

Da die originalen Template-Daten nach dem Update nicht mehr zur Verfügung stehen werden, gibt es ebenfalls die Möglichkeit die HTML-Daten der einzelnen Styles im Original zu exportieren. Exportierte Styles dienen nur Sicherung und können später nicht mehr importiert werden. (Dazu ist die Konvertierungsfuntkion da!)

Aus diesen Gründen sollten alle Styles exportiert werden, auch wenn eine Konvertierung durchgeführt wird! Die Originaldaten der Styles werden im Laufe des Updates unwiderruflich gelöscht!

Darüber hinaus wurden bei den meisten Formularen die Voraussetzungen für eine korrekte Bearbeitung durch das Skript geändert. Daher müssen alle Formulare manuell auf diese Änderungen hin überprüft werden.