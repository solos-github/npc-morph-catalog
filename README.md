## Download & Installation

**Voraussetzung:** GWToolbox++ ist installiert und läuft mit Guild Wars.

1. **DLL herunterladen:** Lade `npc-morph-catalog.dll` von der Release-Seite herunter:https://github.com/solos-github/npc-morph-catalog/releases
    Nimm immer die Datei aus dem neuesten Release.
3. **Datei entsperren (falls nötig):** Rechtsklick auf die DLL → *Eigenschaften* → unten bei "Sicherheit" das Häkchen **Zulassen** setzen → *OK*. Sonst kann Windows das Laden blockieren.
4. **In den Plugin-Ordner legen:** Kopiere die DLL nach

   ```
   C:\Users\<Benutzername>\Documents\GWToolboxpp\<Computername>\plugins\
   ```

   (auf deutschem Windows heißt der Ordner "Dokumente", der Pfad ist derselbe.) Den Ordner `plugins` gibt es, sobald GWToolbox einmal gestartet wurde. Falls er fehlt, lege ihn an.
   Schneller Weg: In GWToolbox in den Einstellungen den Ordner öffnen oder `%USERPROFILE%\Documents\GWToolboxpp` in die Adressleiste des Explorers eingeben und zum Ordner mit dem Namen deines Rechners wechseln.
5. **Plugin aktivieren:** Starte Guild Wars (neu) und öffne die GWToolbox-Einstellungen(Settings). Im Bereich **Plugins** erscheint `npc-morph-catalog`. Aktiviere es dort. Mit dem Knopf *Refresh* wird die Liste neu eingelesen, falls du die DLL bei laufendem Spiel kopiert hast.
6. **Fertig:** `Strg` + Rechtsklick im Spiel öffnet das Radialmenü. Die Figurenauswahl findest du in den Plugin-Einstellungen.

**Aktualisieren:** Beende Guild Wars, ersetze die DLL im Plugin-Ordner durch die neue Version und starte das Spiel wieder. Deine Einstellungen und deine eigene Liste bleiben erhalten, sie liegen in eigenen Dateien. Neue Figuren kommen dagegen ohne Update der DLL über den globalen Katalog.

**Probleme beim Laden?**
- Meldung "Failed to load plugin": Meist blockiert der Virenscanner oder Windows Defender die DLL. Entsperren (Schritt 2) oder eine Ausnahme für den Plugin-Ordner hinzufügen.
- Das Plugin erscheint nicht in der Liste: Prüfen, ob die DLL wirklich direkt im Ordner `plugins` liegt (nicht in einem Unterordner) und ob sie zur installierten GWToolbox-Version passt.
- Die Meldung "YOU ARE USING PLUGINS" erscheint nur, wenn Guild Wars abstürzt, solange ein Plugin geladen ist. Es ist keine Fehlermeldung des Plugins selbst.



## Verwendung

**prinzipiell über die gwtoolbox einstellungen(settings) im Bereich Plugins**
- Ich habe ein Video hier hochgeladen, welches das denke ich ganz gut erklärt:
[https://studio.youtube.com/video/-H8e0g8yvl8/edit](https://youtu.be/-H8e0g8yvl8)
