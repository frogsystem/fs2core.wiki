Im Frogsystem 2 können unter Styles=>Style=>CSS für jeden Style verschiedene CSS-Dateien angelegt werden. Die Benennung der Dateien nach bestimmten speziellen Dateinamen ermöglichen einige besondere Features.

## import.css 

Prinzipiell werden automatisch alle CSS-Dateien in die Seite eingebunden. Wird allerdings eine Datei //import.css// benannt, so wird im HTML-Kopf nur auf diese eine Datei verwiesen. Sie müssen sich daher selbst darum kümmern, dass in dieser CSS-Datei auf alle erforderlichen Dateien verwiesen wird. Dies gilt allerdings nicht für CSS-Dateien mit speziellen Dateinamen.

**Warum?**
  * Schlankere HTML-Definitionen
  * Möglichkeit spezielle CSS-Datien für verschiedene Ausgabemedien zu definieren

## noscript.css (ab 2.alix5b) 

Dieses Stylesheet wird nur eingebunden, wenn der Besucher Javascript deaktiviert hat.

**Warum?**
  * Möglichkeit auf deaktiviertes Javascript zu reagieren.

## go_URL.css (ab 2.alix5b) 

Wird ein Stylesheet mit //go_// am Anfang des Dateinamens gespeichert, so wird die CSS-Datei nur eingebunden, wenn die entsprechende Unterseite, also ?go=URL, aufgerufen wird. Aliase werden dabei zuerst aufgelöst.

**Warum?**
  * Angepasste Stylesheets für bestimmte Unterseiten
  * Schlankeres CSS auf der Hauptseite