# Feature Specification: Fahrstraßenauswahl und Alternativvorschau

**Feature Branch**: `master` (kein Branch-Hook konfiguriert)

**Created**: 2026-12-21

**Status**: Draft

**Input**: User description: "Erweiterung der Fahrstraßenwahl im Simulationsmodus um Vorschauband, alternative Fahrstraßen, Standardkennzeichnung, Verarbeitung der konkret ausgewählten Fahrstraße und vollständiges Rücksetzen des Auswahlzustands."

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [LupeForm: Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl) und [Auflöseelemente](../../.agents/lupeform.md#auflöseelemente) | Aktuelle Bedien- und Auswahlvorgabe; wird durch diesen Auftrag in den genannten Punkten gezielt geändert | FR-001 bis FR-010, FR-019 bis FR-021; BEST-001, BEST-002 |
| [Allgemeine Fahrstraßenlogik: Einschalten und Zulassungsprüfung](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung) | Aktuelle Regel für Start/Ziel, Reihenfolge und einmalige Zulassung | FR-003, FR-004, FR-018, FR-019; BEST-002, BEST-006 |
| [Rangierstraße: Aufbau und Zulassungsprüfung](../../.agents/rangierstrasse.md#struktureller-aufbau-und-definition-in-der-datenstruktur) | Aktuelle Rollen-, Start-, Ziel- und Blindzielregeln | FR-004, FR-014; BEST-003, BEST-006 |
| [Zugstraße: Aufbau, Rollen und Zulassungsprüfung](../../.agents/zugstrasse.md#struktureller-aufbau-und-definition-in-der-datenstruktur) | Aktuelle Rollen, Sollstellungen und Einordnung von Unterwegs-, Vorweg- und Flankenschutzobjekten | FR-004, FR-014; BEST-003, BEST-006 |
| [Datenstrukturen: Fahrstrassen](../../.agents/datenstrukturen.md#fahrstrassen) und [Fahrstrassenelemente](../../.agents/datenstrukturen.md#fahrstrassenelemente) | Aktuelles Fahrstraßenmodell; `structs.h` bleibt Master für konkrete Feldnamen und Typen | FR-009 bis FR-012; BEST-004 |
| [Validierung: Fahrstrassen](../../.agents/rules_isvalid_estwdata.md#in-fahrstrassen) | Aktuelle Prüfregeln für Fahrstraßendaten | FR-010, FR-011; BEST-004, BEST-005 |
| [Lademechanismus Daten](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle Regeln zu verzögertem Laden, CSV-Kompatibilität und Feldprüfung | FR-009, FR-011; BEST-004, BEST-005 |
| [Fahrstraßen-Editmodus](../../.agents/fahrstrasseneditmodus.md#toolform) sowie [Speichern und fachliche Validierung](../../.agents/fahrstrasseneditmodus.md#speichern-und-fachliche-validierung) | Aktuelle Bearbeitungs- und Speicherregeln | FR-010, FR-011; BEST-005 |
| [mrdb als Datenquelle](../../.agents/MRDB.md#zugriffsschicht-und-daten) | Aktuelle vollständige Rundtrip-Vorgabe für Fahrstraßen | FR-009; BEST-005 |
| [Element-Kontextmenükatalog](../../.agents/kontextmenues.md#leseregeln-und-quellen) und [Sichtoption Simulationsbefehle](../017-simulationsbefehle-option/spec.md#functional-requirements) | Aktuelle Menüstruktur und BB/SB-Grenze | FR-016, FR-017; BEST-007 |
| [Feature 013: Fahrstraßenauswahlmarkierung](../013-fahrstrassenauswahl-markierung/spec.md#functional-requirements) | Umgesetzter Auswahlzustand und K1/M100-Vertrag; Teile der Klick- und Verarbeitungssemantik werden durch dieses Feature gezielt ersetzt | FR-001 bis FR-008, FR-019 bis FR-022; BEST-001, BEST-002, BEST-008 |
| [Feature 015: Auswahlrahmen-Geometrie](../015-auswahlrahmen-geometrie/spec.md#functional-requirements) | Verbindliche enge Rahmengeometrie | FR-013, FR-017; BEST-001 |
| [Feature 018: Fahrwegvorschau](../018-fahrwegvorschau/spec.md#functional-requirements) | Umgesetzter Darstellungsalgorithmus und flüchtiger Vorschauzustand; dieses Feature ergänzt ihn um Auswahl, Fahrstraßenermittlung und Farbe | FR-013 bis FR-015, FR-020; BEST-009 |
| [Structs](../../structs.h) | Verbindliche Istquelle für Feldnamen und Feldtypen; keine bestehende Standardkennzeichnung an einer Fahrstraße | FR-009; BEST-004 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [Fahrstraßenauswahlmarkierung](../013-fahrstrassenauswahl-markierung/spec.md#functional-requirements) bleibt auf höchstens zwei Signal-/Blindzielelemente begrenzt; Blindziele sind nur Ziele. | In keiner Bedien- oder K1-Sequenz enthalten die Markierungen mehr als zwei Elemente oder ein Blindziel als fachlichen Start. |
| BEST-002 | K1 und M100 steuern denselben Auswahlzustand wie die lokale Bedienung; Reihenfolge und Start-/Zielrolle werden fachlich ermittelt ([Feature 013](../013-fahrstrassenauswahl-markierung/spec.md#functional-requirements), [LupeForm](../../.agents/lupeform.md#fahrstraßenauswahl)). | Lokale und K1-Änderungen führen zu denselben Auswahl-, Rahmen-, Vorschau- und M100-Ergebnissen. |
| BEST-003 | Start- und Zielrollen sowie erlaubte Elementtypen bleiben durch [Datenstrukturen](../../.agents/datenstrukturen.md#zulässige-zuordnungen-zu-elementtypen), [Rangierstraße](../../.agents/rangierstrasse.md#struktureller-aufbau-und-definition-in-der-datenstruktur) und [Zugstraße](../../.agents/zugstrasse.md#struktureller-aufbau-und-definition-in-der-datenstruktur) bestimmt. | Ein Signal kann Start oder Ziel sein; ein Blindziel nur Ziel; andere Elementtypen werden nicht zur Fahrstraßenauswahl. |
| BEST-004 | `Fahrstrasse.Id`, Projekt, Typ, Bezeichnung, Beschreibung, Start-/Zielrollen und Sollstellungen behalten ihre bestehende Bedeutung. Bestehende Datensätze bleiben ohne Standardkennzeichnung als `false` lesbar. | Bestanddaten lassen sich nach der Erweiterung unverändert laden und bearbeiten; nur die neue Kennzeichnung wird bei fehlendem Wert als nicht gesetzt interpretiert. |
| BEST-005 | Dauerhaftes Bearbeiten und Speichern über Local CSV, MariaDB und mrdb bleibt für Fahrstraßen konsistent; fachliche und technische Schreibfehler bleiben getrennt. | Ein in der Oberfläche gesetzter Standardwert ist nach Speichern und erneutem Laden über jede unterstützte Datenquelle identisch; technische Fehler blockieren weiterhin das Speichern. |
| BEST-006 | Die bestehende [Fahrstraßenzulassungsprüfung](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung) wird erst bei Verarbeitung genutzt und bleibt typabhängig unverändert. | Vorschau und Alternativauswahl verändern keine betrieblichen Zustände; `Verarbeiten` startet weiterhin genau den vorhandenen Zulassungs- und Einstellmechanismus. |
| BEST-007 | Der bestehende [Kontextmenükatalog](../../.agents/kontextmenues.md#menükatalog) und seine BB/SB-Regeln bleiben außerhalb der neuen fahrstraßenspezifischen Auswahlgruppe unverändert. | Bestehende Befehle, Reihenfolgen und Sichtbarkeitsbedingungen bleiben wirksam; nur die dynamischen Fahrstraßeneinträge werden ergänzt oder entfernt. |
| BEST-008 | Allgemeine Markierungen des Edit- und Fahrstraßen-Editmodus bleiben von Fahrstraßenauswahlmarkierungen getrennt. | Auswahl, Vorschau und deren Löschung verändern keine Kreis-, Rollen- oder sonstigen Editor-Markierungen. |
| BEST-009 | Geometrie, Projektierungen, Stränge, Nachbaranschlüsse, Zeichenreihenfolge und Zustandsneutralität aus [Feature 018](../018-fahrwegvorschau/spec.md#functional-requirements) bleiben erhalten. | Die neue Auswahl setzt nur gültige Strangverläufe und Farben; Vorschau verändert weder Betriebszustände noch bestehende Anzeigen. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001, FR-002, FR-006 | [Feature 013](../013-fahrstrassenauswahl-markierung/spec.md#functional-requirements) startet bei einem dritten klickbaren Element eine neue Auswahl; [LupeForm](../../.agents/lupeform.md#fahrstraßenauswahl) dokumentiert dasselbe. | Bei bereits zwei Markierungen wird ein drittes markierbares Element künftig ignoriert. Diese eng begrenzte Änderung verhindert ein unbeabsichtigtes Verwerfen der vorbereiteten Fahrstraße. |
| FR-003 bis FR-008 | Die bisherige passende Fahrstraße wird erst beim `Verarbeiten` ermittelt; keine oder mehrere passende Fahrstraßen werden abgewiesen. | Sobald zwei Elemente markiert sind, werden passende Fahrstraßen sofort ermittelt und deterministisch nach Standardkennzeichnung beziehungsweise bestehender Reihenfolge ausgewählt. |
| FR-009 bis FR-012 | Das [Fahrstraßenmodell](../../.agents/datenstrukturen.md#fahrstrassen) besitzt noch keine Standardkennzeichnung. | Eine dauerhafte boolesche Kennzeichnung wird ergänzt, bearbeitbar gemacht, bei Altbeständen als `false` interpretiert und innerhalb einer Start-Ziel-Kombination validiert. |
| FR-013 bis FR-015 | Feature 018 enthält keine fachlich verbindliche Farbe und keinen Fahrstraßenbezogenen Auslöser. | Die Vorschau wird unmittelbar an die ausgewählte konkrete Fahrstraße gekoppelt. Zugstraßen werden grün, Rangierstraßen blau dargestellt; die Rahmen verwenden dieselbe Farbe. |
| FR-016, FR-017 | Das Kontextmenü des Startelements enthält bisher keine dynamischen Alternativfahrstraßen. | Mehrere passende Fahrstraßen werden am ermittelten Start mit Bezeichnung, Auswahlhäkchen und Standardhinweis angeboten. |
| FR-018 bis FR-022 | `Verarbeiten` war bisher bei zwei beliebigen Markierungen verfügbar und ermittelte danach selbst die Fahrstraße. Vorschau wurde nicht zwingend zurückgesetzt. | Der Button ist nur bei konkret ausgewählter Fahrstraße verfügbar. Genau diese Fahrstraße wird verarbeitet; danach wird unabhängig vom Ergebnis vollständig zurückgesetzt. |

### Widersprüche und offene Entscheidungen

1. **Dritter Klick – explizite Solländerung:** Feature 013 und `lupeform.md` starten bei einem dritten Signal oder Blindziel eine neue Auswahl. Der aktuelle Auftrag verlangt dagegen, den Klick zu ignorieren. Für dieses Nachfolgefeature ist die neue Regel verbindlich; die übrige K1/M100- und Markierungssemantik bleibt erhalten.
2. **Mehrdeutige Start-Ziel-Kombination – explizite Solländerung:** Die allgemeine Fahrstraßenlogik weist bisher Mehrdeutigkeit ab. Vor `Verarbeiten` wird sie in diesem Feature durch die Standardkennzeichnung beziehungsweise die vorhandene Datenreihenfolge aufgelöst. Der bestehende Fahrstraßenmechanismus erhält anschließend nur eine konkrete, bereits ausgewählte Fahrstraße.
3. **Vorschau-Farbe – explizite Ergänzung:** Feature 018 ließ die Farbe fachlich offen. Der aktuelle Auftrag legt Grün für Zug und Blau für Rangier fest.
4. **Auslöser der Vorschau – explizite Ergänzung:** Feature 018 definierte bewusst keinen Bedienauslöser. Dieses Nachfolgefeature verwendet die Auswahl einer konkreten Fahrstraße als Auslöser, ohne die unterliegende Geometrie neu zu definieren.

Keine fachliche Klärung bleibt offen. Bei mehreren als Standard markierten Fahrstraßen wird keine willkürliche Auswahl getroffen; die Kombination gilt bis zur Datenkorrektur als fehlerhaft, der Fehler wird gemeldet und die Verarbeitung bleibt gesperrt.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Passende Fahrstraße visuell auswählen (Priority: P1)

Als Bediener möchte ich zwei Signal-/Blindzielelemente markieren und die dazu passende konkrete Fahrstraße unmittelbar als farbige Vorschau erkennen, damit ich die gewählte Verbindung vor dem Zulassungsversuch kontrollieren kann.

**Why this priority**: Die Vorschau der konkreten Fahrstraße vor jeder betrieblichen Auswirkung ist der Hauptnutzen des Features.

**Independent Test**: Eine einzelne, eine Standard- und eine ohne Standard markierte Kombination markieren; Vorschau, Rahmen und Verarbeiten-Zustand prüfen.

**Acceptance Scenarios**:

1. **Given** die Simulation ist aktiv und ein Signal ist markiert, **When** ein zulässiges zweites Element markiert wird, **Then** wird genau die passende Start-Ziel-Richtung aus den Projektdaten ermittelt, unabhängig von der Klickreihenfolge.
2. **Given** genau eine passende Fahrstraße existiert, **When** beide Elemente markiert sind, **Then** wird diese Fahrstraße automatisch ausgewählt, die Vorschau erscheint und `Verarbeiten` wird verfügbar.
3. **Given** mehrere passende Fahrstraßen und genau eine Standardkennzeichnung existieren, **When** beide Elemente markiert sind, **Then** ist ausschließlich die Standardfahrstraße vorausgewählt.
4. **Given** mehrere passende Fahrstraßen und keine Standardkennzeichnung existieren, **When** beide Elemente markiert sind, **Then** wird die erste passende Fahrstraße in der vorhandenen Datenreihenfolge ausgewählt, ohne Fehlermeldung.
5. **Given** zwei markierte Elemente besitzen keine passende Fahrstraße, **When** die Ermittlung abgeschlossen ist, **Then** werden beide Markierungen, die Vorschau und die Auswahl verworfen; `Verarbeiten` bleibt deaktiviert.

---

### User Story 2 - Zwischen passenden Fahrstraßen wechseln (Priority: P1)

Als Bediener möchte ich bei mehreren Fahrstraßen derselben Start-Ziel-Kombination alle Alternativen im Kontextmenü des Startelements sehen und eine davon für die Vorschau auswählen.

**Why this priority**: Eine alternative Fahrstraße muss ohne erneutes Markieren oder ohne Änderung des gespeicherten Standards auswählbar sein.

**Independent Test**: Zwei Zugstraßen, zwei Rangierstraßen und gemischte Kombinationen anlegen; jede Menüauswahl und den vollständigen Farb- beziehungsweise Vorschauwechsel prüfen.

**Acceptance Scenarios**:

1. **Given** mehrere passende Fahrstraßen sind ermittelt, **When** das Kontextmenü des fachlich ermittelten Startelements geöffnet wird, **Then** enthält es alle Bezeichner dieser Kombination einschließlich der aktuell ausgewählten Fahrstraße.
2. **Given** das Alternativmenü ist geöffnet, **When** es angezeigt wird, **Then** ist die aktuelle Fahrstraße angehakt und eine Standardfahrstraße zusätzlich erkennbar.
3. **Given** eine andere Fahrstraße wird gewählt, **When** die Auswahl wechselt, **Then** wird die bisherige Vorschau vollständig ersetzt, die neue Fahrstraße übernommen und beide Markierungen bleiben erhalten.
4. **Given** Zugstraße ist aktuell ausgewählt, **When** eine Rangierstraße gewählt wird, **Then** wechseln Vorschau und Rahmen von Grün zu Blau.
5. **Given** Rangierstraße ist aktuell ausgewählt, **When** eine Zugstraße gewählt wird, **Then** wechseln Vorschau und Rahmen von Blau zu Grün.
6. **Given** der Wechsel erfolgt zwischen zwei Fahrstraßen desselben Typs, **When** der neue Eintrag ausgewählt wird, **Then** unterscheiden sich ausschließlich der Fahrweg und die Menükennzeichnung; kein Teil des alten Fahrwegs bleibt sichtbar.

---

### User Story 3 - Standardfahrstraße dauerhaft projektieren (Priority: P1)

Als Projektbearbeiter möchte ich für eine Start-Ziel-Kombination eine Standardfahrstraße dauerhaft kennzeichnen, damit diese bei der nächsten Simulation automatisch vorausgewählt wird.

**Why this priority**: Die Standardkennzeichnung macht die automatische Vorwahl reproduzierbar und projektiert statt situationsabhängig.

**Independent Test**: Fahrstraße in jeder Datenquelle bearbeiten, speichern, erneut laden und anschließend bei derselben Kombination simulieren.

**Acceptance Scenarios**:

1. **Given** der Fahrstraßeneditor zeigt eine Fahrstraße, **When** ihre Standardkennzeichnung geändert und gespeichert wird, **Then** ist der neue boolesche Wert nach erneutem Laden unverändert.
2. **Given** eine vorhandene Fahrstraße besitzt in einer älteren Datenquelle keinen Standardwert, **When** sie geladen wird, **Then** gilt die Kennzeichnung als `false` und die Fahrstraße bleibt verwendbar.
3. **Given** Zug- und Rangierstraße besitzen dieselbe Start-Ziel-Kombination und eine davon ist Standard, **When** validiert wird, **Then** ist diese Kombination gültig.
4. **Given** keine Fahrstraße einer Kombination ist Standard, **When** validiert wird, **Then** bleibt die Projektierung gültig.
5. **Given** zwei oder mehr Fahrstraßen derselben Kombination sind als Standard gekennzeichnet, **When** validiert oder geladen wird, **Then** wird ein Projektierungsfehler gemeldet und die betreffende automatische Auswahl bleibt gesperrt.

---

### User Story 4 - Ausschließlich die vorgestellte Fahrstraße verarbeiten (Priority: P1)

Als Bediener möchte ich bei Betätigung von `Verarbeiten` genau die aktuell vorgestellte Fahrstraße an den bestehenden Mechanismus übergeben, ohne weitere automatische Vorwahl oder Zulassungsprüfung bei der reinen Auswahl.

**Why this priority**: Vorschau und tatsächliche Anforderung müssen trotz gemeinsamer Auswahl strikt getrennt bleiben.

**Independent Test**: Eine alternative Fahrstraße auswählen, vor Verarbeitung Betriebszustände aufnehmen und anschließend sowohl positive als auch negative Zulassungsfälle prüfen.

**Acceptance Scenarios**:

1. **Given** zwei Elemente markiert und eine konkrete Fahrstraße ausgewählt, **When** `Verarbeiten` betätigt wird, **Then** erhält der bestehende Mechanismus genau diese Fahrstraße; eine neue Standardermittlung findet nicht statt.
2. **Given** eine ausgewählte Fahrstraße ist momentan nicht zulassungsfähig, **When** ihre Vorschau angezeigt wird, **Then** bleibt das Vorschauband vollständig sichtbar und es treten keine Zulassungsnebenwirkungen auf.
3. **Given** nur ein Element markiert oder mehrere Standards machen die Auswahl fehlerhaft, **When** der Bedienzustand geprüft wird, **Then** ist `Verarbeiten` nicht verfügbar.
4. **Given** die Zulassung ist positiv, **When** die Fahrstraßenanforderung verarbeitet wurde, **Then** werden Vorschau, Markierungen, ausgewählte Fahrstraße und dynamische Menüeinträge vollständig zurückgesetzt.
5. **Given** die Zulassung wird abgewiesen, **When** die vorhandene Diagnose ausgegeben wurde, **Then** wird dieselbe vollständige Auswahlbereinigung durchgeführt und die Fehlerausgabe bleibt unverändert.

---

### User Story 5 - Auswahl in allen Abbruchwegen bereinigen (Priority: P2)

Als Bediener möchte ich, dass Vorschau und Fahrstraßenauswahl beim Abwählen, Verlassen der Simulation oder Wechseln des Projekts restlos verschwinden, damit kein veralteter Zustand in den nächsten Ablauf gelangt.

**Why this priority**: Temporäre Auswahl- und Darstellungszustände dürfen weder Modus- noch Projektgrenzen überschreiten.

**Independent Test**: Auswahl jedes Abbruchpfads unterziehen und Danachzustand in demselben und einem anderen Projekt prüfen.

**Acceptance Scenarios**:

1. **Given** zwei Elemente und eine konkrete Fahrstraße sind ausgewählt, **When** eines der beiden Elemente erneut angeklickt wird, **Then** verschwinden Vorschau und konkrete Auswahl; das verbleibende Element erhält wieder den weißen Rahmen.
2. **Given** bereits zwei Elemente markiert sind, **When** ein drittes Signal oder Blindziel angeklickt wird, **Then** bleiben beide vorhandenen Markierungen, die Vorschau und die konkrete Auswahl unverändert.
3. **Given** eine Auswahl besteht, **When** in Edit-, Fahrstraßen-Editmodus gewechselt, das Projekt gewechselt oder geschlossen oder die Simulation geschlossen wird, **Then** sind Vorschau, Rahmen, Kontextmenüeinträge, Auswahl und Verarbeitungssperre vollständig zurückgesetzt.
4. **Given** die aktuelle Auswahl wurde zurückgesetzt, **When** dieselbe Fahrstraße erneut angefordert werden soll, **Then** muss der Bediener beide Elemente neu markieren.

### Edge Cases

- Die Markierungsreihenfolge ist beliebig; ein Blindziel kann nur durch die Fahrstraßendaten als Ziel bestimmt werden.
- Kein passender Fahrweg entfernt beide Markierungen sofort und erzeugt keine dynamischen Menüeinträge.
- Die dritte Auswahl wird lokal und per K1 nach denselben maximalen Auswahlregeln behandelt und darf nichts verwerfen oder ersetzen.
- Sind mehrere Standards vorhanden, wird kein erster Kandidat als Ersatz ausgewählt und keine zulassungsfähige Vorschau angeboten.
- Zug- und Rangierstraßen zählen gemeinsam bei der Suche nach dem Standard der Kombination.
- Die Alternativauswahl verändert die dauerhafte Standardkennzeichnung nicht.
- Eine Vorschau darf auch dann bestehen, wenn Weichen aktuell anders liegen, Elemente belegt sind oder die Zulassung aus betrieblichen Gründen negativ wäre.
- Bei einer Weiche bestimmt ausschließlich die in der ausgewählten Fahrstraße projektierte Sollstellung den Vorschauband; die Iststellung wird weder gelesen als Darstellungsgrund noch verändert.
- Reine Flankenschutzelemente, Flankenschutztransportelemente und sonstige Elemente außerhalb des tatsächlich befahrenen Fahrwegs erscheinen nicht im Vorschauband. Das in der Rolle `Aufloese` verbindlich zugeordnete Auflöseelement gehört zum dargestellten Fahrweg und bleibt sichtbar.
- Beim Wechsel der Fahrstraße dürfen keine Linien, Rahmenfarben oder Menükennzeichnungen der vorherigen Auswahl bestehen bleiben.
- Das erste von mehreren nicht markierten Standardelementen ist nur eine bestehende Datenreihenfolge; sie ist keine Speicherung einer neuen Standardkennzeichnung.
- Reset, Moduswechsel, Projektwechsel und fehlgeschlagene Verarbeitung müssen dieselben Auswahlzustände vollständig entfernen.
- Bestehende Fehler- und Informationsausgaben des zentralen Fahrstraßenmechanismus dürfen nicht durch vorschauspezifische Diagnosen ersetzt oder verdoppelt werden.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Im Simulationsmodus MUSS die Fahrstraßenauswahl aus höchstens zwei markierten Elementen bestehen, die ausschließlich Signal oder Blindziel sein dürfen.
- **FR-002**: Ein Klick auf ein bereits markiertes Element MUSS dessen Markierung aufheben. Bei bereits zwei markierten Elementen MUSS ein Klick auf ein drittes Signal oder Blindziel ignoriert werden; bestehende Auswahl, Vorschau und konkrete Fahrstraße MÜSSEN unverändert bleiben.
- **FR-003**: Nach dem Markieren des zweiten Elements MUSS das System alle Fahrstraßen des aktuellen Projekts ermitteln, deren fachliche Start- und Zielelemente den beiden markierten Elementen unabhängig von Markierungsreihenfolge entsprechen. Zug- und Rangierstraßen MÜSSEN gemeinsam berücksichtigt werden.
- **FR-004**: Ein Blindziel DARF ausschließlich als Ziel einer passenden Fahrstraße bestimmt werden. Die tatsächliche Zuordnung eines Signals zu Start oder Ziel MUSS ausschließlich aus den Fahrstraßendaten erfolgen.
- **FR-005**: Existiert keine passende Fahrstraße, MÜSSEN beide Markierungen sofort entfernt, Vorschau und konkrete Auswahl leer gelassen, fahrstraßenspezifische Kontextmenüeinträge entfernt und `Verarbeiten` deaktiviert werden.
- **FR-006**: Existiert genau eine passende Fahrstraße, MUSS diese unabhängig von ihrer Standardkennzeichnung automatisch ausgewählt werden.
- **FR-007**: Existieren mehrere passende Fahrstraßen, MUSS bei genau einer Standardkennzeichnung diese Fahrstraße ausgewählt werden. Ohne Standardkennzeichnung MUSS die erste passende Fahrstraße nach vorhandener Datenreihenfolge ohne Meldung ausgewählt werden.
- **FR-008**: Sind mehrere passende Fahrstraßen als Standard gekennzeichnet, MUSS ein Projektierungsfehler gemeldet werden. Keine Fahrstraße DARF willkürlich ausgewählt und `Verarbeiten` DARF nicht verfügbar sein.
- **FR-009**: `Fahrstrasse` MUSS eine dauerhafte boolesche Standardkennzeichnung erhalten. Sie MUSS über Local CSV, MariaDB und mrdb geschrieben und wieder gelesen werden; fehlende Kennzeichnungen bestehender Datensätze MÜSSEN als `false` gelten.
- **FR-010**: Die Standardkennzeichnung MUSS im Fahrstraßeneditiermodus geändert und gespeichert werden können. Das Speichern der Auswahl einer alternativen Fahrstraße im Simulationsmodus DARF diese Kennzeichnung nicht verändern.
- **FR-011**: Die Datenvalidierung MUSS mehrere Standardfahrstraßen derselben Start-Ziel-Kombination über Zug- und Rangierstraßen hinweg erkennen und den Konflikt melden. Eine Kombination ohne Standardfahrstraße MUSS gültig bleiben.
- **FR-012**: Die vorhandene Datenreihenfolge DARF nur als vorläufige Auswahlausregel dienen. Sie DARF den gespeicherten Standardwert weder setzen noch verändern.
- **FR-013**: Mit Auswahl einer konkreten Fahrstraße MUSS deren eigentlicher projektierter Fahrweg als eigenständiges Vorschauband dargestellt werden. Das Band MUSS ausschließlich den befahrenen Fahrweg und die dafür projektierte Weichensollstellung abbilden.
- **FR-014**: Start, Ziel, Fahrwegelemente, tatsächlich unterwegsliegende Signalelemente sowie das verbindlich der Fahrstraße zugeordnete Auflöseelement MÜSSEN entsprechend ihrer Fahrstraßenfunktion berücksichtigt werden. Ein Auflöseelement MUSS seinen gesamten Gleisverlauf im Vorschauband darstellen und DARF das Band nicht unterbrechen. Reine Flanken-, Flankenschutztransport- und Vorwegelemente außerhalb des befahrenen Wegs DÜRFEN nicht allein deshalb dargestellt werden, weil sie der Fahrstraße zugeordnet sind.
- **FR-015**: Eine Zugstraße MUSS Vorschau und Start-/Zielrahmen grün, eine Rangierstraße blau darstellen. Bei einem Fahrstraßenwechsel MÜSSEN Farbe und gezeigter Verlauf atomar vollständig zur neuen Auswahl wechseln.
- **FR-016**: Existieren mehrere passende Fahrstraßen, MUSS das Kontextmenü des aus der Fahrstraße ermittelten Startelements alle passenden Fahrstraßen mit Bezeichner anzeigen; die aktuelle Fahrstraße MUSS angehakt und eine Standardfahrstraße zusätzlich gekennzeichnet sein.
- **FR-017**: Die Auswahl eines Fahrstraßeneintrags MUSS alte Vorschau und alte Rahmenfarbe entfernen, die gewählte Fahrstraße übernehmen, neue Vorschau und Farbe anzeigen, Menükennzeichnung aktualisieren sowie beide Elementmarkierungen erhalten.
- **FR-018**: Vorschau und Alternativauswahl DÜRFEN vor `Verarbeiten` keine Zulassungsprüfung starten und keine Beanspruchung, Weichen-/Signalstellung, Sperre, Verschluss, Fahrstraßenstatus, Belegung oder sonstige sichere Betriebsanzeige verändern.
- **FR-019**: `Verarbeiten` MUSS ausschließlich verfügbar sein, wenn genau eine konkrete fehlerfreie Fahrstraße ausgewählt ist. Beim Betätigen MUSS diese ausgewählte Fahrstraße direkt und ohne erneute Auswahl- oder Standardermittlung an den bestehenden Fahrstraßenmechanismus übergeben werden.
- **FR-020**: Jede ausgewählte Fahrstraße MUSS auch bei aktuell negativer Zulassung als Vorschau darstellbar sein. Erst `Verarbeiten` DARF die bestehende Zulassungsprüfung mit unveränderten Fehler- und Informationsausgaben auslösen.
- **FR-021**: Nach erfolgreicher oder fehlgeschlagener Verarbeitung MUSS die Fahrstraßenauswahl vollständig zurückgesetzt werden: Vorschau, beide Elementmarkierungen, konkrete Fahrstraßenauswahl, fahrstraßenspezifische Kontextmenüeinträge und erneute Verarbeitungsmöglichkeit.
- **FR-022**: Wird eine der beiden Markierungen aufgehoben, MÜSSEN Vorschau, konkrete Auswahl und fahrstraßenspezifische Menüeinträge entfernt werden. Der verbleibende Rahmen MUSS weiß werden und das Element darf noch nicht fachlich als Start oder Ziel gelten.
- **FR-023**: Beim Verlassen des Simulationsmodus, Wechsel in Edit- oder Fahrstraßen-Editmodus, Projektwechsel, Schließen des Projekts und Schließen der Simulation MÜSSEN alle temporären Auswahl- und Vorschauzustände vollständig entfernt werden.
- **FR-024**: Allgemeine Elementmarkierungen, bestehende sichere Zustandsdarstellungen, Rahmengeometrie, Vorschaugeometrie, K1/M100, BB/SB-Kontextbefehle und der zentrale Fahrstraßenablauf MÜSSEN außerhalb der ausdrücklich geänderten Regeln unverändert bleiben.
- **FR-025**: Automatisierte Prüfungen MÜSSEN Auswahlgrenzen, Markierungsreihenfolge, keine/eine/mehrere Treffer, Standardwahl, Altbestände, Persistenzquellen, beide Fahrstraßentypen, Alternativwechsel, Sollstellungsdarstellung, negative Zulassung, exakte Verarbeitung und jeden Rücksetzpfad abdecken.

### Key Entities *(include if feature involves data)*

- **Fahrstraßenauswahl**: Flüchtige Menge von höchstens zwei Signal-/Blindzielelementen in der Simulation.
- **Ausgewählte Fahrstraße**: Konkrete, eindeutig gewählte Fahrstraße zu der markierten Start-Ziel-Kombination; ausschließlich sie darf verarbeitet werden.
- **Standardfahrstraße**: Dauerhaft gespeicherte boolesche Projektkennzeichnung einer Fahrstraße, höchstens einmal je Start-Ziel-Kombination.
- **Vorschauband**: Temporäre Darstellung des befahrenen Fahrwegs der ausgewählten Fahrstraße mit typabhängiger Farbe.
- **Markierungsrahmen**: Weißer Rahmen bei unvollständiger Auswahl beziehungsweise grüner oder blauer Rahmen bei konkreter Zug- oder Rangierstraßenauswahl.
- **Alternativauswahl**: Dynamische Kontextmenüliste aller passenden Fahrstraßen am fachlich ermittelten Startelement.
- **Verarbeitungsschnitt**: Übergabe genau der aktuell ausgewählten Fahrstraße an den bestehenden Zulassungs- und Einstellmechanismus.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften Markierungsreihenfolgen wird dieselbe konkrete Fahrstraße für dieselbe Start-Ziel-Kombination ausgewählt.
- **SC-002**: Null dritter Klick auf ein markierbares Element verändert bei bestehender Zweierauswahl Markierungen, Vorschau, Farbe oder ausgewählte Fahrstraße.
- **SC-003**: In 100 % der Auswahltests mit keiner, einer oder mehreren passenden Fahrstraßen entspricht das Ergebnis exakt den Regeln `keine Auswahl`, konkrete Einzelfahrstraße, Standard, erste Datenfolge oder gesperrter Standardkonflikt.
- **SC-004**: Ein gespeicherter Standardwert bleibt über Speichern und erneutes Laden bei jeder unterstützten Datenquelle in 100 % der geprüften Rundtrips unverändert; alte Datensätze werden in 100 % der Fälle als `false` gelesen.
- **SC-005**: Zugstraßenvorschauen und Auswahlrahmen sind in allen Freigabefällen grün, Rangierstraßen in allen Freigabefällen blau; nach Wechsel bleibt null Anteil der vorherigen Farbe oder des vorherigen Wegs sichtbar.
- **SC-006**: Auswahl oder Wechsel einer Vorschau erzeugt null betriebliche Zustandsänderungen und null Zulassungsprüfungen; eine nicht zulassungsfähige Fahrstraße bleibt vollständig sichtbar.
- **SC-007**: Bei positiver und negativer Verarbeitung wird in 100 % der Fälle exakt die aktuell dargestellte Fahrstraße übergeben und die Auswahl danach vollständig zurückgesetzt.
- **SC-008**: Jede geprüfte Abwahl, jeder Modus-/Projektwechsel, jedes Schließen und jede Verarbeitungsvariante hinterlässt null Vorschau-Linien, null dynamische Fahrstraßeneinträge und null konkrete Fahrstraßenauswahl.
- **SC-009**: Bestehende K1/M100-, Rahmengeometrie-, Melder-, Signal-, Weichen-, Editor-Markierungs- und Fahrstraßenmechanismus-Regressionen bleiben vollständig bestanden.

## Assumptions

- „Erste passende Fahrstraße“ bedeutet die bestehende, bereits determinierte Reihenfolge des aktuellen Fahrstraßenbestands; diese Reihenfolge wird nicht als neue Projektkennzeichnung gespeichert.
- Standardkonflikte werden als fachlicher Datenfehler behandelt und verhindern eine automatische oder manuelle Weiterverarbeitung, bis der Konflikt korrigiert ist.
- Genauigkeits- und Anschlussregeln des Vorschaubands werden aus Feature 018 übernommen; dieses Feature fügt die fahrstraßenspezifische Eingabe, Auswahlfarbe und den Lebenszyklus hinzu.
- „Eigentlicher Fahrweg“ umfasst den befahrenen Verlauf mit Start, Ziel und unterwegsliegender Fahrwegfunktion, jedoch nicht ausschließlich sichernde Nebenfunktionen wie Flankenschutz.
- Fehlende Standardspalten oder vergleichbare Altbestände sind für lokale CSV, MariaDB und mrdb abwärtskompatibel als nicht gesetzte Kennzeichnung zu interpretieren.
- Die endgültige Darstellung der Standardmarkierung im Editor ist fachlich als editierbarer boolescher Wert zu verstehen; konkrete Steuerelemente bleiben der späteren UI-Planung überlassen.
- Temporäre Auswahl und Vorschau werden nicht als Projektierungsdaten persistiert.
