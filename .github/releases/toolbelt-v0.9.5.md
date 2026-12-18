- Im MDA Creator funktionieren die FLA-Prüfung, der Klick auf einen Dateinamen und «Generate FLA’s» auch mit leerem Animate-Startfenster. Der MDA Creator wartet auf beide KeyTween-Panels und führt den gewählten Auftrag anschliessend einmal aus.
- Bei geschlossenem Animate-Panel kann ein mitgelieferter Animate-Befehl eine leere, ungespeicherte HTML5-Canvas-Arbeitsfläche öffnen. Sie bleibt als separater Tab offen. Die eigentliche Prüfung oder Übertragung verwendet immer die Projektdatei oder ein neues eigenes Dokument.
- Im Export-Tab stehen die beiden Verbindungsanzeigen und das gemeinsame Protokoll über den Aktionen.
- Beim Prüfen, Aktualisieren und Erstellen öffnet KeyTween die passende Komposition in After Effects nach Format und Sprache, zum Beispiel «300x600 FR».
- Die vier Spalten im Export zeigen FLAs, HTML, Fallbacks und ZIPs. «Set Frame to Playhead» übernimmt den aktuellen Frame der Hauptzeitleiste in Animate aus einem HTML5-Canvas-Dokument mit 30 fps. Die Auswahl gilt für das ganze Projekt. Bei kürzeren Bannern wird das letzte Bild verwendet.
- «export fallback’s» erzeugt aus den gespeicherten FLAs separate JPEGs mit der Endung «_f.jpg». Ein erster HTML-Export legt bei Bedarf ein Fallback an. Spätere HTML-Exporte behalten vorhandene Bilder. Banner-ZIPs enthalten kein Fallback.
- Die HTML-Einstellungen für Textur oder Spritesheet, Bittiefe, PNG-24 oder PNG-8, Auflösung und maximale Abmessungen werden im Projekt gespeichert und an Animate übergeben.

Grafik Toolbelt im Programme-Ordner ersetzen und bei geschlossenen Adobe-Programmen beide KeyTween-Panels auf dev.50 aktualisieren. Das passende AE-Projekt öffnen und speichern, KeyTween in After Effects öffnen und den Auftrag im MDA Creator starten. Falls Animate das Panel nicht einblendet, dort innerhalb einer Minute «Fenster → Erweiterungen → KeyTween» wählen. Der erste Klick bleibt währenddessen vorgemerkt.

Der Dev-Build ist ad hoc signiert und nicht notarisiert. Die praktische Prüfung mit echten Adobe-Anwendungen steht noch aus.

<!-- toolbelt-source revision=4d56e1718480ddd2e7fd9a5d9ceb3bd6026d87ce -->
<!-- toolbelt-release app-build=39 plugin-version=0.1.0-dev.50 -->
