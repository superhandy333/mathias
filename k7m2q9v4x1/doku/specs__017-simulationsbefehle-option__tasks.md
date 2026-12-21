# Tasks: Simulationsbefehle sichtbar steuern

**Input**: Design documents from `/specs/017-simulationsbefehle-option/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/simulation-command-visibility.md](contracts/simulation-command-visibility.md), [quickstart.md](quickstart.md)

**Tests**: Required by the specification and quickstart; menu matrix, separator and persistence tests precede implementation.

**Organization**: Three independently testable user stories.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Gelesen wurden [AGENTS.md](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Menükatalog](../../.agents/kontextmenues.md#menükatalog), [Feature 014](../014-element-kontextmenues/spec.md), [Menü Ansicht](../../.agents/lupeform.md#menü-ansicht-in-lupeform) und [View-Speicherung](../../.agents/lupeform.md#speicherung-der-view-optionen).

| Anforderung / Bestandsregel | Umsetzungsaufgaben | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001, FR-006; BEST-001 | T008–T010 | T007, T020; Ansichtseintrag und sofortiger Popupfilter |
| FR-002 bis FR-004; BEST-003 | T004–T006, T011–T014 | T002–T003, T007–T010; exakte SB-Menge, BB-Menge und Separatoren |
| FR-005; BEST-001 | T014–T015 | T010, T016; nächstes Popup reagiert sofort |
| FR-007, FR-008; BEST-002 | T017–T019 | T016–T019; Default false und projektbezogene Persistenz |
| FR-009; BEST-003 | T004–T006, T020–T021 | Katalogmatrix bleibt dokumentierte Quelle |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel.
- **[Story]**: Required in user story phases.
- Exact repository paths are included.

## Phase 1: Setup (Baseline)

**Purpose**: Capture current menu and test baselines.

- [X] T001 Review current menu lists and `ShowContextMenu` filtering point in `lupe/lupeelement.cpp`, `lupe/lupeweiche.cpp`, `lupe/lupesignal.cpp` and `lupeform.cpp`
- [X] T002 [P] Record existing `weiche_melder` and `mqtt_markierung` baselines in `specs/017-simulationsbefehle-option/quickstart.md`
- [X] T003 [P] Identify the smallest test path for BB/SB matrices, separators and view-option persistence in `tests/weiche_melder_tests.cpp`, `tests/mqtt_marking_tests.cpp` and existing Form tests

---

## Phase 2: Foundational (Menu Qualification and Filtering)

**Purpose**: Add qualification metadata and a testable separator-normalizing filter.

**⚠️ CRITICAL**: No story implementation starts before this phase is complete.

- [X] T004 Add project-internal qualification metadata to `LupeMenuItem` in `lupe/lupeelement.h` for [data-model.md#kontextmenübefehl](data-model.md#kontextmenübefehl): `Kontextmenübefehl.Caption`, `.CommandID`, `.qualification` and `.visible`
- [X] T005 Mark the exact SB entries from [data-model.md#verbindliche-sb-menge](data-model.md#verbindliche-sb-menge) in `lupe/lupeelement.cpp`, `lupe/lupeweiche.cpp` and `lupe/lupesignal.cpp`
- [X] T006 Implement one testable menu-filter result that removes SB entries and normalizes leading, double and trailing separators without changing BB entries in `lupeform.cpp` or a project-internal helper file

**Checkpoint**: Menu values carry BB/SB qualification and can be filtered consistently.

---

## Phase 3: User Story 1 - Simulationsbefehle gezielt ausblenden (Priority: P1) 🎯 MVP

**Goal**: Default/off state hides all qualified SB entries while preserving BB menus.

**Independent Test**: Filter each element menu with option false and compare against the exact SB matrix.

### Tests for User Story 1

- [X] T007 [P] [US1] Add full element-type SB/BB matrix tests for option false in `tests/weiche_melder_tests.cpp` and `tests/mqtt_marking_tests.cpp`
- [X] T008 [P] [US1] Add separator normalization tests for leading, consecutive and trailing separators in `tests/weiche_melder_tests.cpp`
- [X] T009 [P] [US1] Assert no non-catalog SB inference occurs and all non-listed entries remain visible in `tests/weiche_melder_tests.cpp`

### Implementation for User Story 1

- [X] T010 [US1] Create the `Simulationsbefehle` view option in the `Ansicht` menu and default it to unchecked in `lupeform.cpp`
- [X] T011 [US1] Apply the qualified menu filter when building each popup in `LupeForm::ShowContextMenu` in `lupeform.cpp`
- [X] T012 [US1] Preserve command captions, IDs, order and existing execution while filtering only display values in `lupeform.cpp`

**Checkpoint**: With the option off, no qualified SB entry is visible and all BB behavior remains intact.

---

## Phase 4: User Story 2 - Simulationsbefehle gezielt anzeigen (Priority: P1)

**Goal**: Enabling the option restores all valid SB entries immediately without inventing entries.

**Independent Test**: Filter with option true and verify exact catalog parity plus immediate next-popup behavior.

### Tests for User Story 2

- [X] T013 [P] [US2] Add exact option-true SB matrix and order tests in `tests/weiche_melder_tests.cpp` and `tests/mqtt_marking_tests.cpp`
- [X] T014 [P] [US2] Add a toggle test proving the next popup sees the new state without changing element/menu state in `tests/weiche_melder_tests.cpp`
- [X] T015 [P] [US2] Assert SB entries remain absent from element types that never had them in `tests/weiche_melder_tests.cpp` and `tests/mqtt_marking_tests.cpp`

### Implementation for User Story 2

- [X] T016 [US2] Read the current menu checkbox state at each popup build and bypass filtering only when it is true in `lupeform.cpp`
- [X] T017 [US2] Save the option immediately on toggle using the existing view-option save path in `lupeform.cpp`

**Checkpoint**: Enabled state restores exactly the existing SB menu inventory at the next popup.

---

## Phase 5: User Story 3 - Einstellung wiederherstellen (Priority: P2)

**Goal**: Store and restore the option per project with default false.

**Independent Test**: Set different values for two project IDs, save/load and verify isolation and default.

### Tests for User Story 3

- [X] T018 [P] [US3] Add `simulation_commands_visible` default/load/save tests for one project in `tests/detail_tests.cpp`
- [X] T019 [P] [US3] Add two-project isolation and reopen tests in `tests/detail_tests.cpp` for [data-model.md#sichtoption-simulationsbefehle](data-model.md#sichtoption-simulationsbefehle): `Sichtoption Simulationsbefehle.enabled`, `.projectId`, `.storageKey` and `.menuId`

### Implementation for User Story 3

- [X] T020 [US3] Load the canonical `Sichtoption Simulationsbefehle.enabled/projectId/storageKey` with default false in `lupeform.cpp`
- [X] T021 [US3] Save the canonical `Sichtoption Simulationsbefehle.enabled/storageKey` project-locally in `LupeForm::saveViewOptions` in `lupeform.cpp`
- [X] T022 [US3] Restore the menu checkbox and filtered popup behavior together during `loadViewOptions` in `lupeform.cpp`

**Checkpoint**: Each project independently restores its saved/default option.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, full verification and final reporting.

- [X] T023 [P] Update [.agents/kontextmenues.md](../../.agents/kontextmenues.md) to clarify that table `SB` cells are runtime-effective for the new option
- [X] T024 [P] Update [.agents/lupeform.md](../../.agents/lupeform.md) with menu position, default false and project persistence
- [X] T025 [P] Add Feature 017 to `.agents/index.md` and `AGENTS.md`
- [X] T026 Build application and test targets per `specs/017-simulationsbefehle-option/quickstart.md`
- [X] T027 Run focused CTests and record actual results in `specs/017-simulationsbefehle-option/quickstart.md`
- [X] T028 Record manual popup, separator, toggle and two-project reopen acceptance separately in `specs/017-simulationsbefehle-option/quickstart.md`
- [X] T029 Review the final diff against FR-001–FR-009, BEST-001–BEST-003 and the Constitution in `specs/017-simulationsbefehle-option/spec.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on T001–T003 and blocks stories.
- **US1 (Phase 3)**: Depends on T004–T006.
- **US2 (Phase 4)**: Depends on US1 so the filter and menu option exist.
- **US3 (Phase 5)**: Depends on the option being created; can integrate after US2.
- **Polish (Phase 6)**: Depends on all stories.

### User Story Dependencies

- **US1**: Suggested MVP; proves safe hide behavior.
- **US2**: Adds explicit show/toggle behavior using the same filter.
- **US3**: Adds persistence over the shared option state.

### Within Each Story

- Menu/filter tests before implementation.
- Filter before toggle/persistence integration.
- No changes to command execution.

## Parallel Opportunities

- T002 and T003 can run in parallel.
- T007–T009 all touch related tests; batch into one coordinated patch.
- T013–T015 touch menu tests; batch where files overlap.
- T018–T019 can be developed in parallel if distinct test files are available.
- T023–T025 touch documentation files and may run in parallel.

## Parallel Example: Foundational Matrix

```text
Task: "T005 mark SB entries in lupe/lupeweiche.cpp"
Task: "T005 mark SB entry in lupe/lupesignal.cpp"
Task: "T005 mark Reset in lupe/lupeelement.cpp"
```

These are different files and can be applied as one parallel batch.

## Implementation Strategy

### MVP First (US1)

1. Complete Setup and Foundation.
2. Implement option with default false and filter.
3. Verify no SB entries appear and all BB entries remain.

### Incremental Delivery

1. Menu qualification and separator filter.
2. US1 hide behavior.
3. US2 show/toggle behavior.
4. US3 project persistence.
5. Documentation, build, CTests and manual UI acceptance.

### Parallel Team Strategy

- Developer A: menu qualification and popup filter.
- Developer B: KVS option and persistence tests.
- Developer C: SB/BB matrix, separators and documentation.

## Notes

- Command IDs remain unchanged.
- Default is false.
- Qualification is explicit, never inferred by Caption or behavior.
- Only SB entries in the existing menu list for that element type can be shown or hidden.


## Katalogaktualisierung 2026-12-21

- [X] T030 [US1] [US2] Aktualisierte Katalogzuordnung in Spezifikation, Datenmodell,
  Planung und UI-Vertrag übernehmen (FR-002–FR-004, FR-009; BEST-003).
- [X] T031 [US1] [US2] 23 zusätzliche SB-Qualifikationen in `lupe/lupesignal.cpp`,
  `lupe/lupeblind.cpp` und `lupe/lupeaufloese.cpp` setzen; IDs, Beschriftungen,
  Bedienausführung und BB-Einträge erhalten (FR-002–FR-005; BEST-001, BEST-003).
- [X] T032 [US1] [US2] Laufzeitregressionen für beide Filterzustände, exakte
  SB-Mengen, BB-Erhalt und Trennlinien in `tests/mqtt_marking_tests.cpp` erweitern;
  Auflöseelement in das bestehende Testziel einbinden (FR-002–FR-005; BEST-003).
- [X] T033 Anwendungsbuild, zwei relevante CTests und vollständigen statischen
  Katalogabgleich ausführen; Ergebnisse getrennt von manueller Abnahme in
  `quickstart.md` dokumentieren (FR-002–FR-005, FR-009; BEST-001, BEST-003).
- [X] T034 Sichtabnahme der aktualisierten Signal-, Blindziel- und Auflösemenüs
  im Simulationsfenster mit beiden Hakenstellungen ausführen (FR-002–FR-006;
  BEST-001, BEST-003).

T034: Sichtprüfung durch den Benutzer am 2026-12-21 mit „Sichtprüfung: OK“ bestätigt;
siehe [Prüfanleitung](quickstart.md#benutzerbestätigte-sichtabnahme-2026-12-21).
