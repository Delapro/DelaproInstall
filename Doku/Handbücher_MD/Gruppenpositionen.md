# Gruppenpositionen verwenden

In DELAPRO können mehrere Leistungs- und Materialpositionen zu einer **Positionsgruppe** zusammengefasst werden. Auf Rechnungen, Kostenvoranschlägen und anderen Belegen kann dadurch beispielsweise nur die übergeordnete Position „Krone“ ausgegeben werden, obwohl im Auftrag die einzelnen Leistungen und Materialien erfasst sind.

Die Werte der einzelnen Positionen werden beim Ausdruck zusammengefasst. Für die Verbuchung und die Statistik bleiben die Unterpositionen erhalten.

> **Wichtig:** Die Masterposition dient der zusammengefassten Darstellung auf dem Beleg. Verbucht werden die Unterpositionen, nicht die Masterposition.

## Welche Arten von Gruppenpositionen gibt es?

| Position | Funktion | Ausgabe auf dem Beleg | Verbuchung |
| --- | --- | --- | --- |
| **Masterposition** | Beginnt eine Gruppe und fasst die Werte der Unterpositionen zusammen | Immer | Nein |
| **Unterposition** | Einzelne Leistungs- oder Materialposition innerhalb einer Gruppe | Je nach Einstellung; ohne Einzelpreise | Ja |
| **Gruppenendposition** | Beendet eine Gruppe (`0001GRUP`) | Nein | Nein |

Eine Masterposition besteht aus einer vierstelligen Nummer und dem Kürzel `GRUP`, beispielsweise `1000GRUP`. Mit jeder neuen Masterposition beginnt eine neue Gruppe. Eine gegebenenfalls noch offene Gruppe wird dadurch beendet.

Unterpositionen werden wie normale Leistungs- und Materialpositionen eingegeben. Beim Ausdruck werden ihre Werte addiert und der vorangestellten Masterposition als Summe zugewiesen.

## Voraussetzungen schaffen

Damit Gruppenpositionen verwendet werden können, sind zunächst Einstellungen im Konfigurationsprogramm und in der Leistungsverwaltung erforderlich.

**1. Gruppendruck aktivieren**

1. Im Konfigurationsprogramm mit **F4** die **Vorgabewerte** aufrufen.
2. Mit der Taste **Bild ab** auf die zweite Einstellungsseite wechseln.
3. Den Schalter **Gruppendruck** auf `Master ohne Unterp.` oder `Master mit Unterp.` einstellen.
4. Die Einstellung mit **F10** speichern.

**2. Abrechnungsart anlegen (`ABRECHART.DBF`)**

1. Im Konfigurationsprogramm mit **F6** den Menüpunkt **Dateien** aufrufen.
2. In der Liste ganz nach unten gehen, bis der zunächst nicht sichtbare Menüpunkt **Datei nach Eingabe** erscheint.
3. Den Menüpunkt bestätigen und `ABRECHART.DBF` eingeben.
4. In der angezeigten Tabelle mit **F2** einen neuen Eintrag anlegen.
5. Die folgenden Werte eintragen:

| Spalte | Eintrag |
| --- | --- |
| `ABRECHART` | `GRUP` |
| `KUERZEL` | `G` |

Durch mehrfaches Drücken von **ESC** wieder zum Menü zurückkehren.

**3. Gruppenpositionen zur Auswahl hinzufügen (`BEBART.DBF`)**

Damit das Kürzel `GRUP` beim Anlegen neuer Positionen einfach ausgewählt werden kann, ist ein weiterer Eintrag erforderlich.

1. Erneut mit **F6** den Menüpunkt **Dateien** aufrufen.
2. Ganz nach unten zu **Datei nach Eingabe** wechseln und den Menüpunkt bestätigen.
3. `BEBART.DBF` eingeben.
4. In der Tabelle mit **F2** einen neuen Datensatz anlegen.
5. Die folgenden Werte eintragen:

| Spalte | Eintrag |
| --- | --- |
| `Kuerzel` | `GRUP` |
| `Bezeichnun` | Gruppenpositionen |

Die Eingabe bestätigen und mit **ESC** zum Menü zurückkehren.

**4. Sortierdateien löschen**

Das Konfigurationsprogramm verlassen und vor dem erneuten Start des Abrechnungsprogramms die Sortierdateien löschen. Dies erfolgt normalerweise mit **F6** oder **F7** im Programmverteiler.

**5. Gruppenendposition anlegen (`0001GRUP`)**

1. Das Abrechnungsprogramm starten.
2. Mit **F4** den Menüpunkt **Leistungen** aufrufen.
3. Mit **F6** zur `GRUP`-Leistungsverwaltung wechseln.
4. Mit **F2** einen neuen Eintrag anlegen.
5. Die folgenden Werte eintragen:

| Feld | Eintrag |
| --- | --- |
| Leistungsnummer | `0001` |
| Kürzel | `GRUP` |
| Artikelart | `L` (Leistung) |
| Text | Gruppenende |

> **Wichtig:** Die Position `0001GRUP` ist für das Gruppenende reserviert. Alle anderen Gruppennummern sind frei verfügbar.

## Masterpositionen anlegen

Masterpositionen werden grundsätzlich wie normale Leistungspositionen angelegt.

**Vorgehen**

1. In der Leistungsverwaltung eine neue Position anlegen.
2. Eine vierstellige Leistungsnummer und das Kürzel `GRUP` eingeben.
3. Als Artikelart `L` für Leistung eintragen.
4. Als Text die Bezeichnung eingeben, die auf dem Beleg ausgegeben werden soll.

**Beispiel:** Masterposition für eine Krone

| Feld | Eintrag |
| --- | --- |
| Leistungsnummer | `1000` |
| Kürzel | `GRUP` |
| Artikelart | `L` (Leistung) |
| Text | Krone |

Die vollständige Positionsnummer lautet `1000GRUP`. Langtexte werden ebenfalls unterstützt. Weitere Eingaben, insbesondere Preise, sind nicht erforderlich, da die Werte aus den Unterpositionen ermittelt werden.

## Gruppenpositionen im Auftrag verwenden

**Vorgehen**

1. Die Masterposition im Auftrag erfassen.
2. Anschließend die zugehörigen Leistungs- und Materialpositionen als Unterpositionen eingeben.
3. Bei Bedarf mit einer weiteren Masterposition die nächste Gruppe beginnen.
4. Soll nach einer Gruppe eine eigenständige Einzelposition folgen, zunächst die Gruppenendposition `0001GRUP` eintragen.

**Beispiel:** Zwei Gruppen und eine separate Materialposition

| Reihenfolge | Position | Bedeutung |
| --- | --- | --- |
| 1 | `1000GRUP` – Krone | Beginn der ersten Gruppe |
| 2 | Zugehörige Leistungs- und Materialpositionen | Unterpositionen der ersten Gruppe |
| 3 | Weitere Masterposition | Ende der ersten und Beginn der zweiten Gruppe |
| 4 | Zugehörige Leistungs- und Materialpositionen | Unterpositionen der zweiten Gruppe |
| 5 | `0001GRUP` – Gruppenende | Ende der zweiten Gruppe |
| 6 | Separate Materialposition | Eigenständige Position außerhalb der Gruppen |

> **Wichtig:** Soll eine Material- oder Leistungsposition separat auf der Rechnung erscheinen, muss die vorherige Gruppe mit `0001GRUP` abgeschlossen werden.

## Gruppenpositionen in Jumbos verwenden

Gruppenpositionen können wie gewohnt in Jumbos verwendet werden. Legen Sie für regelmäßig benötigte Positionsgruppen entsprechende Jumbos an und weisen Sie die Master- und Unterpositionen bereits im Jumbo zu. Dadurch lässt sich bei der späteren Auftragserfassung Schreibarbeit vermeiden.

## Gruppenpositionen auf Rechnungen und Kostenvoranschlägen ausgeben

Mit der Einstellung **Gruppendruck** legen Sie fest, wie die Gruppen auf dem Beleg dargestellt werden.

| Einstellung | Masterposition | Unterpositionen |
| --- | --- | --- |
| `Master ohne Unterp.` | Ausgabe mit der Summe der Unterpositionen | Keine Ausgabe |
| `Master mit Unterp.` | Ausgabe mit der Summe der Unterpositionen | Ausgabe der Positionen mit Mengen, jedoch ohne Einzelpreise und Positionswerte |

Die Unterpositionen werden unabhängig von der gewählten Druckeinstellung verbucht. Dadurch bleibt die detaillierte Statistik erhalten, auch wenn auf der Rechnung nur die Masterpositionen erscheinen.

## Was bei Gruppenpositionen zu beachten ist

- **Mengenangaben prüfen:** Wird die Menge einer Unterposition innerhalb einer Gruppe erhöht, erhöht sich die Menge der Masterposition nicht automatisch.
- **Gruppenende beachten:** Verwenden Sie `0001GRUP`, bevor Sie eigenständige Einzelpositionen nach einer Gruppe erfassen.
- **Preise bei Unterpositionen erfassen:** Die Werte der Masterposition ergeben sich aus den zugehörigen Unterpositionen.
- **Reservierte Positionsnummer beachten:** Verwenden Sie `0001GRUP` ausschließlich als Gruppenendposition.

---

*Grundlage: ursprüngliches DELAPRO-Handbuch „Gruppenzusammenfassungen von Positionen“ (`Gruppenpositionen.pdf`, Seiten 1–2). Die Inhalte wurden sprachlich und strukturell überarbeitet. Die beschriebenen Menüwege, Funktionstasten und Datenbankeinstellungen stammen aus dem historischen Handbuch und wurden nicht an einer aktuellen DELAPRO-Version geprüft.*
