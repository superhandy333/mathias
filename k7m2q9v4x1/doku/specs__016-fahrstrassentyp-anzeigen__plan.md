# Implementation Plan: Fahrstraßentyp in der Liste anzeigen

**Branch**: `master` (Spec-Kit-Auswahl: `016-fahrstrassentyp-anzeigen`) | **Date**: 2026-12-20 | **Spec**: [spec.md](spec.md)

**Input**: `specs/016-fahrstrassentyp-anzeigen/spec.md`

Das Setup meldet den Featurepfad als Branchbezeichner. `git branch --show-current` bestätigt weiterhin `master`; `.specify/feature.json` ist maßgeblich.

## Summary

Die bestehende zentrale Fahrstraßen-Listenkonvertierung erhält zwischen `FS-ID` und `Bezeichnung` eine reine Anzeigespalte `Typ`. Die Darstellung leitet `TypId = 1` als `Rangier` und `TypId = 2` als `Zug` ab. `RowID`, Zellwerte der Bestandsdaten, Detailbearbeitung, Filter, Sortierung und Persistenz bleiben unverändert. Da globale und projektspezifische Fahrstraßenlisten denselben Konvertierungspfad verwenden, wird die Erweiterung genau einmal am gemeinsamen Aufbau umgesetzt.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Gelesen wurden [AGENTS.md](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md), [Fahrstrassendaten](../../.agents/datenstrukturen.md#fahrstrassen), [Validierungsregeln](../../.agents/rules_isvalid_estwdata.md#in-fahrstrassen) und [Detailbearbeitung](../../.agents/DETAILBEARBEITUNG.md#bearbeitbare-felder). Als Iststand wurden die zentrale [Listenkonvertierung](../../converts.cpp), ihr Aufruf in [datensatzdetails.cpp](../../datensatzdetails.cpp) und die globalen/projektspezifischen [Dialogaufrufe](../../main.cpp) geprüft.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001, FR-003; BEST-003 | `convert_fahrstrassen_to_listviewdata` erhält Header und Zellenwert an Index nach `FS-ID`; keine Struktur der übrigen Dialoge ändern. | Konvertierungstest prüft exakte Headerreihenfolge und vollständige Zellanzahl. |
| FR-002, FR-005; BEST-001 | Anzeige aus validem `Fahrstrasse.TypId` über den vorhandenen `FahrstrassenTypId`-Katalog ableiten: 1 `Rangier`, 2 `Zug`; kein dritter oder numerischer Fallback. | Rangier- und Zugzeilen; ungültiger Wert durch vorhandene Validierungs-/Fehlerbehandlung, nicht als erfundene Beschriftung. |
| FR-004, FR-006; BEST-002, BEST-003 | Nur `ListViewData` wird erweitert; `RowID = fs.Id`, Doppelklick, `detailProperties`, Persistenz und Editor bleiben unverändert. | Bestehende Detail-/MRDB-Fahrstraßenregression und gezielte RowID-Zuordnung prüfen. |
| FR-007; BEST-003 | Gemeinsamer `detailListData`-Pfad sorgt automatisch für globale und projektspezifische Liste; kein eigener Projektfilter-/UI-Pfad. | Beide Listenkontexte mit identischer Typanzeige und unveränderter Projektfilterung testen. |
| Spezifikationsgrenze „nur Anzeige“ | Keine Änderung an Datenmodell, Datenquellen, Detail-PropertyGrid oder Schreibpfaden. | Diff- und Buildprüfung; bestehende Validierungs- und Detailtests. |

## Technical Context

**Language/Version**: C++20; vorhandenes target-basiertes CMake.

**Primary Dependencies**: Standardbibliothek, vorhandene `ListViewData`/`ListViewRow`, bestehender Datensatzdialog und Detailpfad. Keine neue Bibliothek.

**Storage**: Keine Änderung. `Fahrstrasse.TypId` wird ausschließlich gelesen; CSV, MariaDB, mrdb und Projektmodelle bleiben unverändert.

**Testing**: Direkte Konvertierungsregression in vorhandenen Detail-/MRDB-Testzielen oder fokussierter neuer Test im bestehenden CTest-Aufbau; bestehende Detailbearbeitung, Filterung und Persistenz mit `mrdb_fahrstrassen` prüfen.

**Target Platform**: Windows-Desktop, vorhandene Win32 ListView.

**Project Type**: Bestehende monolithische C++20-Desktopanwendung.

**Performance Goals**: Konstante Zusatzarbeit je Listenzeile; keine zusätzliche Datenbankabfrage oder Mehrfachkonvertierung.

**Constraints**: Keine Schreiboperation aus der neuen Spalte. `RowID` bleibt Fahrstraßen-ID. Spaltenposition exakt. Spaltenbreite muss `Rangier` vollständig anzeigen.

**Scale/Scope**: Eine zusätzliche Headerzelle und eine zusätzliche Zeilenzelle pro Fahrstraße. Keine Änderung an Fahrstraßenelementen, Editor oder Fahrstraßenlogik.

## Constitution Check

*GATE vor Phase 0 und nach Phase 1 geprüft.*

| Prinzip | Vor Phase 0 | Nach Phase 1 |
| --- | --- | --- |
| I – verbindliche Quellen | PASS: Datenmodell, Validierung, Dokumentation und Ist-Code gelesen. | PASS: Keine fachlich offene Frage; Typkatalog eindeutig. |
| II – Bestandserhaltung | PASS: Änderung ist reine Anzeige. | PASS: Gemeinsamer Konverter wird ergänzt; `RowID`, Details und Persistenz bleiben unverändert. |
| III – C++20/RAII | PASS: vorhandene Wertobjekte genügen. | PASS: Kleine C++-Wertableitung; keine Ressourcen oder neuen Besitzformen. |
| IV – Architektur/Datenverträge | PASS: ListView-Aufbau ist bereits zentralisiert. | PASS: Keine Datenquelle, Schema oder Detail-PropertyGrid wird geändert. |
| V – Verifikation | PASS: automatisierte Prüfungen und Agenten-Build sind geplant. | PASS: Quickstart prüft Konvertierung, RowID und Bestandsregressionen. |

Keine unbegründete Gate-Verletzung.

## Project Structure

### Documentation (this feature)

```text
specs/016-fahrstrassentyp-anzeigen/
├── plan.md
├── spec.md
├── checklists/requirements.md
├── research.md
├── data-model.md
├── contracts/route-list-row.md
└── quickstart.md
```

`tasks.md` wird erst durch `$speckit-tasks` erzeugt.

### Source Code (repository root)

```text
converts.cpp                  # Fahrstraßen-Header und Zeilenwert ergänzen
converts.h                    # vorhandene Signatur bleibt voraussichtlich unverändert
datensatzdetails.cpp          # gemeinsamer Konsument; nur Verifikation
main.cpp                     # globale/projektspezifische Aufrufe; nur Verifikation
tests/detail_tests.cpp        # Listen-/RowID-/Detailregressionen ergänzen
tests/fahrstrassen_tests.cpp  # vorhandene MRDB-/Editorregression verifizieren
CMakeLists.txt                # vorhandene Testziele wiederverwenden
.agents/DETAILBEARBEITUNG.md oder .agents/index.md
                              # Dokumentation der neuen Spalte bei Bedarf
```

**Structure Decision**: Bestehende zentrale ListView-Konvertierung weiterverwenden. Keine neue Komponente, kein Datenmodellwechsel, kein paralleler Aufrufpfad.

## Phase 0: Untersuchung

[research.md](research.md) dokumentiert Typkatalog, gemeinsame Aufrufer, `RowID`, vorhandene Breiten-/Aktualisierungsregeln und die Entscheidung, keinen Fallbacktext für ungültige Daten einzuführen.

## Phase 1: Entwurf

[data-model.md](data-model.md) beschreibt abgeleiteten Typtext und Zellenreihenfolge. [UI-Vertrag](contracts/route-list-row.md) legt Headerposition und Wertabbildung fest. [quickstart.md](quickstart.md) enthält Build, fokussierte Tests und manuelle Dialogprüfung. Die Constitution-Gates sind nach diesem Entwurf erneut bestanden.

## Complexity Tracking

Keine Constitution-Verletzung. Ein direkter Zusatz im vorhandenen Konverter ist kleiner und konsistenter als ein zweiter Dialogpfad oder gespeicherter Anzeigewert.
