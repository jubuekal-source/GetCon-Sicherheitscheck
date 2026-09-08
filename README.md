# GetCon - Sicherheitscheck Topropeklettern

Interaktive Sicherheits-Checkliste fuer die Teilnehmer:innen der
GetCon-Kletterkurse. Sie ergaenzt den Kurs und ersetzt keine Ausbildung.

**Live:** https://jubuekal-source.github.io/GetCon_Sicherheitscheck_Klettern/

## Aufbau

    index.html        die komplette App (HTML, CSS und JavaScript in einer Datei)
    img\              die fuenf Bilder, webfertig als WebP
    og-image.jpg      Vorschaubild beim Teilen (WhatsApp, Messenger)

`index.html` laedt die Bilder ueber relative Pfade (`img/...`). Diese Ordner-
struktur muss deshalb so bleiben - liegt ein Bild woanders, erscheint es nicht.
Genau das war frueher schon einmal der Fehler.

`og-image.jpg` muss direkt im Wurzelverzeichnis liegen, sonst greift die
Link-Vorschau beim Teilen nicht.

## Aendern und veroeffentlichen

Dateien ersetzen, in GitHub Desktop committen und pushen. GitHub Pages
veroeffentlicht die Aenderung innerhalb einer Minute.

Die Arbeitsdateien (Originalbilder in voller Aufloesung, Logos, alte Fassungen)
liegen absichtlich nicht hier, sondern eine Ebene darueber im Projektordner.
