Die Datums-Funktion **$DATE** bietet eine einfache Möglichkeit das aktuelle, oder ein beliebiges anderes Datum, formatiert darzustellen.

Wenn das jeweilige Template es unterstützt, kann so die Datums-Formatierung unabhängig von einer Konfiguration erzeugt werden.

***

## Syntax
  * ''$DATE(//string//)''
  * => wobei //string// eine [[http://www.php.net/manual/de/function.date.php|date()]]-kompatible Zeichenkette ist

  * ''$DATE(//string// [//timestamp//])''
  * => wobei //timestamp// ein beliebiger [[http://www.php.net/manual/de/function.time.php|UNIX-Zeitstempel]] ist

***

## Beispiele
  * ''$DATE(D, d.m.Y)''
  * => Mon, 06.05.2013 (wenn heute der 06.05.2013 wäre)

  * ''$DATE(Y-m-d H:i [946706400])''
  * => 2000-01-01 00:00 (da der Zeitstempel 946706400 für eben diesen Zeitpunkt steht)

***

## Vorkommen

Die Datums-Funktion kann überall verwendet werden, außer in [[user-content|Benutzerinhalten]].

***

## Eigenschaften

  * [[namespaces|Namensraum]]-Gruppe „Funktionen“

***

## Versionsgeschichte

  * ab 2.alix6
