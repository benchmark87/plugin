# Teil 5: Interface-Konzept

Stand: 28. November 2026, aus dem Interview vom selben Tag. Beschreibt Oberflächen und Abläufe, nicht deren technische Umsetzung. Konzeptdokument, kein Code.

## 1. Übersicht

| Oberfläche | Nutzende | Stufe 1 (Plugin) | Stufe 2 (Applikation) |
|---|---|---|---|
| Lesesicht | Stakeholder des Unternehmens | Microsite als statisches Paket, vom Unternehmen gehostet | Unverändert, zusätzlich automatische Aktualisierung |
| Register und Freigabe | Nachhaltigkeitsverantwortliche | Excel-Register, Vorschau der Microsite, Freigabe über Microsoft Teams oder Vergleichbares | Cockpit |
| Briefing | CFO, Geschäftsleitung, Verwaltungsrat | PDF oder Folien | Unverändert |
| Review-Ansicht | greenstarter und Unternehmen | Interaktive Ansicht | Unverändert, im Cockpit integriert |
| Demo-Modus | greenstarter für Akquise, Schulung, Lehre | Fiktives Unternehmen | Unverändert |

## 2. Lesesicht

### 2.1 Grundsätze

- **Ort:** eigene Microsite, etwa auf einer Subdomain des Unternehmens (zum Beispiel `nachhaltigkeit.unternehmen.com`). Gehostet vom Unternehmen, im Sinne von White Label.
- **Alle Linsen sind offen.** Lesende können zwischen den Linsen wechseln und sie vergleichen. Das ist eine bewusste Gestaltungsentscheidung: Niemand soll dem Unternehmen vorwerfen können, es erzähle verschiedenen Gruppen verschiedene Geschichten.
- **Belege auf Klick.** Jede Aussage trägt einen Verweis. Ein Klick öffnet die Fundstelle mit Originalwortlaut, Dokument, Seite und Belegart (etwa «extern geprüft, Limited Assurance»). Ein zweiter Link führt direkt in den Bericht.
- **Barrierefrei** von Beginn an. Zielmarke: WCAG 2.2, Stufe AA.
- **Mobil zuerst.** Die Seite ist für das Smartphone entworfen und skaliert auf grössere Bildschirme.
- **Deutsch und Englisch** mit Sprachwahl auf jeder Seite.

### 2.2 Einstieg

Kopf im Corporate Design mit Bild und kurzer Einleitung, darunter die Frage «Was interessiert Sie?» mit einer Kachel pro Linse, benannt nach dem Geschäftsmodell (etwa «Passagiere» statt «Kunden»). Kanäle können direkt in eine Linse führen, etwa ein Link aus dem Investor-Relations-Bereich. Ein Verweis auf den vollständigen Bericht ist immer sichtbar.

### 2.3 Linsenseite (One-Pager)

Aufbau von oben nach unten:

1. **Kopf:** Name der Linse, Berichtsjahr, Stand der Seite.
2. **Kernbotschaften:** drei bis fünf, jeweils mit Kennzahl und Belegverweis.
3. **Kennzahlen:** die für diese Linse ausgewählten Werte, mit Zeitreihe, wo vorhanden.
4. **Fallbeispiel, Bild, Zitat (optional):** nur aus dem Bericht oder den Kanälen des Unternehmens, als Claims im Register geführt. Ein Zitat der Geschäftsleitung muss so veröffentlicht worden sein.
5. **Wo wir noch nicht sind:** berichtete negative Auswirkungen, Zielverfehlungen und offene Baustellen, die für diese Linse relevant sind (Balance-Prüfung, Teil 3, P13).
6. **Andere Linsen ansehen.**
7. **Dialog:** Kontaktformular (Abschnitt 7).
8. **Download** der Seite als PDF.
9. **Fusszeile:** Hinweis, dass die Seite Aussagen aus dem Bericht des Unternehmens zusammenfasst, mit Verweis darauf. Kein Hinweis auf greenstarter.

Die Prüfstufen aus dem Regelwerk erscheinen nicht in der Lesesicht. Sichtbar ist die Belegart. Veröffentlicht wird ohnehin nur, was die Prüfung bestanden hat.

## 3. Corporate Design

Zum Start werden Farben, Schriften, Logo, Bildsprache und Tonalität aus Website und Bericht übernommen und vom Unternehmen mit der Freigabe der Microsite bestätigt. Brand Guidelines sind nicht nötig, werden aber verwendet, wenn das Unternehmen sie liefert.

Bild- und Schriftrechte werden zum Start einfach gehalten, mit zwei Leitplanken: Bilder stammen ausschliesslich aus den eigenen Kanälen des Unternehmens, und das Unternehmen bestätigt bei der Freigabe, dass es sie für die Microsite verwenden darf. Ist die Lizenz einer Webschrift unklar, wird eine ähnliche frei lizenzierte Schrift verwendet.

## 4. Register und Freigabe

**Stufe 1:** kein eigenes Cockpit. Die Nachhaltigkeitsverantwortlichen arbeiten mit dem Excel-Register (Teil 4), einer Vorschau der Microsite und dem Review, sofern beauftragt. Die Vier-Augen-Freigabe läuft über Microsoft Teams oder ein vergleichbares Werkzeug des Unternehmens, etwa mit einer Genehmigungsanfrage pro Freigabepaket. Das Ergebnis jeder Freigabe wird ins Register übernommen.

**Stufe 2:** Cockpit mit Registeransicht, Filtern, Relevanzmatrix, Vorschau jeder Linse, Freigabe-Workflow und Hinweisen auf veraltete Aussagen und neue Regelwerk-Versionen. Die Spezifikation folgt mit Stufe 2.

## 5. Review-Ansicht

Interaktive Ansicht, die greenstarter dem Unternehmen im Rahmen eines Review-Mandats bereitstellt. Sie ist nicht öffentlich.

**Inhalte:**

- Übersicht der Befunde nach Thema und Kanal
- Liste aller Befunde mit Muster, Stufe, Begründung, Fundstelle und Verbesserungsvorschlag, filterbar
- Die wichtigsten Massnahmen, priorisiert
- Lücken zwischen Wesentlichkeitsanalyse und Kommunikation
- Ziel-Kontinuität über die Jahre (P16)
- Einordnung nach der Doughnut-Ökonomie
- Widersprüche zu externen Quellen

Für die Ablage wird zusätzlich ein PDF-Export angeboten.

## 6. Briefing für CFO, Geschäftsleitung und Verwaltungsrat

Höchstens zwei Seiten PDF oder fünf Folien, im Corporate Design, nur intern.

| PDF | Folien |
|---|---|
| Seite 1: Business Case auf einen Blick, Chancen und Risiken in Beträgen mit Bandbreiten, kurz-, mittel- und langfristig | 1: Kernaussage und Entscheidungsbedarf |
| Seite 2: Handlungsoptionen mit Kosten und Nutzen, inklusive Nichtstun, und der Entscheidungsbedarf | 2: Risiken in Beträgen |
| | 3: Chancen in Beträgen |
| | 4: Handlungsoptionen inklusive Nichtstun |
| | 5: Empfehlung und nächste Schritte |

Annahmen und Quellen stehen im Anhang oder in den Notizen, damit der Hauptteil kurz bleibt.

## 7. Dialog

Jede Linsenseite hat ein Kontaktformular. Es erfasst die Linse und optional die Kernbotschaft, auf die sich die Rückmeldung bezieht, damit sie dem Claim zugeordnet werden kann (Teil 4). Die Rückmeldungen gehen an die Nachhaltigkeitsverantwortlichen.

Weil die Microsite statisch ist, leitet das Formular an ein System des Unternehmens weiter, etwa ein bestehendes Formularwerkzeug oder eine Funktionsadresse. Es braucht eine Datenschutzerklärung nach DSG und DSGVO. Die Einzelheiten folgen in Teil 7.

## 8. Weitere Formate

| Format | Zum Start |
|---|---|
| Video- oder Audioskript | Nur Skript, rund 60 bis 90 Sekunden pro Linse |
| Social-Media-Posts | LinkedIn |
| Textbausteine | Newsletter, Produktseiten, Präsentationen für Investor Relations, Intranet |

Alle Formate stammen aus denselben freigegebenen Claims und unterliegen derselben Prüfung. Gekürzte Formate wie Posts werden zusätzlich auf Teil-als-Ganzes (P4) und Vagheit (P3) geprüft, weil diese Muster bei Verkürzung am häufigsten auftreten.

## 9. Demo-Modus

Ein fiktives Unternehmen mit fiktivem Bericht, eigenem Corporate Design und allen Linsen, Befunden und Formaten. Es wird für Akquise, Schulungen und die Lehre an FFHS und BFH verwendet, ohne echte Firmendaten zu zeigen. Damit die Demo glaubwürdig bleibt, enthält sie absichtlich Aussagen jeder Prüfstufe, auch nicht konforme. Sie ist als fiktiv gekennzeichnet.

## 10. Entscheide aus Teil 5

| Nr. | Frage | Status |
|---|---|---|
| 5.1 | Ort der Lesesicht | Entschieden: Microsite, etwa auf einer Subdomain |
| 5.2 | Aufbau des One-Pagers | Entschieden, mit Fallbeispiel, Bild und Zitat als optionalen Elementen |
| 5.3 | Sichtbarkeit der Belege | Entschieden: Verweis, Details auf Klick |
| 5.4 | Wechsel zwischen Linsen | Entschieden: alle Linsen offen und vergleichbar |
| 5.5 | Barrierefreiheit | Entschieden: WCAG 2.2 AA |
| 5.6 | Corporate Design | Entschieden: Übernahme aus Website und Bericht, Freigabe durch Unternehmen |
| 5.7 | Bild- und Schriftrechte | Entschieden: einfach, mit zwei Leitplanken |
| 5.8 | Cockpit | Entschieden: erst in Stufe 2 |
| 5.9 | Freigabekanal | Entschieden: Microsoft Teams oder Vergleichbares |
| 5.10 | Form des Reviews | Entschieden: interaktive Ansicht |
| 5.11 | Inhalte des Reviews | Entschieden |
| 5.12 | Format des Briefings | Entschieden: höchstens 2 Seiten PDF oder 5 Folien |
| 5.13 | Dialog | Entschieden: Kontaktformular |
| 5.14 | Weitere Formate | Entschieden: Skript, LinkedIn, Textbausteine für vier Kanäle |
| 5.15 | Demo-Modus | Entschieden: ja |
| 5.16 | Prüfstufen in der Lesesicht | Entschieden: nur die Belegart ist sichtbar |
