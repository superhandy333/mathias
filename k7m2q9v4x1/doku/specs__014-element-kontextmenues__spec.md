# Feature Specification: Element-Kontextmenüs katalogisieren

**Feature Branch**: `master` (unverändert; unabhängig vom Feature-Verzeichnis)

**Created**: 2026-12-20

**Status**: Spezifiziert; Dokumentationsumfang abgeschlossen

**Input**: Benutzerauftrag: Vorhandene Element-Kontextmenüs als Markdown-Tabelle
mit Elementtyp, Index, Befehlskürzel, Qualifikation und Beschreibung übernehmen;
vorläufig überall BB eintragen. Auswirkungen der Qualifikation sind noch nicht implementiert.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Projektdokumentation](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [LupeForm: Simulation](../../.agents/lupeform.md#simulation) | Aktuelle fachliche Vorgabe | Simulationskontext; BEST-001 |
| [Feature 008: Anforderungen](../008-wue-kontextmenue/spec.md#functional-requirements) | Aktuelle Feature-Vorgabe | WUE unter WUS und nur für Weichen in Simulation; BEST-002 |
| [Menükatalog: Leseregeln und Quellen](../../.agents/kontextmenues.md#leseregeln-und-quellen) | Neue fachliche Dokumentation gemäß Benutzerauftrag; Inventar aus den dort verlinkten Bestandsmethoden | FR-001 bis FR-005 |
| [Datenstrukturen: Elementtypen](../../.agents/datenstrukturen.md#elementtypen) | Aktuelle fachliche Vorgabe | Benennung der Elementtypen; BEST-001 |
| [Validierung](../../.agents/rules_isvalid_estwdata.md#regeln-für-prüfroutine-isvalid_estwdata) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle Querschnittsvorgaben | Keine Änderung an Projektierungsdaten; BEST-001 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | Bestehende Simulationsbedienung und Projektierungsdaten bleiben erhalten; Quellen: Simulation, Datenstrukturen, Validierung und Laden oben. | Änderungen betreffen ausschließlich Dokumentation und die Spec-Kit-Featureauswahl. |
| BEST-002 | [WUE-Menüvorgaben](../008-wue-kontextmenue/spec.md#functional-requirements) bleiben erhalten. | Katalog nennt WUE unmittelbar unter WUS und erhält die Beschränkung auf Weichen in Simulation. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 bis FR-004 | Menüinventar bisher in den im Katalog verlinkten Bestandsmethoden. | Auf Benutzerauftrag in einem zentralen Katalog dokumentieren. |
| FR-005 | Keine bestehende BB/SB-Auswertung. | Qualifikation zunächst ausschließlich dokumentieren, überall BB. |

### Widersprüche und offene Entscheidungen

Keine für diesen Dokumentationsauftrag festgestellt. Fehlende Kommentare werden
nicht durch vermutete Beschreibungen ersetzt. Die vorläufige BB-Einstufung
beschreibt keine bereits vorhandene Unterscheidung des Laufzeitverhaltens.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Menüeinträge nachschlagen (Priority: P1)

Als fachlicher Bearbeiter möchte ich die bestehenden Kontextmenüeinträge je
Elementtyp nachschlagen und ihre vorläufige Qualifikation erkennen können.

**Why this priority**: Der Katalog schafft die Grundlage für spätere fachliche Zuordnungen.

**Independent Test**: Katalog mit allen sechs Bestandslisten und ihren Vererbungen abgleichen.

**Acceptance Scenarios**:

1. **Given** ein Elementtyp, **When** dessen Einträge nachgeschlagen werden,
   **Then** sind gemeinsame und ergänzte Beschriftungen sowie Indizes vollständig rekonstruierbar.
2. **Given** ein Eintrag mit Kommentar, **When** die Beschreibung gelesen wird,
   **Then** entspricht sie diesem Kommentar; ohne Kommentar steht dort `—`.
3. **Given** eine Tabellenzeile, **When** ihre Qualifikation gelesen wird,
   **Then** steht dort BB zwischen Befehlskürzel und Beschreibung.

### Edge Cases

- Gleiche Indizes verschiedener Elementtypen werden nicht zusammengeführt.
- Dynamische Elementnamen sind als Platzhalter gekennzeichnet.
- Trennlinien bleiben als solche erkennbar, auch bei vorläufiger Qualifikation BB.
- Blindziel und Auflöseelement übernehmen die Gleis-Ergänzungen zusätzlich zum gemeinsamen Menü.
- Die BB-Einstufung von WUE hebt die vorhandene Simulationsbedingung nicht auf.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Der Markdown-Katalog MUSS alle im untersuchten Bestand vorhandenen Menüeinträge einschließlich Trennlinien und dynamischem Elementnamen abbilden.
- **FR-002**: Die Spalten MÜSSEN in der Reihenfolge Elementtyp, Index, Befehlskürzel, Qualifikation (BB/SB), Beschreibung stehen.
- **FR-003**: Index und Beschriftung MÜSSEN dem Bestand entsprechen; Reihenfolge und Vererbung MÜSSEN eindeutig rekonstruierbar sein.
- **FR-004**: Beschreibungen MÜSSEN vorhandene Kommentare der Einfügestellen unverändert übernehmen; fehlende Kommentare MÜSSEN als `—` erkennbar bleiben.
- **FR-005**: Alle Zeilen MÜSSEN vorläufig BB tragen. BB MUSS als Bedienbefehl und SB als Simulationsbefehl erklärt sein. Daraus entsteht in diesem Auftrag keine Änderung des Programmverhaltens.

### Key Entities

- **Menüeintrag**: Elementtyp, bestehender Index, angezeigte Beschriftung, vorläufige Qualifikation und gegebenenfalls Kommentar.
- **Qualifikation**: Fachliche Einordnung als Bedienbefehl (BB) oder Simulationsbefehl (SB); zunächst einheitlich BB.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100 % der Einträge aller sechs untersuchten Listen sind einschließlich Reihenfolge und Vererbung im Katalog abgedeckt.
- **SC-002**: 100 % der Tabellenzeilen tragen BB in der geforderten Spaltenposition.
- **SC-003**: 100 % der vorhandenen Kommentare an Einfügestellen sind wortgleich übernommen; keine fehlende Beschreibung wird erfunden.
- **SC-004**: Der Katalog ist über die Projektdokumentationsübersicht und die Projektanweisungen erreichbar.

## Assumptions

- „Index“ meint die bestehende Befehlskennung, nicht die Menüposition.
- Gemeinsame Einträge werden einmal mit expliziter Vererbungsregel dokumentiert.
- Der Auftrag umfasst Dokumentation; eine spätere BB/SB-Verhaltensdefinition benötigt einen eigenen Auftrag.

## Verifikation

Der Katalog wurde automatisiert gegen die sechs Bestandslisten auf Anzahl,
Reihenfolge, Indizes, Beschriftungen, Kommentare und BB-Einstufung abgeglichen.
Relative Dokumentlinks und die Formatierung der fünf Tabellenspalten wurden geprüft.
Builds und Laufzeittests wurden für diese reine Dokumentationsänderung nicht ausgeführt.
Eine manuelle UI-Abnahme ist für den Dokumentationsumfang nicht erforderlich;
das spätere Verhalten von BB/SB ist weder umgesetzt noch geprüft.
