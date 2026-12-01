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

## 5. Bestellungen per Screenshot auslesen (optional)

Das Auslesen erledigt Claude über die Anthropic-API. Dafür brauchst du einen eigenen API-Schlüssel. Er ist unabhängig von einem Claude-Abo und wird nach Verbrauch abgerechnet.

1. Auf [console.anthropic.com](https://console.anthropic.com) ein Konto anlegen und unter **Billing** etwas Guthaben aufladen.
2. Unter **API Keys** auf **Create Key** klicken und den Schlüssel kopieren. Er beginnt mit `sk-ant-`.
3. In der App: **Zahnrad**, dann den Schlüssel bei **API-Schlüssel** einfügen und auf **Schlüssel sichern** tippen.

Eine ausgelesene Bestellung kostet meist wenige Cent. Der Schlüssel bleibt nur auf dem jeweiligen Gerät gespeichert und wird nicht über GitHub abgeglichen.

## Neue Version einspielen

Die neue `index.html` im Repository über **Add file** und dann **Upload files** hochladen, damit wird die alte ersetzt. Die App lädt die neue Version beim nächsten Start automatisch, solange Internet da ist.
