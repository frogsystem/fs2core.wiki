#Applets#
Das Frogsystem 2 bietet Ihnen mit den Applets eine einfache Möglichkeit kleinere PHP-Scripte in Ihre Seite zu integrieren. Es kann sich dabei um Scripte mit oder ohne eigener Ausgabe handeln.

***

**Syntax**
  * $APP(*.php)

Es können nur Applets verwendet werden, die über **System->Applets** zum Frogsystem 2 hinzugefügt wurden.

***

##Vorkommen##

Applets können überall verwendet werden, __außer__ in:
  * Applets
  * [[user-content|Benutzerinhalten]] (z.B. Kommentare)
  * [[snippets|Schnipseln]], die über ein Applet erzeugt wurden

***

##Inhalte##

In der Ausgabe von Applets sind neben normalem Text bzw. HTML auch folgende dynamische Inhalte erlaubt:
  * [[globalvars|Globale Variablen]]
  * [[nav-templates|Navigations-Templates]]
  * [[date-function|Datums-Funktionen]]
  * [[url-function|URL-Funktionen]]
  * Schnipsel
  * [[template-tags|Template-Definitionen]] (sofern diese vom Applet selbst ersetzt werden)

***

##Eigenschaften##

  * [[namespaces|Namensraum]]-Gruppe „Funktionen“
  * Dateien müssen sich im Ordner „[FS]/applets/“ befinden
  * De-/Aktivierung der einzelnen Applets möglich
  * De-/Aktivierung der Ausgabe möglich
Applets mit Ausgabe, können diese einfach darstellen (print, echo) oder den kompletten Inhalt am Ende des Scripts in der Variable **$template** ablegen.