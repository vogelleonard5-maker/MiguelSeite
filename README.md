# Einnahmen erfassen

Eingabe-Webseite für die Einnahmenliste, aufgebaut wie die Excel-Datei „Gewinn Backup“.

## Was die Seite macht

- Fragt zuerst, wie bezahlt wurde (Co-Tasker, PayPal oder Wise), danach nur noch, was dazu passt: Datum, Auftrag, Betrag und Einkunftsart (Privat, Freiberuflich, Gewerbe).
- Rechnet bei Co-Tasker Gebühr, USt. und Auszahlung aus der Summe aus. Den Co-Tasker-Anteil (inklusive 19 % USt.) erkennt sie aus den letzten Einträgen.
- Liest Gutschriften von Co-Tasker als PDF ein (auswählen oder auf die Seite ziehen, auch mehrere auf einmal). Datum, Auftrag, Kunde, Beleg-Nr., Summe, Gebühr, USt. und Auszahlung werden übernommen, nur die Einkunftsart wählst du noch.
- Schlägt die Einkunftsart anhand früherer Aufträge vor.
- Zeigt die Einträge nach Monaten mit Suche und Filter, oben die Summen des Jahres, darunter Monats- und Jahresübersicht.
- Prüfhinweise für Rechenfehler, vertauschte Gebühr und USt., doppelte Einträge und fehlende Einkunftsart.
- „Excel-Datei herunterladen“ erzeugt eine .xlsx im Aufbau von „Gewinn Backup“: Jahresblätter mit den Blöcken Gesamt, Gewerbe, Freiberuflich und Privat sowie Monats- und Jahresübersicht mit Formeln. Beleg-Nr. und Kunde stehen als Notiz an der Auftragszelle.
- „Excel-Datei importieren“ liest so eine Datei ein. Einträge, die schon da sind, werden übersprungen.

## Anmeldung

Vor der Seite steht eine Anmeldung für eine Person, mit einem Benutzernamen und einem Passwort. Im Code steht nur ein PBKDF2-Hash (SHA-256, 600.000 Runden) der Zugangsdaten, nicht die Zugangsdaten selbst. Nach der Anmeldung bleibt man in diesem Tab angemeldet, mit „Auf diesem Gerät angemeldet bleiben“ 30 Tage lang auf dem Gerät. „Abmelden“ oben rechts beendet das.

Das ist ein Sichtschutz, kein Tresor: Die Seite läuft komplett im Browser, und ihr Code ist öffentlich. Wer ihn liest, kann ein kurzes Passwort durchprobieren. Deshalb liegen die Einnahmen weiterhin nicht in diesem Repository.

## Wo die Daten liegen

Die Einträge werden nur im Browser des jeweiligen Geräts gespeichert (localStorage). Nichts wird hochgeladen, auch nicht in dieses Repository.
Auf einem neuen Gerät die Excel-Datei einmal importieren. Die heruntergeladene Excel-Datei ist die Sicherung.

## Technik

Eine einzelne Datei `index.html`, ohne Build-Schritt. Die Bibliotheken werden erst geladen, wenn sie gebraucht werden, zuerst von jsDelivr (mit Integritätsprüfung), sonst aus den lokalen Kopien:

- ExcelJS 4.4.0 für Excel (`exceljs.min.js`, MIT-Lizenz, siehe `exceljs-LICENSE.txt`)
- PDF.js 3.11.174 für Gutschriften (`pdf.min.js` und `pdf.worker.min.js`, Apache-2.0-Lizenz, siehe `pdfjs-LICENSE.txt`)

## Veröffentlichen

GitHub Pages: Settings → Pages → „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
Danach ist die Seite unter https://vogelleonard5-maker.github.io/MiguelSeite/ erreichbar.
