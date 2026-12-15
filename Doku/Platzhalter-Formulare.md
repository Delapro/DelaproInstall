# Platzhalter für Formulare, Rechnungen und Monatsaufstellungen

Platzhalter ermöglichen die automatische Ausgabe von Kunden-, Labor-, Auftrags- und Abrechnungsdaten in Texten. Sie werden bei der Formularausgabe durch den jeweiligen Wert ersetzt.

Die Platzhalter für Nachweise, Konformitätserklärungen, Materialnachweise und den Prothetikpass sind gesondert in [Platzhalter.md](Platzhalter.md) beschrieben.

## 1. Allgemeines zu Formularen

### Verwendung von Platzhaltern

- Platzhalter können innerhalb der dafür vorgesehenen Textfelder mit normalem Text kombiniert werden.
- Die Schreibweise einschließlich der Prozentzeichen und Großbuchstaben ist genau einzuhalten.
- Auftragsbezogene Texte werden anders umgesetzt als Texte für Monatsaufstellungen. Nicht jeder Platzhalter steht in jedem Formular bzw. Textfeld zur Verfügung.
- Bei einem leeren Datenfeld kann die Bezeichnung vor dem Platzhalter weiterhin stehen bleiben.

### Textpositionen im Auftrag

Eine Textposition (Artikelart Text, intern `T`) kann an der gewünschten Stelle in den Auftragspositionen eingefügt werden. Textpositionen haben keinen Preis. Wiederkehrende Texte können als Textartikel angelegt werden.

Beispiel:

```text
Ihre USt-IdNr.: %KUMSATZIDNR%
```

Beim Ausdruck wird der Platzhalter durch die Umsatzsteuer-ID des Kunden ersetzt.

### Werbetextzeilen

Die allgemeinen Werbetexte werden in den Labordaten über F8 – Labor, F3 – Werbetexte hinterlegt. Für die jeweiligen Formulararten kann der Druck der Werbetextzeilen aktiviert oder deaktiviert werden.

Kundenindividuelle Werbetexte können in den Kundenstammdaten über F4 – Ändern, F5 – Werbetext hinterlegt und je Formularart aktiviert werden (Kassenrechnung, Privatrechnung, Kostenvoranschlag und Monatsaufstellung). Bei aktivierten kundenindividuellen Texten werden diese anstelle der entsprechenden allgemeinen Texte verwendet.

In den betreffenden Werbetextfeldern öffnet F4 den Zoomeditor. Dort können über F9 Platzhalter aus der hinterlegten Auswahldatei ausgewählt werden. Die Auswahldatei kann je nach Installation einen anderen Stand als die tatsächliche Umsetzung haben. Die Anzeige eines Platzhalters im Editor bedeutet nicht, dass er in jedem Textfeld umgesetzt wird.

### Allgemeine Formulartexte und Druckattribute

Formularlayouts (`.REP`-Dateien und eingebundene `.TXT`-Dateien) können direkt Datenfelder, Variablen und Funktionen ausgeben. Das ist von der automatischen Ersetzung der Textplatzhalter zu unterscheiden. Ein frei in eine Formulardatei geschriebener Prozent-Platzhalter wird nicht automatisch überall umgesetzt.

| Schreibweise | Bedeutung |
| --- | --- |
| `@Ausdruck@` | Ausgabe eines Ausdrucks im Formularlayout, z. B. `@Kunde->GutUmsatID@` bei verfügbarem Kundenalias |
| `!fe` / `!fa` | Fettschrift ein / aus |
| `!ue` / `!ua` | Unterstreichung ein / aus |
| `$` | In den dafür vorgesehenen Rechnungswerbetexten (z. B. `FORMWREF.TXT`) durch ein Steuerzeichen ersetzt; kein allgemeiner Datenplatzhalter |

Druckattribute können in den entsprechenden Editoren über die Attributauswahl eingefügt werden. Individuelle Formulare müssen die jeweilige Funktion zur Platzhalterersetzung aufrufen, falls solche Textplatzhalter benutzt werden sollen.

### Eigene Steuernummer bzw. Umsatzsteuer-ID des Labors

Im DeLaPro-Konfigurationsprogramm unter F4 – Vorgabewerte setzen, Maske „Vorgabewerte 3“, bei „Steu.-Nr/Um.ID“ werden die Y- und X-Position sowie der vollständige auszugebende Text (maximal 25 Zeichen) eingetragen. Beispiel: `USt-IdNr.: DE123456789`.

Beim Speichern wird die Formulardatei `FORMSTEU.TXT` entsprechend angepasst. In den Standardformularen, welche diese Datei einbinden, erscheint der Text automatisch an der eingestellten Position. Ein leerer Text deaktiviert die Ausgabe. Alternativ kann in auftragsbezogenen Texten `%STEUERNUMMER%` verwendet werden. Dieser gibt den gesamten hinterlegten Text aus, nicht nur die Nummer. Eine doppelte Ausgabe ist zu vermeiden.

## 2. Rechnungen und auftragsbezogene Formulare

Die nachfolgenden Platzhalter werden in Auftragspositionen über `AVD_ExtText()` umgesetzt. Dieselbe Funktion wird für die Werbetexte der Kassen-, Privat- und Reparaturrechnungen, Kostenvoranschläge und Kostenaufstellungen sowie für den konfigurierbaren Kopientext verwendet. Platzhalter, die konkrete Positions- oder Summendaten benötigen, sind nur im entsprechenden Druckkontext sinnvoll.

### Kunden- und Labordaten

| Platzhalter | Bemerkung |
| --- | --- |
| `%KUMSATZIDNR%` | Umsatzsteuer-ID des Kunden |
| `%KZVANR%` | KZV-Abrechnungsnummer des Kunden |
| `%ABRECHNR%` | Eigene Abrechnungsnummer aus den Formularvorgabewerten |
| `%STEUERNUMMER%` | Eigene Steuernummer bzw. Umsatzsteuer-ID aus den Formularvorgabewerten, einschließlich der hinterlegten Bezeichnung |
| `%HERSTORT%` | Herstellungsort: vierte Zeile der Laboranschrift, falls leer dritte Zeile; falls beides leer, Hinweis auf F8 – Labor |
| `%HERSTLAND%` | Herstellungsland des Auftrags |

Die Kunden-Umsatzsteuer-ID wird über Kunde – F4 Ändern – F4 3. Seite bei „Umsatzsatzsteuer-ID“ erfasst (maximal 13 Zeichen). Mit F10 speichern.

Beispiele für Textpositionen:

```text
Ihre USt-IdNr.: %KUMSATZIDNR%
%STEUERNUMMER%
KZV-Abrechnungsnummer: %KZVANR%
Herstellungsland: %HERSTLAND%
```

### Auftragsdaten

| Platzhalter | Bemerkung |
| --- | --- |
| `%LIEFTERM%` | Liefertermin des Auftrags |
| `%BELEGNR%` | Belegnummer |
| `%ZANUMMER%` | Zahnarztauftragsnummer |
| `%VA%` | Kürzel der Versorgungsart (R, A, G, P) |
| `%VERSORGUNGSART%` | Regelversorgung, andersartig, gleichartig oder Privat |
| `%VERSORGUNGSARTLANG%` | Regelversorgung, Andersartige Versorgung, Gleichartige Versorgung oder Privat |

### Gültigkeit (z. B. Kostenvoranschläge)

Ausgehend vom Auftrags-/Formulardatum (`AVD_Master(3)`).

| Platzhalter | Bemerkung |
| --- | --- |
| `%GÜLTIGBIS1%` | Datum + 7 Tage |
| `%GÜLTIGBIS2%` | Datum + 14 Tage |
| `%GÜLTIGBIS3%` | Datum + 21 Tage |
| `%GÜLTIGBIS4%` | Datum + 28 Tage |
| `%GÜLTIGBIS8%` | Datum + 2 Kalendermonate |
| `%GÜLTIGBIS12%` | Datum + 3 Kalendermonate |
| `%GÜLTIGBIS24%` | Datum + 6 Kalendermonate |

```text
Dieser Kostenvoranschlag ist gültig bis %GÜLTIGBIS4%.
```

Die Zahlen 8, 12 und 24 sind historische Bezeichnungen. Hier werden Kalendermonate und nicht Wochen addiert.

### Zwischensummen und Edelmetall

| Platzhalter | Bemerkung |
| --- | --- |
| `%ZWSBGESAMT%` | Zwischensumme Gesamt brutto |
| `%ZWSNGESAMT%` | Zwischensumme Gesamt netto |
| `%ZWSNLEIST%` | Zwischensumme Leistung netto |
| `%ZWSNMAT%` | Zwischensumme Material netto |
| `%NETTOEM%` | Netto-Edelmetallsumme |
| `%MWSTEM%` | Umsatzsteuer auf die Edelmetallsumme |
| `%BRUTTOEM%` | Brutto-Edelmetallsumme |

Die Werte beziehen sich auf die beim Druck bis zu diesem Zeitpunkt aufsummierten Positionen des jeweiligen Teilauftrags. Summenplatzhalter deshalb an der passenden Stelle, für Endbeträge nach allen preisführenden Positionen, verwenden.

### Mehrkosten bei Alternativberechnungen

| Platzhalter | Bemerkung |
| --- | --- |
| `%LMEHRKOST%` | Leistungsmehrkosten inkl. MwSt gegenüber Teilauftrag 1 (Vergleich mit übrigen Teilaufträgen) |
| `%GMEHRKOST%` | Gesamtmehrkosten inkl. MwSt gegenüber Teilauftrag 1 (Summe der Bruttobeträge der übrigen Teilaufträge abzüglich Brutto Teilauftrag 1) |
| `%-EMEHRKOST%` | Mehrkostendifferenz ohne Edelmetall; Berechnung im Source ohne zusätzliche MwSt-Aufschlagrechnung |
| `%TESTMEHRKOST%` | Interner Testwert, derzeit 0; nicht für produktive Betragsangaben verwenden |

### Skonto auf Leistung und Material

| Platzhalter | Bemerkung |
| --- | --- |
| `%SK%` | Skontosatz in Prozent, aus dem Kundenfeld Skonto Leistung |
| `%SKTAGE%` | Skontofrist in Tagen |
| `%SKZIEL%` | Skontodatum (aktuelles Systemdatum + Skontotage) |
| `%SKSUMN%` | Netto-Skontobetrag |
| `%SKSUMM%` | MwSt-Anteil des Skontos |
| `%SKSUMB%` | Brutto-Skontobetrag, direkt aus Bruttosumme berechnet |
| `%SKSUMBD%` | Brutto-Skontobetrag aus Netto-Skonto + MwSt-Anteil |
| `%SKSUMBSUM%` | Verbleibender Bruttobetrag nach Abzug von `%SKSUMB%` |
| `%SKSUMBDSUM%` | Verbleibender Bruttobetrag nach Abzug von Netto-Skonto und MwSt-Anteil |

### Skonto nur auf Leistung

| Platzhalter | Bemerkung |
| --- | --- |
| `%SKL%` | Skontosatz für Leistung in Prozent |
| `%SKLSUMN%` | Netto-Skontobetrag auf Leistung |
| `%SKLSUMM%` | MwSt-Anteil des Leistungs-Skontos |
| `%SKLSUMB%` | Brutto-Skontobetrag auf Leistung, direkt aus Bruttobetrag berechnet |
| `%SKLSUMBD%` | Brutto-Skonto auf Leistung aus Netto-Skonto + MwSt-Anteil |
| `%SKLSUMBSUM%` | Verbleibender Gesamtbruttobetrag nach Abzug des direkt berechneten Leistungs-Skontos |
| `%SKLSUMBDSUM%` | Verbleibender Gesamtbruttobetrag nach Abzug von Netto-Leistungs-Skonto und zugehörigem MwSt-Anteil |

Die Varianten mit `D` addieren einzeln gerundete Beträge. Deshalb kann es gegenüber der direkten Bruttoberechnung zu Rundungsdifferenzen kommen. Die hier beschriebenen Berechnungen verwenden den Kunden-Skontosatz für Leistung; ein separat hinterlegter Material-Skontosatz wird von diesen Platzhaltern nicht berücksichtigt.

Skontoplatzhalter in den Auftragspositionen erst nach sämtlichen preisführenden Positionen eintragen, wenn der Gesamtbetrag gemeint ist. Skontodatum und Beträge bei Nachdrucken bzw. Sonderfällen prüfen.

Beispiel (nach allen Preispositionen):

```text
«Bei Zahlung bis %SKZIEL% abzüglich %SK% % Skonto.»
«Zu zahlender Betrag: %SKSUMBSUM% EUR»
```

### Material- und Chargendaten

| Platzhalter | Bemerkung |
| --- | --- |
| `%CHARGENNUMMER%` | Chargennummer der aktuellen Auftragsposition; bei Kostenvoranschlägen bewusst leer |
| `%MATHERSTELLER%` | Hersteller des Artikels der aktuellen Position |
| `%MATCE%` | CE-Zeichen des Artikels |
| `%MATCEZEICHEN%` | CE-Zeichen des Artikels (wie `%MATCE%`) |
| `%MATZUSAMMENSETZUNG1%` | Erste Materialbeschreibungszeile des Artikels |
| `%MATZUSAMMENSETZUNG2%` | Zweite Materialbeschreibungszeile des Artikels |
| `{KILLCHARGE}` | Zusammen mit `%CHARGENNUMMER%` verwenden; bei leerer Charge werden leere Angaben mit `Charge:` bzw. `LOT:` entfernt, sofern das Textformat dafür geeignet ist |

Diese Angaben benötigen eine konkrete Material-/Auftragsposition mit passendem Artikelstammsatz. Nicht als allgemeine Werbetextplatzhalter verwenden.

### Besondere Steuerzeichen

| Schreibweise | Bemerkung |
| --- | --- |
| `%NEWPAGE%` | Erzwingt im Auftragsdruck einen Seitenwechsel; der gesamte betroffene Text wird geleert. Als separate Textposition verwenden. |
| `«Text»` | Text wird bei Skontosatz 0 entfernt, andernfalls werden nur die Begrenzungszeichen entfernt. |
| `<Text>` | Text einschließlich Begrenzungszeichen wird entfernt (nur das erste Paar wird verarbeitet). |

### Rechnungsnummernformat

In den Formularvorgabewerten (`DLP_MAIN.INI`, `[Formulare]`, `DruckRechNr`) können folgende Kürzel verwendet werden. Sie sind keine Platzhalter für Werbetexte.

| Platzhalter | Bemerkung |
| --- | --- |
| `KKK` | Kundennummer |
| `JJ` | Jahr, zweistellig |
| `MM` | Monat, zweistellig |
| `NNN` | Laufende Rechnungsnummer, dreistellig |

Beispiel: `KKK-JJ-MM-NNN`. Standardvorgabe: `MMNNN`.

### Überschrift für Kostenvoranschläge

| Platzhalter | Bemerkung |
| --- | --- |
| `NNNNN` | Auftragsnummer in der Kostenvoranschlagsüberschrift (ohne führende Nullen im Standardformular) |

Beispiel: `Kostenvoranschlag NNNNN`. Die Vorgabe `KostenvoranschlagText` kann durch den individuellen Kundentext auf der dritten Seite der Kundenparameter überschrieben werden.

## 3. Monatsaufstellungen und Monatszusammenfassungen

Die nachstehenden Platzhalter werden durch `MOA_ExtText()` umgesetzt. Sie können in den vorgesehenen Werbetextzeilen für Monatsaufstellungen, in „Text 2“ für Monatsaufstellungen bzw. Monatszusammenfassungen und in deren konfigurierbaren Überschriften verwendet werden. Betragsplatzhalter benötigen bereits verfügbare Monatssummen; nicht für Kopfzeilen vor der Summenbildung verwenden.

Die Rechnungsplatzhalter `%KUMSATZIDNR%`, `%STEUERNUMMER%`, `%ABRECHNR%` usw. werden hier **nicht** ersetzt. Für solche Ausgaben wäre eine individuelle Formularanpassung (direkter Feld-/INI-Zugriff) oder eine Erweiterung von `MOA_ExtText()` erforderlich.

### Abrechnungsmonat und Nummern

| Platzhalter | Bemerkung |
| --- | --- |
| `KKK` | Kundennummer |
| `MMM` | Monatsname |
| `MM2` | Monat, zweistelliges Feld, ggf. führendes Leerzeichen |
| `MM3` | Monat, zweistellig mit führender Null |
| `MM` | Monat ohne führende Null |
| `JJJJ` | Jahr, vierstellig |
| `JJ` | Jahr, zweistellig |
| `BBBB` | Erster Tag des Abrechnungsmonats |
| `EEEE` | Letzter Tag des Abrechnungsmonats |
| `LFDMNR` | `MA-Nr: ` gefolgt von der Monatsaufstellungsnummer; leer, wenn keine Nummer oder `-1` vorliegt |
| `LFD` | Laufende Nummer (`Rechnung->LNR`) |
| `!NO` | Unterdrückt sämtliche vorstehenden Kürzel-Ersetzungen in diesem Text; `!NO` selbst wird entfernt. Prozent-Platzhalter werden weiterhin ersetzt. |

Beispiele:

```text
Monatsaufstellung MMM JJJJ
Abrechnungszeitraum: BBBB bis EEEE
Monatsaufstellung MM3/JJJJ-LFD
```

Achtung: Die Kürzel ohne Prozentzeichen werden auch innerhalb gewöhnlicher Texte ersetzt. Dies kann insbesondere bei BIC-Angaben vorkommen. Für Texte, in denen diese Ersetzung nicht gewünscht ist, `!NO` verwenden. Beispiel: `!NO BIC: ABCDDEMMXXX`.

### Zahlungsziel und Umsatzsteuer

| Platzhalter | Bemerkung |
| --- | --- |
| `%ZT%` | Zahlungsziel in Tagen aus den Kundenstammdaten |
| `%ZIELDAT%` | Datum der Monatsaufstellung + Zahlungszieltage |
| `%MWSTBETRAG%` | Summe der MwSt auf Leistungen und Material |

```text
Zahlbar innerhalb von %ZT% Tagen, spätestens bis %ZIELDAT%.
Enthaltene MwSt: %MWSTBETRAG% EUR
```

### Skonto auf Leistung und Material

| Platzhalter | Bemerkung |
| --- | --- |
| `%SK%` | Skontosatz in Prozent (Kundenfeld Skonto Leistung) |
| `%SKTAGE%` | Skontofrist in Tagen |
| `%SKZIEL%` | Datum der Monatsaufstellung + Skontotage |
| `%SKSUMMEL%` | Netto-Monatssumme Leistung (kein Skontobetrag) |
| `%SKSUMMEM%` | Netto-Monatssumme Material (kein Skontobetrag) |
| `%SKSUMN%` | Netto-Skontobetrag auf Leistung und Material |
| `%SKSUMM%` | MwSt-Anteil des Skontos |
| `%SKSUMB%` | Brutto-Skontobetrag, direkt berechnet |
| `%SKSUMBD%` | Brutto-Skonto aus Netto-Skonto + MwSt-Anteil |
| `%SKSUMBSUM%` | Verbleibender Gesamtbruttobetrag nach Abzug des direkt berechneten Brutto-Skontos |
| `%SKSUMBDSUM%` | Verbleibender Gesamtbruttobetrag nach Abzug von Netto-Skonto und MwSt-Anteil |

### Skonto nur auf Leistung

| Platzhalter | Bemerkung |
| --- | --- |
| `%SKL%` | Skontosatz für Leistung in Prozent |
| `%SKLSUMN%` | Netto-Skonto auf Leistung |
| `%SKLSUMM%` | MwSt-Anteil des Leistungs-Skontos |
| `%SKLSUMB%` | Brutto-Skonto auf Leistung, direkt berechnet |
| `%SKLSUMBD%` | Brutto-Skonto auf Leistung aus Netto-Skonto + MwSt-Anteil |
| `%SKLSUMBSUM%` | Verbleibender Gesamtbruttobetrag inkl. Material nach Abzug des direkt berechneten Leistungs-Skontos |
| `%SKLSUMBDSUM%` | Verbleibender Gesamtbruttobetrag inkl. Material nach Abzug von Netto-Leistungs-Skonto und zugehörigem MwSt-Anteil |

Bei noch nicht verbuchten Monatsaufstellungen wird das vorgesehene Monatsaufstellungsdatum verwendet, wenn das Datum im Rechnungsdatensatz leer ist.

Die Skonto-Platzhalter verwenden auch hier den Kunden-Skontosatz für Leistung. Ein separat eingetragener Material-Skontosatz wird nicht berücksichtigt. Die getrennt gerundeten Beträge (`D`-Varianten) können von den direkt berechneten Bruttobeträgen abweichen. Die Skonto-Berechnungen sind im Source ausdrücklich als noch nicht endgültig gekennzeichnet. Bei produktiver Nutzung sind insbesondere gemischte Steuersätze, Skontobedingungen und Rundungen anhand eines Testdrucks zu kontrollieren.

Die Steuerzeichen `«…»`, `<…>` und `%NEWPAGE%` aus dem Auftragsdruck werden von `MOA_ExtText()` nicht umgesetzt.

---

## Technische Hinweise und Abgrenzung

Stand der Source-Auswertung: 15.12.2026. Grundlage sind die aktuellen Source- und Formulararchive sowie die [DeLaPro-Historie](https://github.com/Delapro/DelaproHistory).

| Modul / Funktion | Zuständigkeit |
| --- | --- |
| `AVD_MAIN.PRG`, `AVD_Text()` / `AVD_ExtText()` | Auftragspositionen und auftragsbezogene Textplatzhalter |
| `LAB_MAIN.PRG`, `LAB_Daten()` / `LAB_Daten2()` | Allgemeine und kundenindividuelle Werbetextzeilen, Zuordnung der Ersetzungsfunktion |
| `LAB_MAIN.PRG`, `LAB_Platzhalter()` | Auswahl aus `PLATZHAL.DBF` |
| `KUN_MAIN.PRG`, `KUN_Edit3()` | Kunden-Umsatzsteuer-ID (`Kunde->GutUmsatID`) |
| `CON_VORG.PRG`, `CON_4Einstellungen()` / `Bearb3TXT()` | Eigene Steuernummer/Umsatzsteuer-ID (`[Formulare] Steuernummer`) und Ausgabe über `FORMSTEU.TXT` |
| `MOA_MAIN.PRG`, `MOA_ExtText()` / `MOA_Ueberschrift()` | Monatsaufstellungen, Monatszusammenfassungen, Überschriften |
| `AVD_MAIN.PRG`, `AVD_PrintRNr()` | Formatierung von Rechnungsnummern |
| `KUN_MAIN.PRG`, `KUN_KVText()` | Kostenvoranschlagsüberschrift |
| `FORMPOSI.TXT`, `FORMPOS2.TXT`, `FORMPOS3.TXT` | Ausgabe der Positionsbeschreibung über `AVD_Text()` |
| `FORMWREF.TXT` / `MONAUFST.REP` | Rechnungs- bzw. Monatsaufstellungswerbetexte |

Die Tabellen umfassen die im aktuellen Source aktiv umgesetzten Textplatzhalter der beiden zentralen Funktionen. Die interne, nicht aufgerufene Hilfsfunktion `Platzhalter()` in `AVD_MAIN.PRG` (z. B. `%PATIENT%`, `%RECHNUNGSNUMMER%`) ist nicht als verfügbare Textfunktion dokumentiert. Platzhalter für Archiv-/PDF-Exportpfade, Betriebssystemvariablen, Nachweise und andere Spezialmodule sind nicht Gegenstand dieser Datei.

Die Auswahldatei `PLATZHAL.DBF` lag nicht mit ihrem Datenbestand vor. Die tatsächliche Auswahl im installierten Programm und individuelle Formulare können deshalb vom beschriebenen Stand abweichen. Die Angaben wurden anhand des Sources und der Standardformularvorlagen geprüft, nicht durch einen praktischen Testdruck.
