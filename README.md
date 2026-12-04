# Foto → Schneidedatei

Web-App, die aus einem Foto eine SVG-Schneidedatei für Cricut Design Space macht – einfarbig oder in Farbebenen.

**Adresse:** https://chz-ops.github.io/schneideprogramm/

- Läuft komplett im Browser (iPhone, Windows, Mac). Das Foto verlässt das Gerät nicht; es wird nichts hochgeladen.
- „SVG speichern“ legt die Datei im Download-Ordner ab, die Größe steht im Dateinamen (z. B. `blume_120x140mm.svg`).
- Auf dem iPhone: Adresse in Safari öffnen → Teilen → „Zum Home-Bildschirm“.

Die ganze App steckt in `index.html` (eigenes JavaScript plus [ImageTracer.js](https://github.com/jankovicsandras/imagetracerjs), gemeinfrei).
