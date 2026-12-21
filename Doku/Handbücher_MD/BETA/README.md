<p align="right">
  <img src="../_assets/easy-logo.svg" width="300" alt="easy innovative software"><br>
  <strong>easy innovative software</strong><br>
  Inh. Michael Haasl e.K.<br>
  Stripsigweg 3<br>
  73529 Schwäbisch Gmünd<br>
  HRA 701132 · Amtsgericht Ulm<br>
  Tel. 07173 – 929099<br>
  Fax 07173 – 929098<br>
  <a href="mailto:support@easysoftware.de">support@easysoftware.de</a>
</p>

# Rabatt-, Service- und Textpositionen im Delapro

*Support-Info · Originalstand: 2015*

## Inhaltsverzeichnis

- [Grundlagen und KZBV-XML-Dateiexport](#grundlagen-und-kzbv-xml-dateiexport)
- [Textposition eintragen](#textposition-eintragen)
- [Manuellen Rabatt mit bestehender Leistung oder Material eintragen](#manuellen-rabatt-mit-bestehender-leistung-oder-material-eintragen)
- [Manuellen Rabatt mit manueller Position eintragen](#manuellen-rabatt-mit-manueller-position-eintragen)
- [Rabattvergabe durch Absenken bestehender Preise](#rabattvergabe-durch-absenken-bestehender-preise)
- [Automatische Berechnung und Ausweisung von Rabatten](#automatische-berechnung-und-ausweisung-von-rabatten)
- [Servicepositionen mit bestehender Leistung oder Material eintragen](#servicepositionen-mit-bestehender-leistung-oder-material-eintragen)

## Grundlagen und KZBV-XML-Dateiexport

Eine Rabattposition ist eine Auftragsposition, bei der ein bestimmter Betrag gutgeschrieben wird oder die um einen Rabattbetrag reduziert ausgewiesen wird. Servicepositionen sind Auftragspositionen, für die kein Preis berechnet wird, aber ein Einzelpreis ausgewiesen wird, um den Wert einer Leistung deutlich zu machen. Textpositionen sind reine Texte. Dabei sind im Zusammenhang mit den KZBV-XML-Dateien bestimmte Dinge zu beachten. Diese Beschreibung soll Ihnen die verschiedenen Varianten nahebringen.

> [!IMPORTANT]
> Bei Rabatten und Servicepositionen in Verbindung mit dem KZBV-XML-Dateiexport darf die Rechnungssumme nie 0 sein. Ebenso darf eine Rechnung, für die eine KZBV-XML-Datei erstellt werden soll, nie einen negativen Betrag haben.

### Rechnungssumme 0

Andernfalls wird diese Meldung ausgegeben:

![Fehler beim Schemavalidieren: MWST-Gruppe darf nicht leer sein](bilder/01-kzbv-fehler-rechnungssumme-null.png)

Als Folgefehler erscheint dann noch diese Meldung:

![Laufzeitfehler 34239: Keine gültige Auftragsnummer ermittelt](bilder/02-kzbv-folgefehler-rechnungssumme-null.png)

### Negativer Rechnungsbetrag

Bei einem negativen Rechnungsbetrag erscheint diese Fehlermeldung:

![Fehler beim Schemavalidieren: Gesamtbetrag_netto unterschreitet 0](bilder/03-kzbv-fehler-negativer-rechnungsbetrag.png)

Darauf erfolgt wieder eine Folgefehlermeldung:

![Laufzeitfehler 34239 bei negativem Rechnungsbetrag](bilder/04-kzbv-folgefehler-negativer-rechnungsbetrag.png)

## Textposition eintragen

Eine Textposition ist eine Auftragsposition, bei der keine BEL/BEB-Nummer, keine Menge und kein Einzelpreis eingetragen wird. Um eine Textposition zu erhalten, gibt man anstatt einer BEL/BEB-Nummer einfach `T` für Text ein. Danach springt der Cursor in die Textspalte der Position und erlaubt dort die direkte Eingabe des Texts. Dieser Text wird nur für den aktuellen Auftrag eingegeben.

Will man einen bestehenden Text ändern, so geht man in die Spalte Text und drückt die Tastenkombination <kbd>STRG</kbd>+<kbd>Eingabetaste</kbd> und es erscheint der Eingabecursor. Man kann auch direkt in der Textspalte mit der Eingabe des neuen Texts beginnen, dabei wird aber der Inhalt des Textfelds vorweg gelöscht. Durch Drücken von <kbd>F8</kbd> kann man auch den Langtext der Position bearbeiten.

> [!NOTE]
> Textpositionen werden in der KZBV-XML-Datei nicht exportiert.

## Manuellen Rabatt mit bestehender Leistung oder Material eintragen

Dies ist die einfachste Variante. Sie tragen wie gewohnt eine Leistung oder ein Material im Auftrag ein und setzen die Menge der Position auf einen Minuswert. Der Einzelpreis wird positiv eingetragen. Durch die Multiplikation des Einzelpreises mit der negativen Menge ergibt sich ein negativer Gesamtpreis. Dies stellt den Rabatt dar. Dabei wird durch die Einzelposition der Rabatt eindeutig ausgewiesen.

![Auftragsposition mit negativer Menge und positivem Einzelpreis](bilder/05-rabatt-bestehende-leistung.png)

In der XML-Datei wird die Rabattposition über eine spezielle Art `RBT` ausgewiesen:

```xml
<Position Menge="1000" Einzelpreis="450" Beschreibung="Modell" Art="RBT"/>
```

![XML-Beispiel für einen Rabatt mit bestehender Leistung](bilder/06-xml-rabatt-bestehende-leistung.png)

## Manuellen Rabatt mit manueller Position eintragen

Bei dieser Variante tragen Sie eine manuelle Auftragsposition durch Eingabe von `M` ein. Dabei öffnet sich ein Fenster, in dem Sie die Position frei definieren können:

![Dialog Manuelle Eingabe mit Menge -1, Text Rabatt und Einzelpreis 4,00](bilder/07-manuelle-rabattposition.png)

Die Rabattposition muss mit einer Minusmenge eingegeben werden, der Text ist frei eintragbar, der Einzelpreis muss ein positiver Betrag sein. Die Art bestimmt, in welchem Bereich die Position statistisch zugeordnet wird. Kas/Priv muss immer ein Privatleistungsverzeichnis wie BEB, BEB7, BEBZ, PLZ usw. sein.

> [!WARNING]
> Kas/Priv darf wegen bestimmter Einschränkungen beim Export der KZBV-XML-Dateien niemals als BEL2-Position eingetragen werden, sonst erfolgt beim Export eine Fehlermeldung.

Beim Verbuchen des Auftrags erscheint diese Meldung:

![Hinweis beim Verbuchen: Material BEB7 konnte nicht gefunden werden](bilder/08-verbuchung-manuelle-position.png)

Dies ist ein Hinweis darauf, dass es keine Position gibt, unter welcher der Umsatz verbucht werden kann, da es sich um eine manuelle Position handelt.

In der KZBV-XML-Datei wird die Position so ausgewiesen:

```xml
<Position Menge="1000" Einzelpreis="400" Beschreibung="Rabatt" Art="RBT"/>
```

![XML-Beispiel für eine manuelle Rabattposition](bilder/09-xml-manuelle-rabattposition.png)

## Rabattvergabe durch Absenken bestehender Preise

Hat man einen Auftrag und möchte bei diesem einen Rabatt von x % ausweisen, so kann man, wenn man sich in den Auftragspositionen befindet, mit <kbd>ALT</kbd>+<kbd>O</kbd> das Optionenmenü öffnen und den Punkt **Rabatt vergeben** aufrufen. Es erscheint dieser Dialog:

![Dialog Preise senken: Prozent oder gewünschter Brutto-Betrag](bilder/10-preise-senken.png)

Bei der ersten Variante wird bei allen Positionen x % vom Einzelpreis abgezogen. D. h., die Preise werden einfach abgesenkt, es wird keine spezielle Position ausgegeben, dass ein Rabatt vergeben wurde. Wenn man dies haben möchte, muss manuell eine Textposition eingetragen werden, welche auf die Absenkung um x % hinweist.

Die Alternativvariante senkt nicht die einzelnen Positionen des Auftrags um x % ab, sondern Sie geben einen Bruttobetrag X ein, auf den die Gesamtsumme des Auftrags lauten soll. Das Programm berechnet dann automatisch die nötigen Absenkungen der einzelnen Positionen und trägt die abgesenkten Preise ein. Es wird Ihnen auch mitgeteilt, um wie viel Prozent die Preise abgesenkt wurden. Auch bei dieser Variante wird kein automatischer Hinweis auf einen Rabatt eingetragen, dieser muss von Ihnen wieder über eine Textposition eingetragen werden.

## Automatische Berechnung und Ausweisung von Rabatten

Eine weitere Variante der Berechnung von Rabatten ist die Eingabe von `R` bei der BEL/BEB-Nummer. Geben Sie einfach `R` ein und bestätigen Sie die Eingabe. Es erscheint dann ein Fenster, das nach dem Rabatt fragt:

![Dialog Rabatt: Wie viel Prozent Rabatt soll vergeben werden?](bilder/11-rabatt-prozent-eingeben.png)

Geben Sie den gewünschten Rabatt ein und bestätigen Sie die Eingabe. Die Position wird dann automatisch als Rabattposition ausgewiesen und der Rabattbetrag wird automatisch ausgerechnet:

![Automatisch erzeugte Position 8999 FREI mit 10 Prozent Rabatt](bilder/12-automatische-rabattposition.png)

Hierbei sind einige Besonderheiten zu beachten. Es wird immer die Position `8999FREI` eingetragen. Dies ist eine fest reservierte Nummer im Delapro für Rabatte.

> [!IMPORTANT]
> Sollten Sie die FREI-Leistungsverwaltung für eigene private Positionen verwenden, so dürfen Sie die Nummer nicht für andere Zwecke verwenden.

Beim Verbuchen der Rechnung erscheint die Meldung:

![Hinweis: Material 899900FREI konnte nicht gefunden werden](bilder/13-verbuchung-rabattposition.png)

Um diese Meldung nicht jedes Mal beim Verbuchen angezeigt zu bekommen, legen Sie die Position `899900 FREI` in der Leistungsverwaltung wie hier dargestellt an:

![Leistung oder Material anlegen: 899900 FREI, Text Rabatt](bilder/14-rabattposition-leistungsverwaltung.png)

### Rabatt nach Änderungen neu berechnen

Die Berechnung des Rabatts findet nur zum Zeitpunkt der Eingabe statt. Sollten Sie also nach der Eingabe Änderungen an den Positionen darüber vornehmen, so ändert sich der ausgewiesene Rabatt nicht automatisch. Um Änderungen beim Rabatt widerzuspiegeln, geben Sie bei der Rabattposition in der BEL/BEB-Nummer-Spalte nochmals `R` ein und vergeben den Rabatt neu. Durch diese Aktion wird die Rabattberechnung neu angestoßen und der Rabattbetrag neu ausgewiesen.

### Mehrere Rabattpositionen vergeben

Über die hier beschriebene Methode können Sie mehrere Rabattpositionen vergeben. Dabei wird die Summe, auf deren Grundlage die Rabattberechnung durchgeführt wird, immer von der aktuellen Position nach oben berechnet, entweder bis die erste Position des Auftrags erreicht wird oder eine andere Rabattposition mit Nummer `8999FREI`. Dadurch können Sie Rabatte gezielt für unterschiedliche Bereiche oder mit unterschiedlichen Rabattprozenten ausgeben.

In der KZBV-XML-Datei werden solche Rabatte wie folgt ausgewiesen:

```xml
<Position Menge="1000" Einzelpreis="565" Beschreibung="Rabatt 10%" Art="RBT"/>
```

![XML-Beispiel für den automatisch berechneten Rabatt](bilder/15-xml-automatischer-rabatt.png)

## Servicepositionen mit bestehender Leistung oder Material eintragen

Servicepositionen sind Positionen, bei denen zwar ein Einzelpreis ausgegeben wird, dieser aber nicht berechnet wird. Dies wird erreicht, indem die Menge auf 0 gesetzt wird. Dadurch wird auch der Gesamtpreis der Position auf 0 gesetzt. Der Einzelpreis bleibt jedoch erhalten, um den Wert der Serviceposition darzustellen.

Im Einzelfall kann auch der Wert der Serviceposition auf 0 gesetzt werden, indem der Einzelpreis mit 0 eingetragen wird. Beim Eintragen der Menge 0 erscheint dieser Hinweis, der mit **Ja** bestätigt werden muss:

![Rückfrage: War das Absicht mit der Menge 0?](bilder/16-serviceposition-menge-null.png)

Auf der Rechnung werden Servicepositionen so ausgewiesen:

![Rechnungsbeispiel einer Serviceposition mit Einzelpreis 4,50](bilder/17-serviceposition-rechnung.png)

> [!NOTE]
> Servicepositionen erscheinen beim Export in der KZBV-XML-Datei nicht.

---

© 2015 by easy innovative software
