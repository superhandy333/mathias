# Feature Specification: Fahrwegvorschau im Simulationsmodus

**Feature Branch**: `018-fahrwegvorschau` (aktueller Branch; unabhängig vom Feature-Verzeichnis)

**Created**: 2026-12-20

**Status**: Implementiert am 2026-12-21; automatisierte Prüfergebnisse und gesonderte Sichtabnahme siehe [Prüfanleitung](quickstart.md).

**Ursprünglicher Spezifikationsauftrag** (Umsetzung durch `$speckit-implement` am 2026-12-21 beauftragt): Einen möglichen Fahrweg vor der Fahrstraßenauswahl und dem Einlaufen
durch zwei dünne, seitlich abgesetzte Linien je dargestelltem Gleisstrang
hervorheben. Vorschauzustand und Strangauswahl von tatsächlicher Weichenlage,
Beanspruchung und anderen Betriebszuständen trennen. Bestehende Geometrien,
Orientierungen und Zoomstufen berücksichtigen; Zeichenalgorithmus und prüfbare
Akzeptanzkriterien spezifizieren. Keine verbindliche Farbe, kein neuer Ablauf zur
Fahrstraßenermittlung und keine Änderung von Anwendungscode.

## Clarifications

### Session 2026-12-20

- Q: Welche Strangkombinationen sollen bei einer Weiche als Vorschau zulässig sein? → A: Ausschließlich A+B und A+C, jeweils als durchgehende Vorschau (Option A).
- Q: Soll die Vorschau bei Gleisen, Blindzielen und Auflöseelementen immer den ganzen Gleisverlauf umfassen und beim Prellbock am Querstrich enden? → A: Ja; immer der ganze Gleisverlauf. Am Prellbock enden beide Vorschau-Linien offen am Querstrich, ohne ihn entlangzulaufen (Option A).
- Q: Soll jedes Element seine Vorschau eigenständig zeichnen, oder sollen die Linien an Übergängen zu Nachbarelementen ausdrücklich miteinander verbunden werden? → A: Durchgehende Linien auch an schrägen Übergängen; zusammengehörige Nachbaranschlüsse werden ausdrücklich vorgegeben und ihre Vorschaukonturen verbunden. Keine automatische Fahrwegsuche (Option B).

### Nachprüfung A1/A2 vom 2026-12-20

- **A1 – übernommen:** Leere Auswahl-Eingabe deaktiviert ausschließlich die
  Darstellung; die letzte gültige nichtleere Strangauswahl bleibt als
  Anschlussreferenz erhalten. Mitgelieferte Paarungen werden gegen diese Referenz
  validiert. Vollständiges Clear entfernt Referenzen und Paarungen. Ohne Historie
  gibt es keine Anschlussreferenz; Reaktivierung benötigt eine explizite gültige Auswahl.
- **A2 – übernommen:** Dünnheit wird anhand nominaler transformierter Strichbreiten
  beurteilt, der freie Rasterspalt anhand eines festen Bitmap-/Deckungsmessverfahrens.
  Sichtprüfung bleibt ein eigener Nachweis; Farbkontrastabnahme folgt weiterhin separat.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Projektdokumentation](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [ESTW: Stränge und Gleismelder](../../.agents/estw.md#stränge-und-gleismelder) | Verbindliche Bestandsquelle | Typen und Anschlussbezeichnungen; FR-003 bis FR-006, BEST-001 |
| [Weiche: Stränge](../../.agents/weiche.md#stränge), [Stellung](../../.agents/weiche.md#stellung) und [Verschluss](../../.agents/weiche.md#verschluss-einer-weiche) | Verbindliche Bestandsquelle | A = Spitze, B = rechts, C = links; keine Veränderung der Lage oder Sicherung; FR-004/009, BEST-001/002 |
| [Signalarten](../../.agents/signale.md#signalarten-nach-unterelementart) und [Zustandslogik](../../.agents/signale.md#zustandslogik) | Verbindliche Bestandsquelle | Beide Signalarten und tatsächliche Signalzustände; FR-005, BEST-002 |
| [Lupe: Simulation](../../.agents/lupeform.md#simulation), [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl), [Namensbeschriftungen](../../.agents/lupeform.md#position-der-namensbeschriftungen) | Verbindliche Bestandsquelle | Modusgrenze, unabhängige Auswahl und bestehende Darstellungen; FR-001/010/011, BEST-003 |
| [Fahrstraße: Einschalten und Zulassungsprüfung](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung) | Verbindliche Bestandsquelle | Vorschau ist keine Aktivierungsanforderung; FR-009/013, BEST-004 |
| [Rangierstraße: Status 1](../../.agents/rangierstrasse.md#status-1--beanspruchungen-anfordern) und [Zugstraße: Status 1](../../.agents/zugstrasse.md#status-1--beanspruchungen-anfordern) | Verbindliche Regeln für echte Beanspruchungen; keine automatische Vorschauzuordnung | Kontext für Strangauswahl; FR-009/013, BEST-004 |
| [Datenstrukturen: Elemente](../../.agents/datenstrukturen.md#elemente) und [Mögliche Projektierungen](../../.agents/datenstrukturen.md#mögliche-projektierungen) | Verbindliche Bestandsquelle | Unterarten, Rotation und Spiegelung; FR-006/008, BEST-005 |
| [Validierung: Element](../../.agents/rules_isvalid_estwdata.md#in-element), [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) und [Structs](../../structs.h) | Verbindliche Querschnittsvorgaben; Structs sind Master für Felder/Typen | Keine neuen Projektierungsfelder oder Ladepfade; FR-002/011, BEST-005 |
| [Lupenausschnitte](../../.agents/LUPENAUSSCHNITTE.md) | Verbindliche Bestandsquelle | Ansicht und Zoom 0,1 bis 10; FR-008, BEST-003 |
| [Feature 015: Anforderungen](../015-auswahlrahmen-geometrie/spec.md#functional-requirements) | Verbindliche ergänzende Feature-Spezifikation | Signal-/Blindzielrahmen erhalten; FR-010, BEST-003 |
| [Untersuchter Zeichenbestand](#untersuchter-zeichenbestand) | Code-Iststand vom 2026-12-20, keine eigenständige fachliche Sollquelle | Geometrische Grundlage des beauftragten Algorithmus; FR-003 bis FR-008 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | Strangzuordnung aus [ESTW](../../.agents/estw.md#stränge-und-gleismelder) und [Weiche](../../.agents/weiche.md#stränge) bleibt erhalten. | Drehung, Spiegelung und Weichenlage vertauschen keine fachlichen Bezeichnungen; B bleibt rechts, C links. |
| BEST-002 | Tatsächliche Zustände aus [Weiche](../../.agents/weiche.md#stellung), [Verschluss](../../.agents/weiche.md#verschluss-einer-weiche) und [Signal](../../.agents/signale.md#zustandslogik) bleiben erhalten. | Ohne unabhängige Betriebsereignisse sind Zustandsschnappschüsse vor und nach Vorschauaktionen identisch. |
| BEST-003 | [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl), [Beschriftungen](../../.agents/lupeform.md#position-der-namensbeschriftungen), [Rahmengeometrie](../015-auswahlrahmen-geometrie/spec.md#functional-requirements) und [Ausschnitte](../../.agents/LUPENAUSSCHNITTE.md) bleiben erhalten. | Vorschau ändert weder Markierungen und Auswahl noch deren Sichtbarkeitsregeln; Bedienung und Ausschnittabruf funktionieren weiter. |
| BEST-004 | [Zulassung und Einschalten](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung) und die oben referenzierten Beanspruchungsregeln bleiben erhalten. | Vorschau löst keine Fahrstraßenanforderung, Beanspruchung, Verschluss- oder Signaländerung aus. |
| BEST-005 | [Projektierungen](../../.agents/datenstrukturen.md#mögliche-projektierungen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) bleiben erhalten. | Keine neuen zulässigen Projektierungskombinationen und keine persistierten Vorschaufelder. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 bis FR-008 | [Lupe: Simulation](../../.agents/lupeform.md#simulation) beschreibt bisher keine stranggesteuerte Fahrwegvorschau. | Zusätzlichen flüchtigen Darstellungszustand und zwei abgesetzte Linien zur Orientierung vor dem Einstellen einführen. |
| FR-009 bis FR-013 | Auswahl, Beanspruchung und echte Aktivierung sind getrennt dokumentiert, siehe BEST-002 bis BEST-004. | Vorschau unabhängig halten; keine neue Auswahl- oder Aktivierungsmechanik festlegen. |

### Widersprüche und offene Entscheidungen

Stränge sind fachlich Anschlusspunkte. Nur beim Signal ist die Aufteilung in zwei
bis zur Elementmitte reichende Anzeigebereiche eindeutig. Für durchgehend
gemeldete Elemente folgt daraus keine getrennte A-/B-Hälfte. Die Weiche trennt
feste Linien, bewegliche Lageanzeige und Verschlussmelder; der Bestand liefert
keinen vollständigen Vorschaukontur-Vertrag. Vorschau wird deshalb nicht mit
Beanspruchungsanzeige gleichgesetzt.

- **OQ-001 – geklärt:** Ausschließlich A+B und A+C sind zulässig, jeweils als durchgehende Vorschau. A, B oder C einzeln, B+C und A+B+C sind ausgeschlossen; es wird kein fehlender Strang automatisch ergänzt. Entscheidung vom 2026-12-20; umgesetzt in FR-002/004 und den Randfällen.
- **OQ-002 – geklärt:** Gleis, Blindziel und Auflöseelement werden ausschließlich über ihren ganzen vorhandenen Gleisverlauf dargestellt; keine getrennt auswählbaren A-/B-Teilbereiche. Beim Prellbock enden beide Vorschau-Linien offen am Querstrich, ohne ihm zu folgen oder über ihn hinauszulaufen. Entscheidung vom 2026-12-20; konkretisiert in FR-006 und im Zeichenalgorithmus.
- **OQ-003 – geklärt:** Zusammengehörige Nachbaranschlüsse werden ausdrücklich als Anschlusszuordnungen vorgegeben. Beide Vorschaukonturen werden auch bei Richtungswechseln und schrägen Zellgrenzen durchgehend verbunden. Keine automatische Zuordnung aus Rasterposition oder Fahrstraßenzugehörigkeit und keine Fahrwegsuche. Entscheidung vom 2026-12-20; konkretisiert in FR-007/008, Anschlusszuordnung und Zeichenalgorithmus.

Alle drei fachlichen Entscheidungen sind geklärt. Die Anschlusszuordnung ist
eine neue, ausdrücklich bestätigte Eingabe für die Darstellung und keine aus dem
Bestand abgeleitete Topologieregel. Wer sie erzeugt, bleibt außerhalb des Features.
Die Farbe bleibt ausdrücklich einer späteren Spezifikation vorbehalten.

### Untersuchter Zeichenbestand

Überprüfter Iststand, keine neu erfundenen fachlichen Anschlussregeln. Lokale
Koordinaten beziehen sich auf die untransformierte 100×100-Elementzelle;
reguläre Gleislinienbreite ist derzeit 8 Einheiten.

| Element / Quelle | Vorgefundene Gleisgeometrie | Bedeutung für den Entwurf |
| --- | --- | --- |
| [LupeWeiche::init/work](../../lupe/lupeweiche.cpp) | A: (0,50)–(10,50); Verschlusssegment: (10,50)–(20,50). Bewegliche Äste ab (20,50): gerade bis (70,50), abzweigend bis (41,85). Feste Fortsetzungen bis (100,50) bzw. (50,100). Ohne Mirror ist B abzweigend und C gerade; mit Mirror ist B gerade und C abzweigend. | Beide Astgeometrien sind bekannt, obwohl die aktuelle Lageanzeige einen Ast ausblenden kann. Vorschau darf nicht von dessen Sichtbarkeit abhängen. |
| [LupeSignal::init](../../lupe/lupesignal.cpp) | A: (50,50)–(100,50), B: (0,50)–(50,50). | A und B getrennt bis zur Mitte auswählbar; gilt für beide Signalunterarten. |
| [LupeGleis::init](../../lupe/lupegleis.cpp) | Unterart 1: (0,50)–(100,50). Unterart 2: (0,50)–(20,50)–(50,0). Unterart 3: (0,50)–(70,50) mit Querstrich (70,30)–(70,70). | Gerade, Knick und Prellbock unterscheiden; Querstrich ist kein befahrbarer Ast. Keine getrennten A-/B-Teilbereiche; am Prellbock offene Enden am Querstrich. |
| [LupeBlind::init](../../lupe/lupeblind.cpp) und [LupeAufloese::init](../../lupe/lupeaufloese.cpp) | Übernehmen Gleisgeometrie und ergänzen Ziel- bzw. Auflösesymbole. Zulässige Projektierungen derzeit Unterart 1. | Vorschau entlang des Gleises, nicht entlang von Dreieck oder Melderkreisen. |
| [LupeElement](../../lupe/lupeelement.cpp) | Rasterposition, Rotation, Spiegelung mit Positionskorrekturen; getrennte Namensebene und weitere Markierungen. | Dieselbe effektive Transformation auf Gleis und Vorschau anwenden, ohne Markierungen wiederzuverwenden. |
| [CadNode::paint](../../../../tools/cadform/cadpoint.cpp) und [CadForm-Zeichnung](../../../../tools/cadform/cadform.cpp) | Knotentransformationen, zeichnende Kindknoten/Primitive und anschließende zusätzliche Zeichnung; globaler Viewpoint und Zoom. CAD-Koordinaten und Linienbreiten derzeit ganzzahlig. | Zeichenreihenfolge und Genauigkeit später berücksichtigen; bloßes Anhängen eines Kindknotens garantiert keine passende Überlagerung. Werkzeuge nur gelesen. |

`Element` und `FahrstrassenElement` in [structs.h](../../structs.h) enthalten keine
explizite Nachbaranschluss- oder geordnete Strangtopologie. Der Typ Test (99) hat
keine belegte eigene Gleisdarstellung und gehört nicht zu diesem Vorschauumfang.
Die neu vorgegebenen Anschlusszuordnungen sind flüchtige Darstellungseingaben;
sie erfordern keine Erweiterung der persistierten Element- oder Fahrstraßendaten.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Vorgegebene Stränge vorab erkennen (Priority: P1)

Als Bediener möchte ich einen möglichen Fahrweg erkennen, ohne ihn bereits als
Fahrstraße anzufordern. Für Tests werden Elemente und Stränge ausdrücklich
vorgegeben; daraus wird kein neuer Bedienablauf abgeleitet.

**Why this priority**: Sichtbare Trennung von Vorschau und tatsächlicher Einstellung.

**Independent Test**: Vorschau aktivieren, Strangauswahl ändern und beenden;
Darstellung und Betriebsschnappschüsse vergleichen.

**Acceptance Scenarios**:

1. **Given** Simulation und Vorschau aus, **When** eine bestätigte Strangauswahl aktiviert wird, **Then** erscheinen genau zwei abgesetzte dünne Linien entlang des angeforderten Verlaufs; andere Verläufe erhalten keine Vorschau.
2. **Given** sichtbare Vorschau, **When** sie beendet wird, **Then** verschwinden ihre Linien beim nächsten Neuzeichnen; Markierungen und Betriebsanzeigen behalten ihren aktuellen Zustand.
3. **Given** Vorschau für Signal A, **When** die Auswahl auf B geändert wird, **Then** wird A ausgeblendet und nur B beidseitig hervorgehoben.
4. **Given** Edit- oder Fahrstraßen-Editmodus, **When** ein Vorschauzustand vorhanden wäre, **Then** werden keine Vorschau-Linien dargestellt.

5. **Given** Gleis, Blindziel oder Auflöseelement mit angeforderter Gesamtvorschau, **When** die Vorschau gezeichnet wird, **Then** folgt sie dem ganzen vorhandenen Gleisverlauf; beim Prellbock enden beide Linien offen am Querstrich, ohne über ihn hinauszureichen oder ihm zu folgen.

### User Story 2 - Weichenfahrwege unabhängig von der Lage sehen (Priority: P1)

Als Bediener möchte ich den vorgegebenen rechten oder linken Weg sehen, auch
wenn die Weiche tatsächlich anders liegt oder umläuft.

**Why this priority**: Vorschau muss vor einer tatsächlichen Umstellung aussagekräftig sein.

**Independent Test**: A+B und A+C bei Lage rechts, links und keiner Endlage sowie
bei Motorlauf prüfen; jeden Test auch gespiegelt ausführen.

**Acceptance Scenarios**:

1. **Given** tatsächliche Lage links, **When** A+B vorgegeben ist, **Then** folgt die Vorschau A und dem rechten Ast B; Lage und Lageanzeige werden nicht umgestellt.
2. **Given** tatsächliche Lage rechts, **When** A+C vorgegeben ist, **Then** folgt die Vorschau A und dem linken Ast C; der andere Ast erhält keine Vorschau.
3. **Given** laufende Umstellung, **When** sich bei unverändertem Vorschauauftrag die Lage ändert, **Then** bleibt der Vorschauverlauf erhalten; Umlauf- und Verschluss-/Umstellmelder funktionieren weiter.
4. **Given** einer der Wege, **When** das Element gespiegelt dargestellt ist, **Then** folgt die Vorschau dem zu B bzw. C gehörenden Ast; gerade/abzweigend wird nicht mit rechts/links gleichgesetzt.

### User Story 3 - Vorschau bei Ansichtänderungen und Betriebsanzeigen lesen (Priority: P2)

Als Bediener möchte ich die Vorschau bei Zoom, Drehung und Spiegelung erkennen
und gleichzeitig Betriebszustände und Markierungen lesen können.

**Why this priority**: Eine nur in Grundorientierung erkennbare Vorschau reicht nicht aus.

**Independent Test**: Geometrie- und Ansichtsmatrix unten mit bestehenden Anzeigen prüfen.

**Acceptance Scenarios**:

1. **Given** Signal A oder B, **When** um 0°, 90°, 180° oder 270° gedreht wird, **Then** folgt die Vorschau derselben fachlichen Hälfte bis zur Elementmitte.
2. **Given** gerader oder geknickter bestätigter Verlauf, **When** Zoom 0,1 / 0,5 / 1 / 2 / 10 verwendet wird, **Then** bleiben zwei dünne Linien mit sichtbarem Abstand zur Gleislinie erkennbar.
3. **Given** eine ausdrücklich vorgegebene gültige Anschlusszuordnung, **When** beide verbundenen Bereiche Vorschau tragen, **Then** verlaufen beide Konturen über die Elementgrenze durchgehend, auch bei Richtungswechseln und diagonalen Ästen; ohne Zuordnung wird keine Verbindung ergänzt.
4. **Given** Belegung, Beanspruchung, Auswahlrahmen und sichtbare Namen, **When** Vorschau ein-/ausgeschaltet wird, **Then** behalten diese Anzeigen Geometrie und Zustandsaussage; Vorschau erzeugt weder Auswahl noch Beanspruchung.

### Edge Cases

- Leere Auswahl-Eingabe deaktiviert die Vorschau, erhält aber die letzte gültige Strangauswahl als Anschlussreferenz. Mitgelieferte Paarungen bleiben dagegen prüfbar; ohne vorherige Auswahl ist eine Paarung ungültig. Vollständiges Clear verwirft auch die Referenz. Wiederholtes Setzen derselben Auswahl vervielfacht keine Linien.
- C an einem Signal ist ungültig und wird nicht in A/B umgedeutet; der letzte gültige Zustand bleibt erhalten. Keine neue Diagnoseoberfläche festlegen.
- A, B oder C einzeln, B+C und A+B+C an einer Weiche sind ungültig. Eine solche Anforderung verändert den letzten gültigen Vorschauzustand nicht; fehlende Stränge werden nicht automatisch ergänzt.
- Gleis, Blindziel und Auflöseelement ausschließlich als ganzen Gleisverlauf auswählen; einzelne A-/B-Teilbereiche sind ungültig und verändern den letzten gültigen Vorschauzustand nicht.
- Ausgeblendete Elemente zeigen keine Vorschau; erneutes Einblenden innerhalb derselben Simulation berücksichtigt den aktuellen Vorschauzustand.
- Reset, Schließen und Verlassen der Simulation verwerfen Vorschau; erneutes Öffnen beginnt ohne Vorschau.
- Seitliche Offsetlinien dürfen Zellgrenzen überschreiten; nicht pauschal auf die Elementzelle beschneiden. Zugeordnete Nachbaranschlüsse auch bei schrägen Übergängen lückenlos verbinden.
- Ohne ausdrücklich vorgegebene Anschlusszuordnung wird keine Nachbarverbindung erzeugt. Ungültige Zuordnungen zu fehlenden Strängen oder geometrisch nicht zusammenpassenden Anschlussenden werden nicht stillschweigend korrigiert und verändern den letzten gültigen Vorschauzustand nicht.
- Nachbarverbindungen nur zeichnen, solange beide verbundenen Vorschauabschnitte aktiv und sichtbar sind. Wird ein Beteiligter ausgeblendet oder dessen Vorschau beendet/geändert, entfallen nicht mehr gültige Verbindungsteile beim nächsten Neuzeichnen; der andere Vorschauzustand bleibt erhalten.
- Am Prellbock enden beide Vorschau-Linien offen am Querstrich. Keine Verlängerung darüber hinaus, keine Querabschlusslinie und kein Verlauf entlang des Querstrichs.
- Betrieb läuft während der Vorschau weiter; beim Beenden keinen alten Betriebszustand zurückspielen.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Vorschau DARF nur in Simulation bei aktivem Vorschauzustand und nichtleerer gültiger Strangauswahl sichtbar sein.
- **FR-002**: Der flüchtige Zustand MUSS je Element Aktivität und ausdrücklich angeforderte Stränge unterscheiden. Aktivieren, Ersetzen der Auswahl und Beenden MÜSSEN ohne Fahrstraßenauswahl möglich sein. Eine nichtleere gültige neue Auswahl ersetzt alte Abschnitte. Eine leere Auswahl-Eingabe deaktiviert nur die Darstellung und erhält die letzte gültige Auswahl als Anschlussreferenz; vollständiges Clear entfernt diese Referenz. Bei Weichen sind ausschließlich A+B und A+C zulässig; bei Gleis, Blindziel und Auflöseelement ausschließlich der ganze vorhandene Gleisverlauf.
- **FR-003**: Jeder Vorschauverlauf MUSS zwei dünne, offene Begleitlinien besitzen, eine je Seite, mit positivem sichtbarem Abstand zwischen Gleisaußenkante und nächster Vorschaukante. Keine Flächenfüllung, Umfärbung der Gleislinie oder Querlinie als Endkappe verwenden.
- **FR-004**: Weichen MÜSSEN ausschließlich die Strangkombinationen A+B und A+C als gültige Vorschau unterstützen, jeweils durchgehend: A zur Spitze, B zum rechten und C zum linken Ast. Verlauf MUSS unabhängig von tatsächlicher Lage, Zungenstellung, Motorlauf und Sichtbarkeit des beweglichen Lageanzeigesegments sein; auch entgegengesetzte tatsächliche Lage unterstützen.
- **FR-005**: Haupt- und Rangiersignale MÜSSEN A allein, B allein und A+B darstellen können. A/B folgen ihren getrennten Gleismeldern bis zur Mitte; A+B ist durchgehend ohne doppelte Linien oder Querabschluss in der Mitte.
- **FR-006**: Gerade und geknickte Gleise, Blindziele und Auflöseelemente MÜSSEN entlang ihres gesamten vorhandenen A–B-Gleisverlaufs darstellbar sein. Bei diesen Elementtypen sind keine getrennten A-/B-Teilbereiche zulässig. Beim Prellbock MÜSSEN beide Vorschau-Linien offen am Querstrich enden, ohne ihn entlangzulaufen, über ihn hinauszureichen oder durch eine Querabschlusslinie verbunden zu werden. Nur bestehende zulässige Projektierungen unterstützen.
- **FR-007**: Vorschau MUSS gerade und abzweigende Geometrie berücksichtigen und innerhalb eines bestätigten zusammenhängenden Wegs durchgehend sein. Zusammengehörige Nachbaranschlüsse MÜSSEN ausdrücklich vorgegeben werden. Für jede gültige Zuordnung MÜSSEN beide Vorschaukonturen ohne Lücke oder unverbundenen Überstand über die Elementgrenze fortgesetzt werden, auch bei Richtungswechseln und diagonalen Ästen. Ohne Zuordnung keine Verbindung oder automatische Nachbarsuche erzeugen.
- **FR-008**: Vorschau MUSS dieselbe effektive Rasterposition, Rotation, Spiegelung, Ansichtverschiebung und Zoomtransformation wie das Gleis erhalten; Strangbezeichnungen bleiben unverändert. Für Nachbarverbindungen MÜSSEN Anschlussachsen und Konturen in einem gemeinsamen Koordinatensystem unter Berücksichtigung beider Elementtransformationen zusammengeführt werden. Im Zoomintervall 0,1 bis 10 sichtbaren Zwischenraum erhalten; bloße Verkleinerung bis zum optischen Zusammenfallen genügt nicht.
- **FR-009**: Vorschauaktionen DÜRFEN weder tatsächliche Weichen-/Signalzustände, Belegung, Beanspruchungen, Verschlüsse, Sperren, Fahrstraßenstatus und Melderzustände verändern noch betriebliche MQTT-Zustandsmeldungen auslösen. Unabhängige Simulationsereignisse laufen weiter.
- **FR-010**: Markierungen, Auswahlrahmen, Rollenanzeigen, Betriebsfarben, Signalbilder, Melder, Namen und IDs MÜSSEN weiter funktionieren. Vorschau MUSS eigenen Darstellungszustand besitzen; keine anderen Markierungen als Speicher verwenden, setzen oder löschen. Betriebsanzeigen und Auswahlrahmen müssen an Überlagerungen lesbar bleiben.
- **FR-011**: Beenden MUSS alle Vorschau-Linien beim nächsten Neuzeichnen entfernen. Reset, Schließen und Verlassen der Simulation MÜSSEN Vorschauzustände verwerfen. Keine Persistenz in Projektierungsdaten oder gespeicherten Ansichten.
- **FR-012**: Keine fachlich verbindliche Vorschaufarbe festlegen. Geometrieabnahme DARF nicht vom Namen oder Zahlenwert einer Farbe abhängen; endgültige Farb-/Kontrastabnahme folgt der späteren Farbspezifikation.
- **FR-013**: Keinen neuen Ablauf zur Fahrstraßenermittlung, Zulassungsprüfung, Auswahl oder Einstellung definieren. Rollen-/Beanspruchungsregeln sind Kontext, keine automatische Vorschauzuordnung. Kein neuer Menü-, Hover-, Klick-, MQTT- oder Tastaturauslöser gehört zum Auftrag.

### Key Entities

- **Elementvorschau**: Flüchtige Zuordnung von Element, Aktivität und expliziter Strangauswahl; unabhängig vom Betriebsmodell und von anderen Markierungen.
- **Strang**: Fachlicher Anschluss A/B oder A/B/C mit zugehörigem darstellbarem Verlauf; kein Synonym für den gerade aktiven Gleismelder.
- **Vorschauverlauf**: Bestätigter Linienzug entlang der Gleisachse mit zwei seitlich versetzten Begleitlinien. Er darf entsprechend den zulässigen Strangkombinationen und ausdrücklich vorgegebenen Anschlusszuordnungen mehrere Elemente umfassen.
- **Anschlusszuordnung**: Flüchtige ausdrückliche Paarung zweier Anschlussenden, jeweils mit Elementidentität und Strangbezeichnung, deren ausgewählte Gleisachsen geometrisch zusammenpassen. Die Darstellung erhält diese Paarung als Eingabe, ermittelt sie nicht selbst und verändert damit keine betriebliche Topologie. Aktivität und Sichtbarkeit beider Beteiligten bestimmen die Sichtbarkeit der Verbindung.
- **Darstellungsparameter**: Dünne Vorschau-Linienbreite und positiver Abstand zur sichtbaren Gleiskante; gemeinsame Parameter sichern passende Anschlüsse. Farbe später festlegen.

### Zeichenalgorithmus für die spätere Umsetzung

Der geometrische Algorithmus ist ausdrücklich beauftragt. Er legt keine Bibliothek,
öffentliche Schnittstelle oder Speicherstruktur fest. Die geklärten Kombinationen
und Anschlusszuordnungen sind seine fachlichen Eingaben.

1. **Sichtbarkeit prüfen.** Nur aktive Elementvorschau in Simulation mit gültiger,
   nichtleerer Auswahl zeichnen. Elementausblendung beachten. Darstellung beim
   Neuzeichnen ersetzen; keine Betriebsobjekte verändern.
2. **Referenzachsen bilden.** Lokale Gleisachsen der ausgewählten Stränge verwenden,
   auch wenn deren Lageanzeige unsichtbar ist. Signal A ist die rechte, B die linke
   Hälfte der untransformierten Geometrie. Bei bestätigten Weichenwegen Achse
   (0,50)–(20,50) über den Bereich des Verschlussmelders fortführen und dann
   entweder nach (100,50) oder über (41,85) nach (50,100) verfolgen. Dies ist neue
   **Vorschaugeometrie** über vorhandenen Anzeigelücken, keine Änderung von
   Verschlussmelder oder tatsächlicher Zungenlage. Zuordnung zu B/C entsprechend
   Mirror aus der Bestandstabelle. Geknicktes Gleis entlang
   (0,50)–(20,50)–(50,0) verfolgen. Gleis, Blindziel und Auflöseelement
   ausschließlich als ganzen vorhandenen Verlauf behandeln; keine A-/B-Halbierung.
   Beim Prellbock die Achse (0,50)–(70,50) verwenden und beide versetzten
   Linien offen an der durch den Querstrich bestimmten Endposition beenden.
   Weder den Querstrich nachzeichnen noch über die Endposition hinaus verlängern.
3. **Linienzüge zusammenführen und bereinigen.** Lokale Achsen zunächst mit der
   effektiven Transformation des jeweiligen Elements in gemeinsame Modellkoordinaten
   überführen. An ausdrücklich zugeordneten Anschlussenden die zusammenpassenden
   Achsen zu einem elementübergreifenden Linienzug verketten und dessen Richtung
   einheitlich wählen; so bleiben die beiden Konturseiten auch bei unterschiedlich
   orientierten Elementen korrekt zugeordnet. Keine Nachbarzuordnung aus räumlicher
   Nähe ableiten. Bestätigte zusammenhängende Achssegmente verketten;
   längenlose/doppelte Segmente entfernen und kollineare Segmente zusammenfassen.
   Signal A+B bildet einen Linienzug. Gemeinsame Abschnitte nicht doppelt zeichnen.
   Bei Weichen ausschließlich A+B oder A+C zu einem durchgehenden Linienzug
   verbinden; andere Kombinationen vor der Geometrieerzeugung als ungültig behandeln.
4. **Kantenabstand berechnen.** Mit sichtbarer Gleisbreite `wG`, dünner
   Vorschaubreite `wV` und freiem Kantenabstand `g > 0`, alle in demselben
   Koordinatensystem, beträgt der Abstand der Vorschau-Mittellinie zur Gleisachse
   `d = wG/2 + g + wV/2`. Ein bloßer Abstand von der Gleisachse genügt nicht.
   In Weichen-Anzeigelücken reguläre Gleisbreite verwenden, nicht aktuellen
   Blinkzustand oder Melderbreite.
5. **Seitlich versetzen.** Für jedes nicht längenlose Achssegment mit
   Einheitstangente `t = (tx, ty)` ist `n = (-ty, tx)` eine Einheitsnormale.
   Beide Endpunkte einmal um `+d*n` und einmal um `-d*n` verschieben.
   Diagonalen senkrecht zur Achse versetzen, nicht pauschal in X oder Y.
6. **Knicke verbinden.** Gleichseitige Offsetgeraden aufeinanderfolgender Segmente
   schneiden und dort verbinden; kollineare Fortsetzungen zusammenführen. Für
   numerisch parallele Geraden oder überlange Gehrungszipfel begrenzte Verbindungen
   vorsehen, die den freien Gleisabstand erhalten. Keine Endkappen am inneren
   Knick. Dieselbe Regel an ausdrücklich zugeordneten Nachbarenden in gemeinsamen
   Koordinaten anwenden, auch an diagonalen Zellgrenzen. Nur die vorgegebene Paarung
   entscheidet über die Verbindung; der Zeichenalgorithmus ermittelt keinen Fahrweg.
7. **Transformation und Zoom anwenden.** Die in Schritt 3 verwendete effektive
   Elementtransformation enthält auch Mirror-Positionskorrekturen; sie darf nicht
   ein zweites Mal angewendet werden. Auf die gemeinsamen Achsen und Konturen die
   Ansichttransformation anwenden. Spiegelung darf optische Seiten vertauschen,
   aber nicht Strangbezeichnungen.
   Bis zur Rasterung ausreichend genaue Koordinaten verwenden; unabhängiges frühes
   Ganzzahlrunden vermeiden. Bei kleinem Zoom Abstand und dünne Linienbreite
   ansichtsabhängig anpassen, damit der Spalt sichtbar bleibt. Bei einheitlichem
   Zoom `z` lassen sich Bildschirmparameter durch Division durch `z` in lokale
   Werte überführen. Konkrete Größen sind Darstellungsparameter, keine Strangregel.
8. **Anschlussenden behandeln.** Für zugeordnete Nachbarn gemeinsame Breite und
   gemeinsamen Abstand verwenden. Ihre in Schritt 3 verbundenen Achsen und in
   Schritt 6 verbundenen Konturen bilden auch bei schrägem Übergang einen
   durchgehenden Verlauf; keine getrennten Endkappen an der Zellgrenze zeichnen.
   Seitliche Konturstücke bis zum geometrischen Verbindungspunkt fortführen bzw.
   dort kürzen; weder pauschal am Zellrand beschneiden noch auf diesen projizieren.
   Verbindungsteile nur bei aktiven und sichtbaren Bereichen beider Beteiligten
   zeichnen. Ohne Zuordnung bleiben die jeweiligen Enden offen; eine Verbindung
   zu einem anderen Element darf nicht aus Nähe oder Rasterposition ergänzt werden.
   Einzeln angeforderte Signalhälften enden offen an der Mitte; Prellbockenden
   bleiben offen am Querstrich und werden nicht als Durchgang verbunden.
9. **Andere Anzeigen erhalten.** Vorschau getrennt von Gleiszustandsfarben und
   Markierungen ohne Flächenfüllung zeichnen. Betriebs-/Ziel-/Verschlussmelder,
   Auswahlrahmen und Beschriftungen lesbar halten. Konkrete Zeichenebenen sind
   spätere Planung; ein gemeinsamer Elternknoten garantiert im Bestand keine
   gewünschte Reihenfolge.
10. **Beenden und neu zeichnen.** Nur Vorschaugeometrie entfernen/ausblenden;
    betroffenen Bereich einschließlich zugeordneter Nachbarverbindungen und seitlich überstehender Konturen neu
    zeichnen. Keine gespeicherten Betriebsfarben oder Zustände restaurieren;
    aktuelle Betriebsanzeigen weiterverwenden.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In allen Ein-/Aus-/Änderungsfällen entspricht die Vorschau beim nächsten Neuzeichnen dem aktuellen Zustand; nach Beenden verbleiben null Vorschau-Linien.
- **SC-002**: Auf jedem freien geraden/schrägen Prüfabschnitt sind genau zwei Vorschau-Linien erkennbar. Nominale transformierte Vorschau-Strichbreite kleiner als nominale transformierte Gleis-Strichbreite. Der gemessene freie Rasterspalt beträgt senkrecht zur Gleisachse mindestens einen physischen Bildschirmpixel auf dem festgelegten Referenzbitmap. Messbedingungen, Deckungsschwelle und Profilauswertung stehen in der [Prüfanleitung](quickstart.md#referenzmessverfahren-für-linienbreite-und-pixelspalt). Außerhalb von Symbolüberlagerungen und Knoten messen; manuelle Sichtprüfung gegen optisches Zusammenfallen getrennt ergänzen.
- **SC-003**: A+B und A+C werden in 100 % der Weichentests bei tatsächlicher Lage rechts, links und keiner Endlage richtig dargestellt; Motorlauf und Lageanzeige ändern die vorgegebene Vorschau nicht.
- **SC-004**: Signal A, B und A+B werden bei beiden Unterarten in 100 % der Tests korrekt getrennt bzw. durchgehend gezeigt; nicht angeforderte Hälfte bleibt ohne Vorschau.
- **SC-005**: Ohne unabhängige Betriebsereignisse sind alle erfassten Betriebszustände vor/nach Vorschauaktionen identisch; null durch Vorschau verursachte betriebliche Meldungen. Bei laufendem Betrieb bleiben unabhängig eintretende Änderungen auch nach Vorschauende korrekt sichtbar.
- **SC-006**: Alle Orientierungs-/Zoomprüfungen zeigen den bestätigten Verlauf ohne abgetrennte innere Knicke, vertauschte Strangnamen oder unbeabsichtigtes Beschneiden am Elementrand. Jede ausdrücklich zugeordnete Nachbarverbindung ist auch am Richtungswechsel ohne sichtbare Lücke oder unverbundenen Überstand durchgehend; geometrisch übereinstimmende Konturpunkte haben höchstens einen Bildschirmpixel Rasterungsabweichung.
- **SC-007**: Bestehende geprüfte Markierungs-, Auswahl-, Melder- und Beschriftungsfunktionen behalten Zustand und Bedienbarkeit. Keine Vorschau außerhalb der Simulation oder nach erneutem Öffnen.

### Abnahmematrix und Zuordnung

Die Matrix beschreibt **zukünftige** Prüfungen nach Implementierung, keine bereits
bestandenen Laufzeit- oder Sichtprüfungen.

| Prüfgruppe | Mindestfälle | Anforderungen / Bestand | Nachweis |
| --- | --- | --- | --- |
| Lebenszyklus | Aus → Aktiv → Auswahl ersetzen → Aus; leere Auswahl; Wiederholung; Element aus-/einblenden; Reset; Modus verlassen; neu öffnen | FR-001/002/011, BEST-005; SC-001/007 | Zustandsprüfung und Vorher-/Nachher-Bilder |
| Linien und Abstand | Gerade und Diagonale, innerer Knick; kein Querabschluss; mindestens 1 Pixel Spalt; dünner als Gleislinie | FR-003/007/008; SC-002/006 | Geometriemessung und Sichtprüfung |
| Weiche | A+B, A+C × rechts/links/keine Endlage × Motor an/aus; acht Rotations-/Mirror-Kombinationen; A, B, C, B+C und A+B+C als ungültige Auswahlen ohne Zustandsänderung | FR-004, BEST-001/002; SC-003 | Sollverlauf, Bild und Betriebszustand vergleichen |
| Signal | Unterarten 1/2 × A/B/A+B × vier Rotationen | FR-005, BEST-001; SC-004 | Halbabschnitts- und Durchgangsprüfung |
| Weitere Elemente | Zwei gerade und acht geknickte Gleisprojektierungen; je vier Orientierungen Blindziel/Auflöseelement; vier Prellbockorientierungen mit offenen Vorschauenden am Querstrich | FR-006, BEST-005; SC-006 | Geometrie-/Bildvergleich, ganze Verläufe und Prellbock-Enden prüfen |
| Zoom/Ansicht | Alle zuvor genannten zulässigen Projektierungen bei 0,1 / 0,5 / 1 / 2 / 10; Ansichtverschiebung und Ausschnittwechsel | FR-008, BEST-003; SC-002/006 | Sichtprüfung und Pixelabstandsprüfung pro Ansicht |
| Nachbarübergänge | Explizit zugeordnete fluchtende und geknickte Übergänge, diagonale Äste und schräge Zellgrenzen bei allen zulässigen Orientierungen und fünf Zoomwerten; keine/ungültige Paarung; Beteiligten ausblenden oder Vorschau ändern/beenden | FR-007/008/011; SC-001/006 | Beide Konturen ohne Lücke oder unverbundenen Überstand; keine automatisch erzeugte Ersatzverbindung; Verbindungsteile korrekt entfernen |
| Zustandsneutralität | Belegt/frei, Rangier-/Zugbeanspruchung, Weichenverschluss/-sperre, Signalbegriff/-sperre, Fahrstraße aus/ein; mit/ohne parallele Betriebsereignisse | FR-009/013, BEST-002/004; SC-005 | Zustandsschnappschüsse, Ursachenabgleich und Meldungsbeobachtung |
| Überlagerungen | Auswahlrahmen, allgemeine Markierung, Rollenanzeige, Namen/IDs, Belegung, Beanspruchung, Sperr-, FÜM-/ZIF- und Weichenmelder | FR-010, BEST-003; SC-007 | Sichtprüfung und Funktionsregressionen |

Zulässige Spiegelungen richten sich nach den dokumentierten Projektierungen;
dieses Feature erweitert sie nicht. Künstlich gespiegelte Signaltestfälle können
Transformationsprüfungen ergänzen, erlauben aber keine neuen Projektierungen.

## Assumptions

- Strangauswahl und Anschlusszuordnungen werden explizit vorgegeben. Wer diese
  Eingaben ermittelt und welche Bedienhandlung sie auslöst, bleibt außerhalb des Features.
- Bei Weichen sind ausschließlich A+B und A+C zulässig; Signal unterstützt A, B
  und A+B. Andere Kombinationen nicht automatisch aus einem Mengenmodell ableiten.
- Gleis, Blindziel und Auflöseelement werden ausschließlich als ganzer Gleisverlauf
  ausgewählt; beim Prellbock enden die offenen Linien am Querstrich.
- Breite und Abstand dürfen für Lesbarkeit mit Zoom angepasst werden; keine
  beauftragten festen CAD-Maße. Mindestspalt und relative Dünnheit bleiben messbar.
- Endgültige Farbe und Farbkontrastabnahme folgen separat; geometrische
  Lesbarkeit unabhängig davon prüfen.
- Vorschau ist weder Fahrstraßenauswahl noch Nachweis positiver Zulassung,
  tatsächlicher Einstellung oder Beanspruchung.

## Historischer Spezifikationsprüfstand vom 2026-12-20

Dokumentation, Bestandsgeometrie und Transformationen wurden gelesen; Anforderungen,
Quellenverweise und Akzeptanzkriterien geprüft. Anwendungscode und externe
Werkzeuge unverändert. Keine Builds, Laufzeittests oder UI-Abnahmen der zukünftigen
Funktion ausgeführt. OQ-001 bis OQ-003 sind am 2026-12-20 geklärt; keine fachlichen
Klärungsmarker verbleiben. Ausstehend sind Implementierung und deren Abnahmematrix.
Farbe bleibt planmäßig separat. Die Checklisten-Notizen beschreiben den ursprünglichen
Spezifikationsreview vor dieser Klärung; der aktuelle Markerstand bildet die erneute
Prüfung nach Abschluss aller drei Antworten ab.
