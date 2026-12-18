- KeyTween akzeptiert bei MDA-Aufträgen ein leeres Animate-Startfenster. Vor dem ersten Ebenentransfer prüft es, ob die richtige Szene im vorgesehenen Dokument aktiv ist.
- Für den Start aus dem MDA Creator unterstützt KeyTween eine gezielte Anfrage an das Animate-Panel. Die Verbindung wird für beide Panels und das aktuelle Projekt geprüft. Das AE-Panel führt beim Start von After Effects weiterhin keine Host-Skripte aus.
- Die beiden Panels melden den Fortschritt von Prüfungen, Ebenentransfers und Speichervorgängen an das Protokoll im Export-Tab.
- KeyTween öffnet für jede FLA die zugehörige Komposition in After Effects. Bei doppelt vergebenen Namen oder einem Wechsel der Komposition vor dem Transfer stoppt die Aktion.
- Das Animate-Panel liest für «Set Frame to Playhead» den Frame der aktuellen Hauptzeitleiste mit 30 fps. Der separate JPEG-Export verwendet die gespeicherten FLAs und lässt HTML, JavaScript und Bilder unverändert.
- Beim Veröffentlichen übernimmt Animate die HTML-Einstellungen des MDA-Projekts. KeyTween prüft das geladene Veröffentlichungsprofil vor dem Export.

Grafik Toolbelt 0.9.5 installieren und beide Panels bei geschlossenen Adobe-Programmen aktualisieren. Eigenständige Transfers behalten ihre bisherigen Zieleinstellungen. Die praktische Prüfung mit echten Adobe-Anwendungen steht noch aus.

<!-- keytween-source revision=4d56e1718480ddd2e7fd9a5d9ceb3bd6026d87ce -->
