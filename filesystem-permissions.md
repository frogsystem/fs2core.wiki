Das Frogsystem 2 benötigt zur Installation und insbesondere zum vollständigen Betrieb, Zugriffsberechtigungen für bestimmte Dateien. Das bedeutet in der Regel, das der Benutzer, unter welchem der Server ausgeführt wird diese Rechte besitzen muss.

Für die meisten Dateien und Ordner ist lediglich Lesender-Zugriff erforderlich. Für einige Dateien und Ordner müssen aber auch Schreib-Rechte vorhanden sein. Die Datei mit den Zugangsdaten zur Datenbank wiederum, muss unbedingt vor unbefugten Zugriffen von außen geschützt werden.

## Dateien und Ordner mit Schreibzugriff 
  * /styles (sowie alle Unterordner und Dateien)
  * /upload
  * /media/content
  * /media/group-images
  * /media/user-images
  * /images/cat
  * /images/downloads
  * /images/partner
  * /images/press
  * /images/screenshots
  * /images/shop
  * /images/smilies
  * /images/wallpaper


## Linux, Max, Unix & Co 
  * siehe auch http://de.wikipedia.org/wiki/Unix-Dateirechte

Je nach Serverkonfiguration müssen die Dateiberechtigungen unterschiedlich gesetzt werden.

Ist der Server-Benutzer auch der Datei-Eigentümer, sind normalerweise keine Änderungen nötig, da der Eigentümer i.d.R. Schreib-Rechte besitzt. Dies Konfiguration ist aber selten der Fall. **Übliche Modes:** 644 //(Dateien)//, 755 //(Ordner)//


Häufiger anzutreffen ist eine Variante, in der Server-Benutzer der Eigentümer-Gruppe der Datei angehört. Auch hier ist meistens keine Anpassung nötig. Jedenfalls muss der Gruppe das Schreiben erlaubt sein. **Übliche Modes:** 644 //(Dateien)//, 755 //(Ordner)//


Die Datei mit der Datenbankverbindung kann mit diesen beiden Konfiguration geschützt werden. Hier ist der Mode auf //640// zu setzen.


Der letzte Fall ist, das der Server-Benutzer auch nicht zur Eigentümer-Gruppe gehört. In diesem Fall muss allen anderen Benutzern das Schreiben erlaubt sein. **Übliche Modes:** 777 //(Dateien & Ordner)// 

Die Datenbankverbindungs-Datei ist aber für alle zugänglich. Daher sollte diese anderweitig gesichert werden. Sie kann beispielsweise im sicheren Verzeichnis des Webspaces abgelegt werden (falls vorhanden).


## Windows 
Die entsprechenden Dateiberechtigungen müssen normalerweise für den Benutzer vorhanden sein, unter welchem der Server ausgeführt wird. Ansonsten ist das Server-Handbuch zu rate zu ziehen.
