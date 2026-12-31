# PORL 1.1 – juristische Quellenprüfung und Entwicklungshistorie / Legal-source review and drafting history

**Stand / Date:** 31.12.2026  
**Status:** Recherchegestützter Freigabekandidat; keine anwaltliche Prüfung, keine rechtsverbindliche Freigabe und keine DOI / Research-based release candidate; no professional legal opinion, formal release or DOI.

## Deutsch

### Historie und Umfang

- PORL 1.0: historischer Text aus `LICENS` auf `main`, Git-Blob `788af3d2d917e98258af70bd891f9ff04bc0f4a2`; unverändert.
- 23.12.2026: bestehende Erweiterungsentwürfe PORL 1.1 und PORL 2.0. Beide bleiben unverändert. PORL 2.0 ist nicht Teil dieses Vorschlags.
- 31.12.2026: vollständiger kumulativer Entwurf mit der vollständigen historischen PORL 1.0, Trennlinie und Erweiterungen 7–16 in Deutsch und Englisch. Die Originalfassung bleibt unabhängig verfügbar.
- Keine automatische Lizenzumstellung des BetreuungsSystems oder sonstiger Projekte; keine Zenodo-Veröffentlichung ausgeführt.

### Rechtsquellen und Zuordnung

| Prüffeld | Offizielle bzw. primäre Quelle | Folgerung für den Entwurf |
|---|---|---|
| Nutzungsrecht, ausdrücklich benannte Nutzungsarten | [§ 31 UrhG](https://www.gesetze-im-internet.de/urhg/__31.html), [§ 69c UrhG](https://www.gesetze-im-internet.de/urhg/__69c.html) | 7–8: Umfang und nicht ausschließliche Nutzungsrechte konkretisieren. |
| Schutzumfang und Rechtsinhaberschaft | [§ 7 UrhG](https://www.gesetze-im-internet.de/urhg/__7.html), [§ 69a UrhG](https://www.gesetze-im-internet.de/urhg/__69a.html), [UrhG gesamt](https://www.gesetze-im-internet.de/urhg/BJNR012730965.html) | 7, 10, 12: Schutz konkreter Ausdrucksformen; keine Monopolisierung abstrakter Ideen; tatsächliche Rechte und Beiträge unterscheiden. KI-Unterstützung ist keine pauschale Schutz- oder Rechtegarantie. |
| Gesetzliche Softwarebefugnisse | [§ 69d UrhG](https://www.gesetze-im-internet.de/urhg/__69d.html), [§ 69e UrhG](https://www.gesetze-im-internet.de/urhg/__69e.html), [§ 69g UrhG](https://www.gesetze-im-internet.de/urhg/__69g.html) | 8, 11, 12: gesetzliche Befugnisse und zwingende Schranken unberührt lassen. |
| Datenbankherstellerrecht und amtliche Materialien | [§ 87b UrhG](https://www.gesetze-im-internet.de/urhg/__87b.html), [§ 5 UrhG](https://www.gesetze-im-internet.de/urhg/__5.html) | 12: Datenbankrecht gesondert beachten; fremde und gemeinfreie Inhalte nicht pauschal umlizenzieren; amtliche Materialien differenziert behandeln. |
| Grenzen der Haftung | [§ 276 BGB](https://www.gesetze-im-internet.de/bgb/__276.html), [§ 307 BGB](https://www.gesetze-im-internet.de/bgb/__307.html), [§ 309 Nr. 7 BGB](https://www.gesetze-im-internet.de/bgb/__309.html), [§ 310 BGB](https://www.gesetze-im-internet.de/bgb/__310.html) | 13–14: keine grenzenlose Freizeichnung; Vorsatz, grobe Fahrlässigkeit, Leben/Körper/Gesundheit und zwingende Haftung ausdrücklich ausnehmen; wesentliche Vertragspflichten beachten. Anwendungsbereich nach Vertrag und Adressaten differenzieren. |
| Unwirksame AGB | [§ 306 BGB](https://www.gesetze-im-internet.de/bgb/__306.html), [§ 307 BGB](https://www.gesetze-im-internet.de/bgb/__307.html) | 16: gesetzliche Rechtsfolgen statt automatischer geltungserhaltender Reduktion; Verständlichkeit. |
| Forks und Plattformrechte | [GitHub: Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository), [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) | 9–10: Forks und Pull Requests von Übernahme und Lizenzübertragung unterscheiden. Die plattforminterne Fork-Erlaubnis ist von den darüber hinausgehenden PORL-Rechten zu trennen. |
| Open-Source-Einordnung | [Open Source Initiative: Open Source Definition](https://opensource.org/osd), [OSI FAQ](https://opensource.org/faq) | Keine OSI-Zertifizierung oder geprüfte Kompatibilität behaupten. Insbesondere Publikationspflichten, Gleichwertigkeitsregel und fehlende zusätzliche Quellcodebereitsstellung sind separat an den OSI-Kriterien zu prüfen. |
| Datenschutz und regulierte Nutzung | [DSGVO, amtlicher EU-Text](https://eur-lex.europa.eu/eli/reg/2016/679/oj) | 12, 14: keine eigenständige Erlaubnis zur Verarbeitung personenbezogener Daten oder Freigabe einer regulierten Anwendung aus der Softwarelizenz ableiten. |

Die Quellen begründen keine abschließende Gültigkeitsfeststellung. Die Prüfung umfasst vor allem deutsches Urheber- und Zivilrecht. Sonderregelungen für konkrete Produkte, Rechtsordnungen und Betriebsmodelle sind nicht vollständig geprüft.

### Vor Freigabe durch den Rechteinhaber zu entscheiden

1. **Kommerzielle Nutzung / Gebühren:** Der Kandidat stellt die allgemeine Nutzungserlaubnis aus 1.0 als grundsätzlich unentgeltliche Lizenz inklusive gewerblicher Nutzung klar. Keine Forschungsabgabe oder Umsatzregel aus 2.0 übernehmen.
2. **Quellcodebereitstellung:** Keine neue allgemeine Pflicht bei Objektcode oder Netzwerkbetrieb. Punkt 6 (PORL oder gleichwertige Lizenz) bleibt. Falls stattdessen striktes Source-Copyleft oder Netzwerk-Copyleft gewünscht ist, muss der vollständige Text eigens geprüft und geändert werden.
3. **Patente:** Kein neuer Patentgrant und keine Patentübertragung; eine spätere Patentstrategie separat entscheiden.
4. **Beiträge:** Keine automatische Rechteabtretung. Künftige CONTRIBUTING-Regeln und Nachweis der Rechte gesondert prüfen; die Version 1.1 darf nicht ungeprüft auf vorhandene fremde Inhalte angewendet werden.
5. **Sprache, Rechtswahl und Publikation:** Deutsche/englische Fassung als korrespondierende Texte; verbindlichen Umgang mit Übersetzungskonflikten und etwaige Rechtswahl vor Veröffentlichung ausdrücklich entscheiden. Keine DOI erfunden. Zenodo-Metadaten dürfen nicht den Eindruck erwecken, eine andere Lizenz gelte für die beigefügten Werke. 
6. **Rechtliche Prüfung:** Insbesondere Teil 3 der Altversion (Information und Mitautorenschaft), Gleichwertigkeit nach Punkt 6/9, Haftung, Lizenzannahme, Anwendbarkeit auf KI-unterstützte Software und internationale Durchsetzbarkeit fachjuristisch prüfen. Keine OSI-Anerkennung behaupten.

### Verifikation (tatsächliche Resultate)

| Kontrolle | Ergebnis |
|---|---|
| Originaldatei LICENS auf Arbeitszweig gegen Ausgangstext | PASS – exakte Zeichenfolge; unveränderter Git-Blob |
| Vollständige historische PORL 1.0 im neuen Dokument | PASS – exakte Zeichenfolge |
| Neu geschriebener vollständiger Text gegen erneut gelesenen GitHub-Text | PASS – exakte Übereinstimmung |
| Ergänzungspunkte 7 bis 16 jeweils einmal DE und einmal EN | PASS – 2 Vorkommen pro Nummer |
| Juristische Einzelprüfung durch zugelassenen Anwalt | NOT_RUN |
| DOI/Zenodo-Publikation | NOT_RUN |
| Lizenzwechsel anderer Projekte | NOT_RUN |

## English

### Drafting history and scope

The historical PORL 1.0 text in `LICENS` remains unchanged, Git blob `788af3d2d917e98258af70bd891f9ff04bc0f4a2`. The two drafts dated 23 December 2026 remain unchanged. On 31 December 2026 a cumulative complete candidate was prepared with the exact original followed by a separator and additional bilingual provisions 7–16. PORL 2.0 is not part of this proposal. No other project was relicensed; no Zenodo publication was performed.

### Legal-source mapping

The linked sources in the German table are the primary references used: German Copyright Act sections 7, 31, 69a, 69c–69g, 87b and 5; German Civil Code sections 276, 306, 307, 309 and 310; the GitHub licensing documentation and Terms of Service; the OSI Open Source Definition; and the GDPR official publication. They support drafting decisions concerning scope, copyright limitations, attribution, forks, independent contributions, mandatory liability, data protection and version identification. They do not establish enforceability or OSI recognition.

### Decisions before release

The candidate clarifies royalty-free commercial and non-commercial use; introduces no additional source-delivery or network-copyleft requirement; adds no new patent grant; does not automatically assign contributor rights; preserves already granted rights; and leaves language precedence and any choice-of-law clause for explicit determination. Review notification/co-authorship, license equivalence, liability, acceptance, AI-assisted materials and international enforceability with qualified counsel. Determine contribution procedures and permissions for any relicensing. Do not claim OSI approval or automatic compatibility. The DOI is not assigned yet.

### Actual verification

PASS: exact original file and embedded historical text; exact round-trip comparison of the newly written document; each new numbered clause occurs once per language. NOT_RUN: professional legal review, DOI/Zenodo publication, other-project license migration. No software regression tests are applicable to this purely textual license draft.
