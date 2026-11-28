# Teil 4: Claim-Modell

Stand: 28. November 2026, aus dem Interview vom selben Tag. Ersetzt das Beispiel im Outline v0.1, Abschnitt 5. Konzeptdokument, kein Code.

## 1. Was ein Claim ist

Ein Claim ist **die kleinste Aussage, die für sich allein belegt oder widerlegt werden kann**. Ein Satz mit zwei Kennzahlen ergibt zwei Claims. Bei Fliesstext ohne Kennzahlen wird so weit zerlegt, bis jede Einheit eine eigene prüfbare Behauptung enthält. Der umgebende Satz wird als Kontext mitgespeichert, damit die Aussage nicht aus dem Zusammenhang gerissen wird.

**Quellen von Claims** sind Text, Tabellen und Grafiken. Werte, die nur aus einer Grafik abgelesen werden können, erhalten die Kennzeichnung «aus Grafik abgelesen» mit der Ablesegenauigkeit. Wo derselbe Wert auch in Text oder Tabelle steht, gilt diese Fundstelle.

## 2. Arten von Claims

| Art | Beispiel |
|---|---|
| Fakt | «Die Scope-1- und -2-Emissionen sanken 2025 gegenüber 2019 um 42 %.» |
| Ziel | «Netto-Null bis 2040.» |
| Zusage | «Wir beziehen ab 2027 ausschliesslich zertifizierten Rohstoff X.» |
| Absicht | «Wir prüfen den Einstieg in Kreislaufmodelle.» |
| Methodenangabe | «Die Emissionen werden nach GHG Protocol berechnet, Scope 2 marktbasiert.» |
| Governance-Angabe | «Der Verwaltungsrat ist für die Klimastrategie zuständig.» |
| Werbeaussage | «Führend in nachhaltiger Mobilität.» |

Methodenangaben sind nicht nur eigene Claims, sie sind auch Belege für andere Claims: Eine Emissionskennzahl ohne verknüpfte Methodenangabe erfüllt das Transparenzmuster P1 nicht vollständig.

## 3. Klassen von Claims

| Klasse | Herkunft | Verwendung |
|---|---|---|
| Öffentlich | Vom Unternehmen veröffentlicht (Bericht, Website, weitere Kanäle) | Alle Linsen, sofern freigegeben |
| Intern | Vom Unternehmen bereitgestellt, nicht veröffentlicht | Nur CFO-Linse (internes Briefing); technisch nie in öffentlichen Linsen |
| Extern | Dritte: Medien, NGO-Analysen, Kontroversen-Datenbanken, Gerichtsurteile, Ratings | Nur Konsistenzprüfung und separater Review; erscheint nie als Aussage des Unternehmens in einer Linse |

Externe Quellen erhalten eine Einschätzung ihrer Verlässlichkeit (etwa Gerichtsurteil vor Fachanalyse vor Medienbericht). Ein Widerspruch zwischen einem externen und einem öffentlichen Claim führt zu einem Befund nach Muster P11 (Konsistenz), nicht zu einer automatischen Abstufung. Kontroversen-Datenbanken sind in der Regel lizenzpflichtig.

## 4. Felder

Pflichtfelder sind fett. Optionale Felder werden gefüllt, wo die Quelle es hergibt.

| Gruppe | Feld | Inhalt |
|---|---|---|
| Identität | **ID, Version** | Eindeutige Kennung, fortlaufende Version |
| | Vorgänger | Verweis auf den entsprechenden Claim im Vorjahresbericht (Abschnitt 6) |
| Inhalt | **Text original, Sprache original** | Wortlaut der Quelle |
| | **Kontext** | Umgebender Satz oder Absatz |
| | **Fassung DE, Fassung EN** | Übersetzung, wo die Originalsprache abweicht |
| | **Art** | Eine der sieben Arten aus Abschnitt 2 |
| | Kennzahl | Wert, Einheit, Basisjahr, Berichtsjahr, Zieljahr |
| | **Geltungsbereich** | Konzern, Segment, Standort, Produkt oder Dienstleistung |
| Herkunft | **Klasse** | Öffentlich, intern, extern |
| | **Quelle** | Dokument mit Version, Seite und Abschnitt oder URL, Kanal, Abrufdatum |
| | **Fundstellentyp** | Text, Tabelle, Grafik (mit Ablesegenauigkeit) |
| Einordnung | **Thema** | ESRS-Thema und Unterthema als Hauptsystematik |
| | Abbildung GRI, SASB | Entsprechende Angabe im jeweiligen Standard |
| | IRO-Bezug | Verweis auf Auswirkung, Risiko oder Chance aus der Wesentlichkeitsanalyse |
| | Rahmenwerk | Standard, nach dem die Aussage berichtet wird |
| Beleg | **Belegart** | Reasonable Assurance, Limited Assurance, Zertifikat Dritter, Methodenbericht oder Studie, interne Daten, kein Beleg |
| | Belegdokument | Verweis auf das Dokument mit Datum |
| | Verknüpfte Methodenangabe | Verweis auf den Claim der Art Methodenangabe |
| Prüfung | **Stufe** | Eine der sechs Stufen aus Teil 3 |
| | **Befunde** | Je Befund: Muster (P1 bis P16), Begründung, Verbesserungsvorschlag, Urteil durch Regel, Modell oder Mensch |
| | **Regelwerk-Version** | Version, gegen die geprüft wurde |
| Relevanz | **Relevanz pro Linse** | Wert pro Linse |
| | **Herkunft der Gewichtung** | Wesentlichkeitsanalyse, Standardgewichtung oder dokumentierte Anpassung |
| Varianten | Fassung pro Linse und Sprache | Zielgruppengerechte Formulierung im Rahmen des Originals |
| Freigabe | **Status** | Entwurf, in Prüfung, freigegeben, zurückgezogen |
| | **Vier-Augen-Freigabe** | Zwei Personen mit Datum |
| | IR- oder Rechtsfreigabe | Pflicht für die Investorenlinse |
| Zeit | **Veraltet ab** | Nach Regel aus Teil 3: neuer Bericht oder 18 Monate nach Ende der Berichtsperiode |
| | Zielstatus | Nur bei Zielen und Zusagen (Abschnitt 6) |
| Feedback | Rückmeldungen | Verknüpfte Rückmeldungen aus den Linsen (Abschnitt 7) |
| Protokoll | **Änderungshistorie** | Jede Änderung mit Person, Datum, Begründung |

## 5. Gewichtung ohne Wesentlichkeitsanalyse

Liegt keine veröffentlichte doppelte Wesentlichkeitsanalyse vor, etwa bei einem reinen GRI-Bericht, greift eine **Standardgewichtung pro Linse**. Sie wird aus den Leitfragen und Schwerpunkten der Linsen (Teil 2) abgeleitet und ist Teil der offenen Methodik. Das Unternehmen kann sie anpassen. Jede Anpassung wird im Vier-Augen-Prinzip freigegeben und mit Begründung dokumentiert. Die Balance-Prüfung (P13) gilt unverändert, sodass eine Anpassung negative Auswirkungen nicht aus einer Linse herausgewichten kann.

## 6. Entwicklung über die Jahre

Mit jedem neuen Bericht werden Claims mit ihren Vorgängern verknüpft. Das macht Zeitreihen sichtbar und vor allem den Verlauf von Zielen und Zusagen.

| Zielstatus | Bedeutung |
|---|---|
| Erreicht | Ziel ist erfüllt und belegt |
| Auf Kurs | Fortschritt entspricht dem Pfad zu den Zwischenzielen |
| Nicht auf Kurs | Fortschritt bleibt hinter dem Pfad zurück |
| Verfehlt | Zieljahr ist vorbei, Ziel nicht erreicht |
| Angepasst | Ziel wurde verändert, die Änderung ist offengelegt und begründet |
| Still fallen gelassen | Ziel erscheint im neuen Bericht nicht mehr, ohne Erklärung |

«Still fallen gelassen» und «angepasst ohne Begründung» werden als neues Prüfmuster **P16 Ziel-Kontinuität** ins Regelwerk aufgenommen (Teil 3).

## 7. Feedback am Claim

Rückmeldungen aus den Linsen werden den Claims zugeordnet, auf die sie sich beziehen. So wird sichtbar, welche Aussagen Fragen, Zweifel oder Widerspruch auslösen. Zum Start gehen die Rückmeldungen an die Nachhaltigkeitsverantwortlichen (Teil 2). Die Zuordnung zu Claims schafft die Grundlage, sie später in die Wesentlichkeitsanalyse einfliessen zu lassen.

## 8. Nachweis für die Prüfung

Das Register ist so aufgebaut, dass es als Nachweis für die externe Prüfung (Limited Assurance) dienen kann, in der Logik einer Nachweisakte. Daraus folgen Anforderungen:

- **Nichts wird überschrieben.** Korrekturen erzeugen eine neue Version, die alte bleibt erhalten.
- **Lückenlose Herkunft.** Jeder Claim führt auf Dokument, Version und Fundstelle zurück, jeder Beleg auf ein Dokument mit Datum.
- **Nachvollziehbare Urteile.** Jeder Befund nennt Regelwerk-Version, Muster, Begründung und ob Regel, Modell oder Mensch geurteilt hat.
- **Prüferexport.** Ein Export pro Berichtsperiode mit allen Claims, Belegen, Befunden, Freigaben und der Änderungshistorie.

## 9. Handhabung und Eigentum

**Bearbeitung in Excel.** Nachhaltigkeitsverantwortliche sehen und bearbeiten das Register als Tabelle, die sich in Excel öffnen lässt. Das eigentliche Register bleibt strukturiert gespeichert. Beim Zurückspielen einer bearbeiteten Tabelle wird jede Änderung gegen das Modell geprüft und als neue Version mit Protokoll übernommen. Ungültige Änderungen werden zurückgewiesen und erklärt.

**Sprachen.** Claims werden in der Originalsprache gespeichert, mit Fassungen auf Deutsch und Englisch.

**Eigentum.** Das Register gehört dem Unternehmen. Es kann jederzeit vollständig exportiert und ohne greenstarter weiterverwendet werden, in einem offenen, dokumentierten Format. Das Datenmodell ist Teil der offenen Methodik (CC BY 4.0).

## 10. Entscheide aus Teil 4

| Nr. | Frage | Status |
|---|---|---|
| 4.1 | Definition eines Claims | Entschieden: kleinste für sich belegbare oder widerlegbare Aussage |
| 4.2 | Arten von Claims | Entschieden: sieben Arten inklusive Methoden- und Governance-Angaben |
| 4.3 | Grafiken als Quelle | Entschieden: ja, mit Kennzeichnung |
| 4.4 | Thematische Systematik | Entschieden: ESRS als Hauptsystematik, GRI und SASB abgebildet |
| 4.5 | Gewichtung ohne Wesentlichkeitsanalyse | Entschieden: Standardgewichtung, anpassbar |
| 4.6 | Register als Nachweis für die Prüfung | Entschieden: ja |
| 4.7 | Externe Quellen | Entschieden: ja, als eigene Klasse |
| 4.8 | Verknüpfung über die Jahre | Entschieden: ja, mit neuem Prüfmuster P16 |
| 4.9 | Feedback am Claim | Entschieden: ja |
| 4.10 | Bearbeitung in Excel | Entschieden: ja |
| 4.11 | Sprachen | Entschieden: Original mit Fassungen DE und EN |
| 4.12 | Eigentum und Export | Entschieden: vollständig exportierbar, nutzbar ohne greenstarter |
