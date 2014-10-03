
Syntax für das neue Player-Feature:

    Code: Alles auswählen
        [player=BREITE,HÖHE]MULTI[/player]


        =BREITE,HÖHE ist
            optional und
            eine Angabe von zwei durch ein Komma getrennte Zahlenwerten für die Breite und Höhe des Players in Pixeln.
            Das Fehlen eines Wertes führt zu einer fehlerhaften Anzeige des Players. (Die Höhe wird automatisch auf 0 Pixel gesetzt.)
        MULTI ist
            verpflichtend und
            entweder die ID eines Videos aus unserer Player-Datenbank
            oder eine Angabe von URL|TITEL.
                URL ist
                    verpflichtend und
                    die URL zu einer gültigen Video-Datei (im FLV-Format).
                |TITEL ist
                    optional und
                    der gewünschte Titel des Videos.