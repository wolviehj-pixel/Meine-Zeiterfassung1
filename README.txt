# Meine Zeiterfassung – Android-Web-App

## Enthalten
- `index.html`: App
- `manifest.json`: Installations-Metadaten
- `sw.js`: Offline-Cache

## Regeln
- Sollzeit: 7:00 Stunden pro Montag bis Freitag
- Automatische unbezahlte Pause: 45 Minuten pro gespeicherten Tag
- Arbeitsbeginn und -ende flexibel
- Monatlicher und gesamter Gleitzeitsaldo wird fortlaufend berechnet
- Wochenenden haben standardmäßig 0:00 Sollzeit

## Auf GitHub Pages veröffentlichen
1. ZIP entpacken.
2. Alle drei Dateien in das Hauptverzeichnis deines GitHub-Repositories hochladen.
3. In GitHub unter Settings → Pages die Veröffentlichung aus dem Branch `main`, Ordner `/ (root)` aktivieren.
4. Die veröffentlichte HTTPS-Adresse auf dem Android-Handy in Chrome öffnen.
5. Menü ⋮ → „App installieren“ oder „Zum Startbildschirm hinzufügen“.

## Wichtig
Die Daten werden lokal im Browser auf diesem Gerät gespeichert. Mit „Datensicherung“ regelmäßig eine JSON-Datei exportieren. CSV exportiert die Buchungen für Excel.

Die Pause wird pauschal mit bis zu 45 Minuten pro gebuchtem Tag abgezogen. Für einen kürzeren Arbeitstag wird höchstens die tatsächlich erfasste Zeit abgezogen. Feiertage/Urlaub müssen manuell berücksichtigt werden (derzeit keine Feiertagsdatenbank).
