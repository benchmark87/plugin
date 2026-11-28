# Teil 7: Betrieb, Rahmen und Pilotplan

Stand: 28. November 2026, aus dem Interview vom selben Tag. Konzeptdokument, kein Code.

## 1. Daten und Datenschutz

**Verarbeitungsort:** ausschliesslich in der Schweiz und in der EU.

Für öffentliche Berichte und Websites, die Grundlage der Testversion und der meisten Linsen, ist das unkritisch, weil keine vertraulichen oder personenbezogenen Daten verarbeitet werden. Anders bei den internen Zahlen für das CFO-Briefing (Teil 2) und bei Rückmeldungen aus dem Kontaktformular. Vor dem ersten Mandat mit internen Daten ist deshalb zu klären, wie die Analyse mit Claude so aufgesetzt werden kann, dass die Verarbeitung in der Schweiz oder der EU bleibt (Optionen der Anbieter, Vertragsgrundlagen zur Auftragsverarbeitung). Bis das geklärt ist, werden keine internen Daten verarbeitet.

**Rückmeldungen aus dem Kontaktformular** gehen direkt in ein System des Unternehmens (Teil 5). greenstarter erhält sie nur, wenn das Unternehmen sie für ein Review-Mandat bereitstellt, und dann ohne Namen und Kontaktangaben.

**Aufbewahrung:** Die Kopie der Mandatsdaten bei greenstarter wird sechs Monate nach Abschluss eines Mandats gelöscht. Das Register selbst gehört dem Unternehmen und bleibt dort, auch als Nachweis für die Prüfung (Teil 4). Bei wiederkehrenden Mandaten (jährliche Aktualisierung) beginnt die Frist mit dem Ende des letzten Mandats.

## 2. Verträge und Haftung

**Berufshaftpflicht:** vorhanden.

**Haftungsbegrenzung:** vorgesehen, Höhe offen. Der Hinweis, dass das Werkzeug keine Rechtsberatung ist (Teil 3), steht im Vertrag und im Produkt.

**Vertraulichkeit:** Grosse kotierte Unternehmen werden ihre eigenen Vertraulichkeitsvereinbarungen vorlegen. Damit diese das Geschäftsmodell nicht aushebeln, prüft greenstarter jede Vereinbarung auf drei Punkte:

1. **Weiterentwicklung der Methodik:** Erkenntnisse aus dem Mandat dürfen in anonymisierter Form in die offene Methodik einfliessen, etwa neue Prüfmuster oder Begriffe. Keine Kundendaten, keine Rückschlüsse auf das Unternehmen.
2. **Verarbeitung mit KI:** Die Vereinbarung erlaubt die Analyse mit Claude im Rahmen von Abschnitt 1.
3. **Löschfrist:** Die Vereinbarung ist mit der Löschung nach sechs Monaten vereinbar.

## 3. Gratis-Testversion

**Inhalt:**

- eine Linse nach Wahl als One-Pager
- eine Zusammenfassung der Basis-Compliance mit den fünf wichtigsten Befunden
- ein Ausschnitt aus dem Claim-Register

Alles beruht auf dem öffentlichen Bericht. Die Testversion geht nur an das Unternehmen und wird nicht veröffentlicht.

**Zugang:** Jedes Unternehmen kann eine Testversion anfragen. Voraussetzung ist ein Bericht nach einem anerkannten Standard (GRI, ESRS, SASB oder vergleichbar), weil das Werkzeug darauf aufbaut. Damit Anfragen den Betrieb nicht überlasten, wird die Testversion so weit standardisiert, dass sie wenig persönliche Zeit braucht, und bei Bedarf über eine Warteliste mit monatlicher Kapazitätsgrenze geführt.

## 4. Pilotplan

### 4.1 Testfälle

Interne Testfälle mit öffentlichen Berichten, ohne Beteiligung der Unternehmen und ohne Veröffentlichung (Teil 1):

1. **SAP:** stark strukturierter Bericht, geeignet zum Kalibrieren von Claim-Extraktion und Register.
2. **Lufthansa:** hohes Transitionsrisiko, geeignet für Prüfregelwerk, Zukunftsaussagen, Kompensation und die Frage «Was bewirkt mein Franken?» pro Passagierkilometer.
3. **Patagonia:** Kontrastfall mit anderem Berichtsstil und Steward Ownership, nicht börsenkotiert.

### 4.2 Testlesende

- **Studierende an FFHS und BFH** beurteilen die Kundenlinse und die Investorenlinse. Die Teilnahme ist freiwillig und wird nicht benotet.
- **Fachleute aus dem Netzwerk von greenstarter** beurteilen die CFO-Linse und die drei Investoren-Untergruppen.

### 4.3 Messgrössen

| Messgrösse | Vorgehen |
|---|---|
| Zeit bis zur relevanten Information | Testlesende suchen eine vorgegebene Information mit und ohne Werkzeug |
| Verständlichkeit | Einschätzung durch Testlesende pro Linse |
| Übereinstimmung der Prüfung | Feste Regeln, Modellurteil und Urteil von greenstarter auf derselben Stichprobe (Teil 3) |
| Wiedererkennung | Nachhaltigkeitsverantwortliche erkennen ihr Unternehmen in den Sichten wieder (erst mit echten Unternehmen, ab Phase 5) |
| Investoren-Untergruppen | Bevorzugen die Untergruppen ihre eigene Sicht gegenüber einer gemeinsamen? (Teil 2) |

### 4.4 Phasen

**Zeitbudget:** 2 Stunden pro Woche durch dich. Ausarbeitung, Recherche und Bau übernimmt Claude. Deine Zeit geht in Entscheide, fachliche Durchsicht, das Expertenurteil für den Prüfungstest und die Koordination der Testlesenden. Die Dauer der Phasen richtet sich nach diesem Engpass.

| Phase | Inhalt | Ergebnis | Deine Zeit (Schätzung) | Zeitraum (Richtwert) |
|---|---|---|---|---|
| 0 | Methodische Grundlagen fertigstellen: Begriffslisten DE und EN, Linsen-Vorlagen, Standardgewichtung, Formulierung der Prüfregeln | Methodik Version 1.0 | rund 12 h | Dezember 2026 bis Januar 2027 |
| 1 | Plugin für Stufe 1 bauen, mit Demo-Unternehmen als erstem Testobjekt | Lauffähiges Plugin, Demo-Modus | rund 8 h | Februar 2027 |
| 2 | Testfall SAP | Kalibriertes Claim-Register | rund 6 h | März 2027 |
| 3 | Testfälle Lufthansa und Patagonia, inklusive Expertenurteil für den Prüfungstest | Kalibriertes Prüfregelwerk | rund 12 h | März bis April 2027 |
| 4 | Testlesende an FFHS, BFH und im Netzwerk | Messergebnisse, Entscheid zu Investoren-Untergruppen und Modellurteil | rund 8 h | Mai 2027, im Frühlingssemester |
| 5 | Erste Gratis-Testversionen an anfragende Unternehmen | Rückmeldungen echter Nachhaltigkeitsverantwortlicher | rund 2 bis 3 h pro Testversion | ab Juni 2027 |
| 6 | Erstes bezahltes Mandat | Bestätigung des Geschäftsmodells | Mandatszeit | zweites Halbjahr 2027 |

Phase 0 ist bewusst vorangestellt: Die Methodik ist das Asset, das Plugin setzt sie um.

**Zeit sparen.** Das Expertenurteil in Phase 3 ist der grösste Einzelposten. Es lässt sich mit einer kleinen, gezielt gezogenen Stichprobe von Claims begrenzen. Phase 4 lässt sich mit der Lehre verbinden, wenn die Beurteilung der Linsen als Übung in ein Modul passt. Die Semestertermine an FFHS und BFH sind dafür mit der Modulplanung abzustimmen.

## 5. Schulung

**Formate:** offen, grundsätzlich ist alles möglich (Workshop, Kurs, E-Learning, Begleitung bei der ersten Anwendung). Der Demo-Modus (Teil 5) ist die gemeinsame Grundlage aller Formate.

**Nachweis:** Geschulte Personen erhalten einen Schulungsnachweis, kein Zertifikat und kein Siegel. Der Nachweis bezieht sich auf die Person, nie auf das Unternehmen.

## 6. Veröffentlichung der Methodik

**Ort:** auf der Website von greenstarter und in einem öffentlichen Repository auf GitHub.

**Rhythmus:** neue Versionen nach Bedarf, etwa bei Rechtsänderungen, neuen Prüfmustern oder Erkenntnissen aus Mandaten. Jede Version ist nummeriert und mit Änderungsprotokoll versehen. Kunden werden nicht separat informiert, sondern über die automatische Neuprüfung ihrer veröffentlichten Sichten (Teil 3): Wo eine neue Version eine Einstufung verändert, erhalten die Nachhaltigkeitsverantwortlichen eine Benachrichtigung.

## 7. Entscheide und offene Punkte aus Teil 7

| Nr. | Frage | Status |
|---|---|---|
| 7.1 | Verarbeitungsort | Entschieden: nur CH und EU. Offen: technische und vertragliche Umsetzung für Claude vor dem ersten Mandat mit internen Daten |
| 7.2 | Aufbewahrung | Entschieden: Löschung sechs Monate nach Mandatsende |
| 7.3 | Haftung | Berufshaftpflicht vorhanden, Höhe der Haftungsbegrenzung offen |
| 7.4 | Vertraulichkeit | Entschieden: Vereinbarungen der Unternehmen, Prüfung auf drei Punkte |
| 7.5 | Inhalt der Testversion | Entschieden |
| 7.6 | Zugang zur Testversion | Entschieden: offen für alle mit Bericht nach Standard, bei Bedarf Warteliste |
| 7.7 | Reihenfolge der Testfälle | Entschieden: SAP, Lufthansa, Patagonia |
| 7.8 | Testlesende | Entschieden |
| 7.9 | Messgrössen | Entschieden |
| 7.10 | Zeitbudget | Entschieden: 2 h pro Woche, Zeitplan in Abschnitt 4.4 |
| 7.11 | Schulungsformate | Offen |
| 7.12 | Schulungsnachweis | Entschieden: Nachweis, kein Zertifikat |
| 7.13 | Ort der Methodik | Entschieden: Website und öffentliches Repository |
| 7.14 | Rhythmus | Entschieden: nach Bedarf, mit Versionierung |
