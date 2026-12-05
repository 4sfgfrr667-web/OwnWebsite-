# Packer

Web-App zum Packen und Verkleinern von Dateien – am PC und am Handy, auch offline.

### Modus „Packen“ (verlustfrei)

- **Formate:** ZIP, TAR.GZ und GZ (eine Datei)
- **Stärke:** Stufe 0 (nur packen) bis 9 (maximal), mit Voreinstellungen Schnell / Ausgewogen / Maximal
- **Ordner** werden mit ihrer Struktur gepackt (Auswahl oder Drag & Drop am PC)
- Fotos, Videos, MP3, ZIP usw. werden auf Wunsch nur eingepackt, weil sie sich kaum weiter verkleinern lassen
- Am Handy: Archiv direkt über „Teilen“ weiterschicken

### Modus „Verkleinern“ (für E-Mails)

- **Bilder** (JPG, PNG, WebP, HEIC): längste Seite begrenzen (800–3840 px), Qualität 30–95 %, speichern als JPG, WebP oder PNG
- **PDFs – „Text behalten“** (Standard): verkleinert nur die Fotos und Scans in der PDF, wie die Vorschau am Mac. Text, Links und Formulare bleiben echt
- **PDFs – „Alles als Bild“**: baut jede Seite als Bild neu auf (100/150/220 dpi) – stärkste Verkleinerung, Text danach nicht mehr markierbar
- optional schwarz-weiß
- Voreinstellungen „Sehr klein“, „Für E-Mail“, „Gute Qualität“
- Das Original bleibt unverändert; wird die Kopie nicht kleiner, wird das Original behalten
- Ergebnisse einzeln speichern, als ZIP oder am Handy direkt teilen (Mail, WhatsApp …)
- Direktlink: `…/packer/#verkleinern`

Alles passiert im Browser, keine Datei wird hochgeladen. Eine Anleitung steckt in der App unter „Anleitung“ (`…/packer/#anleitung`).

## Als App installieren

1. Seite öffnen: `https://4sfgfrr667-web.github.io/OwnWebsite-/packer/`
2. iPhone (Safari): Teilen → „Zum Home-Bildschirm“
   Android (Chrome): ⋮ → „App installieren“

## Technik

Eine einzige `index.html`; die Kompression macht [fflate](https://github.com/101arrowz/fflate) 0.8.2 (MIT-Lizenz), direkt eingebettet. PDFs liest [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache-2.0, Ordner `pdfjs/`) und bearbeitet [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1 (MIT, Ordner `vendor/`). Die Skifahrerin ist eine eigene Zeichnung.
`sw.js` speichert die App für den Offline-Betrieb.

Grenzen: Das fertige Archiv entsteht im Arbeitsspeicher, also am Handy besser unter ~1,5 GB bleiben. Einzelne Dateien in ZIP höchstens 4 GB (kein ZIP64). Passwortschutz gibt es nicht.
