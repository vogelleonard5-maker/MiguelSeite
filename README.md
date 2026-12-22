# Einnahmen und Ausgaben

Aktuelle Version: **2.0.0.1** (siehe [Versionen](#versionen)).

Kassenbuch für eine Person, aufgebaut wie die Excel-Datei „Gewinn Backup“: Einnahmen und Ausgaben erfassen und daraus die Übersichten für Finanzamt, Jobcenter und andere Stellen erstellen.

## Was die Seite macht

**Anmeldung**

- Beim ersten Öffnen legst du ein Konto an (Benutzername und Passwort, mindestens 8 Zeichen), danach meldest du dich an. Weitere Konten lassen sich über „Registrieren“ anlegen.
- Alle Konten sehen dieselben Einnahmen und Ausgaben. Die Daten bleiben im Browser des Geräts.
- Gespeichert wird je Konto nur ein PBKDF2-Hash (SHA-256, 600.000 Runden), nie das Passwort. Das ist ein Sichtschutz, kein Tresor: Wer an den Browser kommt, kann ein eigenes Konto anlegen oder die Daten im Speicher lesen.

**Übersicht (Startseite)**

- Gewinn, Gewerbe, Freiberuflich, Ausgaben und Privat für das gewählte Jahr.
- Durchschnitt pro Monat, bester Monat und Vergleich mit denselben Monaten im Vorjahr.
- Woher die Einnahmen kommen (Co-Tasker, PayPal, Wise, Co-Tasker-Gebühren), größte Aufträge, wofür das Geld ging (Kategorien), was noch zu prüfen ist und die zuletzt eingetragenen Einnahmen und Ausgaben.
- Monats- und Jahrestabelle. Ein Klick auf einen Monat, eine Kategorie oder einen Eintrag führt direkt zur passenden Liste oder zum Bearbeiten.

**Belege ablegen**

- Oben auf der Seite ist ein Ablagefeld. PDFs, Fotos von Kassenbons und Excel-Dateien hineinziehen, auswählen oder mit Strg+V einfügen, bis zu 30 auf einmal.
- Die Seite liest daraus Datum, Betrag, Firma, Beleg-Nr. und Kategorie und zeigt einen Vorschlag. Den prüfst du kurz und trägst ihn mit einem Klick ein, einzeln oder alle auf einmal.
- Co-Tasker-Gutschriften werden genau erkannt und bei den Einnahmen eingetragen. Bei anderen Rechnungen als PDF sucht die Seite selbst nach Rechnungsdatum, Gesamtbetrag und Rechnungsnummer. Fotos und eingescannte PDFs liest nur die Claude-Version: Dort liest Claude die Belege, nachdem du einmal zugestimmt hast.
- Excel-Dateien landen automatisch bei Einnahmen oder Ausgaben, je nachdem, was drinsteht.
- Was schon eingetragen ist, wird erkannt und nicht doppelt übernommen. Trägst du alle auf einmal ein, werden unsichere Vorschläge zum Prüfen markiert.
- Von Hand eingetragen wird seit Version 2 nichts mehr. Korrigieren geht weiterhin per Klick auf einen Eintrag.

**Einnahmen und Ausgaben**

- Listen nach Monaten mit Suche und Filtern, Bearbeiten und Löschen mit Rückgängig, Prüfhinweise für Rechenfehler, vertauschte Gebühr und USt., doppelte Einträge und fehlende Einkunftsart.
- Bei Co-Tasker rechnet die Seite Gebühr, USt. und Auszahlung aus der Summe; den Anteil erkennt sie aus den letzten Einträgen.
- Ausgaben-Kategorien folgen den Zeilen der Anlage EKS (zum Beispiel B1 Material, B6.5 Fahrten, B11 Telefon, B14.1 Reparaturen, B14.4 Entsorgung, B14.5 Arbeitskleidung und Helfer). Erstattungen stehen mit Minus.
- Excel-Dateien (Einnahmen im Aufbau von „Gewinn Backup“ oder eine Ausgaben-Tabelle mit mindestens Datum und Betrag) einfach ins Ablagefeld legen. Spalten wie Brutto, Netto, Kostenart und Hinweis werden erkannt; unklare Zeilen werden zum Prüfen markiert.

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

## Wo die Daten liegen

Einnahmen und Ausgaben werden nur im Browser des jeweiligen Geräts gespeichert (localStorage). Nichts wird hochgeladen, auch nicht in dieses Repository.
Fremde sehen auf dieser Seite nichts von dir, weil die Daten nur in deinem Browser liegen. Auf einem anderen Gerät importierst du einmal die Excel-Sicherung.
Auf einem neuen Gerät die Excel-Datei einmal importieren. Die heruntergeladene Excel-Datei ist die Sicherung.
Belege im Ablagefeld liest die Seite im Browser. Die Dateien werden weder hochgeladen noch gespeichert, nur die eingetragenen Werte und der Dateiname als Notiz.

## Technik

Eine einzelne Datei `index.html`, ohne Build-Schritt. Die Bibliotheken werden erst geladen, wenn sie gebraucht werden, zuerst von jsDelivr (mit Integritätsprüfung), sonst aus den lokalen Kopien:

- ExcelJS 4.4.0 für Excel (`exceljs.min.js`, MIT-Lizenz, siehe `exceljs-LICENSE.txt`)
- PDF.js 3.11.174 für Gutschriften und Rechnungen (`pdf.min.js` und `pdf.worker.min.js`, Apache-2.0-Lizenz, siehe `pdfjs-LICENSE.txt`)

## Veröffentlichen

GitHub Pages: unter Settings, Pages „Deploy from a branch“ wählen, Branch `main`, Ordner `/ (root)`.
Danach ist die Seite unter https://vogelleonard5-maker.github.io/MiguelSeite/ erreichbar.

## Versionen

**2.0.0.1** (22.12.2026)
- Anmeldung mit Registrieren und Anmelden, mehrere Konten, alle sehen dieselben Daten.
- Neue Startseite „Übersicht“ mit Monatsdurchschnitt, Vorjahresvergleich, Zahlungswegen, größten Aufträgen, Kategorien, offenen Prüfungen und letzten Einträgen.
- Manuelle Eingabe entfernt. Belege, Gutschriften und Excel-Dateien kommen nur noch über das Ablagefeld, die Knöpfe für Excel-Sicherung und Ausgaben-Vorlage stehen direkt daneben.
- Einnahmen, die das Ablagefeld in einer Rechnung erkennt, öffnen einen vorausgefüllten Dialog.

**1.x** (19. bis 21.12.2026)
- Einnahmen und Ausgaben erfassen, Co-Tasker-Gutschriften lesen, Excel-Import und -Export, Bereich für Ämter (EÜR, Anlage EKS, 12 Monate), Ablagefeld für Belege.
