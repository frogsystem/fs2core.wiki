Das Frogsystem 2.alix6b ist ein kleines Bug Fix-Release für die vorherige Version.

## Download
* [Frogsystem 2.alix6b [1.357 KB]](http://dl.frogsystem.de/frogsystem2.alix6b.zip)  
MD5: fdb0f39ec08d4f52cb8d020691d0eaa0  
SHA1: 86638eacb0f4d7cd48f1ebfd5772e49eb26157e0

### Installation und Update von v2.alix6
Einfach den Ordner /fs2installer aus dem Archiv auf deinen Webspace hochladen und die entsprechende URL aufrufen. Eine ausführlichere Anleitung, auch für die halbautomatische Installation, findest du in der Datei readme.txt

### Update von 2.alix5
Das Update mit dem Assistenten durchführen. Im Frogsystem gibt es ab Version 2.alix6 ein neues System für die Inhaltsbilder. Dazu müssen einmalig alle alten Bilder importiert werden.
Rufe im Admin-CP den Menü-Punkt "Inhalt->Inhaltsbilder->importieren" auf. Hier alle (benötigten) Bilder auswählen und dann die Auswahl importieren. Achtung: Je nach Menge der Inhaltsbilder kann das eine Weile dauern. Bei sehr vielen Bildern, sollten evtl. nicht alle auf einmal importiert werden.

### Voraussetzungen
* PHP 5.1.0 und höher
* MySQL Datenbank ab Version 4

### Lizenz
Das Frogsystem 2.alix6b wird unter der Creative Commons Lizenz "Namensnennung-Weitergabe unter gleichen Bedingungen 3.0 Deutschland" veröffentlicht.
* Zusammenfassung der Lizenzbedingung in allgemein verständlicher Sprache: http://creativecommons.org/licenses/by-sa/3.0/de/
* vollständiger Lizenztext: http://creativecommons.org/licenses/by-sa/3.0/de/legalcode

Der vollständige und gültige Lizenzvertrag zur Nutzung der Software befindet sich in der Datei "lizenz.txt". Mit dem Beginn einer Installation bzw. eines Updates der Software, sowie der Nutzung oder Weitergabe
der Software an Dritte, gilt der Lizenzvertrag als gelesen, verstanden und angenommen. 

## Changelog
**Bug-Fixes**
* Improved Social Meta Tags Applet
* Fixed Bug with SEO URL redirects (possible infinite loop)
* New namespace compatible autoloader
* Fix for broken Downloads
* Fix for StringCutter edge cases
* Updated YouTube embed code
* Fixed bug with Content Image file endings
* Fix for Hash URLs
* Some fixes for the request new password feature
