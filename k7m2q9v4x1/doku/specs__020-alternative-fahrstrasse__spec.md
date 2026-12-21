# Feature Specification: Alternative Fahrstraße im Simulationsmodus auswählen

**Feature Branch**: `master` (unverändert; kein Branch-Hook konfiguriert)

**Created**: 2026-12-21

**Status**: Implementiert und automatisiert verifiziert; manuelle Popup-/Sichtabnahme ausstehend

**Input**: Benutzerauftrag: Für eine gültige Start-Ziel-Auswahl eine alternative passende Fahrstraße über das Kontextmenü des Startelements wählen, Vorschau und Typfarbe umschalten und anschließend genau die zuletzt gewählte Fahrstraße mit dem bestehenden Verfahren verarbeiten.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Projektdokumentation](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [LupeForm: Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl) | Aktuelle fachliche Bedienvorgabe | FR-001–FR-013; BEST-001–BEST-004, BEST-007 |
| [Feature 019: Anforderungen](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements), insbesondere FR-003–FR-008, FR-015–FR-024 | Verbindliche bestehende Regeln zu Vorwahl, Alternativen, Farben, Verarbeitung und Rücksetzen; keine neue Standardprojektierung in diesem Feature | FR-001–FR-013; BEST-001–BEST-007 |
| [Feature 019: Alternativmenü](../019-fahrstrassenauswahl-vorschau/contracts/fahrstrassenauswahl.md#alternative-menu), [Farben](../019-fahrstrassenauswahl-vorschau/contracts/fahrstrassenauswahl.md#preview-and-frame-colors), [Verarbeitung](../019-fahrstrassenauswahl-vorschau/contracts/fahrstrassenauswahl.md#processing) | Bestehende konkretisierte Auswahl- und Darstellungsverträge | FR-002–FR-010; BEST-002–BEST-004 |
| [Feature 018: Anforderungen](../018-fahrwegvorschau/spec.md#functional-requirements) | Verbindliche Vorschaugeometrie und Zustandsneutralität; die dort offengelassene Farbe ist durch Feature 019 ergänzt | FR-005, FR-006, FR-009; BEST-003, BEST-004 |
| [Allgemeine Fahrstraßenlogik: Einschalten](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung) und [Diagnose](../../.agents/fahrstrasse.md#diagnose-bei-abweisung) | Aktuelle Zulassungs- und Ablaufregeln; Mehrdeutigkeitsbehandlung ist für die konkrete Simulationsauswahl durch Feature 019 präzisiert | FR-008–FR-010; BEST-004 |
| [Rangierstraße: Zulassungsprüfung](../../.agents/rangierstrasse.md#1-zulassungsprüfung) und [Zugstraße: Zulassungsprüfung](../../.agents/zugstrasse.md#zulassungsprüfung) | Verbindliche typabhängige Betriebsregeln | FR-008, FR-009; BEST-004 |
| [Datenstrukturen: Fahrstrassen](../../.agents/datenstrukturen.md#fahrstrassen) und [Fahrstrassenelemente](../../.agents/datenstrukturen.md#fahrstrassenelemente) | Aktuelle Datenbedeutung: Identität, Bezeichnung, Typ, Standard und Rollen | FR-001–FR-003, FR-012; BEST-002, BEST-006 |
| [Validierung: Fahrstrassen](../../.agents/rules_isvalid_estwdata.md#in-fahrstrassen) | Aktuelle Vorgabe: Bezeichnung innerhalb eines Projekts eindeutig und nicht leer | FR-002; BEST-006 |
| [Lademechanismus](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle Querschnittsvorgabe; keine Änderung an Laden, Altbeständen oder Speicherung | FR-012; BEST-006 |
| [Element-Kontextmenükatalog](../../.agents/kontextmenues.md#menükatalog) und [Feature 017: Anforderungen](../017-simulationsbefehle-option/spec.md#functional-requirements) | Aktuelle BB/SB-Qualifikation und Sichtoption für bestehende Befehle | FR-003, FR-013; BEST-005 |
| [Feature 013: Anforderungen](../013-fahrstrassenauswahl-markierung/spec.md#functional-requirements) | Bestehende gemeinsame lokale/K1-Auswahl und M100; abweichende ältere Klickregeln sind bereits durch Feature 019 ersetzt | FR-007, FR-011; BEST-001, BEST-007 |
| [Auswahl- und Menücode](../../simulationroutechoice.cpp), [LupeForm](../../lupeform.cpp), [Vorschauzuordnung](../../simulationroutepreview.cpp), [ESTW-Anforderung](../../estw/estw.cpp), [Modell](../../structs.h) | Gelesener Istzustand zur Abweichungsanalyse; keine eigenständige Sollquelle | Befunde unten; FR-004, FR-007, FR-008 |
| [Bestehende Auswahltests](../../tests/fahrstrassenauswahl_tests.cpp) und [Prüfstand 019](../019-fahrstrassenauswahl-vorschau/quickstart.md) | Testumfang beziehungsweise historischer Prüfstand; keine Bestätigung der vollständigen Bediensequenz dieses Features | Akzeptanzszenarien US1–US4 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | Höchstens zwei Signal-/Blindzielelemente, Blindziel nur Ziel; Klickreihenfolge und fachliche Rollen nach [019 FR-001–FR-004](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements). | Wechsel einer Alternative erhält dieselben zwei Markierungen; ein drittes Element ersetzt die Auswahl nicht. |
| BEST-002 | Erste Auswahl nach [019 FR-006–FR-008, FR-010–FR-012](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements): Einzeltreffer, genau ein Standard, sonst erste Datenreihenfolge; mehrere Standards sperren. | Vorwahl bleibt unverändert; manuelle Alternativwahl schreibt keinen Standard und löst keinen Standardkonflikt durch willkürlichen Ersatz. |
| BEST-003 | Fahrweg, Sollstellungsdarstellung, Rahmen und Typfarben aus [019 FR-013–FR-017](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements) und Geometrie aus [018](../018-fahrwegvorschau/spec.md#functional-requirements). | Zug grün, Rangier blau; überlappende Wege und geänderte Weichenäste zeigen nach dem Wechsel genau den neuen Verlauf. |
| BEST-004 | Auswahl ist zustandsneutral; erst Verarbeiten startet die einmalige Zulassung und bestehenden typabhängigen Abläufe ([019 FR-018–FR-020](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements), [Fahrstraßenlogik](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung)). | Vor Verarbeitung keine Stellungs-/Beanspruchungsänderung; bei Ablehnung kein Einschalten einer anderen Fahrstraße. |
| BEST-005 | Bestehende Signalbefehle und BB/SB-Sichtbarkeit gemäß [Katalog](../../.agents/kontextmenues.md#menükatalog) und [017](../017-simulationsbefehle-option/spec.md#functional-requirements) bleiben erhalten. | Beide Hakenstellungen filtern unverändert die statischen Befehle; die reguläre Alternativauswahl ist in beiden Stellungen nutzbar. |
| BEST-006 | Identität, projektspezifisch eindeutige Bezeichnung, Typ, Standard und Laden behalten ihre Bedeutung ([Datenstrukturen](../../.agents/datenstrukturen.md#fahrstrassen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-fahrstrassen), [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten)). | Alternativwahl benötigt keine neuen Stammdaten und verändert keine Datenquelle oder Standardkennzeichnung. |
| BEST-007 | Rücksetzen nach [019 FR-021–FR-024](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements); lokale/K1-Markierungen gemeinsam, Editor-Markierungen unabhängig. | Nach Abwahl eines Endpunkts keine konkrete Fahrstraße/Vorschau; ein verbleibender Auswahlrahmen ist weiß. Nach Abbrechen, Verarbeitung oder Verlassen der Simulation kein temporärer Auswahlrest. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001–FR-006 | [019 FR-016/FR-017](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements) beschreibt das Alternativmenü bereits; Menü- und Vorschaugrundlagen sind vorhanden. | Den angefragten Bedienablauf eigenständig und überprüfbar präzisieren; bestehende Teile werden nicht allein durch Referenzierung erneut zur Implementierungsaufgabe. |
| FR-004, FR-007, FR-008 | [019 FR-019](../019-fahrstrassenauswahl-vorschau/spec.md#functional-requirements) verlangt genau die gewählte Fahrstraße; der Istcode kann die Wahl durch erneute Vorwahl überschreiben. | Explizit festlegen, dass die letzte Wahl über Menüende, erneutes Öffnen, unveränderte Auswahlabgleiche und Verarbeiten hinweg erhalten bleibt. Dies konkretisiert bestehendes Sollverhalten. |
| FR-010–FR-013 | Lebenszyklus, Daten und Menübedingungen sind bereits in 019 und 017 beschrieben. | Bestandserhalt als eigene Akzeptanzfälle absichern; keine neue Rücksetz-, Zulassungs-, Speicher- oder Farbregel. |

### Widersprüche und offene Entscheidungen

1. **Bereits spezifizierter Umfang:** Feature 019 enthält den größten Teil des Auftrags. Feature 020 präzisiert dessen Alternativwahl und die durchgängige Gültigkeit der aktuellen Auswahl; Standardprojektierung, Suchreihenfolge und Geometrie werden nicht neu entworfen.
2. **Konkrete Codeabweichung, statisch festgestellt:** In `LupeForm` folgt auf das Schließen des Kontextmenüs ein Auswahlabgleich. Auch `Verarbeiten` beginnt damit. Bei unveränderten Endpunkten ruft dieser Abgleich erneut die Vorauswahl auf; sie bevorzugt wiederum Standard beziehungsweise erste Datenreihenfolge. Eine zuvor gewählte Alternative kann dadurch überschrieben werden. Die reine Menüauswahl ist vorhanden, die vollständige Bediensequenz ist deshalb nicht als korrekt implementiert anzusehen. Die bestehenden Auswahltests prüfen das Menümodell, jedoch nicht diese vollständige LupeForm-Sequenz. Dies ist ein durch Quelltextlesen belegter Befund, kein ausgeführter Laufzeittest.
3. **Farben:** Feature 018 FR-012 ließ die Farbe offen. Feature 019 FR-015 legt ausdrücklich Grün für Zug und Blau für Rangier einschließlich Auswahlrahmen fest. Diese spätere Ergänzung ist maßgeblich; keine neue Farbfrage und keine neuen Zahlenwerte.
4. **Ältere allgemeine Mehrdeutigkeitsregel:** Die allgemeine Fahrstraßenlogik beschreibt die Abweisung einer mehrdeutigen reinen Endpunktsuche. Feature 019 löst diese Mehrdeutigkeit vor Verarbeitung durch eine konkrete Auswahl auf. Die Anforderung einer konkret gewählten Fahrstraße lässt diese allgemeine Schutzregel und die Zulassungsbedingungen unverändert.
5. **Ältere Rahmenfarbe und Ablaufbeschreibung:** `lupeform.md` enthält neben dem aktuellen Abschnitt zu Weiß/Grün/Blau noch eine vorläufige Magenta-Aussage und eine ältere Beschreibung des Entfernens der Markierungen vor dem Einschalten. Für dieses Feature gelten die expliziten Regeln aus 019 FR-015 und FR-021/FR-022: Typfarben und Rücksetzen nach dem Verarbeitungsversuch. Die Originaldokumente werden in diesem Spezifikationsauftrag nicht bereinigt.

Keine wesentliche fachliche Angabe fehlt: Bezeichnungen sind im Projekt eindeutig, die Menükennzeichnung ist bereits vereinbart, Farben und Rücksetzen sind festgelegt. Es gibt keine offenen fachlichen Klärungspunkte.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Alternative am Startsignal wählen (Priority: P1)

Als Bediener möchte ich aus den passenden Fahrstraßen der aktuellen Auswahl eine andere wählen und meine aktuelle Wahl im Kontextmenü erkennen.

**Why this priority**: Bei mehreren Wegen muss die Auswahl vor dem Einschalten kontrollierbar sein.

**Independent Test**: Für ein Signal und ein Signal/Blindziel drei unterschiedlich bezeichnete Fahrstraßen bereitstellen, eine davon als Standard. Endpunkte in beiden Klickreihenfolgen wählen und das Kontextmenü des fachlichen Starts öffnen.

**Acceptance Scenarios**:

1. **Given** mehrere passende Fahrstraßen und eine bestehende Vorauswahl, **When** das Startsignal-Kontextmenü geöffnet wird, **Then** enthält eine von den regulären Befehlen getrennte Gruppe alle passenden Fahrstraßen einschließlich der aktuellen, jeweils mit vollständiger Bezeichnung in bestehender Datenreihenfolge; genau die aktuelle trägt ein Häkchen, der Standard zusätzlich ` (Standard)`.
2. **Given** die Standardfahrstraße A ist vorgewählt, **When** Fahrstraße B gewählt und das Kontextmenü geschlossen wird, **Then** ist B die einzige aktuelle Wahl, beide Endpunktmarkierungen bleiben erhalten und A bleibt ausschließlich gespeicherter Standard.
3. **Given** B ist manuell gewählt, **When** das Kontextmenü erneut geöffnet und ohne Befehl geschlossen wird, **Then** bleibt B angehakt und ausgewählt; die Vorwahl A wird nicht wiederhergestellt.
4. **Given** dieselbe Auswahl, **When** das Kontextmenü des Zielelements oder eines unbeteiligten Signals geöffnet wird, **Then** wird dort keine Alternativgruppe für diese Auswahl angeboten.
5. **Given** mehrere passende Fahrstraßen, **When** `Simulationsbefehle` ausgeschaltet beziehungsweise eingeschaltet ist, **Then** ist die Alternativgruppe in beiden Fällen verfügbar; die bestehenden BB/SB-Befehle folgen weiter Feature 017.

### User Story 2 - Vorschau vollständig auf die Alternative umstellen (Priority: P1)

Als Bediener möchte ich nach dem Wechsel genau den neuen Fahrweg in seiner Typfarbe erkennen.

**Why this priority**: Vorschau, Menükennzeichnung und konkrete Auswahl müssen dieselbe Fahrstraße darstellen.

**Independent Test**: Zwei Wege mit gemeinsamen und unterschiedlichen Abschnitten, einer gemeinsam benutzten Weiche mit verschiedenen Sollästen sowie eine Kombination aus Zug- und Rangierstraße wählen.

**Acceptance Scenarios**:

1. **Given** A enthält einen nur dort verwendeten Abschnitt und B einen anderen, **When** B gewählt wird, **Then** zeigt die nächste Darstellung genau B; nur zu A gehörende Vorschausegmente verschwinden, gemeinsame Abschnitte bleiben ohne doppelte alte Konturen sichtbar.
2. **Given** dieselbe Weiche wird in A über A+B und in B über A+C projektiert, **When** von A auf B gewechselt wird, **Then** zeigt die Vorschau ausschließlich A+C, unabhängig von der tatsächlichen Weichenlage.
3. **Given** A ist eine Zugstraße, **When** eine Rangierstraße B gewählt wird, **Then** wechseln Vorschauband und beide Auswahlrahmen von Grün zu Blau; beim Rückwechsel wieder zu Grün.
4. **Given** A und B haben denselben Typ, **When** gewechselt wird, **Then** bleibt die Typfarbe erhalten und der dargestellte Verlauf entspricht vollständig der neuen Fahrstraße.
5. **Given** B ist gewählt, **When** nur neu gezeichnet oder ein unveränderter Auswahlzustand abgeglichen wird, **Then** bleiben B, seine Farbe und sein Fahrweg erhalten; die Auswahl verursacht keine betrieblichen Zustandsänderungen.

### User Story 3 - Zuletzt gewählte Fahrstraße verarbeiten (Priority: P1)

Als Bediener möchte ich, dass Verarbeiten genau den zuletzt kontrollierten Weg anfordert.

**Why this priority**: Ein Rückfall auf die Vorwahl würde Vorschau und tatsächliche Anforderung voneinander trennen.

**Independent Test**: A als Standard oder ersten Datensatz vorwählen, anschließend B und C wählen und Verarbeiten betätigen. Den Versuch mit zulässiger sowie mit abgewiesener letzter Fahrstraße wiederholen.

**Acceptance Scenarios**:

1. **Given** A war vorgewählt, danach wurden B und C gewählt, **When** `Verarbeiten` betätigt wird, **Then** wird ausschließlich C dem bestehenden Einschaltverfahren zugeführt, mit dessen Typ und einmaliger Zulassungsprüfung; A und B werden nicht angefordert.
2. **Given** die letzte Wahl B ist betrieblich nicht zulassungsfähig, A wäre zulassungsfähig, **When** `Verarbeiten` betätigt wird, **Then** wird B nach den bestehenden Regeln abgewiesen, der bestehende Grund ausgegeben und A nicht ersatzweise eingeschaltet.
3. **Given** B ist gewählt und zulassungsfähig, **When** verarbeitet wird, **Then** startet der bestehende typabhängige Einschaltablauf für B; es gibt keine alternative Ausführungslogik.
4. **Given** B ist nur vorangezeigt, **When** noch nicht verarbeitet wurde, **Then** findet keine Zulassungsprüfung statt; auch eine aktuell nicht zulassungsfähige B darf vollständig vorangezeigt werden.
5. **Given** ein positiver oder negativer Verarbeitungsversuch, **When** der Versuch abgeschlossen ist, **Then** sind Markierungen, Vorschau, konkrete Alternative und Alternativgruppe entfernt und `Verarbeiten` deaktiviert.

### User Story 4 - Einzeltreffer und Aufheben beibehalten (Priority: P2)

Als Bediener möchte ich den bisherigen Ablauf bei nur einem passenden Weg und beim Aufheben der Auswahl beibehalten.

**Why this priority**: Die Alternativwahl darf die einfachen Bedienfälle nicht verändern.

**Independent Test**: Kombination mit genau einer Fahrstraße sowie Abwahl eines Endpunkts, Abbrechen, Reset und Verlassen der Simulation prüfen.

**Acceptance Scenarios**:

1. **Given** genau eine passende Fahrstraße, **When** die Start-Ziel-Auswahl vollständig wird, **Then** wird sie wie bisher vorgewählt und vorangezeigt; keine Alternativgruppe erscheint und Verarbeiten fordert genau diese Fahrstraße an.
2. **Given** eine manuelle Alternative B, **When** ein Endpunkt lokal oder per K1 abgewählt wird, **Then** verschwinden Vorschau, konkrete Alternative und Alternativgruppe, Verarbeiten ist deaktiviert und der gegebenenfalls verbleibende einzelne Rahmen ist weiß.
3. **Given** B wurde gewählt, **When** abgebrochen, ein Reset bestätigt, das Projekt gewechselt/geschlossen oder die Simulation verlassen wird, **Then** bleiben keine temporären Auswahl- oder Vorschauzustände zurück.
4. **Given** die Auswahl wurde vollständig aufgehoben, **When** dieselbe Endpunktkombination neu gewählt wird, **Then** gilt erneut die bestehende Standard-/Erstwahl; B wird nicht als neue dauerhafte Vorwahl gespeichert.
5. **Given** keine passende Fahrstraße oder ein Konflikt mehrerer Standards, **When** ermittelt wird, **Then** gelten die bisherigen Leer-/Fehlerregeln aus Feature 019 und keine beliebige Alternative wird verarbeitet.

### Edge Cases

- Erneute Wahl des bereits angehakten Eintrags verändert weder Auswahl noch Betriebszustand; es entsteht keine zweite Vorschau.
- Mehrfaches Wechseln, auch zurück zur ursprünglichen Vorauswahl, hinterlässt genau eine aktuelle Wahl und deren Vorschauband.
- Gleiche Abschnitte mit anderer Strangauswahl werden als neuer Verlauf behandelt; bloßer Vergleich der Elementzugehörigkeit reicht fachlich nicht zur Gleichheit der Vorschau.
- Ein unveränderter K1-Zielzustand, ein ignorierter dritter Klick und das Schließen eines Menüs dürfen keine neue Vorwahl erzwingen.
- Die Vorschau ist keine Bestätigung einer positiven Zulassung. Ein anderer betrieblicher Zustand zwischen Wahl und Verarbeitung wird durch die bestehende Zulassungsprüfung bewertet.
- Ist die konkrete Wahl für die aktuelle Auswahl nicht mehr vorhanden oder gültig, darf keine andere Fahrstraße stillschweigend an ihrer Stelle eingeschaltet werden; bestehende Fehler-/Rücksetzregeln bleiben wirksam.
- Reguläre Kontextbefehle, die tatsächlich die Auswahl aufheben, wirken weiterhin entsprechend ihrem bestehenden Verhalten; die Erhaltung der Alternative gilt nur bei weiter bestehender Start-Ziel-Auswahl.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Für eine vollständige gültige Start-Ziel-Auswahl MUSS die bestehende Ermittlung passender Fahrstraßen des aktuellen Projekts verwendet werden. Die erstmalige Vorwahl MUSS die bestehende Einzeltreffer-/Standard-/Datenreihenfolgeregel einschließlich Standardkonflikt beibehalten.
- **FR-002**: Bei mehreren passenden Fahrstraßen MUSS das Kontextmenü des fachlich ermittelten Startsignals alle passenden Fahrstraßen einschließlich der aktuellen mit ihrer vollständigen projektierten Bezeichnung in bestehender Reihenfolge anbieten. Die aktuelle Wahl MUSS als einziger Fahrstraßeneintrag angehakt sein; eine Standardfahrstraße MUSS unabhängig davon den bestehenden Zusatz ` (Standard)` tragen.
- **FR-003**: Die Alternativgruppe MUSS durch eine Trennlinie von regulären Befehlen getrennt und auf das zugehörige Startsignal sowie den Simulationsmodus begrenzt sein. Bei nur einer passenden Fahrstraße DARF keine Alternativgruppe erscheinen.
- **FR-004**: Wahl einer Alternative MUSS die bisherige konkrete Auswahl ersetzen und beide Endpunktmarkierungen erhalten. Die Wahl MUSS nach dem Schließen des Menüs und bei erneutem Öffnen aktuell bleiben. Die Wahl des bereits aktuellen Eintrags MUSS wirkungsgleich zur unveränderten Auswahl bleiben.
- **FR-005**: Der Wechsel MUSS das Vorschauband vollständig auf den projektierten Fahrweg der neuen Fahrstraße umstellen. Alte, nicht mehr benötigte Konturen MÜSSEN spätestens bei der nächsten Darstellung entfernt sein; gemeinsame Elemente mit geändertem Verlauf MÜSSEN den neuen Verlauf zeigen. Die vorhandenen Geometrie-, Rollen- und Sollstellungsregeln bleiben verbindlich.
- **FR-006**: Vorschau und beide Auswahlrahmen MÜSSEN entsprechend Feature 019 für Zugstraßen grün und für Rangierstraßen blau sein. Ein Typwechsel MUSS Auswahlkennzeichnung, Fahrweg und Typfarbe als konsistenten sichtbaren Zustand übernehmen. Neue verbindliche Farbwerte werden nicht eingeführt.
- **FR-007**: Solange dieselbe gültige Endpunktauswahl besteht, MUSS die zuletzt gewählte Fahrstraße erhalten bleiben, insbesondere bei Menüende, unverändertem Auswahlabgleich, erneutem Öffnen des Menüs, Neuzeichnen und unmittelbar vor Verarbeiten. Standard-/Erstwahl DARF eine bestehende gültige manuelle Wahl nicht überschreiben.
- **FR-008**: Verarbeiten MUSS ausschließlich die zuletzt gewählte konkrete Fahrstraße anfordern. Eine erneute automatische Vorwahl oder der Ersatz durch eine andere zulassungsfähige Fahrstraße DARF dabei nicht stattfinden. Die bestehenden Zulassungsprüfungen, Diagnosen und typabhängigen Einschaltabläufe MÜSSEN erhalten bleiben.
- **FR-009**: Vorschau und Alternativwahl DÜRFEN vor Verarbeiten keine Zulassungsprüfung, Fahrstraßeneinschaltung oder Änderung an Weichen-/Signalstellung, Belegung, Beanspruchung, Verschluss oder Sperre auslösen. Eine momentan nicht zulassungsfähige Fahrstraße MUSS weiterhin voranzeigbar sein.
- **FR-010**: Nach positivem oder negativem Verarbeitungsversuch MÜSSEN gemäß Feature 019 beide Endpunktmarkierungen, konkrete Auswahl, Vorschau und dynamische Alternativgruppe entfernt und Verarbeiten deaktiviert werden.
- **FR-011**: Endpunktabwahl, Abbrechen, bestätigter Reset und Modus-/Projekt-/Fensterwechsel MÜSSEN den bestehenden Auswahllebenszyklus erhalten. Nach Endpunktabwahl DARF kein altes Vorschauband oder alter Alternativzustand verbleiben; ein verbliebener einzelner Rahmen MUSS weiß sein. Erneutes vollständiges Auswählen MUSS wieder die bestehende erstmalige Vorwahl verwenden.
- **FR-012**: Die manuelle Alternativwahl MUSS flüchtig sein und DARF keine Standardkennzeichnung, Bezeichnung, Fahrwegprojektierung, Datenreihenfolge oder Datenquelle ändern. Einzeltreffer, keine Treffer und Standardkonflikte MÜSSEN weiterhin wie in Feature 019 behandelt werden.
- **FR-013**: Die Alternativwahl MUSS als reguläre Fahrstraßenbedienung unabhängig vom Haken `Simulationsbefehle` verfügbar bleiben. Bestehende BB-/SB-Zuordnungen und statische Signalbefehle, lokale/K1-Markierung einschließlich M100 sowie allgemeine Editor-Markierungen DÜRFEN durch dieses Feature nicht verändert werden.

### Key Entities

- **Start-Ziel-Auswahl**: Höchstens zwei markierte Signale/Blindziele im aktiven Projekt; fachliche Rollen ergeben sich aus der Fahrstraßenprojektierung.
- **Passende Fahrstraße**: Vorhandene Fahrstraße, die nach den bestehenden Ermittlungsregeln zur Endpunktauswahl gehört; besitzt Identität, Bezeichnung, Typ, Fahrweg und gegebenenfalls Standardkennzeichnung.
- **Aktuelle Fahrstraße**: Genau eine konkrete Wahl innerhalb der passenden Fahrstraßen; maßgeblich für Häkchen, Vorschauband, Rahmenfarbe und spätere Verarbeitung.
- **Alternativgruppe**: Kontextmenügruppe am aktuellen Startsignal mit eindeutigen Bezeichnungen, einem Auswahlhäkchen und unabhängigem Standardhinweis.
- **Vorschauband**: Zustandsneutrale, flüchtige Darstellung des aktuellen projektierten Fahrwegs in seiner bereits festgelegten Typfarbe.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In allen geprüften Mehrfachkombinationen sind 100 % der passenden Fahrstraßen im Startmenü unterscheidbar; genau ein Eintrag bezeichnet die aktuelle Wahl. In Ziel-/Fremdmenüs sowie bei einem Einzeltreffer erscheinen null unzulässige Alternativgruppen.
- **SC-002**: In 100 % der geprüften Wechsel sind beim nächsten Darstellen sämtliche nur zur alten Vorschau gehörenden Konturen entfernt; Verlauf, Weichensollstellung, Rahmen und Typfarbe entsprechen ausschließlich der neuen Wahl.
- **SC-003**: In 100 % der Sequenzen „Vorwahl A, Alternative B, Menü schließen/öffnen, unveränderte Auswahl, Verarbeiten“ bleibt B erhalten und ausschließlich B wird angefordert; die Sequenz A–B–C verarbeitet ausschließlich C.
- **SC-004**: Bei jeder getesteten Ablehnung der letzten Wahl wird null Ersatzfahrstraße angefordert; dieselben Zulassungsbedingungen und Diagnoseergebnisse gelten wie bei der bestehenden direkten Anforderung dieser Fahrstraße.
- **SC-005**: Reine Alternativwahl erzeugt null Zulassungsversuche, null betriebliche Zustandsänderungen und null Änderungen an Standard oder Stammdaten.
- **SC-006**: Alle geprüften Rücksetzfälle hinterlassen null Vorschaukonturen, null konkrete Alternativwahl und null Alternativmenüeinträge; Verarbeiten ist deaktiviert. Bei Endpunktabwahl bleibt ausschließlich die nach Bestand zulässige einzelne weiße Markierung bestehen.
- **SC-007**: Einzeltreffer, Vorwahl ohne manuellen Wechsel und beide Stellungen der SB-Sichtoption erfüllen in 100 % der geprüften Fälle BEST-001 bis BEST-007.

## Assumptions

- Der Auftrag ist eine fokussierte Ergänzung beziehungsweise Präzisierung von Feature 019. Er umfasst keine neue dauerhafte Standardkennzeichnung, Suchsortierung, Streckengeometrie oder zusätzliche Fahrstraßenart.
- Die vorhandene Validierungsregel einer projektspezifisch eindeutigen, nicht leeren Bezeichnung ermöglicht die Unterscheidung der Menüeinträge. Zusätzliche Pflichttexte aus Beschreibung, Typ oder ID sind daher nicht erforderlich; die bestehende Menükonvention bleibt erhalten.
- Die Vorgabe gilt für erfolgreich auflösbare gültige Fahrstraßendaten. Vorhandene Datenfehlerbehandlung bleibt bestehen; aus einem Fehler darf keine unbemerkte Anforderung einer anderen Fahrstraße entstehen.
- Unabhängige Simulationsereignisse laufen während der Vorschau weiter. Zustandsneutralität meint die Wirkung der Vorschauauswahl selbst.
- Änderungen an Farben und Rahmen werden ausschließlich aus den bereits geltenden Vorgaben von Feature 019 übernommen; konkrete RGB-Werte sind nicht Gegenstand dieses Auftrags.

## Umfang und Verifikation

Die Spezifikation wurde in `simulationroutechoice` und `LupeForm` umgesetzt. Vorhandene
Fachquellen, Datenformate und Feature-019-Verträge bleiben unverändert.

Stand 2026-12-21: Der Anwendungs- und Testbuild in `build/feature020` ist erfolgreich;
alle acht fokussierten CTests bestehen. Die Implementierung enthält die reine
Abgleichfunktion, die Produktionsintegration einschließlich Schließen-Pfad sowie
Regressionen für Vorschau, Verarbeitung, Ablehnung, ungültige IDs, Lebenszyklus und
K1/M100. Die tatsächliche native Popup-/Sicht- und Bedienabnahme bleibt offen und ist
in der [Prüfanleitung](quickstart.md#manuelle-sicht--und-bedienabnahme) getrennt
ausgewiesen.
