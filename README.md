# Einnahmen und Ausgaben

Kassenbuch für eine Person, aufgebaut wie die Excel-Datei „Gewinn Backup“: Einnahmen und Ausgaben erfassen und daraus die Übersichten für Finanzamt, Jobcenter und andere Stellen erstellen.

## Was die Seite macht

**Belege ablegen**

- Oben auf der Seite ist ein Ablagefeld. PDFs, Fotos von Kassenbons und Excel-Dateien hineinziehen, auswählen oder mit Strg+V einfügen, bis zu 30 auf einmal.
- Die Seite liest daraus Datum, Betrag, Firma, Beleg-Nr. und Kategorie und zeigt einen Vorschlag. Den prüfst du kurz und trägst ihn mit einem Klick ein, einzeln oder alle auf einmal.
- Co-Tasker-Gutschriften werden genau erkannt und bei den Einnahmen eingetragen. Bei anderen Rechnungen als PDF sucht die Seite selbst nach Rechnungsdatum, Gesamtbetrag und Rechnungsnummer. Fotos und eingescannte PDFs liest nur die Claude-Version: Dort liest Claude die Belege, nachdem du einmal zugestimmt hast.
- Excel-Dateien landen automatisch bei Einnahmen oder Ausgaben, je nachdem, was drinsteht.
- Was schon eingetragen ist, wird erkannt und nicht doppelt übernommen. Trägst du alle auf einmal ein, werden unsichere Vorschläge zum Prüfen markiert.

**Einnahmen**

- Fragt zuerst, wie bezahlt wurde (Co-Tasker, PayPal oder Wise), danach nur noch, was dazu passt: Datum, Auftrag, Betrag und Einkunftsart (Privat, Freiberuflich, Gewerbe).
- Rechnet bei Co-Tasker Gebühr, USt. und Auszahlung aus der Summe aus. Den Co-Tasker-Anteil (inklusive 19 % USt.) erkennt sie aus den letzten Einträgen.
- Liest Gutschriften von Co-Tasker als PDF ein (auswählen oder auf die Seite ziehen, auch mehrere auf einmal). Datum, Auftrag, Kunde, Beleg-Nr., Summe, Gebühr, USt. und Auszahlung werden übernommen, nur die Einkunftsart wählst du noch.
- Schlägt die Einkunftsart anhand früherer Aufträge vor.
- Zeigt die Einträge nach Monaten mit Suche und Filter, oben die Summen des Jahres, darunter Monats- und Jahresübersicht.
- Prüfhinweise für Rechenfehler, vertauschte Gebühr und USt., doppelte Einträge und fehlende Einkunftsart.

**Ausgaben**

- Fragt Schritt für Schritt Datum, wofür, Kategorie, Betrag und Tätigkeit (Gewerbe, Freiberuflich oder beides je zur Hälfte). Beleg-Nr. oder Notiz sind freiwillig.
- Die Kategorien folgen den Zeilen der Anlage EKS (zum Beispiel B1 Material, B6.5 Fahrten mit dem eigenen Auto, B11 Telefon, B14.1 Reparaturen, B14.4 Entsorgung, B14.5 Arbeitskleidung und Helfer). Fahrten werden in Kilometern erfasst, beim Handy und anderen gemischt genutzten Dingen gibt es einen betrieblichen Anteil in Prozent.
- „Ausgaben aus Excel importieren“ liest eine Tabelle mit mindestens Datum und Betrag ein. Spalten wie Wofür, Kategorie, Tätigkeit, Kilometer, Anteil und Beleg-Nr. werden erkannt, Summenzeilen und Einnahmen-Blätter übersprungen, schon vorhandene Ausgaben nicht doppelt übernommen. Spalten wie Brutto, Netto, Kostenart und Hinweis werden ebenfalls erkannt; gibt es eine Brutto-Spalte, zählt nur diese. Zeilen ohne Datum oder Betrag werden übersprungen und nach dem Einlesen aufgelistet. Auch Excel-Dateien aus Buchhaltungsprogrammen, die etwas anders gespeichert sind, lassen sich lesen. Eine passende Vorlage mit Auswahllisten gibt es zum Herunterladen.
- Erstattungen mit Minus eintragen (zum Beispiel -12,90), sie verringern die Ausgaben.
- Ausgaben, bei denen etwas offen ist (zum Beispiel Tätigkeit in der Datei ungeklärt oder Kategorie unklar), sind mit „prüfen“ markiert. „Anzeigen“ zeigt nur diese, „Passt so“ oder Speichern im Dialog nimmt die Markierung weg. Bis dahin zählt eine ungeklärte Tätigkeit je zur Hälfte für Gewerbe und freiberuflich.
- Liste nach Monaten mit Suche, Filter nach Tätigkeit und Kategorie, Bearbeiten und Löschen mit Rückgängig, dazu eine Übersicht nach Kategorien.

**Für Ämter**

- Finanzamt: Einnahmenüberschussrechnung für ein Jahr, getrennt nach Gewerbe (Anlage G) und freiberuflich (Anlage S).
- Jobcenter: Anlage EKS für sechs Monate mit den Zeilen des Formulars (A1, B1 bis B14.5), Summe, Monatsdurchschnitt und Einzelaufstellung je Monat. Gewerbe, freiberuflich oder beides zusammen. Arbeitskleidung, Helfer, Co-Tasker-Gebühren und Sonstiges stehen zusammen in B14.5.
- Andere Stellen (Krankenkasse, Wohngeld, Kita, Bank): Einkommen der letzten 12 Monate.
- Jede Übersicht als Excel-Datei mit Formeln und zum Drucken.

**Excel**

- „Excel-Datei herunterladen“ erzeugt eine .xlsx im Aufbau von „Gewinn Backup“: Jahresblätter mit den Blöcken Gesamt, Gewerbe, Freiberuflich und Privat, Monats- und Jahresübersicht mit Formeln und das Blatt Betriebsausgaben. Beleg-Nr. und Kunde stehen als Notiz an der Auftragszelle.
- „Excel-Datei importieren“ liest so eine Datei wieder ein, Einnahmen und Ausgaben. Was schon da ist, wird übersprungen.

## Rechenregeln

- Gerechnet wird als Kleinunternehmer nach § 19 UStG: alle Beträge brutto, ohne Umsatzsteuer und Vorsteuer.
- Für Finanzamt und Jobcenter zählt bei Co-Tasker die volle vereinnahmte Summe als Einnahme und die Vermittlungsgebühr (mit USt.) als Ausgabe. Der Gewinn ist derselbe wie Auszahlung minus Ausgaben.
- Fahrten mit dem eigenen Auto: 0,30 € pro Kilometer beim Finanzamt, 0,10 € pro Kilometer beim Jobcenter.
- Einnahmen und Ausgaben zählen in dem Monat, in dem das Geld floss.
- Private Einnahmen zählen nirgends mit.

Die Übersichten sind eine Hilfe zum Ausfüllen. Vor dem Abgeben die Zahlen prüfen, im Zweifel mit einer Steuerberatung.

## Anmeldung

Vor der Seite steht eine Anmeldung für eine Person. Bei der ersten Anmeldung mit dem Start-Zugang verlangt die Seite einen eigenen Benutzernamen und ein eigenes Passwort (mindestens 8 Zeichen). Danach funktioniert nur noch dieser Zugang, der Start-Zugang nicht mehr. Ändern geht oben rechts unter „Zugang ändern“.

Gespeichert wird nur ein PBKDF2-Hash (SHA-256, 600.000 Runden), nie Benutzername oder Passwort selbst. Nach der Anmeldung bleibt man in diesem Tab angemeldet, mit „Auf diesem Gerät angemeldet bleiben“ 30 Tage lang. „Abmelden“ beendet das.

Auf dieser GitHub-Seite gilt der Zugang je Browser und Gerät, genau wie die Daten: Auf einem anderen Gerät legt man beim ersten Mal dort einen Zugang fest. „Zugang vergessen?“ setzt den Browser zurück und löscht dabei Zugang und Daten auf diesem Gerät. Mit der Excel-Sicherung kommen die Daten zurück.

Das ist ein Sichtschutz, kein Tresor: Die Seite läuft komplett im Browser, und die Daten im Browser sind nicht verschlüsselt.

## Wo die Daten liegen

Einnahmen und Ausgaben werden nur im Browser des jeweiligen Geräts gespeichert (localStorage). Nichts wird hochgeladen, auch nicht in dieses Repository.
Auf einem neuen Gerät die Excel-Datei einmal importieren. Die heruntergeladene Excel-Datei ist die Sicherung.
Belege im Ablagefeld liest die Seite im Browser. Die Dateien werden weder hochgeladen noch gespeichert, nur die eingetragenen Werte und der Dateiname als Notiz.

## Technik

Eine einzelne Datei `index.html`, ohne Build-Schritt. Die Bibliotheken werden erst geladen, wenn sie gebraucht werden, zuerst von jsDelivr (mit Integritätsprüfung), sonst aus den lokalen Kopien:

- ExcelJS 4.4.0 für Excel (`exceljs.min.js`, MIT-Lizenz, siehe `exceljs-LICENSE.txt`)
- PDF.js 3.11.174 für Gutschriften und Rechnungen (`pdf.min.js` und `pdf.worker.min.js`, Apache-2.0-Lizenz, siehe `pdfjs-LICENSE.txt`)

## Veröffentlichen

GitHub Pages: unter Settings, Pages „Deploy from a branch“ wählen, Branch `main`, Ordner `/ (root)`.
Danach ist die Seite unter https://vogelleonard5-maker.github.io/MiguelSeite/ erreichbar.
