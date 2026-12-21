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

Damit Gruppenpositionen verwendet werden können, sind zunächst Einstellungen im Konfigurationsprogramm und in der Leistungsverwaltung erforderlich. Zudem benötigen Sie evtl. angepasste Formulare die die Ausgabe der Gruppen unterstützen.

**1. Gruppendruck aktivieren**

1. Im Konfigurationsprogramm mit **F4** die **Vorgabewerte** aufrufen.
2. Mit der Taste **Bild ab** auf die zweite Einstellungsseite wechseln.
3. Den Schalter **Gruppendruck** auf `Master ohne Unterp.` oder `Master mit Unterp.` einstellen.
4. Die Einstellung mit **F10** speichern.

**2. Abrechnungsart anlegen (`ABRECHAR.DBF`)**

1. Im Konfigurationsprogramm mit **F6** den Menüpunkt **Dateien** aufrufen.
2. In der Liste ganz nach unten gehen, bis der zunächst nicht sichtbare Menüpunkt **Datei nach Eingabe** erscheint.
3. Den Menüpunkt bestätigen und `ABRECHAR.DBF` eingeben.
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

**6. Formulare anpassen**

Damit Gruppenpositionen beim Belegdruck berücksichtigt werden, muss der Formularbaustein FORMPOSI.TXT den Gruppenstatus auswerten. Vor der Änderung ist eine Sicherung des vorhandenen (gegebenenfalls individuell angepassten) Formularbausteins anzulegen.

Die Berechnung der Masterpositionssummen erfolgt vor dem Druck durch APD_MPInit() in APD_UTIL.PRG. Nach dem Druck setzt APD_MPDeInit() die vorübergehend eingetragenen Gesamtpreise der GRUP-Positionen wieder auf null. Die Druckoption wird über AVW_Gruppe übergeben. Für jede Position muss vor der Ausgabe APD_MPGetStatus (AVW_Gruppe) aufgerufen werden. APD_MPDrucken () liefert den ermittelten Status.

| Status | Positionsnummer/Text | Menge/Preise | Summierung |
|---|---|---|---|
| 0 | Nein | Nein | Nein |
| 1 | Ja | Nein | Nein |
| 2 | Ja | Ja | Ja |
| 3 | Nein | Nein | Nein |

Die Zeilenzählung (ABSVZeile) darf nur bei tatsächlich ausgegebenen Positionen erhöht werden. AAT_Addiere() darf bei aktivem Gruppendruck nur für Masterpositionen und nicht gruppierte Einzelpositionen ausgeführt werden. Die Unterpositionen sind bereits in der Masterpositionssumme enthalten. Bei „Gruppen ignorieren“ werden ausschließlich die normalen Positionen ausgegeben und summiert.
Änderungen an FORMPOSI.TXT (DIFF)
Die folgende Gegenüberstellung zeigt die tatsächlichen Textänderungen zwischen dem Standardformular und der Variante mit Gruppendruck. Zeilen mit - werden entfernt, Zeilen mit + hinzugefügt. Die DIFF-Kennzeichen gehören nicht in die Formulardatei. Der führende Punkt der Formularanweisungen muss erhalten bleiben. Neben FORMPOSI.TXT (Rechnung und Gutschriften) sollte noch FORMPOS2.TXT für KVs angepasst werden.

```Diff
--- FORMPOSI.TXT (Standard)
+++ FORMPOSI.TXT (Gruppendruck)
@@ -1,25 +1,34 @@
 .*Positionen für Rechnungen, Reklamationen, Kulanzen, Stornos,  usw.
-.  IF AuftrPos->ArtArt # "O"
-.    @ 1 SAY APD_SplitBel (AuftrPos->BelBebNr, AuftrPos->ArtArt) LINKSBÜNDIG
-.    IF AuftrPos->Menge # 0
-.      IF INT (AuftrPos->Menge) == AuftrPos->Menge .AND. .NOT. AuftrPos->ArtArt == "E"
-.        @ 11 SAY STR (AuftrPos->Menge, 3) LINKSBÜNDIG
-.      ELSE
-.        @ 11 SAY DMNum (Auftrpos->Menge, 6) LINKSBÜNDIG
+.  APD_MPGetStatus (AVW_Gruppe)
+.  IF AuftrPos->ArtArt # "O" .AND. APD_MPDrucken () >= 1
+.    IF APD_MPDrucken () # 3
+.      @ 1 SAY APD_SplitBel (AuftrPos->BelBebNr, AuftrPos->ArtArt) LINKSBÜNDIG
+.      IF APD_MPDrucken () # 1
+.        IF AuftrPos->Menge # 0
+.          IF INT (AuftrPos->Menge) == AuftrPos->Menge .AND. .NOT. AuftrPos->ArtArt == "E"
+.            @ 11 SAY STR (AuftrPos->Menge, 3) LINKSBÜNDIG
+.          ELSE
+.            @ 11 SAY DMNum (Auftrpos->Menge, 6) LINKSBÜNDIG
+.          ENDIF
+.        ENDIF
 .      ENDIF
+.      @ 18 SAY RTRIM (AVD_Text ()) LINKSBÜNDIG
+.      IF APD_MPDrucken () # 1
+.        IF AuftrPos->EPreis # 0
+.          @ 59 SAY DMNum (AVD_EPreis (), 9) LINKSBÜNDIG
+.        ENDIF
+.        IF AuftrPos->GPreis # 0
+.          IF AuftrPos->ArtArt == "L"
+.            @ 78 SAY DMNum (AVD_GPreis (), 9) LINKSBÜNDIG
+.          ELSE
+.            @ 68 SAY DMNum (AVD_GPreis (), 9) LINKSBÜNDIG
+.          ENDIF
+.        ENDIF
+.      ENDIF
+
+.      ABSVZeile := ABSVZeile +1
 .    ENDIF
-.    @ 18 SAY RTRIM (AVD_Text ()) LINKSBÜNDIG
-.    IF AuftrPos->EPreis # 0
-.      @ 58 SAY DMNum (AuftrPos->EPreis, 9) LINKSBÜNDIG
+.    IF APD_MPDrucken () # 1 .AND. APD_MPDrucken () # 3
+.      AAT_Addiere (AuftrPos->GPreis, AuftrPos->MwSt, AuftrPos->ArtArt)
 .    ENDIF
-.    IF AuftrPos->GPreis # 0
-.      IF AuftrPos->ArtArt == "L"
-.        @ 78 SAY DMNum (AuftrPos->GPreis, 9) LINKSBÜNDIG
-.      ELSE
-.        @ 68 SAY DMNum (AuftrPos->GPreis, 9) LINKSBÜNDIG
-.      ENDIF
-.    ENDIF
-
-.    ABSVZeile := ABSVZeile +1
-.    AAT_Addiere (AuftrPos->GPreis, AuftrPos->MwSt, AuftrPos->ArtArt)
 .  ENDIF
```
Die ebenfalls enthaltene Umstellung auf AVD_EPreis () und AVD_GPreis () dient der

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
