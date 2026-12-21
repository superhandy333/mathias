# Feature Specification: Fahrstraßen-Editor für Edit und Löschen vereinfachen

**Feature Branch**: `master` (unverändert; kein Branch-Hook konfiguriert)

**Created**: 2026-12-21

**Status**: Draft

**Input**: Benutzerauftrag: Bedienoberfläche und Elementmarkierungen im Fenster „Fahrstrassen-Edit“ für die Bearbeitungsarten „Edit“ und „Löschen“ anpassen, ohne „Neu“ oder andere Funktionen zu verändern.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Projektdokumentation](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Fahrstrassen-Editmodus: ToolForm](../../.agents/fahrstrasseneditmodus.md#toolform) | Aktuelle fachliche Bedienvorgabe; bestehende Typauswahl und Hervorhebung werden für „Edit“ und „Löschen“ durch dieses Feature gezielt geändert | FR-001–FR-006, FR-009; BEST-001–BEST-003, BEST-007 |
| [Bearbeitungsart „Neu“](../../.agents/fahrstrasseneditmodus.md#bearbeitungsart-neu) | Aktuelle, unverändert beizubehaltende Bedienvorgabe | FR-009, FR-010; BEST-004 |
| [Bearbeitungsart „Edit“](../../.agents/fahrstrasseneditmodus.md#bearbeitungsart-edit) | Aktuelle Vorgabe zur Auswahl und Eigenschaftsbearbeitung; der bisherige Rollenauswahlteil wird ausdrücklich aufgehoben | FR-002–FR-004; BEST-005 |
| [Bearbeitungsart „Löschen“](../../.agents/fahrstrasseneditmodus.md#bearbeitungsart-löschen) | Aktuelle Lösch- und Aktualisierungsvorgabe | FR-005, FR-006; BEST-006 |
| [Wechsel und Zurücksetzen des Modus](../../.agents/fahrstrasseneditmodus.md#wechsel-und-zurücksetzen-des-modus) | Aktuelle Vorgabe für Auswahl- und Darstellungswechsel | FR-007, FR-008; BEST-002, BEST-003 |
| [Datenstrukturen: Fahrstrassenelemente](../../.agents/datenstrukturen.md#fahrstrassenelemente) | Aktuelle Bedeutung von Zuordnung, Element, Typ und Sollstellung | FR-003, FR-006; BEST-005, BEST-006 |
| [LupeForm: Fahrstrasse](../../.agents/lupeform.md#fahrstrasse) und [allgemeine Elementmarkierung](../../.agents/fahrstrasseneditmodus.md#toolform) | Aktuelle Abgrenzung der Editor-Kreise von Simulationsmarkierungen | FR-004, FR-007; BEST-007 |
| [Werkzeugfenster](../../toolform.cpp), [Lupendarstellung](../../lupeform.cpp), [Fahrstraßen-Arbeitsmodell](../../fahrstrasseneditor.cpp) und [bestehende Tests](../../tests/fahrstrassen_tests.cpp) | Gelesener Istzustand zur Abweichungsanalyse; keine eigenständige fachliche Sollquelle | Dokumentierte Übergänge, vorhandene Ausblendregeln und bestehende Typfilterung |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | Genau eine ausgewählte Fahrstraße ist allein maßgeblich; Zuordnungen werden über stabile IDs bestimmt ([ToolForm](../../.agents/fahrstrasseneditmodus.md#toolform)). | Nach Auswahl einer Fahrstraße werden in Edit und Löschen nur deren zugeordnete Elemente markiert. |
| BEST-002 | Wechsel der ausgewählten Fahrstraße setzt Elementselektion und Typauswahl zurück und baut die Markierungen neu auf ([ToolForm](../../.agents/fahrstrasseneditmodus.md#toolform)). | Nach Auswahl einer anderen Fahrstraße ist kein früheres Fahrstraßenelement ausgewählt und keine Markierung der vorherigen Fahrstraße bleibt sichtbar. |
| BEST-003 | Ohne ausgewählte Fahrstraße werden keine fahrstraßenbezogenen Kreismarkierungen angezeigt und die Bearbeitungsbedienelemente bleiben ausgeblendet ([ToolForm](../../.agents/fahrstrasseneditmodus.md#toolform), [Wechsel](../../.agents/fahrstrasseneditmodus.md#wechsel-und-zurücksetzen-des-modus)). | Aufheben der Fahrstraßenauswahl entfernt alle Editor-Kreis- und Typmarkierungen sowie die modusspezifischen Bedienelemente. |
| BEST-004 | „Neu“ verwendet den ausgewählten Fahrstraßen-Elementtyp und die Sollstellung; zulässige neue Zuordnungen werden angelegt und als ausgefüllter Kreis dargestellt ([Bearbeitungsart „Neu“](../../.agents/fahrstrasseneditmodus.md#bearbeitungsart-neu)). | In „Neu“ bleiben Typauswahl, Sollstellung, Zuordnungsprüfung und bisherige gefüllte Typmarkierung unverändert nutzbar. |
| BEST-005 | „Edit“ selektiert genau eine bestehende Zuordnung; Name und Typ werden angezeigt, die Sollstellung ist bearbeitbar. Ohne ausgewähltes Element ist die Eigenschaftsliste leer beziehungsweise ausgeblendet ([Bearbeitungsart „Edit“](../../.agents/fahrstrasseneditmodus.md#bearbeitungsart-edit)). | In „Edit“ zeigt die erste Auswahl eines zugeordneten Elements seine Eigenschaften; nicht zugeordnete Elemente oder leere Felder erzeugen keine Auswahl. |
| BEST-006 | „Löschen“ entfernt ausschließlich die ausgewählte Zuordnung; Fahrstraße und Element bleiben erhalten ([Bearbeitungsart „Löschen“](../../.agents/fahrstrasseneditmodus.md#bearbeitungsart-löschen)). | Nach dem Löschklick fehlt nur der Zuordnungsdatensatz und seine Kreis-Markierung; ein Klick auf eine nicht zugeordnete Stelle hat keine Wirkung. |
| BEST-007 | Editor-Kreismarkierungen sind unabhängig von rechteckigen Simulationsmarkierungen und von K1/M100 ([ToolForm](../../.agents/fahrstrasseneditmodus.md#toolform)). | Die Änderung von Fahrstraßen-Editor-Markierungen verändert keine Simulationsauswahl oder -vorschau. |
| BEST-008 | Speichern, Verwerfen, Prüfung, Fachvalidierung und Route-Verwaltung bleiben unverändert ([Speichern und fachliche Validierung](../../.agents/fahrstrasseneditmodus.md#speichern-und-fachliche-validierung)). | Die vereinfachte Bedienoberfläche verändert weder den Speicherumfang noch Prüfungen, Datenquellen oder Fahrstraßenoperationen. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-002, FR-003 | Der bisherige Abschnitt „Edit“ synchronisiert die Typauswahl und erlaubt dort Typänderungen ([Bearbeitungsart „Edit“](../../.agents/fahrstrasseneditmodus.md#bearbeitungsart-edit)). | Die Auswahl „Fahrstrassenelementtyp“ wird in „Edit“ ausgeblendet. Die Eigenschaftsliste bleibt der vorhandene Ort zur Auswahl- und Sollstellungsbearbeitung; der angezeigte Typ bleibt unverändert und nicht über die ausgeblendete Auswahl bearbeitbar. |
| FR-005 | Die Typauswahl ist bisher bei ausgewählter Fahrstraße in allen Bearbeitungsarten sichtbar ([ToolForm](../../.agents/fahrstrasseneditmodus.md#toolform)). | In „Löschen“ werden Typauswahl und Eigenschaftsliste ausgeblendet; das bestehende direkte Löschen per Klick bleibt erhalten. |
| FR-004, FR-006, FR-007 | Zugeordnete Elemente werden aktuell zusätzlich nach ausgewähltem Typ als gefüllte Kreise dargestellt ([ToolForm](../../.agents/fahrstrasseneditmodus.md#toolform)). | In „Edit“ und „Löschen“ erhalten alle und ausschließlich die Elemente der ausgewählten Fahrstraße dünne, nicht ausgefüllte Kreise. Eine zusätzliche Hervorhebung nach Typ entfällt. |

### Widersprüche und offene Entscheidungen

1. **Gezielte Abweichung von der Bestandsspezifikation:** Die allgemeine Beschreibung verlangt derzeit Typauswahl und gefüllte Typmarkierung bei ausgewählter Fahrstraße. Der Benutzerauftrag ersetzt dieses Verhalten ausdrücklich nur für „Edit“ und „Löschen“.
2. **Typänderung in „Edit“:** Die bisherige Änderung über die Typauswahl entfällt, weil diese nicht mehr sichtbar ist. Der Typ des bestehenden Fahrstraßen-Elements bleibt in der Eigenschaftsliste sichtbar; eine alternative Bearbeitungsmethode für den Typ ist nicht beauftragt.
3. **Keine Auswahl:** Ohne ausgewählte Fahrstraße bleiben die bisherigen Regeln erhalten. Ohne ausgewähltes Fahrstraßenelement bleibt die Eigenschaftsliste in „Edit“ gemäß Bestand leer beziehungsweise ausgeblendet.
4. **Keine wesentlichen offenen Fachfragen:** Sichtbarkeit, Auswahlrücksetzung, Markierungsumfang, Löschen und Unverändertheit von „Neu“ sind durch Auftrag und bestehende Quellen bestimmt. Es bestehen keine offenen Klärungspunkte.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Bestehendes Fahrstraßenelement in „Edit“ bearbeiten (Priority: P1)

Als Bediener möchte ich in „Edit“ das bestehende Fahrstraßenelement einer gewählten Fahrstraße eindeutig erkennen und seine Eigenschaften bearbeiten, ohne eine zusätzliche Typauswahl bedienen zu müssen.

**Why this priority**: Dies ist der maßgebliche Bearbeitungsablauf der Änderung und muss ohne Mehrdeutigkeit nutzbar bleiben.

**Independent Test**: Eine Fahrstraße mit mehreren Zuordnungen und unterschiedlichen Typen auswählen, in „Edit“ wechseln und nacheinander ein zugeordnetes sowie ein nicht zugeordnetes Element anklicken.

**Acceptance Scenarios**:

1. **Given** eine Fahrstraße ist ausgewählt und die Bearbeitungsart steht auf „Neu“, **When** „Edit“ gewählt wird, **Then** ist die Auswahl „Fahrstrassenelementtyp“ ausgeblendet und die Eigenschaftsliste wird erst für eine vorhandene Elementselektion sichtbar.
2. **Given** „Edit“ ist aktiv, **When** auf ein zu dieser Fahrstraße zugeordnetes Element geklickt wird, **Then** wird genau dessen Zuordnung ausgewählt und die Eigenschaftsliste zeigt Elementname, Fahrstraßen-Elementtyp und Sollstellung an.
3. **Given** eine Zuordnung ist ausgewählt, **When** die Sollstellung in der Eigenschaftsliste geändert wird, **Then** wird die gültige Änderung wie bisher in den Arbeitsdaten übernommen und die Darstellung aktualisiert; der Typ bleibt unverändert.
4. **Given** „Edit“ ist aktiv, **When** auf ein nicht zugeordnetes Element oder ein leeres Feld geklickt wird, **Then** entsteht keine neue Zuordnung und keine neue Eigenschaftsauswahl.

---

### User Story 2 - Zwischen „Edit“ und „Löschen“ ohne veraltete Bedienzustände wechseln (Priority: P1)

Als Bediener möchte ich beim Wechsel der Bearbeitungsart sofort nur die zu diesem Modus passenden Bedienelemente sehen.

**Why this priority**: Eine sichtbare, aber wirkungslose Typauswahl oder eine veraltete Eigenschaftsauswahl würde Bedienfehler begünstigen.

**Independent Test**: Eine Fahrstraße und anschließend ein Element in „Edit“ auswählen, nach „Löschen“ wechseln und wieder in „Edit“ zurückkehren.

**Acceptance Scenarios**:

1. **Given** „Edit“ ist aktiv und ein Element ist ausgewählt, **When** auf „Löschen“ gewechselt wird, **Then** sind Eigenschaftsliste und Typauswahl nicht sichtbar und die vorherige Elementselektion ist zurückgesetzt.
2. **Given** „Löschen“ ist aktiv, **When** zurück auf „Edit“ gewechselt wird, **Then** ist die Typauswahl weiterhin nicht sichtbar, während die Eigenschaftsliste ohne neue Elementselektion gemäß Bestand leer beziehungsweise ausgeblendet bleibt.
3. **Given** „Löschen“ ist aktiv, **When** ein zugeordnetes Element angeklickt wird, **Then** wird ausschließlich diese Zuordnung entfernt, die Fahrstraße und das Element bleiben bestehen und die zugehörige Kreismarkierung verschwindet.
4. **Given** „Löschen“ ist aktiv, **When** auf ein nicht zugeordnetes Element oder ein leeres Feld geklickt wird, **Then** bleiben Arbeitsdaten, Selektion und Markierungen unverändert.

---

### User Story 3 - Markierungen ausschließlich auf die gewählte Fahrstraße beziehen (Priority: P1)

Als Bediener möchte ich in „Edit“ und „Löschen“ ohne Füllungsfilter erkennen, welche Elemente zur ausgewählten Fahrstraße gehören.

**Why this priority**: Die Lupendarstellung muss während beider Bearbeitungsarten konsistent mit der Listenwahl sein.

**Independent Test**: Zwei Fahrstraßen mit teilweise unterschiedlichen Zuordnungen und unterschiedlichen Fahrstraßen-Elementtypen anlegen und wiederholt zwischen ihnen wechseln.

**Acceptance Scenarios**:

1. **Given** eine Fahrstraße ist ausgewählt, **When** „Edit“ aktiv ist, **Then** besitzt jedes ihrer Fahrstraßen-Elemente einen dünnen, nicht ausgefüllten Kreis; Elemente außerhalb dieser Fahrstraße besitzen keinen solchen Kreis.
2. **Given** dieselbe Fahrstraße und unterschiedliche Fahrstraßen-Elementtypen, **When** „Edit“ aktiv ist, **Then** gibt es keinerlei zusätzliche Füllung oder sonstige Hervorhebung eines der Typen.
3. **Given** dieselbe Fahrstraße, **When** auf „Löschen“ gewechselt wird, **Then** bleiben ihre vorhandenen Zuordnungen weiterhin ausschließlich als dünne, nicht ausgefüllte Kreise markiert.
4. **Given** in „Edit“ oder „Löschen“ ist Fahrstraße A ausgewählt, **When** Fahrstraße B ausgewählt wird, **Then** verschwinden die Kreise für nur A zugeordnete Elemente sofort, erscheinen für die Elemente von B und bleiben für gemeinsame Elemente genau einmal sichtbar.
5. **Given** in einem der beiden Modi ist ein Element ausgewählt, **When** die Fahrstraße gewechselt wird, **Then** ist die Eigenschaftsauswahl zurückgesetzt und es bleibt keine Markierung oder Hervorhebung des vorherigen Auswahlzustands bestehen.

---

### User Story 4 - „Neu“ und andere Funktionen unverändert nutzen (Priority: P2)

Als Bediener möchte ich dieselbe bekannte Zuordnungsfunktion in „Neu“ behalten.

**Why this priority**: Die Vereinfachung darf die Entstehung neuer Fahrstraßen-Elemente nicht beeinträchtigen.

**Independent Test**: Nach Prüfung von „Edit“ und „Löschen“ die Bearbeitungsart „Neu“ auswählen und mit ausgewähltem Typ eine neue gültige Zuordnung anlegen.

**Acceptance Scenarios**:

1. **Given** eine Fahrstraße ist ausgewählt, **When** „Neu“ aktiviert wird, **Then** sind Typauswahl und Sollstellung wie bisher sichtbar und bedienbar, während die Eigenschaftsliste nicht sichtbar ist.
2. **Given** „Neu“ und ein gültiger Fahrstraßen-Elementtyp sind ausgewählt, **When** ein noch nicht zugeordnetes, zulässiges Element angeklickt wird, **Then** wird die Zuordnung mit der eingegebenen Sollstellung angelegt und wie bisher typbezogen ausgefüllt markiert.
3. **Given** keine Fahrstraße ist ausgewählt, **When** zwischen „Neu“, „Edit“ und „Löschen“ gewechselt wird, **Then** bleiben Bearbeitungsart, Typauswahl, Sollstellung, Eigenschaftsliste und fahrstraßenbezogene Kreise gemäß bestehender Regel nicht verfügbar beziehungsweise nicht sichtbar.
4. **Given** „Neu“, „Edit“ oder „Löschen“ wird verwendet, **When** gespeichert, verworfen oder geprüft wird, **Then** bleiben die bestehenden Speicher-, Verwerfungs-, Validierungs- und Fahrstraßenverwaltungsabläufe unverändert.

### Edge Cases

- Ein vorhandenes Fahrstraßen-Element kann im Projekt nur einmal der gewählten Fahrstraße zugeordnet sein; Auswahl und Löschung beziehen sich auf dessen Zuordnungsdatensatz, nicht allein auf die Elementgrafik.
- Beim Wechsel der Bearbeitungsart wird eine begonnene Eigenschaftsauswahl nicht in die nächste Bearbeitungsart übernommen.
- Mehrere Elemente der ausgewählten Fahrstraße können denselben oder verschiedene Fahrstraßen-Elementtypen besitzen; in „Edit“ und „Löschen“ sind dennoch alle Kreise gleichartig nicht ausgefüllt.
- Ein Element, das Fahrstraße A und B angehören kann, erhält beim Wechsel von A nach B genau einen Kreis, sofern es auch B zugeordnet ist.
- Wird die zuletzt markierte Zuordnung in „Löschen“ entfernt, endet der Modus ohne fahrstraßenbezogene Markierung, solange keine weitere Zuordnung der ausgewählten Fahrstraße vorhanden ist.
- „Nur speichern“, „Prüfung“ und Fensterwechsel dürfen keinen alten Typfilter oder eine alte Elementselektion in „Edit“/„Löschen“ wieder sichtbar machen.
- Eine ungültige Sollstellung bleibt den bestehenden Fehlermeldungs- und Zurücksetzregeln von „Edit“ unterworfen; diese Änderung führt keine neue Eingabevalidierung ein.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Das Feature MUSS ausschließlich im Fahrstraßen-Editmodus und dort nur die Bearbeitungsarten „Edit“ und „Löschen“ ändern. „Neu“, übrige Bedienarten und Funktionen außerhalb des Editors MÜSSEN unverändert bleiben.
- **FR-002**: In „Edit“ MUSS bei genau einer ausgewählten Fahrstraße die Eigenschaftsliste „Ausgewähltes Fahrstrassenelement“ für ein ausgewähltes, vorhandenes Fahrstraßen-Element verfügbar sein. Ohne ausgewähltes Fahrstraßen-Element MUSS die bestehende leere beziehungsweise ausgeblendete Darstellung erhalten bleiben.
- **FR-003**: In „Edit“ MUSS ein Klick auf eine vorhandene Zuordnung deren Eigenschaften anhand der stabilen Zuordnungs-ID auswählen. Die Auswahl eines nicht zugeordneten Elements oder eines leeren Feldes DARF keine neue Zuordnung und keine Eigenschaftsauswahl erzeugen.
- **FR-004**: Die Auswahl „Fahrstrassenelementtyp“ DARF in „Edit“ nicht sichtbar oder bedienbar sein. Der in der Eigenschaftsliste angezeigte Typ MUSS dem ausgewählten vorhandenen Datensatz entsprechen; die Sollstellung MUSS weiterhin über die Eigenschaftsliste bearbeitbar sein.
- **FR-005**: In „Löschen“ DÜRFEN weder Eigenschaftsliste „Ausgewähltes Fahrstrassenelement“ noch Auswahl „Fahrstrassenelementtyp“ sichtbar oder bedienbar sein.
- **FR-006**: In „Löschen“ MUSS ein Klick auf eine zu der ausgewählten Fahrstraße gehörende Zuordnung weiterhin ausschließlich diese Zuordnung aus den Arbeitsdaten entfernen. Element, Fahrstraße und übrige Zuordnungen MÜSSEN erhalten bleiben; nicht zugeordnete Ziele DÜRFEN keine Wirkung haben.
- **FR-007**: In „Edit“ und „Löschen“ MÜSSEN die Elemente der ausgewählten Fahrstraße ausschließlich durch dünne, nicht ausgefüllte Kreise markiert werden. Elemente ohne Zuordnung zu dieser Fahrstraße DÜRFEN keinen solchen Kreis erhalten.
- **FR-008**: In „Edit“ und „Löschen“ DARF eine frühere oder interne Typauswahl keine zusätzliche sichtbare Hervorhebung verursachen. Die Kreismarkierung darf nicht in einen ausgefüllten, typgefilterten Zustand wechseln.
- **FR-009**: Beim Wechsel von „Edit“ nach „Löschen“ und zurück MUSS die ausgewählte Zuordnung zurückgesetzt und Sichtbarkeit sowie Markierung unmittelbar auf die neue Bearbeitungsart abgestimmt werden. Es DARF kein Eigenschaftsinhalt oder Typ-Hervorhebungszustand aus der vorherigen Bearbeitungsart sichtbar bleiben.
- **FR-010**: Beim Wechsel der ausgewählten Fahrstraße MÜSSEN Elementselektion und Typauswahl zurückgesetzt sowie alle Lupenmarkierungen vollständig aus den Zuordnungen der neuen Fahrstraße neu aufgebaut werden. Markierungen der vorherigen Fahrstraße DÜRFEN nicht bestehen bleiben.
- **FR-011**: Ohne ausgewählte Fahrstraße DARF in „Edit“ oder „Löschen“ keine fahrstraßenbezogene Markierung sichtbar sein; modusspezifische Bedienelemente MÜSSEN gemäß bestehender Regel ausgeblendet sein.
- **FR-012**: In „Neu“ MUSS die Auswahl „Fahrstrassenelementtyp“, die Sollstellung und die bisherige Zuordnung über Klick erhalten bleiben. Die typbezogene ausgefüllte Kreisdarstellung dieser Bearbeitungsart DARF sich nicht verändern.
- **FR-013**: Das Feature DARF keine Änderungen an Fahrstraßen- oder Elementdatenmodell, Persistenz, Validierung, Speichern, Verwerfen, Prüfung, Fahrstraßenverwaltung oder Betriebslogik vornehmen.

### Key Entities

- **Fahrstraße**: Die in der Liste gewählte fahrbare Zuordnungseinheit; ihre stabile ID bestimmt, welche Zuordnungen markiert und bearbeitet werden.
- **Fahrstraßen-Elementzuordnung**: Verknüpft eine Fahrstraße mit genau einem Element und enthält den Fahrstraßen-Elementtyp sowie die Sollstellung. Sie ist Gegenstand von Auswahl, Eigenschaftsanzeige und Löschung.
- **Bearbeitungsart**: Einer der Werte „Neu“, „Edit“ oder „Löschen“; bestimmt Sichtbarkeit von Bedienelementen, zulässige Mausaktionen und zulässige Markierungsdarstellung.
- **Elementmarkierung**: Visuelle Kreisdarstellung einer bestehenden Zuordnung in der Lupendarstellung. In „Edit“ und „Löschen“ ist sie nicht gefüllt und nie typgefiltert; in „Neu“ bleibt die bestehende typbezogene Darstellung maßgeblich.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der geprüften Übergänge zu „Edit“ ist die Typauswahl unsichtbar; die Eigenschaftsliste ist genau bei einer gültig ausgewählten vorhandenen Zuordnung sichtbar und zeigt deren drei definierten Eigenschaften.
- **SC-002**: In 100 % der geprüften Übergänge zu „Löschen“ sind Typauswahl und Eigenschaftsliste unsichtbar, während eine vorhandene Zuordnung per Klick löschbar bleibt.
- **SC-003**: Bei allen geprüften Elementen entspricht die Kreis-Markierung in „Edit“ und „Löschen“ vollständig der Schnittmenge aus dargestellten Elementen und Zuordnungen der ausgewählten Fahrstraße; kein anderer Elementkreis ist sichtbar.
- **SC-004**: Bei allen geprüften ausgewählten Fahrstraßen wird nach einem Wechsel der Fahrstraße in „Edit“ oder „Löschen“ innerhalb derselben Aktualisierung kein Kreis der vorherigen Auswahl mehr angezeigt und genau die Zuordnungen der neuen Auswahl markiert.
- **SC-005**: Elemente mit mindestens zwei verschiedenen Fahrstraßen-Elementtypen erhalten in „Edit“ und „Löschen“ dieselbe nicht ausgefüllte Kreisdarstellung; es gibt 0 zusätzliche typabhängige Hervorhebungen.
- **SC-006**: Nach jedem Wechsel „Edit“ → „Löschen“ → „Edit“ ist die vorherige Elementselektion entfernt und werden genau die sichtbaren Bedienelemente des aktuellen Modus angezeigt.
- **SC-007**: Alle bestehenden Prüfungen für „Neu“ zu Typauswahl, Sollstellung, zulässiger Zuordnung und ausgefüllter Markierung bleiben unverändert erfolgreich.
- **SC-008**: Speichern, Verwerfen, fachliche Prüfung, Fahrstraßenverwaltung und unabhängige Simulationsmarkierungen zeigen in den Akzeptanzprüfungen gegenüber dem Bestand keine Verhaltensänderung.

## Assumptions

- Die Bearbeitungsarten „Neu“, „Edit“ und „Löschen“ bleiben im Fahrstraßen-Editmodus weiterhin als drei wählbare Werte verfügbar.
- Die in der bestehenden Dokumentation beschriebene Einzelzuordnung zwischen Fahrstraße und Element bleibt gültig.
- Die Eigenschaftsliste zeigt den vorhandenen Fahrstraßen-Elementtyp nur an; eine Typänderung ist in diesem Feature weder vorgesehen noch über die ausgeblendete Typauswahl verfügbar.
- „Bearbeiten“ außerhalb des Fahrstraßen-Editors und die rechteckige Fahrstraßenauswahl des Simulationsmodus sind nicht Bestandteil des Features.
- Vorhandene technische oder fachliche Fehlermeldungen für ungültige Auswahl, Zuordnung, Sollstellung und Speicherabläufe werden wiederverwendet; neue Meldungen sind nicht beauftragt.
