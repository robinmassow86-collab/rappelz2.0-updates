# Runenbund – Updates

Öffentliches Update-Verzeichnis für den Runenbund-Launcher (ohne GitHub Actions, ohne Releases).

- `version.json` – aktuelle Spielversion, Patchnotes, minimale Launcher-Version
- `manifest.json` – alle Spieldateien mit Größe, SHA-256 und Download-Link(s)
- `files/v<version>/` – die Spieldateien; Dateien über 45 MB als Teile `.000`, `.001`, …
  (der Launcher setzt sie zusammen und prüft die Prüfsumme)
- `launcher/RunenbundLauncher.zip` – aktueller Launcher

## Spielen
1. [RunenbundLauncher.zip](https://raw.githubusercontent.com/robinmassow86-collab/rappelz2.0-updates/main/launcher/RunenbundLauncher.zip) laden und entpacken.
2. In einen eigenen Ordner legen (z. B. `Dokumente\Runenbund`) und `RunenbundLauncher.exe` starten.
3. Der Launcher lädt das Spiel nach `game\` und hält es automatisch aktuell.

Koop: Der Host gibt UDP-Port **24565** im Router frei und nennt seine IP.
