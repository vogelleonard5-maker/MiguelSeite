# Einnahmen erfassen

Eingabe-Webseite für die Einnahmenliste, aufgebaut wie die Excel-Datei „Gewinn Backup“.

## Was die Seite macht

- Fragt Schritt für Schritt nach Datum, Auftrag, Summe, Gebühr, Gebühr-USt., Co-Tasker, PayPal, Wise und Einkunftsart (Privat, Freiberuflich, Gewerbe).
- Rechnet Gebühr, USt. und Co-Tasker aus der Summe vor. Den Airtasker-Anteil (inklusive 19 % USt.) erkennt sie aus den letzten Einträgen.
- Schlägt die Einkunftsart anhand früherer Aufträge vor.
- Zeigt die Einträge wie in der Excel-Datei: ein Blatt pro Jahr (Gesamt, Gewerbe, Freiberuflich, Privat), dazu Monatsübersicht und Jahresübersicht.
- Prüfhinweise für Rechenfehler, vertauschte Gebühr und USt., doppelte Einträge und fehlende Einkunftsart.
- „Excel-Datei herunterladen“ erzeugt eine .xlsx im Aufbau von „Gewinn Backup“: Jahresblätter mit den Blöcken Gesamt, Gewerbe, Freiberuflich und Privat sowie Monats- und Jahresübersicht mit Formeln.
- „Excel-Datei importieren“ liest so eine Datei ein. Einträge, die schon da sind, werden übersprungen.

## Wo die Daten liegen

Die Einträge werden nur im Browser des jeweiligen Geräts gespeichert (localStorage). Nichts wird hochgeladen, auch nicht in dieses Repository.
Auf einem neuen Gerät die Excel-Datei einmal importieren. Die heruntergeladene Excel-Datei ist die Sicherung.

## Technik

Eine einzelne Datei `index.html`, ohne Build-Schritt. Für Excel lädt die Seite ExcelJS 4.4.0 von jsDelivr (mit Integritätsprüfung) und nimmt sonst die lokale Kopie `exceljs.min.js` (MIT-Lizenz, siehe `exceljs-LICENSE.txt`).

## Veröffentlichen

GitHub Pages: Settings → Pages → „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
Danach ist die Seite unter https://vogelleonard5-maker.github.io/MiguelSeite/ erreichbar.
