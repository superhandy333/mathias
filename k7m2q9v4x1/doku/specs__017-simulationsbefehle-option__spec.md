# Feature Specification: Simulationsbefehle sichtbar steuern

**Feature Branch**: `master` (kein Branch-Hook konfiguriert)

**Created**: 2026-12-20

**Status**: Fachlich geklärt; Katalogaktualisierung vom 2026-12-21 übernommen

**Input**: User description: "Der Sichtbarkeitsmenüeintrag „Simulationsbefehle“ soll die im vorhandenen Menükatalog als SB gekennzeichneten Kontextmenübefehle ein- oder ausblenden, projektbezogen speichern und beim Öffnen wiederherstellen. Unklare Zuordnungen offen lassen; nicht implementieren."

**Aktualisierung 2026-12-21**: Auf Benutzerauftrag wird die aktualisierte BB/SB-Zuordnung des Menükatalogs übernommen. Angehakt zeigt `Ansicht > Simulationsbefehle` im Lupenfenster des Simulationsmodus BB und SB; nicht angehakt ausschließlich BB, jeweils unter den bestehenden Elementtypbedingungen.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Bestehende Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Element-Kontextmenükatalog](../../.agents/kontextmenues.md#menükatalog) | Maßgebliche aktuelle Bestandsdokumentation für die konkrete SB-Zuordnung; ihre Tabellenzellen überschreiben für dieses Feature die widersprüchliche frühere Einleitung | FR-001, FR-003, FR-004; BEST-003 |
| [Feature 014: Qualifikation](../014-element-kontextmenues/spec.md#functional-requirements) | Historischer Dokumentationsstand; die frühere pauschale BB-Festlegung wird für diese konkrete Sichtoption durch die aktuelle Katalogtabelle ersetzt | FR-001; BEST-003 |
| [LupeForm: Menü Ansicht](../../.agents/lupeform.md#menü-ansicht-in-lupeform) | Aktuelle Sollbeschreibung der vorhandenen an-/abwählbaren Sichtoptionen | FR-002, FR-006; BEST-001, BEST-002 |
| [LupeForm: Speicherung der View-Optionen](../../.agents/lupeform.md#speicherung-der-view-optionen) | Aktuelle Speicher-/Standardregel; projektspezifische KVS-Schlüssel und dokumentierte Defaults | FR-007, FR-008; BEST-001, BEST-002 |
| Bestehender Simulations-Istcode für `LupeForm` | Istzustand als Untersuchungsquelle; Ansichtseinträge werden beim Erstellen und nach dem Öffnen einer Simulation gesetzt, Änderungen wirken auf nachfolgend geöffnete Kontextmenüs | FR-002 bis FR-008; BEST-001 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | [Menü Ansicht](../../.agents/lupeform.md#menü-ansicht-in-lupeform) enthält projektbezogene anhakbare Sichtoptionen und wendet Änderungen unmittelbar auf nachfolgende Anzeigen an. | Die neue Option sitzt im selben Menü und wirkt beim nächsten Kontextmenüöffnen, ohne ein Neuladen des Projekts. |
| BEST-002 | [Speicherung der View-Optionen](../../.agents/lupeform.md#speicherung-der-view-optionen) erfolgt beim Schließen projektbezogen und wird beim erneuten Öffnen wiederhergestellt. | Nach Schließen/Wiederöffnen ist derselbe neue Optionszustand aktiv. |
| BEST-003 | Alle nicht ausdrücklich als SB freigegebenen Kontextmenüeinträge, Trennlinien und regulären Bedienbefehle bleiben von der Option unberührt. | Aktivieren oder Deaktivieren darf nur die nach fachlicher Klärung festgelegten SB-Zeilen verändern. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 bis FR-004 | Kontextmenüs enthalten derzeit das vollständige Bestandsinventar; die BB/SB-Qualifikation hat laut Feature 014 noch keine Laufzeitwirkung. | Eine neue Sichtoption soll ausschließlich die fachlich als SB klassifizierten Einträge ausblenden beziehungsweise einblenden. |
| FR-005 bis FR-008 | Bestehende Sichtoptionen werden projektbezogen gespeichert und beim Öffnen geladen. | `Simulationsbefehle` soll dieselbe Lebensdauer, Speicherlogik und unmittelbare Anwendungsweise erhalten. |

### Widersprüche und offene Entscheidungen

Die Katalogtabelle und die frühere „alle BB“-Vorgabe widersprachen sich. Der Benutzer hat am 2026-12-20 geklärt: **Die konkreten SB-Zellen der aktuellen Katalogtabelle sind maßgeblich.**

Der Benutzerauftrag vom 2026-12-21 gibt die aktualisierte Katalogtabelle ausdrücklich zur Übernahme frei. Sie ersetzt die bisherige Liste mit zwölf SB-Einträgen und umfasst jetzt 35 explizite SB-Einträge (gemeinsame Einträge einmal gezählt). Die bisherige Implementierung behandelte die 23 neu qualifizierten Einträge noch als BB; diese Abweichung ist zu beseitigen.

Damit umfasst die verbindliche SB-Menge:

- Alle Elemente: `Reset` (ID 9)
- Weiche: `Besetzt` (ID 13), `Vs++` (ID 14), `Vs--` (ID 15), `Auffahren` (ID 16), `BEAB None` (ID 17), `BEAB Rangier` (ID 18), `BEAB Zug` (ID 19), `BEAC None` (ID 20), `BEAC Rangier` (ID 21), `BEAC Zug` (ID 22)
- Signal: `HSV -3 Kennlicht` (ID 13), `HSV -2 freies RS` (ID 14), `HSV -1 RS mit Fahrstr` (ID 15), `HSV 0` (ID 16), `HSV 100` (ID 17), `BEAA None` (ID 21), `BEAA Rangier` (ID 22), `BEAA Zug` (ID 23), `BEAB None` (ID 24), `BEAB Rangier` (ID 25), `BEAB Zug` (ID 26), `BEAF` (ID 27), `FUEM None` (ID 28), `FUEM Rangier` (ID 29), `FUEM Zug_B` (ID 30), `FUEM Zug_R` (ID 31), `ZIF None` (ID 32), `ZIF Rangier` (ID 33), `ZIF Zug` (ID 34)
- Blindziel: `ZIF None` (ID 14), `ZIF Rangier` (ID 15), `ZIF Zug` (ID 16)
- Auflöseelement: `AUF true` (ID 14), `AUF false` (ID 15)

Alle übrigen Katalogeinträge bleiben reguläre BB-Befehle oder Trennlinien. Eine spätere Änderung der Qualifikation benötigt eine eigene fachliche Entscheidung; die Laufzeitoption darf keine weiteren Befehle allein aufgrund ihrer Wirkung neu einstufen.

Der Standardzustand der neuen, noch nicht gespeicherten Option ist **ausgeblendet (`false`)**. Dies entspricht sicherheitsnahen Sonderoptionen und den vorhandenen Defaults für `Elementnamen (alle)` sowie `Frame`; reguläre Ansichtselemente wie IDs, Elementname und Gitter sind standardmäßig sichtbar.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Simulationsbefehle gezielt ausblenden (Priority: P1)

Als Bediener möchte ich die zusätzlichen Simulationsbefehle in Element-Kontextmenüs ausblenden können, damit im Simulationsfenster nur die reguläre ESTW-Bedienung sichtbar bleibt.

**Why this priority**: Ausgeblendete SB-Befehle reduzieren Fehlbedienungen; reguläre BB-Befehle bleiben unverändert nutzbar.

**Independent Test**: Option deaktivieren, je Elementtyp ein anschließend geöffnetes Kontextmenü gegen den geklärten SB-Satz prüfen.

**Acceptance Scenarios**:

1. **Given** die Option ist deaktiviert, **When** ein Element-Kontextmenü neu geöffnet wird, **Then** ist kein fachlich als SB gekennzeichneter Befehl sichtbar.
2. **Given** die Option ist deaktiviert, **When** ein regulärer Bedienbefehl vorhanden ist, **Then** bleibt er sichtbar und in seiner bisherigen Reihenfolge erhalten.
3. **Given** die Option wird während der geöffneten Simulation deaktiviert, **When** danach ein neues Kontextmenü geöffnet wird, **Then** berücksichtigt es den neuen Zustand sofort; bereits geöffnete Menüs bleiben bis zum erneuten Öffnen nicht Gegenstand der Laufzeitaktualisierung.

---

### User Story 2 - Simulationsbefehle gezielt anzeigen (Priority: P1)

Als Entwickler oder Simulationsbetreuer möchte ich die Simulationsbefehle bewusst einblenden können, um Zustände für Prüf- und Testabläufe herzustellen.

**Why this priority**: Die Einstellung muss die SB-Befehle verfügbar machen, ohne die reguläre Menüstruktur zu ändern.

**Independent Test**: Option aktivieren und die verbindlichen SB-Einträge in passenden Elementmenüs vergleichen.

**Acceptance Scenarios**:

1. **Given** die Option ist aktiviert, **When** ein passendes Elementmenü geöffnet wird, **Then** sind die fachlich als SB gekennzeichneten Befehle zusätzlich sichtbar.
2. **Given** ein SB-Befehl gehört nicht zum Elementtyp, **When** dessen Kontextmenü geöffnet wird, **Then** erscheint der Befehl dort nicht.
3. **Given** Trennlinien oder reguläre BB-Befehle um SB-Einträge liegen, **When** die Option umgeschaltet wird, **Then** bleiben reguläre Befehle erhalten und Menüblöcke bleiben verständlich; die Option erzeugt keine neuen Befehle.

---

### User Story 3 - Einstellung wiederherstellen (Priority: P2)

Als Benutzer möchte ich, dass mein gewählter Zustand für dasselbe Projekt beim nächsten Öffnen des Simulationsfensters wieder aktiv ist.

**Why this priority**: Die neue Sichtoption soll sich wie bestehende View-Optionen verhalten.

**Independent Test**: Option in zwei Projekten unterschiedlich setzen, Fenster schließen und beide Projekte erneut öffnen.

**Acceptance Scenarios**:

1. **Given** die Option wurde geändert, **When** das Simulationsfenster geschlossen wird, **Then** wird ihr Zustand projektbezogen gespeichert.
2. **Given** für das Projekt ist ein Zustand gespeichert, **When** die Simulation erneut geöffnet wird, **Then** wird die Option im Menü und die darauf beruhende Kontextmenü-Sichtbarkeit wiederhergestellt.
3. **Given** für ein Projekt existiert noch kein gespeicherter Wert, **When** die Simulation geöffnet wird, **Then** ist die Option standardmäßig deaktiviert.
4. **Given** zwei Projekte haben unterschiedliche Werte, **When** sie nacheinander geöffnet werden, **Then** beeinflusst der gespeicherte Zustand des einen Projekts das andere Projekt nicht.

### Edge Cases

- Ein Kontextmenü für einen Elementtyp darf nur die SB-Einträge zeigen, die in diesem Typmenü bereits vorhanden sind.
- Trennlinien werden nicht eigenständig als SB eingestuft; sie werden zusammen mit verständlichen Menüblöcken behandelt und dürfen keine leeren Doppeltrenner erzeugen.
- `WUE`, `HaGT`, `SS` und andere reguläre Bedienbefehle bleiben sichtbar, sofern sie nach den bestehenden fachlichen Bedingungen verfügbar sind.
- Die Option darf in Edit- oder Fahrstraßen-Edit-Modus keine zusätzliche Sichtbarkeit oder Bedienbarkeit erzeugen; sie ist Teil des Simulationsfensters.
- Eine Änderung wirkt beim nächstfolgend geöffneten Kontextmenü, ohne die Menükatalogdaten oder Elementzustände zu verändern.
- Änderungen der BB/SB-Klassifikation im Katalog werden nicht nach Benennung oder Befehlswirkung erraten; neue oder ungeklärte Einträge bleiben BB, bis ihre Qualifikation explizit fachlich geändert ist.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Das Sichtbarkeitsmenü des Simulationsfensters MUSS einen anhakbaren Eintrag `Simulationsbefehle` erhalten.
- **FR-002**: Bei angehaktem Eintrag `Ansicht > Simulationsbefehle` im Lupenfenster des Simulationsmodus MÜSSEN die BB- und SB-Befehle des jeweiligen Elements sichtbar sein. Ohne Haken MÜSSEN ausschließlich BB-Befehle sichtbar sein. Maßgeblich ist die oben aus der aktualisierten Katalogtabelle abgeleitete SB-Menge; bestehende Elementtypbedingungen bleiben erhalten.
- **FR-003**: Reguläre BB-Befehle, Elementnamen, Trennlinien außerhalb der durch SB-Filterung betroffenen Stellen und bestehende Menübedingungen MÜSSEN unverändert bleiben.
- **FR-004**: Ein SB-Befehl DARF nur dann sichtbar sein, wenn er zusätzlich in der bestehenden Kontextmenüliste des jeweiligen Elementtyps vorhanden ist.
- **FR-005**: Eine Änderung der Option MUSS auf jedes nachfolgend geöffnete Kontextmenü sofort angewendet werden, ohne Elementzustände, Auswahl, Signalstellung oder Daten zu verändern.
- **FR-006**: Der Zustand MUSS sich im Menü als an-/abgewählt abbilden und dieselbe Benutzerführung wie vorhandene Sichtoptionen verwenden.
- **FR-007**: Der Zustand MUSS beim Schließen des Simulationsfensters unter einem eigenen projektbezogenen Schlüssel gespeichert und beim Öffnen wiederhergestellt werden.
- **FR-008**: Ohne gespeicherten Wert MUSS die Option standardmäßig deaktiviert sein.
- **FR-009**: Dokumentation MUSS die maßgeblichen SB-Einträge aus der geklärten Quelle eindeutig nennen und darf keine unklaren Befehle allein aufgrund von Name oder Wirkung als SB einstufen.

### Key Entities *(include if feature involves data)*

- **Sichtoption Simulationsbefehle**: Boolescher, projektbezogener Menü-/KVS-Zustand.
- **Kontextmenübefehl**: Bestehender Eintrag mit Elementtyp, Index, Beschriftung und fachlicher Qualifikation BB/SB.
- **Projektbezogene View-Einstellung**: Gespeicherter Zustand, der beim Öffnen/Schließen desselben Projekts wiederhergestellt wird.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Bei deaktivierter Option erscheinen in 100 % der geprüften Elementmenüs null nach der geklärten SB-Zuordnung eingestufte Befehle.
- **SC-002**: Bei aktivierter Option erscheinen 100 % der für den jeweiligen Elementtyp zulässigen geklärten SB-Befehle in unveränderter Reihenfolge gegenüber dem Bestandsmenü.
- **SC-003**: 100 % der regulären BB-Befehle bleiben in beiden Schaltzuständen sichtbar, sofern ihre bestehenden fachlichen Bedingungen erfüllt sind.
- **SC-004**: Nach dem Umschalten zeigt das nächste geöffnete Kontextmenü sofort den neuen Zustand.
- **SC-005**: Nach Schließen und erneutem Öffnen desselben Projekts stimmt der wiederhergestellte Zustand in 100 % der getesteten Fälle mit dem zuletzt gespeicherten Wert überein.
- **SC-006**: Zwei Projekte mit unterschiedlichen Zuständen beeinflussen sich in 100 % der geprüften Fälle nicht gegenseitig.

## Assumptions

- „Simulationsbefehle“ bedeutet ausschließlich die oben verbindlich aufgeführten SB-Einträge; Namen oder Wirkungen anderer Befehle werden nicht eigenmächtig neu bewertet.
- Die Option ist eine View-Einstellung und verändert keine Element- oder Fahrstraßenzustände.
- Standardmäßig ist die Option deaktiviert, da sie zusätzliche Simulationsmanipulationen betrifft und vorhandene Sonderoptionen wie `Frame` und `Elementnamen (alle)` ebenfalls standardmäßig deaktiviert sind.
- Speicherung erfolgt analog zu den vorhandenen View-Optionen pro Projekt.
- Die in diesem Dokument aufgeführte SB-Menge ist die verbindliche Ausgangsliste für die Implementierung; spätere Katalogänderungen benötigen eine eigene fachliche Entscheidung.
