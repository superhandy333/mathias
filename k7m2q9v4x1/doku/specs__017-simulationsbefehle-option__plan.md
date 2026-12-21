# Implementation Plan: Simulationsbefehle sichtbar steuern

**Branch**: `master` (Spec-Kit-Auswahl: `017-simulationsbefehle-option`) | **Date**: 2026-12-20 | **Spec**: [spec.md](spec.md)

**Input**: `specs/017-simulationsbefehle-option/spec.md`

Das Setup meldet den Featurepfad als Branchbezeichner. `git branch --show-current` bestätigt weiterhin `master`; `.specify/feature.json` ist maßgeblich.

## Summary

Das Simulationsfenster erhält im vorhandenen Menü `Ansicht` eine anhakbare Option `Simulationsbefehle`. Ihr Zustand steuert die Sichtbarkeit ausschließlich der im Katalog als SB festgelegten Kontextmenüeinträge. Die BB-Einträge bleiben unverändert. Die optionale Qualifikation wird den bestehenden `LupeMenuItem`-Werten projektintern hinzugefügt und beim Erzeugen eines Popups gefiltert. Eine projektbezogene KVS-Option mit Standard `false` wird zusammen mit den vorhandenen View-Optionen geladen und gespeichert.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Gelesen wurden [AGENTS.md](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md), [Menükatalog](../../.agents/kontextmenues.md#menükatalog), [Feature 014](../014-element-kontextmenues/spec.md), [Menü Ansicht](../../.agents/lupeform.md#menü-ansicht-in-lupeform) und [View-Speicherung](../../.agents/lupeform.md#speicherung-der-view-optionen). Der Widerspruch zur früheren pauschalen BB-Aussage ist durch die Benutzerentscheidung zugunsten der konkreten SB-Tabellenzellen geklärt.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001, FR-006; BEST-001 | Neuer anhakbarer Eintrag `Simulationsbefehle` im bestehenden `Ansicht`-Menü. | Menüprüfung und Umschaltprüfung in vorhandenen Lupe-/UI-Testpfaden. |
| FR-002 bis FR-004; BEST-003 | `LupeMenuItem` erhält eine projektinterne Qualifikation. Die im Katalog genannte SB-Menge wird an ihren bestehenden Erzeugungsstellen markiert. `ShowContextMenu` filtert ausschließlich diese Einträge. | Vollständiger SB/BB-Matrixtest je Elementtyp; Reihenfolge und Trennlinien prüfen. |
| FR-005; BEST-001 | Filter erfolgt bei jedem Aufruf von `ShowContextMenu` anhand des aktuellen Checkboxzustands. Keine gespeicherten Menülisten oder Elementzustandsänderungen. | Umschalten zwischen zwei Kontextmenüöffnungen im Test beziehungsweise manueller UI-Abnahme. |
| FR-007, FR-008; BEST-002 | Eigener projektbezogener KVS-Schlüssel analog `frame_visible`; Default `false`; Laden nach Elementinitialisierung, Speichern beim Optionsklick und Fensterabschluss. | Zwei-Projekt-Persistenztest sowie Neustart/Default-Prüfung. |
| FR-009; BEST-003 | Katalogqualifikation bleibt Quelle; keine automatische Neuzuordnung nach Caption oder Wirkung. | Matrixvergleich mit [.agents/kontextmenues.md](../../.agents/kontextmenues.md#menükatalog). |

## Technical Context

**Language/Version**: C++20; vorhandenes target-basiertes CMake.

**Primary Dependencies**: Vorhandene Win32-Menü-/Contextmenu-APIs, bestehende `LupeMenuItem`-Werte und KVS-View-Optionen. Keine neue Bibliothek oder Persistenz.

**Storage**: Eigener boolescher KVS-Wert pro Projekt, analog zu bestehenden `estw3_lupe_project_<id>_*`-Schlüsseln. Kein Datenbank- oder Projektmodellfeld.

**Testing**: Bestehende CAD-/Lupe-Regressionen für Menülisten (`weiche_melder_tests`, vorhandene Markierungstests) erweitern; projektbezogene KVS-/View-Logik in vorhandenen Form-/MRDB-Testzielen oder fokussiertem Lupe-Test prüfen. Manuelle UI-Sichtprüfung bleibt erforderlich.

**Target Platform**: Windows-Desktop mit Win32 Popup-Menüs und KVS.

**Project Type**: Bestehende monolithische C++20-Desktopanwendung.

**Performance Goals**: Lineare Filterung beim bereits vorhandenen Kontextmenüaufbau; keine zusätzliche Persistenz- oder Netzwerkoperation.

**Constraints**: Standard false. Nur Simulationsmodus erhält die Option. Bereits geöffnete Kontextmenüs werden nicht nachträglich verändert. Keine Zustandswirkung durch das Filtermenü. Trennlinien müssen nach Filterung keine unbrauchbaren Leerblöcke erzeugen.

**Scale/Scope**: 35 explizit SB-markierte Einträge gemäß Katalogaktualisierung 2026-12-21: `Reset`; zehn Weichen-SB; 19 Signal-SB; drei Blindziel-SB; zwei Auflöseelement-SB. Keine Änderung an Ausführungscallbacks, CommandIDs oder BB-Befehlen.

## Constitution Check

*GATE vor Phase 0 und nach Phase 1 geprüft.*

| Prinzip | Vor Phase 0 | Nach Phase 1 |
| --- | --- | --- |
| I – verbindliche Quellen | PASS: Katalog, Feature 014 und Konfliktentscheidung gelesen. | PASS: Maßgebliche SB-Menge explizit aus der Katalogtabelle abgeleitet. |
| II – Bestandserhaltung | PASS: Option und Filter eng begrenzt. | PASS: CommandIDs, Ausführung, BB-Befehle und Datenverträge bleiben erhalten. |
| III – C++20/RAII | PASS: bestehende Wertobjekte genügen. | PASS: additive Qualifikation und keine neue Ressourcenarchitektur. |
| IV – Architektur/Datenverträge | PASS: View-/KVS-/UI-Pfade bereits vorhanden. | PASS: Kein Datenbankschema; Filter in `LupeForm`, Qualifikation in `LupeMenuItem`. |
| V – Verifikation | PASS: Tests, Build und manuelle Abnahme vorgesehen. | PASS: Quickstart trennt vollständige SB-Matrix und manuelle Menü-/Persistenzprüfung. |

Keine unbegründete Gate-Verletzung.

## Project Structure

### Documentation (this feature)

```text
specs/017-simulationsbefehle-option/
├── plan.md
├── spec.md
├── checklists/requirements.md
├── research.md
├── data-model.md
├── contracts/simulation-command-visibility.md
└── quickstart.md
```

`tasks.md` wird erst durch `$speckit-tasks` erzeugt.

### Source Code (repository root)

```text
lupe/lupeelement.h             # optionale MenuItem-Qualifikation
lupe/lupeelement.cpp           # Reset (SB) markieren
lupe/lupeweiche.cpp            # Weichen-SB-Einträge markieren
lupe/lupesignal.cpp            # HSV-, BEAA-/BEAB-/BEAF-, FUEM- und ZIF-SB markieren
lupe/lupeblind.cpp             # ZIF-SB markieren
lupe/lupeaufloese.cpp          # AUF-SB markieren
lupeform.h/.cpp                # Ansichtseintrag, KVS und Popupfilter
tests/weiche_melder_tests.cpp  # vorhandene Weichenmenütests erweitern
tests/mqtt_marking_tests.cpp   # Signal-/Allgemeinmenütests verifizieren
tests/detail_tests.cpp oder vorhandener Lupe-Test
                               # projektbezogene View-Persistenz prüfen
.agents/kontextmenues.md
.agents/lupeform.md
.agents/index.md
AGENTS.md
```

**Structure Decision**: Keine neue Menükomponente. Qualifikation wird am bestehenden `LupeMenuItem` gehalten; `LupeForm::ShowContextMenu` bleibt die einzige Filterstelle. Trennlinien bleiben Bestandteil der Listen und werden beim Herausfiltern angrenzender SB-Blöcke auf verständliche, nicht doppelte Darstellung normalisiert.

## Phase 0: Forschung

[research.md](research.md) dokumentiert die geklärte SB-Menge, den Stand der bestehenden Ansichtsspeicherung, die Popup-Aufbaufolge, CommandID-Kollisionen zwischen Elementtypen, Trennlinienbehandlung und Teststrategie.

## Phase 1: Entwurf

[data-model.md](data-model.md) definiert Sichtoption, Qualifikation und Filterergebnis. [UI-Vertrag](contracts/simulation-command-visibility.md) legt die Ein-/Ausblendeverträge je Elementtyp fest. [quickstart.md](quickstart.md) enthält Build, fokussierte CTests, KVS-Szenarien und manuelle Kontextmenüabnahme. Die Constitution-Gates sind nach Entwurf erneut bestanden.

## Complexity Tracking

Keine Constitution-Verletzung. Die SB-Kennzeichnung im bestehenden Menüwert ist geringer als eine parallele Caption-/CommandID-Tabelle in `LupeForm`, vermeidet textbasierte Filter und erhält die Bestandsmenüs als einzige Inventarquelle.
