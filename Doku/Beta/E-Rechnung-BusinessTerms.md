# **E-Rechnung im Dentallabor – Übersicht der Rabatt- und Konditionsfelder**

**Geltungsbereich:** ZUGFeRD 2.3.x (Profil EN16931) und XRechnung 3.0.x, insbesondere für die Abrechnung zwischen Dentallabor und Zahnarztpraxis.

Ziel ist eine möglichst datensparsame, rechtlich und technisch korrekte Rechnungsstellung, ohne unnötige Offenlegung interner kaufmännischer Kalkulationen.

# **1. Definition der unterschiedlichen Rabattarten**

Für alle folgenden Beispiele gelten Nettopreise ohne Umsatzsteuer.

| Variante                           | Definition                                                                                                                                    | Beispiel                                                      |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **A – Reduzierter Einzelpreis**    | Der Nachlass ist bereits im fakturierten Einzelpreis enthalten. Der ursprüngliche Preis wird nicht ausgewiesen.                               | Statt 100 € werden direkt 90 € berechnet.                     |
| **B – Einzelpreisrabatt**          | Der Nachlass bezieht sich auf den Preis einer einzelnen Leistungseinheit vor Multiplikation mit der Menge.                                    | 100 € − 10 € = 90 € je Einheit.                               |
| **C – Positionsrabatt**            | Der Nachlass bezieht sich auf den Gesamtbetrag einer konkreten Rechnungsposition.                                                             | 5 × 100 € − 50 € = 450 €.                                     |
| **D – Dokumentenrabatt**           | Der Nachlass bezieht sich auf die gesamte Rechnung oder einen definierten Teil der Rechnung, beispielsweise ausschließlich Arbeitsleistungen. | 1.000 € Leistung + 200 € Material − 100 € Nachlass = 1.100 €. |
| **E – Negative Rechnungsposition** | Ein negativer Positionsbetrag wird durch eine negative Menge bei positivem Einzelpreis erzeugt.                                               | Menge −1 × 100 € = −100 €.                                    |
| **F – Skonto**                     | Bedingter Nachlass, der erst bei Einhaltung vereinbarter Zahlungsbedingungen wirksam wird.                                                    | 3 % auf Arbeitsleistungen bei fristgerechter Zahlung.         |
| **G – Konditionsvereinbarung**     | Übergeordnete Vereinbarung zwischen Labor und Praxis, auf die in der Einzelrechnung verwiesen wird.                                           | Zahlbar entsprechend Konditionsvereinbarung vom 01.01.2027.   |

## **Grafische Unterscheidung der Rabattebenen**

Beispiel: 5 Einheiten à 100 €, jeweils 10 % Rabatt

**Einzelpreisebene – BT-147**

Ursprünglicher Preis

**100 €**

Rabatt je Einheit

### **10 €**

Neuer Einzelpreis

**90 €**

5 × 90 € = 450 € Positionsbetrag

**Positionsebene – BT-136**

5 × 100 €

**500 €**

Positionsrabatt

### **50 €**

Positionsbetrag

**450 €**

**Dokumentenebene – BT-92**

Positionssumme

**500 €**

Rechnungsrabatt

### **50 €**

Rechnung netto

**450 €**

Alle drei Varianten ergeben denselben Endbetrag, unterscheiden sich aber in der strukturierten Darstellung.

# **2. Übersicht der relevanten Business Terms (BT)**

**Legende:**

- **P** = Pflichtfeld im jeweiligen Anwendungsfall
- **B** = bedingt erforderlich
- **O** = optional

Die Pflichtangaben beziehen sich jeweils auf die Verwendung der entsprechenden Rabattebene und nicht auf jede beliebige Rechnung.

## **2.1 Einzelpreisebene – BG-29 (Price Details)**

| BT         | Bezeichnung                   | Status | Bedeutung / Beispiel                                         |
| ---------- | ----------------------------- | ------ | ------------------------------------------------------------ |
| **BT-146** | Item net price                | P      | Tatsächlich berechneter Einzelpreis ohne MwSt., z. B. 90 €.  |
| BT-147     | Item price discount           | O      | Rabattbetrag je Preiseinheit, z. B. 10 €.                    |
| BT-148     | Item gross price              | O      | Ursprünglicher Einzelpreis vor Rabatt, z. B. 100 €.          |
| BT-149     | Item price base quantity      | O      | Bezugsmenge des Einzelpreises, z. B. Preis je 100 Einheiten. |
| BT-150     | Item price base quantity unit | B      | Mengeneinheit zur Preisbezugsmenge.                          |

**Kommentar:** Für die datensparsame Abrechnung genügt grundsätzlich BT-146. BT-147 und BT-148 können entfallen, wenn der Nachlass bereits vollständig im Einzelpreis berücksichtigt ist.

Bei einem expliziten Einzelpreisrabatt sollten BT-147 und BT-148 gemeinsam übermittelt werden.

Wichtig: BT-148 bezeichnet keinen Preis inklusive Umsatzsteuer, sondern den Preis vor Abzug des Rabatts.

## **2.2 Positionsebene – BG-27 (Invoice Line Allowances)**

| BT         | Bezeichnung                        | Status | Bedeutung / Beispiel                                    |
| ---------- | ---------------------------------- | ------ | ------------------------------------------------------- |
| **BT-136** | Invoice line allowance amount      | P      | Positionsrabatt, z. B. 50 €.                            |
| BT-137     | Invoice line allowance base amount | O/B    | Rabattbasis, z. B. 500 €.                               |
| BT-138     | Invoice line allowance percentage  | O/B    | Rabattsatz, z. B. 10 %.                                 |
| BT-139     | Invoice line allowance reason      | B      | Rabattgrund als Text, z. B. „Leistungsrabatt“.          |
| BT-140     | Invoice line allowance reason code | B      | Standardisierter Rabattgrund, z. B. Code 95 (Discount). |

**Kommentar:** Wird ein Positionsrabatt ausgewiesen, sind der Rabattbetrag sowie mindestens ein Rabattgrund erforderlich. Der Rabattgrund kann als Text oder als Code angegeben werden.

Basisbetrag und Prozentsatz können bei einem reinen Betragsrabatt entfallen. Bei XRechnung 3 müssen sie grundsätzlich gemeinsam angegeben werden, wenn eines der beiden Felder verwendet wird.

**Datensparsames Beispiel:**

| BT     | Inhalt          |
| ------ | --------------- |
| BT-136 | 50.00           |
| BT-139 | Leistungsrabatt |

## **2.3 Dokumentenebene – BG-20 (Document Level Allowances)**

| BT        | Bezeichnung                                | Status | Bedeutung / Beispiel                                 |
| --------- | ------------------------------------------ | ------ | ---------------------------------------------------- |
| **BT-92** | Document level allowance amount            | P      | Rechnungsrabattbetrag, z. B. 100 €.                  |
| BT-93     | Document level allowance base amount       | O/B    | Rabattbasis, z. B. 1.000 € Arbeitsleistungen.        |
| BT-94     | Document level allowance percentage        | O/B    | Rabattsatz, z. B. 10 %.                              |
| **BT-95** | Document level allowance VAT category code | P      | Umsatzsteuerkategorie, z. B. S.                      |
| **BT-96** | Document level allowance VAT rate          | B      | Zugehöriger Steuersatz, z. B. 7 %.                   |
| BT-97     | Document level allowance reason            | B      | Rabattgrund, z. B. „Nachlass auf Arbeitsleistungen“. |
| BT-98     | Document level allowance reason code       | B      | Standardisierter Rabattgrund, z. B. 95.              |

**Kommentar:** Diese Variante eignet sich insbesondere für einen pauschalen Nachlass auf die Summe der zahntechnischen Arbeitsleistungen, während Materialkosten unberührt bleiben.

Ein Rabattgrund als Text oder Code ist erforderlich. Bei steuerpflichtigen Laborleistungen muss außerdem der zutreffende Steuersatz angegeben werden.

**Datensparsames Beispiel:**

| BT    | Inhalt                         |
| ----- | ------------------------------ |
| BT-92 | 100.00                         |
| BT-95 | S                              |
| BT-96 | 7.00                           |
| BT-97 | Nachlass auf Arbeitsleistungen |

BT-93, BT-94 und BT-98 können in diesem Beispiel entfallen.

Bei mehreren betroffenen Umsatzsteuersätzen muss der Rechnungsrabatt entsprechend aufgeteilt werden.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.peppol.eu\&sz=32)

docs.peppol.eu+2



## **2.4 Zahlungsbedingungen und Konditionsvereinbarungen**

| BT        | Bezeichnung        | Status | Bedeutung / Beispiel                                       |
| --------- | ------------------ | ------ | ---------------------------------------------------------- |
| BT-9      | Payment due date   | B      | Fälligkeitsdatum der Rechnung.                             |
| BT-12     | Contract reference | O      | Referenz auf eine Vertrags- oder Konditionsvereinbarung.   |
| **BT-20** | Payment terms      | B      | Zahlungsbedingungen, Skontohinweis oder Konditionsverweis. |
| BT-22     | Invoice note       | O      | Ergänzende allgemeine Rechnungshinweise.                   |

**Kommentar:** Ein bedingtes Skonto ist kein bereits gewährter Rechnungsrabatt. Es darf deshalb nicht vorzeitig über BT-92 oder BT-136 vom Rechnungsbetrag abgezogen werden.

Für unser zuvor besprochenes Dental-Monatsabrechnungsmodell wäre BT-20 das zentrale Feld.

Beispiel:

> Zahlbar entsprechend Konditionsvereinbarung KV-2027-001 vom 01.01.2027. Zahlungsabwicklung über Monatsaufstellung.

Bei einem solchen Verweis muss die zugrunde liegende Vereinbarung ausreichend dokumentiert und eindeutig nachvollziehbar sein.

Die gemeinsame Empfehlung von KoSIT und FeRD vom 25.07.2025 sieht solche Konditionsverweise ausdrücklich vor.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://xeinkauf.de\&sz=32)

Teil I: Pflichtangaben gemäß Umsatzsteuergesetz



# **3. Relevante Mengen-, Steuer- und Summenfelder**

Diese Felder sind zwar keine eigentlichen Rabattfelder, werden aber durch die gewählte Rabattierungsart beeinflusst.

| BT         | Bezeichnung                         | Bedeutung                                              |
| ---------- | ----------------------------------- | ------------------------------------------------------ |
| BT-129     | Invoiced quantity                   | Berechnete Menge; grundsätzlich auch negativ möglich.  |
| BT-130     | Invoiced quantity unit              | Mengeneinheit.                                         |
| **BT-131** | Invoice line net amount             | Positionsgesamtbetrag nach Positionsrabatten.          |
| **BT-106** | Sum of invoice line net amounts     | Summe aller Nettopositionsbeträge.                     |
| **BT-107** | Sum of allowances on document level | Summe ausschließlich der Dokumentenrabatte.            |
| BT-108     | Sum of charges on document level    | Summe der Zuschläge auf Dokumentenebene.               |
| **BT-109** | Invoice total amount without VAT    | Gesamtes Nettoentgelt.                                 |
| **BT-110** | Invoice total VAT amount            | Gesamter Umsatzsteuerbetrag.                           |
| **BT-112** | Invoice total amount with VAT       | Gesamtrechnungsbetrag brutto.                          |
| BT-113     | Paid amount                         | Bereits gezahlter Betrag, kein Skonto.                 |
| BT-114     | Rounding amount                     | Rundungsbetrag, kein Rabatt.                           |
| **BT-115** | Amount due for payment              | Offener Zahlbetrag.                                    |
| BT-116     | VAT category taxable amount         | Bemessungsgrundlage je Steuerkategorie und Steuersatz. |
| BT-117     | VAT category tax amount             | Steuerbetrag je Steuerkategorie und Steuersatz.        |
| BT-118     | VAT category code                   | Umsatzsteuerkategorie.                                 |
| BT-119     | VAT category rate                   | Umsatzsteuersatz.                                      |
| BT-151     | Invoiced item VAT category code     | Steuerkategorie einer Rechnungsposition.               |
| BT-152     | Invoiced item VAT rate              | Steuersatz einer Rechnungsposition.                    |

**Besonders wichtig ist BT-107:** Dieses Feld ist keine Gesamtsumme sämtlicher Rabatte einer Rechnung. Es enthält ausschließlich die Summe der über BT-92 gewährten Dokumentenrabatte.

Einzelpreisrabatte und Positionsrabatte sind bereits in BT-106 berücksichtigt. Ein zusätzlicher Ausweis in BT-107 würde zu einer doppelten Rabattierung führen.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.peppol.eu\&sz=32)

BR-CO-11+1



# **4. Direkter Vergleich sämtlicher Varianten**

Beispiel: Fünf zahntechnische Arbeitsleistungen zu jeweils 100 €, Gesamtrabatt 10 %, Umsatzsteuer 7 %.

| BT-Feld                     | Reduzierter Preis | Einzelpreisrabatt | Positionsrabatt | Dokumentenrabatt |
| --------------------------- | ----------------- | ----------------- | --------------- | ---------------- |
| BT-129 Menge                | 5                 | 5                 | 5               | 5                |
| BT-146 Einzelpreis          | 90 €              | 90 €              | 100 €           | 100 €            |
| BT-147 Einzelpreisrabatt    | –                 | 10 €              | –               | –                |
| BT-148 Ursprünglicher Preis | –                 | 100 €             | –               | –                |
| BT-136 Positionsrabatt      | –                 | –                 | 50 €            | –                |
| BT-131 Positionsbetrag      | 450 €             | 450 €             | 450 €           | 500 €            |
| BT-92 Dokumentenrabatt      | –                 | –                 | –               | 50 €             |
| BT-106 Positionssumme       | 450 €             | 450 €             | 450 €           | 500 €            |
| BT-107 Dokumentenrabatte    | –                 | –                 | –               | 50 €             |
| **BT-109 Netto**            | **450 €**         | **450 €**         | **450 €**       | **450 €**        |
| BT-110 MwSt.                | 31,50 €           | 31,50 €           | 31,50 €         | 31,50 €          |
| **BT-112 Brutto**           | **481,50 €**      | **481,50 €**      | **481,50 €**    | **481,50 €**     |
| BT-115 Zahlbetrag           | 481,50 €          | 481,50 €          | 481,50 €        | 481,50 €         |

Die Tabelle zeigt nur die relevanten Berechnungsfelder, nicht sämtliche Pflichtfelder einer vollständigen E-Rechnung.

Alle vier Varianten können denselben wirtschaftlichen und steuerlichen Sachverhalt korrekt abbilden.

# **5. Unterschiede zwischen ZUGFeRD 2.3 und XRechnung 3**

Beide Standards basieren in den hier betrachteten Profilen auf dem semantischen Datenmodell der EN 16931. Die Business Terms sind daher weitgehend identisch.

Unterschiede bestehen hauptsächlich in der XML-Syntax, den Profilen und zusätzlichen Geschäftsregeln.

| Eigenschaft                         | ZUGFeRD 2.3 EN16931   | XRechnung 3                                  |
| ----------------------------------- | --------------------- | -------------------------------------------- |
| Einzelpreisrabatt BT-147            | Ja                    | Ja                                           |
| Positionsrabatt BT-136              | Ja                    | Ja                                           |
| Dokumentenrabatt BT-92              | Ja                    | Ja                                           |
| Konditionshinweis BT-20             | Ja                    | Ja                                           |
| Negative Einzelpreise BT-146        | Nein                  | Nein                                         |
| Negative Mengen BT-129              | Grundsätzlich möglich | Grundsätzlich möglich                        |
| Spezielle Skontosyntax BR-DE-18     | Nicht vorgeschrieben  | Bei konkreter Skontoangabe vorgeschrieben    |
| XML-Syntax CII                      | Ja                    | Ja                                           |
| XML-Syntax UBL                      | Nein                  | Ja                                           |
| Integrierte PDF-Sichtdarstellung    | Üblich                | Nicht Bestandteil des eigentlichen Standards |
| Zusätzliche nationale Pflichtfelder | Profilabhängig        | Ja                                           |

ZUGFeRD BASIC und EXTENDED sind gesondert zu betrachten, da deren Feldumfang und Geschäftsregeln vom EN16931-Profil abweichen können.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.ferd-net.de\&sz=32)

ferd-net.de+2



## **5.1 Zuordnung der wichtigsten XML-Elemente**

Die folgenden XML-Pfade sind verkürzt und ohne Namespace-Präfixe dargestellt.

| BT     | CII – ZUGFeRD / XRechnung                                                    | UBL – XRechnung                           |
| ------ | ---------------------------------------------------------------------------- | ----------------------------------------- |
| BT-146 | `NetPriceProductTradePrice/ChargeAmount`                                     | `Price/PriceAmount`                       |
| BT-147 | `GrossPriceProductTradePrice/AppliedTradeAllowanceCharge/ActualAmount`       | `Price/AllowanceCharge/Amount`            |
| BT-148 | `GrossPriceProductTradePrice/ChargeAmount`                                   | `Price/AllowanceCharge/BaseAmount`        |
| BT-136 | `SpecifiedLineTradeSettlement/SpecifiedTradeAllowanceCharge/ActualAmount`    | `InvoiceLine/AllowanceCharge/Amount`      |
| BT-92  | `ApplicableHeaderTradeSettlement/SpecifiedTradeAllowanceCharge/ActualAmount` | `Invoice/AllowanceCharge/Amount`          |
| BT-107 | `SpecifiedTradeSettlementHeaderMonetarySummation/AllowanceTotalAmount`       | `LegalMonetaryTotal/AllowanceTotalAmount` |
| BT-20  | `SpecifiedTradePaymentTerms/Description`                                     | `PaymentTerms/Note`                       |

Bei Rabattstrukturen wird der Rabattbetrag grundsätzlich positiv übermittelt. Der zugehörige `ChargeIndicator` mit dem Wert `false` kennzeichnet ihn als Abschlag.

# **6. Gesetzliche Grundlage für eine datensparsame Rechnung**

Der entscheidende Satz in § 14 Abs. 4 Nr. 7 UStG lautet:

> sofern sie nicht bereits im Entgelt berücksichtigt ist

Das bedeutet, dass bereits im berechneten Preis enthaltene Entgeltminderungen nicht nochmals separat ausgewiesen werden müssen.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.gesetze-im-internet.de\&sz=32)

Einzelnorm



Daraus ergibt sich folgende grundsätzliche Bewertung:

| Information                                             | Separate Übermittlung erforderlich?       |
| ------------------------------------------------------- | ----------------------------------------- |
| Ursprünglicher Listenpreis                              | Nein                                      |
| Interne Rabattkalkulation                               | Nein                                      |
| Bereits eingerechneter Rabattprozentsatz                | Nein                                      |
| Bereits eingerechneter Rabattbetrag                     | Nein                                      |
| Tatsächlich berechneter Einzelpreis                     | Ja                                        |
| Tatsächlich berechneter Positionsbetrag                 | Ja                                        |
| Korrekte Nettobeträge                                   | Ja                                        |
| Umsatzsteueraufschlüsselung                             | Ja                                        |
| Noch nicht berücksichtigte vereinbarte Entgeltminderung | Ja, zumindest durch ausreichenden Hinweis |
| Interne Konditionshistorie                              | Nein                                      |
| Vollständige Konditionsvereinbarung als Rechnungsanhang | Grundsätzlich nein                        |

**Dentalrechtliche Besonderheit:** Zusätzlich zum Umsatzsteuerrecht sind §§ 9 und 10 GOZ zu berücksichtigen. Insbesondere müssen die tatsächlich entstandenen Laborkosten sowie die einzelnen Leistungen und direkt zurechenbaren Materialien mit ihren Preisen nachvollziehbar bleiben.

Datensparsamkeit darf also nicht dazu führen, dass erforderliche zahntechnische Leistungspositionen verschwinden oder die Praxis gegenüber dem Patienten höhere als die tatsächlich entstandenen Kosten abrechnet.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.gesetze-im-internet.de\&sz=32)

Einzelnorm+1



# **7. Empfohlenes Minimum für eine Dentallaborsoftware**

Ich würde bei der Entwicklung der Rechnungslogik grundsätzlich drei Ausgabemodelle unterstützen.

## **Modell 1 – Kompakt**

Standardmodell für maximale Datensparsamkeit

| BT     | Inhalt                                 |
| ------ | -------------------------------------- |
| BT-146 | Bereits rabattierter Einzelpreis       |
| BT-131 | Tatsächlicher Positionsbetrag          |
| BT-20  | Konditionshinweis, sofern erforderlich |

Sämtliche separaten Rabattfelder entfallen, sofern kein separat dargestellter Rabatt und keine weitere ausstehende Entgeltminderung vorliegt.

## **Modell 2 – Detailliert**

Für Praxen, die explizite Rabatte auswerten möchten

| BT     | Inhalt                  |
| ------ | ----------------------- |
| BT-146 | Einzelpreis nach Rabatt |
| BT-147 | Einzelpreisrabatt       |
| BT-148 | Einzelpreis vor Rabatt  |
| BT-131 | Positionsbetrag         |

Ursprüngliche Preise und Nachlässe bleiben nachvollziehbar.

## **Modell 3 – Pauschaler Nachlass**

Für einen separat ausgewiesenen Rabatt auf die Rechnung oder Arbeitsleistungen

| BT     | Inhalt                          |
| ------ | ------------------------------- |
| BT-92  | Rabattbetrag                    |
| BT-95  | Steuerkategorie                 |
| BT-96  | Steuersatz, soweit erforderlich |
| BT-97  | Rabattgrund, alternativ BT-98   |
| BT-107 | Summe der Dokumentenrabatte     |

Der Prozentsatz und die Bemessungsgrundlage können bei reinen Betragsrabatten entfallen.

Die übrigen gesetzlichen und formatspezifischen Pflichtfelder der E-Rechnung sind selbstverständlich bei allen drei Modellen zusätzlich zu befüllen.

# **8. Abschließende Entscheidungsmatrix**

| Geschäftsvorfall im Dentallabor           | Empfohlene minimale Abbildung                      |
| ----------------------------------------- | -------------------------------------------------- |
| Individuelle Kundenpreisliste             | BT-146                                             |
| Individueller BEL-/BEB-Preis              | BT-146                                             |
| Eingerechneter Rabatt auf Einzelpreis     | BT-146                                             |
| Expliziter Einzelpreisrabatt              | BT-146, BT-147, BT-148                             |
| Expliziter Positionsrabatt                | BT-136 + BT-139 oder BT-140                        |
| Expliziter Rechnungsrabatt                | BT-92, BT-95, ggf. BT-96, BT-97 oder BT-98, BT-107 |
| Tatsächliche Leistungskorrektur           | Negative Menge BT-129                              |
| Skonto auf Monatsaufstellung              | BT-20 mit Konditionsverweis                        |
| Zukünftiger Bonus                         | BT-20 mit Konditionsverweis                        |
| Keine Rabatt- oder Konditionsvereinbarung | Keine zusätzlichen Rabattfelder                    |

# **9. Fazit und Entwicklungsempfehlung**

**So viele Informationen wie nötig, so wenige wie möglich.**

Für eine Dentallaborsoftware würde ich die interne Konditionsverwaltung vollständig von der externen Rechnungsdarstellung trennen.

**Interne Datenhaltung**

Listenpreise · Sonderpreise · Rabatte · Skonto · Konditionshistorie · Controlling

**Kundenbezogene Ausgabekonfiguration**

Kompakt · Detailliert · Separater Nachlass

**ZUGFeRD 2.3**

CII

**XRechnung 3**

CII / UBL

Meine allgemeinen Entwicklungsgrundsätze wären:

- Nicht benötigte optionale XML-Tags vollständig weglassen.
- Keine künstlichen Rabattfelder mit 0,00 € oder 0 % erzeugen.
- Bereits eingerechnete Rabatte nicht nochmals übermitteln müssen.
- Separat ausgewiesene Nachlässe bevorzugt über die vorgesehenen Rabattstrukturen abbilden.
- Keine doppelte Verrechnung von Rabatten.
- Keine vorzeitige Verrechnung von bedingtem Skonto.
- Übereinstimmende kaufmännische Darstellung in PDF und XML gewährleisten.
- Vollständige interne Nachvollziehbarkeit der ursprünglichen Kalkulation sicherstellen.

## **Quellen und Spezifikationen**

| Quelle                                                                                                                                                                                      | Relevanz                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| [§ 14 UStG](https://www.gesetze-im-internet.de/ustg_1980/__14.html?utm_source=chatgpt.com)                                                                                                  | Gesetzliche Rechnungspflichtangaben      |
| [§ 9 GOZ](https://www.gesetze-im-internet.de/goz_1987/__9.html?utm_source=chatgpt.com)                                                                                                      | Tatsächlich entstandene Laborkosten      |
| [§ 10 GOZ](https://www.gesetze-im-internet.de/goz_1987/__10.html?utm_source=chatgpt.com)                                                                                                    | Detaillierung zahntechnischer Leistungen |
| [KoSIT / FeRD – Empfehlungen zu Pflichtangaben vom 25.07.2025](https://xeinkauf.de/app/uploads/2025/07/Empfehlungen_Pflichtangaben_E-Rechnung_gem_UStG_20250725.pdf?utm_source=chatgpt.com) | Insbesondere Seiten 5 und 6              |
| [Spezifikation XRechnung 3.0.2](https://xeinkauf.de/app/uploads/2024/07/XRechnung-v3.0.2.pdf?utm_source=chatgpt.com)                                                                        | Business Terms und Geschäftsregeln       |
| [ZUGFeRD 2.3](https://www.ferd-net.de/publikationen-produkte/publikationen/detailseite/zugferd-23-deutsch?utm_source=chatgpt.com)                                                           | Technische Spezifikation                 |
| [EN16931-Geschäftsregeln](https://docs.peppol.eu/poacc/billing/3.0/rules/ubl-tc434/?utm_source=chatgpt.com)                                                                                 | Pflichtangaben und Berechnungsregeln     |

Die Übersicht ist bewusst auf ZUGFeRD 2.3 im Profil EN16931 und XRechnung 3 beschränkt. Die Feldzuordnungen und Geschäftsregeln wurden anhand der veröffentlichten Spezifikationen geprüft, jedoch nicht anhand vollständiger Testrechnungen validiert.

**Unter dem Strich ist BT-146 für bereits eingerechnete Preisnachlässe und BT-20 für noch ausstehende vereinbarte Konditionen die datensparsamste Lösung.** Alle anderen Rabattfelder kommen erst dann hinzu, wenn der konkrete Geschäftsvorfall oder die gewünschte Rechnungsdarstellung sie tatsächlich benötigt.
