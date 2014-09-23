Globale Variablen enthalten festgelegte Werte, die an verschiedenen Stellen im Frogsystem 2 benötigt werden.

Diese Werte sind aber keine Konstanten, sondern werden bei jedem Seitenaufruf, abhängig von der aufgerufenen Seite, dem aktiven Style oder der Uhrzeit variabel belegt.

***

**Syntax**
  * ''$VAR(*)''

***

**Vorkommen**

Globale Variablen können überall verwendet werden, außer in [[user-content|Benutzerinhalten]].

***

**Auflistung**

Folgende Globale Variablen sind in Version 2.alix6 mit Werten belegt:
  - $VAR(**url**) => URL zur Installation (Config-Wert)
  - $VAR(**style_url**) => URL zum Ordner des aktiven Styles
  - $VAR(**style_images**) => URL zum Bilder-Ordner des aktiven Styles
  - $VAR(**style_icons**) => URL zum Icon-Ordner des aktiven Styles
  - $VAR(**page_title**) => Seitentitel (Config-Wert)
  - $VAR(**page_dyn_title**) => Dynamischer Seitentitel (Config-Wert)
  - $VAR(**date**) => Datum (formatiert nach Config-Wert)
  - $VAR(**time**) => Zeit (formatiert nach Config-Wert)
  - $VAR(**date_time**) => Datum und Zeit (formatiert nach Config-Wert)

***

**Eigenschaften**

  * [[namespaces|Namensraum]]-Gruppe „Funktionen“
