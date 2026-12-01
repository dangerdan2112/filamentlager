# Filamentlager

Eine kleine Web-App für dein 3D-Druck-Lager: Filament, Harz, Düsen, Druckplatten, Ersatzteile, Kleber und Bestellungen. Sie läuft komplett im Browser und lässt sich auf iPhone, iPad und PC wie eine App auf den Home-Bildschirm legen.

## 1. Auf GitHub hochladen (einmalig, am besten am PC)

1. Bei [github.com](https://github.com) anmelden, oben rechts auf **+** und dann **New repository** klicken.
2. Als Namen `filamentlager` eintragen, **Public** auswählen und auf **Create repository** klicken.
3. Auf der neuen Seite auf den Link **uploading an existing file** klicken.
4. Alle Dateien aus diesem Ordner in das Fenster ziehen: `index.html`, `manifest.webmanifest`, `sw.js`, die vier `.png`-Dateien und diese `README.md`.
   Wichtig: Die ZIP-Datei vorher entpacken. Die Datei mit deinen Daten (`filamentlager-daten-aus-claude.json`) **nicht** hochladen, die ist nur für den Import gedacht.
5. Unten auf **Commit changes** klicken.
6. Oben auf **Settings** gehen, dann links auf **Pages**. Bei **Branch** `main` und `/ (root)` auswählen und auf **Save** klicken.
7. Nach ein bis zwei Minuten erscheint oben auf der Pages-Seite der Link, zum Beispiel `https://DEIN-NAME.github.io/filamentlager/`.

GitHub Pages ist bei kostenlosen Konten nur für öffentliche Repositorys verfügbar. Öffentlich ist dabei nur der Programmcode. Deine Lagerdaten liegen nicht im Repository.

## 2. Auf den Home-Bildschirm legen

- **iPhone und iPad:** Den Link in **Safari** öffnen, auf **Teilen** tippen und dann auf **Zum Home-Bildschirm**.
- **PC (Chrome oder Edge):** Den Link öffnen und in der Adressleiste auf das Symbol **App installieren** klicken.

Danach startet die App ohne Browserleiste und funktioniert auch ohne Internet.

## 3. Deine bisherigen Daten übernehmen

In der App oben auf das **Zahnrad** tippen, dann auf **Daten importieren** und die Datei `filamentlager-daten-aus-claude.json` auswählen.
Mach das nur auf einem Gerät. Wenn der Abgleich (Punkt 4) eingerichtet ist, kommen die Daten automatisch auf die anderen Geräte.

## 4. Abgleich zwischen Handy, iPad und PC (optional)

Ohne Abgleich speichert jedes Gerät seine eigenen Daten. Damit alle Geräte dasselbe Lager zeigen:

1. Auf [github.com/settings/tokens](https://github.com/settings/tokens) gehen, dann **Generate new token** und **Generate new token (classic)** wählen.
2. Einen Namen eingeben, zum Beispiel `Filamentlager`. Bei **Expiration** eine Laufzeit wählen und nur den Haken bei **gist** setzen.
3. Auf **Generate token** klicken und den Token kopieren. Er beginnt mit `ghp_` und wird nur einmal angezeigt.
4. In der App: **Zahnrad**, dann Token bei **GitHub-Token** einfügen und auf **Verbinden** tippen.
5. Das auf jedem Gerät einmal machen, mit demselben Token.

Die App legt in deinem GitHub-Konto einen geheimen Gist mit dem Namen `filamentlager.json` an und gleicht ihn automatisch ab. Geheim bedeutet: Er ist nicht auffindbar, aber wer den genauen Link kennt, kann ihn lesen. Der Token bleibt nur auf dem jeweiligen Gerät gespeichert. Wenn der Token abläuft, erzeugst du einfach einen neuen und trägst ihn ein.

## 5. Bestellungen per Screenshot einbuchen

Tippe auf **Einbuchen** und wähle einen oder mehrere Screenshots der Bestellbestätigung oder Rechnung. Die App erkennt Shop, Datum, Versand, Gesamtbetrag und die einzelnen Positionen mit Material, Farbe, Menge und Preis. Mehrfachpacks wie „4er Pack“ werden in einzelne Rollen aufgeteilt. Vorhandene Artikel werden aufgestockt. Du prüfst die Liste kurz und buchst alles mit einem Tipp ein.

- **Kostenlos (Standard):** Die Texterkennung läuft direkt auf deinem Gerät. Beim ersten Mal lädt sie etwa 5 MB, danach funktioniert sie auch offline. Sie ist nicht perfekt, kontrolliere vor allem Preise, Mengen und Farben. Unter „Erkannten Text anzeigen“ siehst du, was gelesen wurde.
- **Genauer (optional):** Mit einem API-Schlüssel von [console.anthropic.com](https://console.anthropic.com) liest Claude die Screenshots aus. Schlüssel im Zahnrad-Menü eintragen. Eine Bestellung kostet meist wenige Cent, getrennt von einem Claude-Abo.

## 6. Verbrauch aus der Druckdatei abbuchen

Tippe auf das **Ebenen-Symbol** (oder im Tab **Verbrauch** auf **Druck abbuchen**) und öffne die Druckdatei aus dem Slicer. Am PC kannst du die Datei auch einfach ins Fenster ziehen.

- **Bambu Studio:** nach dem Slicen das Projekt speichern (.3mf) oder die geslicte Plattendatei (.gcode.3mf) exportieren.
- **Anycubic Slicer, Orca, PrusaSlicer, Cura:** die exportierte .gcode-Datei.

Die App liest aus, wie viel Gramm von jeder Farbe gebraucht werden, schlägt die passende Rolle vor (nach Material und Farbe), zeigt den Rest danach und die Kosten des Drucks. Bei mehreren Druckplatten wählst du die Platte. Bei einem abgebrochenen Druck trägst du ein, wie viel Prozent fertig wurden. Alle Drucke mit Gramm und Kosten stehen im Tab **Verbrauch**.

## Neue Version einspielen

Die neue `index.html` im Repository über **Add file** und dann **Upload files** hochladen, damit wird die alte ersetzt. Die App lädt die neue Version beim nächsten Start automatisch, solange Internet da ist.
