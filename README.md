# Einnahmen erfassen

Eine einfache Eingabe-Webseite für die Einnahmenliste („Gesamteinnahmen“).
Die Seite fragt Schritt für Schritt nach Datum, Auftrag, Summe, Gebühr, Gebühr-USt., Co-Tasker, PayPal, Wise und Einkunftsart (Privat, Freiberuflich, Gewerbe).

- Die Einträge werden im Browser gespeichert (localStorage), nur auf dem jeweiligen Gerät.
- „Excel-Datei herunterladen“ erzeugt eine .xlsx mit denselben Spalten und einer Summenzeile.
- „Zum Einfügen in Excel kopieren“ legt die Zeilen in die Zwischenablage.

Die Excel-Erzeugung nutzt SheetJS 0.18.5 (`xlsx.full.min.js`, Lizenz in `xlsx-LICENSE.txt`).
