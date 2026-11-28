# Outline v0.1 (Produktname offen)

Produktname offen. Stand: 28. November 2026. Dieses Dokument ist die Diskussionsgrundlage für Scope, Architektur und Interface, bevor Code entsteht.

## 1. Worum es geht

Unternehmen publizieren Nachhaltigkeitsaussagen in Berichten, auf der Website, in Ratings und in Produktkommunikation. Diese Aussagen sind für ein Generalpublikum geschrieben und damit für keine Zielgruppe wirklich passend: Kundinnen suchen den Bezug zum Produkt und zu ihrem Kaufentscheid, Investoren suchen vergleichbare Fakten und die Einordnung von Ratings, der CFO sucht die finanzielle Logik hinter Risiken und Chancen.

Das Werkzeug zerlegt die vorhandenen Aussagen in einzelne, belegte Claims, ordnet sie nach Relevanz pro Stakeholder und stellt sie im Corporate Design des Unternehmens als zielgruppenspezifische Sicht dar. Der zweite, gleichwertige Zweck ist die kritische Prüfung: Dieselbe Claim-Basis zeigt, wo Aussagen unbelegt, vage oder regulatorisch heikel sind und wo die Nachhaltigkeitsleistung selbst Lücken hat.

Das tragende Prinzip lautet **eine Wahrheit, viele Linsen**. Jede Stakeholder-Sicht kombiniert und gewichtet nur Claims, die im Register stehen und belegt sind. Keine Sicht darf eine Aussage enthalten, die nicht auf einen Claim mit Quelle zurückführbar ist. Damit wird die Zielgruppenansprache selbst zur Absicherung gegen Greenwashing, statt zu dessen Einfallstor.

## 2. Nutzergruppen des Werkzeugs

Es gibt drei Rollen, die das Werkzeug bedienen, und davon getrennt die Stakeholder, die das Ergebnis lesen.

| Rolle | Ziel | Typische Handlung |
|---|---|---|
| Nachhaltigkeitsverantwortliche im Unternehmen | Zielgruppengerecht kommunizieren, Aufwand senken | Quellen einspielen, Claims freigeben, Sichten publizieren |
| greenstarter als Betreiber, Berater, Trainer | Mandate effizient durchführen, kritischer Blick von aussen | Analyse fahren, Review-Bericht erstellen, Schulungen geben |
| Kommunikation / Marketing | Konsistenz zwischen Bericht, Website und Kampagnen | Sichten in Kanäle übernehmen, Texte prüfen lassen |

## 3. Stakeholder-Linsen (erste Fassung)

Jede Linse ist eine konfigurierbare Vorlage: Leitfragen, bevorzugte Kennzahlen, Detailtiefe, Tonalität, Format und regulatorische Leitplanken. Die Gewichtung pro Unternehmen sollte aus der Stakeholder-Einbindung der doppelten Wesentlichkeitsanalyse kommen, wo es eine gibt.

| Linse | Leitfrage | Inhalte im Vordergrund | Besondere Sorgfalt |
|---|---|---|---|
| Kundin / Kunde (B2C) | Was bewirkt mein Kauf, mein Franken? | Produkt-Impact, Lieferkette, Footprint und Handprint pro Franken oder Einheit, Labels | Höchstes Greenwashing-Risiko, siehe Abschnitt 6 |
| Geschäftskunde (B2B) | Hilft mir der Lieferant bei meinen eigenen Zielen und Pflichten? | Scope-3-relevante Daten, PCF, Zertifikate, Due-Diligence-Angaben, EcoVadis | Datenqualität und Methodik offenlegen |
| Investor / Analyst | Wo steht das Unternehmen, wie belastbar ist das? | ESG-Ratings mit Einordnung, Peer-Vergleich, Transitionsplan, Taxonomie-KPIs, Zielerreichung | Lizenzrechte an Ratingdaten, Vergleichbarkeit |
| CFO / Geschäftsleitung | Warum müssen wir das angehen, was kostet Nichtstun? | Finanzielle Effekte von Risiken und Chancen, CapEx/OpEx, CO2-Preisexposition, Finanzierungskonditionen | Annahmen und Bandbreiten statt Punktwerte |
| Verwaltungsrat | Ist die Strategie steuerbar und haftungsfest? | Governance, Zielpfad, Wesentlichkeit, Prüfstand, offene Risiken | Kurz, entscheidungsorientiert |
| Mitarbeitende / Talente | Ist das ein Arbeitgeber mit Haltung, und was ist mein Beitrag? | Arbeitsbedingungen, Purpose, Beteiligungsmöglichkeiten, interne Fortschritte | Glaubwürdigkeit nach innen |
| Lieferanten | Was wird von uns erwartet? | Code of Conduct, Anforderungen, Unterstützungsangebote | Klarheit über Pflichten |
| Behörden / Regulator | Werden Pflichten erfüllt? | Pflichtangaben mit Fundstellen | Vollständigkeit statt Auswahl |
| NGOs / Zivilgesellschaft / Medien | Wo sind die Schwachstellen, wird ehrlich berichtet? | Zielverfehlungen, Kontroversen, negative Auswirkungen, Massnahmen | Negatives darf nicht weggefiltert werden |
| Gemeinde / Region | Was bedeutet das Unternehmen für uns vor Ort? | Lokale Arbeitsplätze, Umweltwirkungen am Standort, Engagement | Lokaler Bezug |
| Stille Stakeholder (Natur, künftige Generationen) | Was würde fehlen, wenn niemand für sie spricht? | Planetare Grenzen, Biodiversität, langfristige Folgen, Doughnut-Einordnung | Optionales Differenzierungsmerkmal von greenstarter |

Eine Regel gilt für alle Linsen: Die Auswahl darf nur nach Relevanz gewichten, nicht nach Vorteilhaftigkeit. Wesentliche negative Auswirkungen bleiben in jeder Sicht sichtbar, wenn sie für diese Zielgruppe relevant sind. Das ist der Unterschied zwischen Zielgruppenkommunikation und Cherry Picking, und das Werkzeug muss ihn technisch erzwingen (Abschnitt 5, Balance-Prüfung).

## 4. Funktionsmodule

**M1 Quellen einlesen.** Nachhaltigkeitsbericht und Geschäftsbericht (PDF), Website (Crawl der Nachhaltigkeitsseiten und Produktseiten), Rating-Berichte, Ergebnisse der Wesentlichkeitsanalyse (IRO-Liste), optional interne Daten wie Produkt-Footprints. Jede Quelle wird mit Datum und Version abgelegt.

**M2 Claims extrahieren.** Texte werden in atomare Aussagen zerlegt. Ein Claim ist eine einzelne prüfbare Behauptung, etwa «Wir haben unsere Scope-1- und Scope-2-Emissionen seit 2019 um 42 % reduziert».

**M3 Claims klassifizieren.** Thema (ESRS-Themenstandard bzw. eigene Taxonomie), Bezug zu IRO aus der Wesentlichkeitsanalyse, Art (Fakt, Ziel, Zusage, Absicht, Werbeaussage), Quantifizierung, Basisjahr, Zeithorizont, Geltungsbereich (Konzern, Standort, Produkt), Beleg mit Fundstelle.

**M4 Substanz- und Greenwashing-Prüfung.** Regelbasierte und modellgestützte Prüfung jedes Claims gegen ein versioniertes Regelwerk (Abschnitt 6). Ergebnis pro Claim: Ampel, Befund, Begründung, Verbesserungsvorschlag.

**M5 Relevanz-Engine.** Matrix Claim × Stakeholder mit Relevanzwert, gespeist aus Linsen-Vorlage, Wesentlichkeitsanalyse und manueller Justierung. Daraus entstehen Kernbotschaften, Kennzahlen-Sets und Reihenfolge pro Linse.

**M6 Corporate Design und Sprache.** Extraktion von Farben, Schriften, Logo, Bildsprache und Tonalität aus Website und Bericht, abgelegt als Design-Tokens und Sprachprofil. Bilder nur aus eigenen Kanälen des Unternehmens und mit dessen Freigabe. Sprachen DE, FR, EN, IT nach Bedarf.

**M7 Ausgabe.** Stakeholder-Sichten als gebrandete Microsite oder Website-Modul mit Linsen-Wahl, zusätzlich Exporte (One-Pager pro Zielgruppe, Folien, Textbausteine für Newsletter oder Produktseiten). Jede Aussage verlinkt auf ihren Beleg.

**M8 Review-Bericht für greenstarter.** Die Aussensicht: Greenwashing-Risiken, Lücken zwischen Wesentlichkeit und Kommunikation, Widersprüche zwischen Kanälen (Website sagt mehr als der Bericht), schwache Belege, und darüber hinaus Vorschläge zur Verbesserung der Nachhaltigkeitsleistung selbst. Das ist das Beratungsprodukt.

**M9 Governance.** Freigabe-Workflow (kein Claim wird publiziert ohne Freigabe), Versionierung, Änderungsprotokoll, Ablaufdaten für Claims (eine Aussage zu 2024-Daten wird nach dem nächsten Bericht markiert).

## 5. Datenmodell im Kern

Das Claim-Register ist das Herzstück. Alles andere sind Sichten darauf. Das vollständige Modell steht in Teil 4 (docs/05-claim-modell.md), das Beispiel hier ist überholt.

```yaml
claim:
  id: CLM-0142
  text_original: "Wir haben unsere Scope-1- und -2-Emissionen seit 2019 um 42 % reduziert."
  quelle: { dokument: NB-2025.pdf, seite: 34, abgerufen: 2026-11-20 }
  kanal: [bericht, website]
  thema: E1-Klimawandel
  iro_bezug: [IRO-07]          # aus der Wesentlichkeitsanalyse
  art: fakt                    # fakt | ziel | zusage | absicht | werbeaussage
  kennzahl: { wert: -42, einheit: "%", basisjahr: 2019, berichtsjahr: 2025 }
  geltungsbereich: konzern
  beleg: { status: belegt, nachweis: "THG-Bilanz 2025, geprüft (limited assurance)" }
  pruefung: { ampel: gruen, befunde: [] }
  relevanz: { investor: 0.9, cfo: 0.7, kunde_b2c: 0.4, mitarbeitende: 0.5 }
  tonalitaet_varianten:        # nur Umformulierungen, keine neuen Inhalte
    kunde_b2c: "..."
    investor: "..."
  freigabe: { status: freigegeben, durch: "...", am: 2026-11-25 }
  gueltig_bis: 2027-06-30
```

Zwei Prüfungen laufen auf Ebene der Sichten, nicht der einzelnen Claims. Die **Rückführbarkeitsprüfung** stellt sicher, dass jeder Satz einer Sicht auf freigegebene Claims verweist. Die **Balance-Prüfung** vergleicht pro Sicht, welche wesentlichen negativen Auswirkungen und Zielverfehlungen für diese Zielgruppe relevant wären und ob sie enthalten sind.

## 6. Regulatorisches Regelwerk (versioniert)

Das Regelwerk ist eine eigene, datierte Komponente, weil sich die Rechtslage laufend bewegt. Stand der Recherche vom 28. November 2026, vor der Implementierung jeweils zu prüfen:

- **EU-Richtlinie 2024/825 (Empowering Consumers for the Green Transition, ECGT)**: von den Mitgliedstaaten seit 27. September 2026 anzuwenden. Verbietet unter anderem generische Umweltaussagen ohne nachgewiesene hervorragende Umweltleistung und Klimaneutralitätsaussagen über Produkte, die auf Kompensation beruhen. Für die Kundenlinse die wichtigste Leitplanke.
- **Green Claims Directive**: Nach aktuellen Berichten steht der Vorschlag im Arbeitsprogramm 2027 der Kommission auf der Liste der zurückzuziehenden Vorschläge. Das Werkzeug sollte deshalb nicht auf deren Vorabprüfung bauen, sondern auf ECGT und nationales Lauterkeitsrecht.
- **Omnibus I, Richtlinie (EU) 2026/470**: seit 18. März 2026 in Kraft, CSRD-Pflicht nur noch über 1000 Mitarbeitenden und über 450 Mio. EUR Nettoumsatz, Umsetzungsfrist für die Mitgliedstaaten 12 Monate. Für die Zielgruppe heisst das: Viele Unternehmen berichten künftig freiwillig, etwa nach VSME, und genau dort ist das Werkzeug nützlich.
- **Schweiz**: Art. 964a ff. OR (Berichterstattung über nichtfinanzielle Belange) mit der Klimaverordnung, sowie die Lauterkeitsregel zu Klimaaussagen in Art. 3 Abs. 1 lit. x UWG (seit 1. Januar 2025, aus der Revision des CO2-Gesetzes). Beides vor Implementierung im Wortlaut prüfen.
- **Weitere Prüfmuster**, unabhängig von einzelnen Erlassen: vage Begriffe ohne Beleg, fehlendes Basisjahr, Zukunftsaussagen ohne Plan und Zwischenziele, Teilaussagen, die als Ganzes verkauft werden (ein Produkt «klimaneutral», das Unternehmen nicht), verdeckte Zielkonflikte, Widersprüche zwischen Kanälen, veraltete Daten.

Das Werkzeug gibt Hinweise und Risikoeinschätzungen, keine Rechtsberatung. Diese Grenze muss im Produkt und in den Verträgen klar stehen.

## 7. Heikle Punkte, die wir bewusst entscheiden müssen

**«Was bewirkt mein Franken?»** Diese Frage ist für die Kundenlinse am attraktivsten und methodisch am anfälligsten. Eine saubere Variante rechnet Footprint-Intensitäten pro Franken Umsatz oder pro Produkteinheit aus vorhandenen Daten und stellt positive Wirkungen nur dar, wo Zurechnung und Zusätzlichkeit begründet sind. Die Methodik muss in der Sicht selbst offen liegen. Ich schlage vor, diese Funktion als eigenes Modul mit strengerer Freigabe zu führen.

**Peer-Vergleich für Investoren.** Öffentlich zugänglich sind etwa CDP-Scores, Teile von MSCI- und Sustainalytics-Ratings und publizierte Berichte der Konkurrenz. Detaillierte Ratingdaten sind lizenzpflichtig. Der Vergleich sollte daher auf öffentlich belegbaren Kennzahlen beruhen und die Datenquelle je Wert ausweisen.

**Sprachmodell zur Laufzeit.** Wenn auf der öffentlichen Website ein Modell frei formuliert, entsteht jede halluzinierte Aussage im Namen des Unternehmens. Deshalb: Texte werden zur Erstellungszeit generiert, von Menschen freigegeben und statisch publiziert. Eine Fragefunktion für Lesende kommt frühestens später, streng auf das Register begrenzt und mit Belegen.

**Kritischer Blick und Kundenbeziehung.** Der Review-Bericht (M8) ist nur glaubwürdig, wenn das Unternehmen die Befunde nicht wegkonfigurieren kann. Vorschlag: Prüfregeln und Befunde sind für Kundinnen sichtbar, aber nur von greenstarter änderbar.

## 8. Interface

Drei Oberflächen, ein Register darunter.

**Lesesicht (öffentlich, im Corporate Design).** Einstieg mit der Frage «Was interessiert Sie?» und Linsen-Wahl (Kundin, Investor, Mitarbeitende usw.), danach eine kuratierte Seite mit drei bis fünf Kernbotschaften, den passenden Kennzahlen, einer ehrlichen Rubrik «Wo wir noch nicht sind» und Verweisen auf Belege im Bericht. Einbettbar als Modul auf der bestehenden Website.

**Cockpit (Nachhaltigkeitsverantwortliche).** Claim-Register mit Filtern, Relevanzmatrix als Heatmap, Vorschau jeder Linse, Freigabe-Workflow, Ablaufwarnungen.

**Review-Ansicht (greenstarter).** Risiko-Heatmap nach Thema und Kanal, Befundliste mit Begründung und Vorschlag, Lückenanalyse Wesentlichkeit gegenüber Kommunikation, Export als Review-Bericht.

## 9. Plugin oder Applikation

Meine Empfehlung ist ein zweistufiges Vorgehen.

**Stufe 1: Claude-Plugin für greenstarter.** Ein Plugin mit Skills für Quellen-Einlesen, Claim-Extraktion, Prüfung, Linsen-Erstellung, Brand-Extraktion und Review-Bericht, das als Ergebnis ein Claim-Register (strukturierte Datei), eine gebrandete statische Microsite mit Linsen-Wahl und einen Review-Bericht erzeugt. Das ist schnell gebaut, du kannst damit sofort Mandate und Schulungen machen, und die eigentliche Schwierigkeit, nämlich Claim-Modell, Prüfregeln und Linsen-Logik, wird an echten Fällen geschärft, bevor Software-Infrastruktur entsteht.

**Stufe 2: Web-Applikation mit einbettbarem Modul.** Sobald zwei oder drei Pilotkunden die Methodik bestätigt haben: Cockpit mit Mehrbenutzerbetrieb und Freigabe, gehostete Lesesicht als Website-Modul, Mandantenfähigkeit, Datenhaltung in der Schweiz. Das Claim-Register-Format aus Stufe 1 bleibt dabei gleich, sodass nichts neu gebaut werden muss.

Ein technischer Schnitt ist in beiden Stufen gleich: Die Methodik (Linsen-Vorlagen, Prüfregeln, Regelwerk) liegt als versionierte Konfiguration vor und nicht im Code. So bleibt sie dein Asset, unabhängig von der Plattform.

## 10. MVP-Vorschlag

Ein öffentlich verfügbarer Nachhaltigkeitsbericht plus Website eines Unternehmens als Testfall, drei Linsen (Kundin, Investor, CFO), Claim-Register, Greenwashing-Prüfung mit einer ersten Regelbasis, Brand-Extraktion, eine gebrandete Microsite mit Linsen-Wahl und ein Review-Bericht. Erfolgskriterium: Eine Nachhaltigkeitsverantwortliche erkennt ihr Unternehmen in der Sicht wieder, und jeder Satz ist rückführbar.

## 11. Offene Fragen an dich

1. Welche Zielkunden zuerst: Schweizer KMU mit freiwilliger Berichterstattung, CSRD-pflichtige Konzerne, oder beide mit unterschiedlichen Paketen?
2. Hast du einen Testfall, idealerweise ein Unternehmen mit öffentlichem Bericht, das du gut kennst, damit wir die Qualität beurteilen können?
3. Welche Sprachen braucht der MVP?
4. Soll das Produkt unter der Marke greenstarter laufen, als eigenständige Marke oder als White Label für die Kunden?
5. Wie stark soll die Linse «Stille Stakeholder» im MVP sein: eigener Bestandteil oder später?
6. Geschäftsmodell: Mandat pro Bericht, Jahreslizenz, Schulungspaket oder Kombination?
