# Feature Specification: Fahrstraßenauswahlmarkierung

**Feature Branch**: `master` (kein Branch-Hook konfiguriert)

**Created**: 2026-12-20

**Status**: Draft

**Input**: User description: "Erweitere im Programm estw3 die Elementmarkierung um eine eigenständige Fahrstraßenauswahlmarkierung und ordne K1/M100 ausschließlich diesem Zustand zu. Allgemeine Elementmarkierungen müssen unabhängig bleiben."

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Telegramme: Kommandos und Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen), [Aktionen](../../.agents/telegramme.md#aktionen) und [Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat) | Aktuelle fachliche Telegrammvorgabe | FR-002 bis FR-006, FR-014; BEST-001 |
| [MQTT: Vorbereitung des späteren Telegrammempfangs](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) und [Grenzen und Prüfung](../../.agents/MQTT.md#grenzen-und-prüfung) | Aktuelle Empfangs-, Sitzungs- und Betriebsregeln | FR-005 bis FR-009, FR-013, FR-015; BEST-002, BEST-003 |
| [LupeForm: Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl) und [Auflöseelemente](../../.agents/lupeform.md#auflöseelemente) | Aktuelle Bedien- und Auswahlregeln | FR-001, FR-003 bis FR-011; BEST-004 |
| [Fahrstraßen-Editmodus: Markierungsdarstellung](../../.agents/fahrstrasseneditmodus.md#toolform), [Bearbeitungsart „Edit“](../../.agents/fahrstrasseneditmodus.md#bearbeitungsart-edit) und [Bearbeitungsart „Löschen“](../../.agents/fahrstrasseneditmodus.md#bearbeitungsart-löschen) | Aktuelle Vorgaben für allgemeine Fahrstraßen-Elementmarkierungen | FR-001, FR-010 bis FR-012; BEST-005 |
| [Editmodus: Elementauswahl und Bezeichnung](../../.agents/editmodus.md#elementauswahl-und-bezeichnung) | Aktuelle Vorgabe für allgemeine Auswahlmarkierungen | FR-001, FR-012; BEST-005 |
| [Datenstrukturen: Elementtypen und Elemente](../../.agents/datenstrukturen.md#elementtypen) sowie [Fahrstrassenelemente](../../.agents/datenstrukturen.md#fahrstrassenelemente) | Aktuelle Typen- und Rollendefinitionen; fachliche Identifikation erfolgt über stabile IDs | FR-003, FR-004, FR-007; BEST-006 |
| [Allgemeine Fahrstraßenlogik: Auswahl und Zulassung](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung) | Aktuelle Fahrstraßenauswahl- und Mehrdeutigkeitsregeln | FR-004, FR-008, FR-009; BEST-004 |
| [Feature 003: Elementmarkierungen per MQTT](../003-element-markierungen/spec.md) | Bestehende Spezifikation; die darin dokumentierte Unabhängigkeit von MQTT-Markierung und lokaler Fahrstraßenauswahl wird durch den vorliegenden Benutzerauftrag gezielt aufgehoben | FR-002 bis FR-013 |
| [Feature 010: MQTT-Kommandos fachlich ablehnen](../010-mqtt-fachablehnung/spec.md) | Bestehende fachliche Ablehnungsregeln für transportseitig gültige Kommandos | FR-007, FR-013; BEST-003 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat) und Action-Identität bleiben verbindlich. K1/M100 behalten die Actions 1/100 und ihre Element-Topics. | Ein K1-Telegramm ist als `id=Element-ID, action=1, value=0/1` und eine M100-Meldung als `action=100` eindeutig auf dasselbe Element bezogen. |
| BEST-002 | [MQTT-Empfang](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) bleibt auf die aktive Simulation sowie die vorhandenen Größen-, Queue-, Duplikat- und Sitzungsgrenzen beschränkt. | Kommandos außerhalb der aktiven Simulation, retained Kommandos, DUPs und Überläufe verändern keinen Auswahlzustand. |
| BEST-003 | Formale Annahme und fachliche Ablehnung bleiben getrennt; bestehende [M999-Regeln](../010-mqtt-fachablehnung/spec.md#functional-requirements) bleiben für unbekannte IDs erhalten. | Unbekannte IDs erzeugen weiterhin M999 mit `value=1`; ein gültiges Empfangspaket wird dadurch nicht zu einem MQTT-Protokollfehler. |
| BEST-004 | Die [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl) enthält höchstens zwei Signal-/Blindzielelemente; Reihenfolge ist unerheblich, und ein Auflöseelement löst statt Auswahl eine Auflösung aus. | Die Auswahl bleibt auf zwei Elemente begrenzt und findet mit den bestehenden projektbezogenen Start-/Zielrollen die Fahrstraße. |
| BEST-005 | Allgemeine Markierungen in [Fahrstraßen-Edit](../../.agents/fahrstrasseneditmodus.md#toolform) und [Editmodus](../../.agents/editmodus.md#elementauswahl-und-bezeichnung) bleiben unabhängig verfügbar. | Kreis-/Rollenzuordnung und Elementauswahl funktionieren nach dem Feature unverändert und werden durch K1/M100 oder Fahrstraßenauswahl-Löschungen nicht verändert. |
| BEST-006 | Signale und Blindziele werden anhand stabiler `ElementTypId`-Werte unterschieden; ein Blindziel kann nur Fahrstrassenziel, nicht Fahrstrassenstart sein. | Blindziele können markiert werden, werden aber bei der Fahrstraßenauflösung nie als Start akzeptiert. |
| BEST-007 | M100 bleibt als retained, wiederholbarer Zustandsbericht erhalten; unverändertes wiederholtes Setzen erzeugt keinen neuen Zustandswechsel. | Neue Abonnenten erhalten den letzten Auswahlzustand; Wiederholungen werden nicht als zusätzliche Auswahländerung gewertet. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 bis FR-006 | [Feature 003](../003-element-markierungen/spec.md) und [MQTT.md](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) behandeln K1/M100 als eigenständigen Zustand, der von der lokalen Fahrstraßenauswahl unabhängig ist. | K1/M100 gelten künftig ausschließlich für dieselbe Fahrstraßenauswahl, die auch durch lokale Auswahl bedient wird. Eine parallele „MQTT-Auswahl“ entfällt, weil der neue Auftrag genau diese Trennung anders festlegt. |
| FR-010 bis FR-011 | Die lokale [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl) wird bisher mit der allgemeinen Kreismarkierung dargestellt. | Ausgewählte Signale und Blindziele erhalten einen eigenen Rechteckrahmen. Der allgemeine Markierungskreis und die Fahrstraßen-Edit-Markierung behalten ihre bisherige Darstellung. |
| FR-007 | M999 aus [Feature 010](../010-mqtt-fachablehnung/spec.md) kennzeichnet bisher ausschließlich die unbekannte Element-ID mit `value=1`. | Ein formal gültiges K1 für einen vorhandenen, aber unzulässigen Elementtyp wird als weitere fachliche Ablehnung mit `value=2` und `command_action=1` ausgegeben. Der bestehende `value=1`-Fall bleibt unverändert. |
| FR-009 | Bisherige M100-Änderungen konnten nur aus einem K1- oder Resetpfad entstehen. | Lokales Setzen, Abwählen, Abbrechen und Verarbeiten verändern denselben Auswahlzustand und damit gegebenenfalls M100. |

### Widersprüche und offene Entscheidungen

1. **Explizite Solländerung**: Feature 003 verlangt bisher, dass K1/M100 von der lokalen Fahrstraßenauswahl unabhängig sind. Der aktuelle Benutzerauftrag verlangt das Gegenteil und ordnet K1/M100 ausdrücklich der Fahrstraßenauswahl zu. Diese Spezifikation behandelt den aktuellen Auftrag als verbindliche, eng begrenzte Abweichung; die allgemeine Editor-Markierung bleibt hingegen eigenständig.
2. **Istzustand**: Die aktuelle Darstellung besitzt einen allgemeinen Markierungskreis und einen separaten MQTT-Markierungsrahmen. Die lokale Auswahl wird weiterhin über den allgemeinen Markierungszustand gepflegt. Diese bestehende Kopplung ist kein Sollvorgang, sondern der Istzustand, der für das Feature getrennt werden muss.
3. **Fachliche Ablehnung**: M999 besitzt für unbekannte IDs bereits `value=1`. Für K1 an einem vorhandenen falschen Elementtyp wird hier `value=2` als nächster stabiler fachlicher Ablehnungsgrund festgelegt. Unzulässige Feld-/Topicformen bleiben Transport-/Parserfehler und werden nicht als M999-Telegramm umklassifiziert.

Keine fachliche Klärung ist offen.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Start und Ziel über eine gemeinsame Auswahl markieren (Priority: P1)

Als Bediener möchte ich ein Signal oder Blindziel lokal oder über K1 in dieselbe Fahrstraßenauswahl aufnehmen und wieder daraus entfernen können, damit lokale und angebundene Bedienung den gleichen fachlichen Zustand sehen.

**Why this priority**: Die Trennung zwischen allgemeiner Markierung und Fahrstraßenauswahl sowie die neue Bedeutung von K1/M100 sind der Kern des Auftrags.

**Independent Test**: Ein Signal und ein Blindziel abwechselnd lokal und per K1 markieren und abwählen; nach jedem echten Zustandswechsel M100 sowie den Status des Verarbeiten-Buttons prüfen.

**Acceptance Scenarios**:

1. **Given** die Simulation ist aktiv und ein Signal ist nicht ausgewählt, **When** K1 mit `value=1` für dieses Signal verarbeitet wird, **Then** ist das Signal Teil der Fahrstraßenauswahl und M100 meldet `value=1`.
2. **Given** ein Blindziel ist nicht ausgewählt, **When** es lokal oder per K1 mit `value=1` gewählt wird, **Then** ist es als Zielkandidat ausgewählt und M100 meldet `value=1`.
3. **Given** ein Signal ist lokal ausgewählt, **When** K1 mit `value=0` dasselbe Signal adressiert, **Then** verschwindet nur diese Fahrstraßenauswahlmarkierung, und M100 meldet `value=0`.
4. **Given** ein Signal wurde per K1 ausgewählt, **When** es lokal angeklickt wird, **Then** wird dieselbe Auswahlmarkierung aufgehoben und M100 meldet den neuen Zustand.
5. **Given** bereits zwei Elemente sind ausgewählt, **When** ein drittes Signal oder Blindziel gemäß der vorhandenen Klickregel ausgewählt wird, **Then** gilt dieselbe Begrenzung wie bei lokaler Bedienung: Die bisherige Auswahl wird verworfen und das neue Element wird zur einzigen Auswahl.
6. **Given** derselbe Fahrstraßenauswahlzustand ist bereits erreicht, **When** erneut derselbe K1-Zielzustand verarbeitet wird, **Then** bleibt die Auswahl unverändert und es entsteht kein zusätzlicher M100-Zustandswechsel.

---

### User Story 2 - Fahrstraßenauswahl optisch eindeutig erkennen (Priority: P1)

Als Bediener möchte ich ausgewählte Signale und Blindziele an einem Rechteckrahmen erkennen, der sich klar von allgemeinen Markierungskreisen unterscheidet.

**Why this priority**: Die optische Unterscheidung verhindert Verwechslungen zwischen Auswahl, Elementbearbeitung und Fahrstraßenrollenzuordnung.

**Independent Test**: Signal und Blindziel mit aktiver Fahrstraßenauswahl darstellen; parallel eine allgemeine Markierung erzeugen und beide Darstellungen vergleichen.

**Acceptance Scenarios**:

1. **Given** ein Signal ist in der Fahrstraßenauswahl markiert, **When** die Lupendarstellung aktualisiert wird, **Then** umrahmt ein Rechteck das vollständige Signalsymbol einschließlich des zugehörigen horizontal verlaufenden Gleisabschnitts.
2. **Given** ein Blindziel ist in der Fahrstraßenauswahl markiert, **When** die Lupendarstellung aktualisiert wird, **Then** umrahmt ein Rechteck Dreieck und zugehörigen horizontalen Gleisabschnitt.
3. **Given** eine allgemeine Markierung ist im Edit- oder Fahrstraßen-Editmodus aktiv, **When** die Darstellung betrachtet wird, **Then** bleibt deren bisherige Kreis-/Rollendarstellung unverändert und kein Fahrstraßenauswahlrahmen wird dadurch erzeugt.
4. **Given** ein Element ist gedreht, gespiegelt oder die Lupenansicht ist gezoomt, **When** die Fahrstraßenauswahlmarkierung dargestellt wird, **Then** bleibt der Rahmen vollständig sichtbar, folgt der Elementorientierung und weist weiterhin eindeutig auf Symbol und Gleislinie.

---

### User Story 3 - Unzulässige Elementtypen sicher abweisen (Priority: P1)

Als angebundenes System möchte ich, dass K1 auf Gleis, Weiche, Auflöseelement oder sonstige Nicht-Zielelemente abgewiesen wird, ohne bestehende Markierungen oder Fahrstraßenauswahl zu verändern.

**Why this priority**: Die Typbegrenzung ist ausdrücklich Teil des Auftrags und verhindert Fehlbedienungen außerhalb der Start-/Zielauswahl.

**Independent Test**: Für jeden vorhandenen Elementtyp K1 mit `value=0` und `value=1` senden; Zustände, M100 und fachliche Antwort prüfen.

**Acceptance Scenarios**:

1. **Given** ein vorhandenes Gleis, eine Weiche oder ein Auflöseelement besitzt einen beliebigen allgemeinen Markierungszustand, **When** K1 dieses Element mit `value=1` adressiert, **Then** wird das Kommando fachlich abgewiesen, der Zustand bleibt unverändert und kein M100 wird erzeugt.
2. **Given** derselbe unzulässige Elementtyp wird mit K1 `value=0` adressiert, **When** er verarbeitet wird, **Then** wird ebenfalls nichts entfernt oder anderweitig verändert.
3. **Given** ein formal gültiges K1 betrifft einen vorhandenen unzulässigen Elementtyp, **When** die fachliche Prüfung erfolgt, **Then** erhält der Sender M999 mit ursprünglicher ID, `command_action=1` und `value=2`; die bestehende Verbindung bleibt transportseitig nutzbar.
4. **Given** eine unbekannte Element-ID, **When** K1 formal gültig eingeht, **Then** gelten weiterhin die vorhandenen M999-Regeln mit `value=1`.

---

### User Story 4 - Markierungsarten unabhängig setzen und entfernen (Priority: P2)

Als Bediener im Fahrstraßen-Editmodus möchte ich allgemeine Markierungen weiterhin verwenden können, auch wenn gleichzeitig ein Fahrstraßenauswahlzustand besteht oder entfernt wird.

**Why this priority**: Gleichzeitige Markierungen und getrennte Aufhebung schützen bestehende Bearbeitungsabläufe vor regressiven Seiteneffekten.

**Independent Test**: An einem Signal eine allgemeine Markierung und eine Fahrstraßenauswahlmarkierung setzen; jede Markierungsart einzeln entfernen und die jeweils andere prüfen.

**Acceptance Scenarios**:

1. **Given** ein Signal besitzt sowohl eine allgemeine Markierung als auch eine Fahrstraßenauswahlmarkierung, **When** die allgemeine Markierung entfernt wird, **Then** bleiben Auswahlrahmen, Auswahlmenge und M100 unverändert.
2. **Given** dasselbe Signal besitzt beide Markierungen, **When** K1 oder lokale Auswahl den Fahrstraßenauswahlzustand entfernt, **Then** bleibt die allgemeine Markierung unverändert und M100 wechselt genau einmal auf `0`.
3. **Given** der Fahrstraßen-Editmodus wechselt Fahrstraße oder Rolle, **When** die allgemeinen Markierungen neu aufgebaut werden, **Then** ändert dies keine K1-/M100-Fahrstraßenauswahl; außerhalb der Simulation existiert kein wirksamer K1-Empfang.

---

### Edge Cases

- K1 mit `value=0` ist ein gültiger gerichteter Zielzustand und darf nicht mit einem fehlenden Parameter verwechselt werden.
- K1 mit anderen Werten, fehlendem Wert, falscher Action oder abweichender Topic-/Nutzlast-ID folgt den bestehenden Parser-Abweisungen.
- Ein wiederholtes K1 auf denselben Zustand löst keinen weiteren M100-Zustandswechsel aus.
- Eine lokale Auswahländerung wirkt wie eine K1-Änderung auf denselben Fachzustand und wird daher von M100 abgebildet.
- Blindziele können in der Auswahl stehen, sind aber ausschließlich als Fahrstraßenziel interpretierbar. Ein Blindziel als vermeintlicher Start führt bei fehlender passender Fahrstraße zur normalen fachlichen Ablehnung.
- Abbrechen, Verarbeiten und Reset dürfen ausschließlich die Fahrstraßenauswahlmarkierung löschen; allgemeine Editor-Markierungen bleiben erhalten.
- Ein K1 für einen vorhandenen unzulässigen Typ darf weder Auswahl noch allgemeine Markierung, Fahrstraßenstatus oder Elementstatus verändern.
- Mehrere gültige Kommandos für dasselbe Signal behalten die festgelegte Annahmereihenfolge. Ausstehende Kommandos verfallen mit dem Ende der Simulationssitzung.
- Unbekannte ID und vorhandener falscher Typ sind getrennte M999-Fälle; ihre Werte dürfen nicht vertauscht werden.
- M100 darf niemals eine allgemeine Markierung aus dem Fahrstraßen-Editmodus oder dem allgemeinen Editmodus melden.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: estw3 MUSS zwei fachlich getrennte Markierungsarten führen: eine allgemeine Elementmarkierung und eine Fahrstraßenauswahlmarkierung für Start beziehungsweise Ziel.
- **FR-002**: K1 MUSS ausschließlich die Fahrstraßenauswahlmarkierung setzen oder entfernen; M100 MUSS ausschließlich den tatsächlichen Zustand dieser Markierungsart melden. K1/M100 DÜRFEN allgemeine Elementmarkierungen weder setzen noch entfernen oder melden.
- **FR-003**: Eine Fahrstraßenauswahlmarkierung MUSS nur vorhandene Elemente vom Typ Signal oder Blindziel betreffen. Gleis, Weiche, Auflöseelement, Testelement und sonstige Typen MÜSSEN für K1 fachlich unzulässig sein.
- **FR-004**: Signale MÜSSEN als Start oder Ziel auswählbar sein. Blindziele MÜSSEN als Ziel auswählbar sein und DÜRFEN in der Fahrstraßenauflösung nicht als Start gelten.
- **FR-005**: K1 MUSS nur `value=0` (ausgewählte Markierung entfernen) und `value=1` (ausgewählte Markierung setzen) unterstützen. Andere oder fehlende Werte MÜSSEN abgewiesen werden.
- **FR-006**: Lokale Auswahl und K1 MÜSSEN denselben Fahrstraßenauswahlzustand verändern. Ein K1-Zielzustand MUSS dieselben Auswahlgrenzen und dieselbe Behandlung eines dritten ausgewählten Elements anwenden wie die lokale Mausbedienung.
- **FR-007**: Ein formal gültiges K1 an einem vorhandenen, aber unzulässigen Elementtyp MUSS ohne Zustandsänderung fachlich abgewiesen werden. Die Ablehnung MUSS als M999 mit `id`, `action=999`, `value=2` und `command_action=1` erfolgen. Unbekannte IDs MÜSSEN weiterhin M999 mit `value=1` verwenden.
- **FR-008**: Bei jedem tatsächlichen Wechsel einer Fahrstraßenauswahlmarkierung MUSS M100 den neuen Wert `0` oder `1` melden, unabhängig davon, ob die Änderung lokal, über K1, durch Abbrechen, Verarbeiten oder Reset entstand. Ein unveränderter Zielzustand DARF keine Änderungsmeldung erzeugen.
- **FR-009**: Das Setzen oder Entfernen der Fahrstraßenauswahlmarkierung darf den Verarbeiten-Button und die Auswahlreihenfolge nur nach den bestehenden Auswahlregeln beeinflussen. Es DARF keine Fahrstraße selbstständig aktivieren oder auflösen.
- **FR-010**: Das Entfernen einer Markierungsart DARF die jeweils andere Markierungsart nicht verändern. Allgemeine Editor- und Fahrstraßen-Editmarkierungen MÜSSEN nach Auswahl-, Rollen- und Moduswechseln unverändert weiterfunktionieren.
- **FR-011**: Ein fahrstraßenausgewähltes Signal MUSS durch einen Rechteckrahmen um Signalsymbol und horizontalen Gleisabschnitt hervorgehoben werden. Ein ausgewähltes Blindziel MUSS durch einen Rahmen um Dreieck und horizontalen Gleisabschnitt hervorgehoben werden.
- **FR-012**: Der Rahmen MUSS bei allen unterstützten Drehungen, Spiegelungen und Zoomstufen vollständig sichtbar sein und mit dem Element stimmig transformiert werden. Die bisherige Darstellung allgemeiner Markierungen DARF sich nicht ändern.
- **FR-013**: Die Rahmenfarbe MUSS vorläufig gut sichtbar und kontrastreich sein. Es MUSS dokumentiert sein, dass diese Farbe noch nicht fachlich endgültig ist, und sie MUSS später ohne Anpassung der Markierungslogik austauschbar bleiben.
- **FR-014**: K1/M100 MÜSSEN die bestehenden Topic-, Retain-, Wiederholungs-, Queue-, QoS-, Duplikat- und Simulationssitzungsregeln einhalten. Formal ungültige oder nicht freigegebene Telegramme DÜRFEN keine Auswahländerung auslösen.
- **FR-015**: `telegramme.md`, `MQTT.md`, `lupeform.md`, `fahrstrasseneditmodus.md` und die Dokumentationsübersicht MÜSSEN K1/M100 als Fahrstraßenauswahlmarkierung, die zwei Markierungsarten und den vorläufigen Rahmenfarbstatus eindeutig beschreiben.
- **FR-016**: Automatisierte Prüfungen MÜSSEN Signal, Blindziel, unzulässige Typen, beide Änderungsrichtungen, idempotentes Setzen, M100 und die Unabhängigkeit der allgemeinen Markierung abdecken. Soweit eine automatische Bildprüfung nicht möglich ist, MUSS eine wiederholbare manuelle visuelle Prüfung für beide Elementtypen und alle unterstützten Orientierungen dokumentiert werden.

### Key Entities *(include if feature involves data)*

- **Allgemeine Elementmarkierung**: Bestehender Markierungszustand für allgemeine Elementauswahl und editorbezogene Zuordnungen; unabhängig von K1/M100.
- **Fahrstraßenauswahlmarkierung**: Fachlicher Start-/Zielauswahlzustand eines Signals oder Blindziels; wird lokal oder per K1 verändert und durch M100 gemeldet.
- **Fahrstraßenauswahl**: Geordnete Menge von höchstens zwei markierten Element-IDs; die Reihenfolge ist für die Fahrstraßenauflösung ohne Bedeutung.
- **Auswahldarstellung**: Eigenständiger Rechteckrahmen für Signale und Blindziele, getrennt von Kreis- und Rollendarstellungen.
- **Fachliche K1-Ablehnung**: Separates M999-Ereignis für formal gültige, aber nicht ausführbare K1-Kommandos.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100 % der automatisierten K1-Prüfungen setzen oder entfernen K1-Kommandos ausschließlich vorhandene Signale und Blindziele und verändern keinen allgemeinen Elementmarkierungszustand.
- **SC-002**: In 100 % der getesteten K1-Fälle mit Gleis, Weiche, Auflöseelement oder Testelement bleiben alle Element-, Markierungs- und Fahrstraßenzustände unverändert; M999 mit `value=2` und `command_action=1` wird genau einmal erzeugt.
- **SC-003**: Jede einzelne tatsächliche Änderung des Fahrstraßenauswahlzustands erzeugt genau eine M100-Änderungsmeldung mit dem erreichbaren Wert; idempotente Wiederholungen erzeugen null zusätzliche Änderungsmeldungen.
- **SC-004**: Die Unabhängigkeit beider Markierungsarten wird in allen getesteten Setz-/Löschkombinationen nachgewiesen: Keine der vier Arten „allgemein setzen/löschen, Auswahl setzen/löschen“ verändert die jeweils andere Markierungsart.
- **SC-005**: In manueller visueller Abnahme sind Signal- und Blindzielrahmen bei jeder unterstützten Drehung, Spiegelung und Zoomstufe vollständig sichtbar, umfassen Symbol und Gleislinie und sind eindeutig von Kreis-/Rollenmärkern unterscheidbar.
- **SC-006**: Die vorhandenen Fahrstraßen-Editabläufe einschließlich Rollenauswahl, Zuweisung, Bearbeitung, Löschung und erneuter Prüfung funktionieren nach dem Feature in 100 % der vorhandenen relevanten Regressionen.
- **SC-007**: Für jede gebaute und ausgeführte Regression wird deren tatsächliches Ergebnis dokumentiert; nicht durchführbare visuelle oder externe Prüfungen werden ausdrücklich als offene manuelle Abnahme ausgewiesen.

## Assumptions

- „Fahrstraßenauswahlmarkierung“ bezeichnet denselben Auswahlzustand, der lokal durch Auswahl eines Signals oder Blindziels sowie künftig durch K1 bedient wird.
- Die bestehende Regel für ein drittes ausgewähltes Signal oder Blindziel wird unverändert auch für K1 `value=1` verwendet.
- Die vorläufige Rahmenfarbe darf fachlich später geändert werden, ohne die Markierungszustände, Telegramme oder Auswahlregeln zu verändern.
- Die allgemeine Markierungsart umfasst die bisherigen Editor- und Fahrstraßen-Editmarkierungen; eine dauerhafte Projektierung dieser Laufzeitmarkierungen ist nicht vorgesehen.
- M999-Erweiterung `value=2` wird auf den eindeutig beschriebenen K1-Fehler „vorhandener unzulässiger Elementtyp“ begrenzt. Weitere Ablehnungsgründe sind nicht Bestandteil dieses Features.
- Die vorhandenen Benutzer dokumentieren und unterscheiden in der Benutzeroberfläche vorerst keine Start-/Zielrolle innerhalb der Markierung; diese Rolle wird weiterhin aus der Projektierung ermittelt.
