# Tasks: Fahrstraßentyp in der Liste anzeigen

**Input**: Design documents from `/specs/016-fahrstrassentyp-anzeigen/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/route-list-row.md](contracts/route-list-row.md), [quickstart.md](quickstart.md)

**Tests**: Requested by the specification and quickstart; conversion and behavior regressions precede implementation.

**Organization**: Two independently testable user stories.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Gelesen wurden [AGENTS.md](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Datenstrukturen](../../.agents/datenstrukturen.md#fahrstrassen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-fahrstrassen), [Datensatzdetails](../../.agents/DETAILBEARBEITUNG.md#bearbeitbare-felder) und der vorhandene gemeinsame Listenpfad in [converts.cpp](../../converts.cpp) sowie [datensatzdetails.cpp](../../datensatzdetails.cpp).

| Anforderung / Bestandsregel | Umsetzungsaufgaben | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001, FR-003; BEST-003 | T004–T006 | T002–T003, T007–T008; exakte Headerposition und Zellanzahl |
| FR-002, FR-005; BEST-001 | T004–T006 | T002–T003, T009; nur `Rangier`/`Zug`, kein Fallback |
| FR-004, FR-006; BEST-002 | T010–T012 | T009–T011; stabile RowID, Doppelklick und Details |
| FR-007; BEST-003 | T006, T012 | T008, T011; global und projektbezogen identisch |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on incomplete tasks).
- **[Story]**: Required for user story tasks only.
- Exact repository paths are included.

## Phase 1: Setup (Baseline)

**Purpose**: Record the existing list and test baseline.

- [X] T001 Review `convert_fahrstrassen_to_listviewdata`, `detailListData` and the global/project dialog callers in `converts.cpp`, `datensatzdetails.cpp` and `main.cpp`
- [X] T002 [P] Record the existing `mrdb_fahrstrassen` and `validation` baselines in `specs/016-fahrstrassentyp-anzeigen/quickstart.md`
- [X] T003 [P] Identify the smallest existing test target for list conversion and RowID/detail behavior in `tests/detail_tests.cpp` and `tests/fahrstrassen_tests.cpp`

---

## Phase 2: Foundational (Display Contract)

**Purpose**: Define and test the shared list-row contract before implementation.

**⚠️ CRITICAL**: No story implementation starts before this phase is complete.

- [X] T004 Add a test fixture with one Rangier and one Zug route for [data-model.md#fahrstraße](data-model.md#fahrstraße) `Fahrstraße.TypId` values 1 and 2 in `tests/detail_tests.cpp`
- [X] T005 Add a conversion test for [data-model.md#fahrstrassen-listenzeile](data-model.md#fahrstrassen-listenzeile): exact headers, positions and six-cell shape in `tests/detail_tests.cpp`
- [X] T006 Add type-display and RowID expectations from [contracts/route-list-row.md](contracts/route-list-row.md) in `tests/detail_tests.cpp`

**Checkpoint**: The required row contract and stable identity are executable tests.

---

## Phase 3: User Story 1 - Fahrstraßentyp direkt erkennen (Priority: P1) 🎯 MVP

**Goal**: Add the visible `Typ` column and show `Rangier`/`Zug`.

**Independent Test**: Convert a list containing one route of each type and verify exact header position and text values.

### Tests for User Story 1

- [X] T007 [P] [US1] Assert exact header order `Proj-ID`, `Projekt`, `FS-ID`, `Typ`, `Bezeichnung`, `Beschreibung` in `tests/detail_tests.cpp`
- [X] T008 [P] [US1] Assert type text `Rangier` for 1 and `Zug` for 2 in both global and project-filtered lists in `tests/detail_tests.cpp`
- [X] T009 [P] [US1] Assert no numeric or invented fallback is emitted for invalid type input at the conversion boundary in `tests/detail_tests.cpp`

### Implementation for User Story 1

- [X] T010 [US1] Insert the `Typ` header immediately after `FS-ID` in `convert_fahrstrassen_to_listviewdata` in `converts.cpp` while resolving [data-model.md#fahrstraßen-listenzeile](data-model.md#fahrstrassen-listenzeile)
- [X] T011 [US1] Derive and insert the read-only display in `converts.cpp` for [data-model.md#fahrstraße](data-model.md#fahrstraße) `Fahrstraße.TypId` and [data-model.md#fahrstraßentypanzeige](data-model.md#fahrstraßentypanzeige)
- [X] T012 [US1] Preserve `Fahrstraße.Id`, `.ProjektId`, `.Bezeichnung` and `.Beschreibung` plus stable ListView-`RowID` from [data-model.md#fahrstraße](data-model.md#fahrstraße) while updating only the shared converter in `converts.cpp`

**Checkpoint**: Both route types are directly visible in the exact requested column position.

---

## Phase 4: User Story 2 - Bestehende Listenbedienung beibehalten (Priority: P1)

**Goal**: Selection, details, filters and persistence continue to use the same route and ID.

**Independent Test**: Select/double-click a route, apply project filtering and verify the stable route identity and unchanged detail/persistence behavior.

### Tests for User Story 2

- [X] T013 [P] [US2] Assert `RowID` remains the route ID after the extra type column in `tests/detail_tests.cpp`
- [X] T014 [P] [US2] Extend project filter tests so type cells do not alter included route IDs in `tests/detail_tests.cpp`
- [X] T015 [P] [US2] Add a detail-opening/refresh regression for one route before and after conversion through the new column layout in `tests/detail_tests.cpp`

### Implementation / Verification for User Story 2

- [X] T016 [US2] Verify and preserve the unchanged `detailListData` and `detailProperties` consumers in `datensatzdetails.cpp`
- [X] T017 [US2] Verify global and project-specific dialog callers remain on the shared converter in `main.cpp`
- [X] T018 [US2] Run `mrdb_fahrstrassen` and ensure the existing persistence/editor path remains unchanged in `tests/fahrstrassen_tests.cpp`

**Checkpoint**: Adding `Typ` does not change selection, details, filtering or persistence.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, full verification and final reporting.

- [X] T019 [P] Document the `Typ` column and display-only nature in `.agents/DETAILBEARBEITUNG.md`
- [X] T020 [P] Add Feature 016 to `.agents/index.md` and `AGENTS.md`
- [X] T021 Build application and test targets per `specs/016-fahrstrassentyp-anzeigen/quickstart.md`
- [X] T022 Run focused CTests and record actual results in `specs/016-fahrstrassentyp-anzeigen/quickstart.md`
- [X] T023 Record the remaining manual global/project UI check and column readability in `specs/016-fahrstrassentyp-anzeigen/quickstart.md`
- [X] T024 Review the final diff against FR-001–FR-007, BEST-001–BEST-003 and the Constitution in `specs/016-fahrstrassentyp-anzeigen/spec.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on T001–T003 and blocks stories.
- **US1 (Phase 3)**: Depends on T004–T006.
- **US2 (Phase 4)**: Depends on US1 so the final six-column layout can be exercised.
- **Polish (Phase 5)**: Depends on both stories.

### User Story Dependencies

- **US1 (P1)**: Suggested MVP; provides complete visible behavior.
- **US2 (P1)**: Guards all existing interactions against the inserted column.

### Within Each Story

- Conversion tests before implementation.
- Identity tests before final regression.
- Shared-converter implementation once; no project/global duplicates.

## Parallel Opportunities

- T002 and T003 can run in parallel.
- T007–T009 all touch `tests/detail_tests.cpp`; batch them into one patch despite the test cases being independent.
- T013–T015 share `tests/detail_tests.cpp`; batch them into one patch.
- T019 and T020 update different documentation files and can run in parallel.

## Parallel Example: User Story 1

```text
Task: "T007 exact header order in tests/detail_tests.cpp"
Task: "T008 type text for Rangier/Zug in tests/detail_tests.cpp"
Task: "T009 invalid-type boundary behavior in tests/detail_tests.cpp"
```

Apply these together because they share one test file.

## Implementation Strategy

### MVP First (US1)

1. Complete Setup and Foundation.
2. Implement T010–T012.
3. Run the conversion and detail tests.
4. Validate exact header order and both display values.

### Incremental Delivery

1. Foundation contract and failing conversion tests.
2. US1 type column.
3. US2 stable selection/detail/persistence.
4. Documentation, build, CTests and manual UI acceptance.

### Parallel Team Strategy

- Developer A: conversion implementation and US1 tests.
- Developer B: RowID/filter/detail regressions after the converter contract.
- Documentation owner: T019–T020.

## Notes

- The `Typ` column is display-only.
- `RowID` remains `Fahrstrasse.Id`.
- No new data field or persistence path is created.
- Invalid type IDs get no invented fallback label.

