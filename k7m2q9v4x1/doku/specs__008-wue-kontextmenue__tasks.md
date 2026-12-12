---

description: "Task list for WUE and directed WUS in the switch context menu"
---

# Tasks: WUE im Weichen-Kontextmenü

**Input**: Design documents from `/specs/008-wue-kontextmenue/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/wue-wus-menu.md, quickstart.md

**Tests**: Required by the specification and quickstart; test tasks precede implementation.

**Organization**: Tasks are grouped by user story for independent implementation and verification.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Die [Projektanweisungen](../../AGENTS.md), der [Dokumentationskatalog](../../.agents/index.md)
und die in [spec.md](spec.md) und [plan.md](plan.md) referenzierten Quellen wurden
berücksichtigt. Originaldokumente unter `.agents/` bleiben unverändert.

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001, BEST-002 | T008-T009; vorhandene Menüerzeugung in `lupe/lupeweiche.cpp` | T004; Reihenfolge `WUS`, `WUE`, `AWU` |
| FR-002, FR-004, BEST-003, BEST-004 | T006-T011; vorhandenes `Weiche::setUmstellsperre()` | T005, T013; gerichtete WUE/WUS-Wirkung und Fachguards |
| FR-003, FR-005, FR-006, BEST-001, BEST-002 | T007-T009, T014-T016 | T012-T013; Nicht-Weichen und Nicht-Simulation unverändert |
| FR-007 bis FR-009 | T006-T011; bestehender M105-Callback aus Feature 007 | T005, T013; exakte Diagnose, unveränderter Zustand, keine M105 bei Abweisung |
| SC-001 bis SC-006 | Story-Implementierungen | T004-T005, T012-T014, T017-T019 |

## Format: `- [ ] [ID] [P?] [Story?] Description`

- **[P]**: Parallel ausführbar in anderen Dateien ohne Abhängigkeit von noch offenen Aufgaben.
- **[Story]**: User-Story-Zuordnung nur in Story-Phasen.
- Alle Dateipfade beziehen sich auf das Projektverzeichnis.

## Phase 1: Setup

**Purpose**: Bestehenden Menü-, Modell- und Testpfad vor der Änderung sichern.

- [X] T001 Verify the current `WUS` menu toggle, command IDs and LupeForm menu dispatch in `lupe/lupeweiche.cpp` and `lupeform.cpp`.
- [X] T002 Verify the existing `Weiche::setUmstellsperre()` success/rejection behavior and M105 callback transition in `estw/weiche.cpp`, `estw/weiche.h` and `mqttweichenadapter.h`.
- [X] T003 [P] Record the baseline build and focused CTest commands for `weiche_melder` and `mqtt` in `specs/008-wue-kontextmenue/quickstart.md`.

---

## Phase 2: Foundational

**Purpose**: Simulationsmodus und Diagnoseweg für die Weichenansicht verfügbar machen.

**CRITICAL**: Keine User Story beginnt, bevor Initialisierung, Diagnose und Bestandsschutz trennbar sind.

- [X] T004 Add simulation-menu baseline tests for the existing `WUS`/`AWU` order and command behavior in `tests/weiche_melder_tests.cpp`.
- [X] T005 Add a failing diagnosis baseline test capturing exact local command messages and lock-change callbacks in `tests/weiche_melder_tests.cpp`.
- [X] T006 Extend `LupeWeicheInitData` with simulation-mode state, citing `data-model.md` (`LupeWeiche.Simulationsbedienung`) and its optional diagnosis callback, citing `data-model.md` (`LupeWeiche.Diagnose-Callback`) in `lupe/lupeweiche.h`.
- [X] T007 Preserve the existing non-simulation WUS toggle path in `lupe/lupeweiche.cpp` and reserve a distinct command ID for WUE.

**Checkpoint**: Simulationsbedienung und Diagnose können separat konfiguriert werden; Nicht-Simulation bleibt identifizierbar.

---

## Phase 3: User Story 1 - WUE direkt im Weichenmenü auswählen (Priority: P1) 🎯 MVP

**Goal**: WUE steht unter WUS und beide lokalen Befehle arbeiten gerichtet mit exakter Abweisung.

**Independent Test**: Eine simulierte Weiche zeigt WUS/WUE/AWU in dieser Reihenfolge; erfolgreiche Zieländerungen wirken, bereits erreichte oder fachlich abgelehnte Ziele bleiben unverändert und erzeugen exakt eine Diagnose ohne M105.

### Tests for User Story 1

- [X] T008 [US1] Test `WUS`, `WUE`, `AWU` menu order and WUE visibility only for simulation-mode `LupeWeiche` in `tests/weiche_melder_tests.cpp`, citing `data-model.md` (`LupeWeiche.WUE-Befehl`).
- [X] T009 [US1] Test successful directed WUE/WUS transitions, idempotent-target rejection, exact element-name diagnosis and zero diagnostics on success in `tests/weiche_melder_tests.cpp`, citing `data-model.md` (`Weiche.umstellsperre`).
- [X] T010 [US1] Test WUE running-motor rejection and WUS existing guard rejection with unchanged state, exactly one diagnosis and zero lock callbacks in `tests/weiche_melder_tests.cpp`.
- [X] T011 [US1] Test that successful local WUE/WUS produce only the existing M105 transitions and rejected commands produce none in `tests/weiche_melder_tests.cpp`, citing `data-model.md` (`M105.vorhandener Zustandswechsel-Callback`).

### Implementation for User Story 1

- [X] T012 [US1] Add `WUE` immediately after `WUS` in the simulation-only menu and keep `AWU` and subsequent command IDs stable in `lupe/lupeweiche.cpp`.
- [X] T013 [US1] Implement a shared directed local WUE/WUS execution helper that rejects an already reached target, calls `Weiche::setUmstellsperre()` otherwise, and emits the exact `<Elementname>,Befehl,abgewiesen` diagnosis from `data-model.md` (`LupeWeiche.Elementname`) in `lupe/lupeweiche.cpp`.
- [X] T014 [US1] Route command ID 11 to directed WUS and the new WUE command ID to directed WUE only in simulation mode in `lupe/lupeweiche.cpp`.
- [X] T015 [US1] Bind the simulation diagnosis callback to the existing `LupeForm::showSimulationMessage()` path while constructing simulated Weichen in `lupeform.cpp`.

**Checkpoint**: User Story 1 ist unabhängig nutzbar; Menü, gerichtete Zielzustände und exakte Abweisung sind vollständig geprüft.

---

## Phase 4: User Story 2 - Bestehende Weichenbedienung beibehalten (Priority: P2)

**Goal**: Nicht-Simulationsmodi, Nicht-Weichen und alle übrigen Weichenbefehle bleiben unverändert.

**Independent Test**: Eine Nicht-Simulations-Weiche zeigt kein WUE und behält den bisherigen WUS-Toggle; Nicht-Weichen bleiben ohne WUE; WU/AWU und nachfolgende Kommandos funktionieren wie zuvor.

### Tests for User Story 2

- [X] T016 [P] [US2] Add a regression test for non-simulation WUS toggle compatibility and absence of WUE in `tests/weiche_melder_tests.cpp`.
- [X] T017 [P] [US2] Add a regression assertion that a non-switch `LupeElement` menu contains no WUE and retains existing commands in `tests/mqtt_marking_tests.cpp`.

### Implementation for User Story 2

- [X] T018 [US2] Gate WUE visibility and directed WUE/WUS behavior on `LupeWeiche.Simulationsbedienung` while preserving the existing fallback WUS toggle in `lupe/lupeweiche.cpp`.
- [X] T019 [US2] Set the simulation-mode initialization flag and diagnosis callback only for actual simulation-created Weichen without changing edit or route-edit construction in `lupeform.cpp`.

**Checkpoint**: User Story 2 schützt alle übrigen Modi und Elementtypen; User Story 1 bleibt wirksam.

---

## Phase 5: Integration & Polish

**Purpose**: Vollständige Regression, Dokumentation und manuelle Abnahmegrenze festhalten.

- [X] T020 [P] Update the Feature 008 project overview entries in `AGENTS.md` and `.agents/index.md` with links to the completed design artifacts.
- [X] T021 Run `cmake --build build`, document the result and any build warnings in `specs/008-wue-kontextmenue/quickstart.md`.
- [X] T022 Run `ctest --test-dir build -R '^(weiche_melder|mqtt)$' --output-on-failure` and record passed/failed counts in `specs/008-wue-kontextmenue/quickstart.md`.
- [X] T023 Perform the automated quickstart scenarios and distinguish remaining manual Win32 menu and Commandline acceptance in `specs/008-wue-kontextmenue/quickstart.md`.
- [X] T024 Run `git diff --check` and review changed C++ files for C++20, RAII, right-const and trailing-return rules.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup**: T001-T003 haben keine Abhängigkeiten.
- **Foundational**: T004-T007 hängen von Setup ab und blockieren beide Stories.
- **User Story 1**: T008-T011 hängen von der Testkonfiguration aus T006-T007 ab; T012-T015 setzen die Tests um.
- **User Story 2**: Hängt von der Foundation ab und verwendet dieselben Initialisierungsfelder; T016/T017 können parallel in verschiedenen Testdateien laufen.
- **Polish**: Hängt von beiden Stories ab.

### User Story Order

1. **US1**: Lokales WUE, gerichtetes WUS und exakte Abweisung.
2. **US2**: Bestandsschutz für Nicht-Simulation und Nicht-Weichen.

### Parallel Opportunities

- T003 und die Quelluntersuchungen T001/T002 können parallel laufen.
- T016 in `tests/weiche_melder_tests.cpp` und T017 in `tests/mqtt_marking_tests.cpp` können parallel bearbeitet werden.
- T020 kann parallel zur Abschlussvalidierung bearbeitet werden.

## Parallel Example: User Story 2

```text
Task: "Regression for non-simulation WUS and hidden WUE in tests/weiche_melder_tests.cpp"
Task: "Non-switch menu regression in tests/mqtt_marking_tests.cpp"
```

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 und Foundation abschließen.
2. Tests T008-T011 ergänzen und fehlschlagen lassen.
3. WUE-Menü, gerichtete WUE/WUS-Ausführung und Diagnose T012-T015 umsetzen.
4. `weiche_melder` prüfen; erst danach Bestandsschutz ergänzen.

### Incremental Delivery

1. Foundation trennt Simulationskonfiguration und Diagnose.
2. US1 liefert sichtbares WUE und die exakten WUE/WUS-Abweisungen.
3. US2 sichert Nicht-Simulation, Nicht-Weichen und bestehende Befehle.
4. Polish führt Build, Regressionen, Dokumentation und offene manuelle UI-Abnahme zusammen.

## Notes

- K5/MQTT bleiben idempotent; die neue Abweisung gilt nur für lokale Menübedienung.
- Eine Diagnose wird genau einmal ausgegeben; erfolgreiche Änderungen erzeugen sie nicht.
- Abgewiesene WUE/WUS dürfen keine M105 auslösen.
- `WUE` erscheint ausschließlich im Simulations-Kontextmenü einer Weiche.
