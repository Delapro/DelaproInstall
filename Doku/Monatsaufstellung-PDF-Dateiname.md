# Eindeutige PDF-Dateinamen für Monatsaufstellungen

## Für Anwender

Beim E-Mail-Versand einer Monatsaufstellung verwendet Delapro standardmäßig den Abrechnungsmonat und das Jahr für den E-Mail-Betreff und den Namen des PDF-Anhangs, z. B. `Monatsaufstellung November 2026.PDF`.

Die Monatsaufstellungen verschiedener Kunden für denselben Monat haben dadurch denselben Dateinamen. Werden die Anhänge in einem gemeinsamen Verzeichnis gespeichert, können bereits vorhandene Dateien überschrieben werden.

### Kundennummer in den Dateinamen aufnehmen

1. Das Delapro-Konfigurationsprogramm aufrufen.
2. Unter **F4-Vorgabewerte** auf die vierte Seite (Vorgabewerte 4) wechseln.
3. Im Feld **Mon.-Auf.-Über.** die bisherige Überschrift ändern. Bei Verwendung der Standardeinstellung lautet der neue Eintrag:

   ```text
   !feMonatsaufstellung MMM JJJJ - KD KKK!fa
   ```

4. Die Einstellungen speichern und Delapro neu starten.

`KKK` wird automatisch durch die jeweilige Kundennummer ersetzt. Bei den Kunden 101 und 102 ergeben sich beispielsweise folgende PDF-Dateinamen:

- `Monatsaufstellung November 2026 - KD 101.PDF`
- `Monatsaufstellung November 2026 - KD 102.PDF`

Die Dateien können nun ohne Namenskonflikt zwischen diesen Kunden im selben Verzeichnis abgelegt werden.

> **Hinweis:** Die Änderung wirkt sich auch auf den E-Mail-Betreff und die Überschrift der Monatsaufstellung aus. Eine vorhandene individuell angepasste Überschrift sollte nicht durch das Beispiel ersetzt, sondern um `KKK` ergänzt werden. Auch die Formatierungskennzeichen `!fe` und `!fa` einer vorhandenen Vorlage sollten erhalten bleiben.

### Weitere Möglichkeiten

Werden mehrere Monatsaufstellungen für einen Kunden im selben Abrechnungsmonat verbucht, kann zusätzlich die laufende Nummer `LFD` aufgenommen werden:

```text
!feMonatsaufstellung MMM JJJJ - KD KKK-LFD!fa
```

Für eine chronologische Sortierung nach Dateinamen empfiehlt sich die Schreibweise Jahr-Monat:

```text
!feMonatsaufstellung JJJJ-MM3 - KD KKK-LFD!fa
```

Beispiel: `Monatsaufstellung 2026-11 - KD 101-1.PDF`.

Erneut erzeugte Aufstellungen mit derselben Kunden-, Monats- und laufenden Nummer erhalten weiterhin denselben Dateinamen. Bei Aufstellungen ohne Verbuchung wird die laufende Nummer auf `1` gesetzt. Die Einstellung ist daher kein allgemeiner Schutz gegen das Überschreiben bereits vorhandener Dateien.

## Für IT-Betreuer und Administratoren

### Einstellung in DLP_MAIN.INI

Die Änderung kann alternativ direkt in der `DLP_MAIN.INI` der betreffenden Delapro-Installation bzw. des betreffenden Mandanten vorgenommen werden. Delapro vorher beenden und die INI-Datei sichern. Den vorhandenen Eintrag in der Sektion `[Formulare]` ändern bzw. bei fehlendem Eintrag ergänzen:

```ini
[Formulare]
MonAufÜberschrift="!feMonatsaufstellung MMM JJJJ - KD KKK!fa"
```

Die übrigen Einträge und die vorhandene Zeichencodierung der INI-Datei beibehalten. Anschließend die betroffenen Delapro-Instanzen neu starten. Die ursprüngliche Standardeinstellung lautet:

```ini
MonAufÜberschrift="!feMonatsaufstellung MMM JJJJ!fa"
```

### Verwendbare Platzhalter (Auswahl)

| Platzhalter | Bedeutung | Beispiel |
| --- | --- | --- |
| `KKK` | Kundennummer | 101 |
| `MMM` | Monatsname | November |
| `MM` | Monat ohne führende Null | 1 |
| `MM2` | Monat zweistellig, ggf. mit führendem Leerzeichen | ` 1` |
| `MM3` | Monat zweistellig mit führender Null | 01 |
| `JJJJ` | Jahr vierstellig | 2026 |
| `JJ` | Jahr zweistellig | 26 |
| `LFD` | Laufende Nummer der Monatsaufstellung | 1 |

Die Platzhalter in Großbuchstaben schreiben. `!fe` und `!fa` sind Formatierungskennzeichen für den Ausdruck und werden für den E-Mail-Betreff entfernt. Enthält eine Vorlage `!NO`, wird die hier beschriebene Platzhalterersetzung unterdrückt.

