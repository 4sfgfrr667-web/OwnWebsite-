# Packer

Web-App zum Komprimieren beliebiger Dateien – am PC und am Handy, auch offline.

- **Formate:** ZIP, TAR.GZ und GZ (eine Datei)
- **Stärke:** Stufe 0 (nur packen) bis 9 (maximal), mit Voreinstellungen Schnell / Ausgewogen / Maximal
- **Ordner** werden mit ihrer Struktur gepackt (Auswahl oder Drag & Drop am PC)
- Fotos, Videos, MP3, ZIP usw. werden auf Wunsch nur eingepackt, weil sie sich kaum weiter verkleinern lassen
- Am Handy: Archiv direkt über „Teilen“ weiterschicken
- Alles passiert im Browser, keine Datei wird hochgeladen

## Als App installieren

1. Seite öffnen: `https://4sfgfrr667-web.github.io/OwnWebsite-/packer/`
2. iPhone (Safari): Teilen → „Zum Home-Bildschirm“
   Android (Chrome): ⋮ → „App installieren“

## Technik

Eine einzige `index.html`, die Kompression macht [fflate](https://github.com/101arrowz/fflate) 0.8.2 (MIT-Lizenz), direkt eingebettet.
`sw.js` speichert die App für den Offline-Betrieb.

Grenzen: Das fertige Archiv entsteht im Arbeitsspeicher, also am Handy besser unter ~1,5 GB bleiben. Einzelne Dateien in ZIP höchstens 4 GB (kein ZIP64). Passwortschutz gibt es nicht.
