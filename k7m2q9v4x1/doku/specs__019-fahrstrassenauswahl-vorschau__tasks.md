# Tasks: Fahrstraßenauswahl und Alternativvorschau

**Input**: Design documents from `specs/019-fahrstrassenauswahl-vorschau/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/fahrstrassenauswahl.md](contracts/fahrstrassenauswahl.md)

**Tests**: Tests sind verpflichtend angefordert, um Auswahl, Persistenz, Vorschau, Verarbeitung, Rücksetzen und Bestandserhaltung nach FR-025 nachzuweisen.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Maßgeblich sind [Projektanweisungen](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), die Quellen in [spec.md](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich) sowie die Entwurfsentscheidungen in [plan.md](plan.md).

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001/002, BEST-001/002/008 | T005, T011 bis T017 | T007, T010, T057; Begrenzung, dritter Klick, M100 und unabhängige Markierungen |
| FR-003 bis FR-008, BEST-003 | T006, T012 bis T017 | T008, T010, T057; alle Auswahlregeln und Standardauflösung |
| FR-009 bis FR-012, BEST-004/005 | T004, T027 bis T036 | T007, T037, T056; drei Datenquellen, Legacywerte, Editor und Konfliktvalidierung |
| FR-013 bis FR-015, BEST-009 | T018 bis T023, vorhandene Feature-018-Module | T009, T024, T056; Sollstellung, Typfarbe und unveränderte Geometrie |
| FR-016/017, BEST-007 | T025, T026 | T024, T025; Alternativen ausschließlich am Start, Häkchen und Standardtext |
| FR-018 bis FR-021, BEST-006 | T038 bis T044 | T043, T044, T056; keine Vorprüfung, exakte ID, Ausgabe und Reset |
| FR-022/023 | T011, T045 bis T050 | T049 bis T052, T057; gemeinsamer Clear-Pfad für alle Abbrüche |
| FR-024/025 | T052 bis T057 | T055 bis T058; bestehende Regressionen, Builds, CTests und manuelle Restabnahmen |
| BEST-001 bis BEST-009 | Vorhandene Umsetzung wird erhalten und nicht als Neuentwicklung wiederholt | T007 bis T010, T024, T043, T052, T055 bis T058 |

## Format

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: User story label (`US1` to `US5`)
- Every task includes an exact file path.

## Path Conventions

Paths are relative to the repository root unless they link into this feature directory. Production code and CMake are at the root; automated tests are under `tests/`.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Prepare the isolated feature build and test target without changing behavior.

- [X] T001 Create an isolated Feature-019 CMake build directory and verify the existing `ESTW_BUILD_TESTS=ON` configuration using `CMakeLists.txt` and `specs/019-fahrstrassenauswahl-vorschau/quickstart.md`.
- [X] T002 [P] Register the planned `fahrstrassenauswahl` test executable and CTest entry in `CMakeLists.txt`, initially compiling the existing `simulationselection.h` only from `tests/fahrstrassenauswahl_tests.cpp`.
- [X] T003 [P] Add the initial Feature-019 test fixture for routes, elements, member roles and UI-neutral selection values in `tests/fahrstrassenauswahl_tests.cpp`.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Establish shared fields and pure modules required by all stories.

**⚠️ CRITICAL**: No user story UI or persistence work begins until this phase is complete.

- [X] T004 Add the persisted `Fahrstrasse.Standard` Boolean with default `false` in `structs.h`, following the canonical `data-model.md` definition for [Fahrstrasse.Standard](data-model.md#fahrstrasse).
- [X] T005 Change `SimulationSelection::setSelected` in `simulationselection.h` so a new third valid element is ignored while retaining directed transitions, idempotence and removal semantics.
- [X] T006 Create pure candidate and resolution value types in `simulationroutechoice.h`, implementing the canonical fields [MatchingFahrstrasse.routeId](data-model.md#matchingfahrstrasse), [MatchingFahrstrasse.startElementId](data-model.md#matchingfahrstrasse), [MatchingFahrstrasse.targetElementId](data-model.md#matchingfahrstrasse), [MatchingFahrstrasse.standard](data-model.md#matchingfahrstrasse), [MatchingFahrstrasse.dataIndex](data-model.md#matchingfahrstrasse), [SimulationRouteChoice.state](data-model.md#simulationroutechoice) and [SimulationRouteChoice.selectedRouteId](data-model.md#simulationroutechoice).
- [X] T007 [P] Add foundational contract tests for third-click ignore, incomplete/complete selection and actual `SimulationSelectionChange` transitions in `tests/fahrstrassenauswahl_tests.cpp`.
- [X] T008 [P] Add baseline deterministic route fixture tests for route order, `Standard`, Start/Ziel orientation and mixed route types in `tests/fahrstrassenauswahl_tests.cpp`.
- [X] T009 [P] Add baseline adapter fixture declarations for Start, Ziel, Gleis, Weiche, Signal and Blindziel in `tests/fahrstrassenauswahl_tests.cpp`, following [RoutePreviewSelection](data-model.md#routepreviewselection).
- [X] T010 Update existing third-click expectations from replacement to ignore in `tests/mqtt_marking_tests.cpp` and `tests/fahrstrassen_tests.cpp`.

**Checkpoint**: Shared model, test target and deterministic test fixtures compile; new behavior tests fail before story implementation.

---

## Phase 3: User Story 1 - Passende Fahrstraße visuell auswählen (Priority: P1) 🎯 MVP

**Goal**: Two endpoint marks deterministically select a route and expose its preview-ready state.

**Independent Test**: Pure selection fixtures prove reversed marking order, no/one/many matches, single standard, first-in-order fallback and duplicate-standard blocking without UI or operating-state changes.

### Tests for User Story 1

- [X] T011 [P] [US1] Add selection-resolution tests for no match, one match and reversed endpoint order in `tests/fahrstrassenauswahl_tests.cpp`.
- [X] T012 [P] [US1] Add tests for one standard, no standard and duplicate standards across mixed Zug/Rangier routes in `tests/fahrstrassenauswahl_tests.cpp`.
- [X] T013 [P] [US1] Add tests that an invalid or incomplete route never yields `selectedRouteId` and never requests operating activation in `tests/fahrstrassenauswahl_tests.cpp`.

### Implementation for User Story 1

- [X] T014 [US1] Implement candidate extraction by stable Start and Ziel roles, independent of selection order, in `simulationroutechoice.cpp`.
- [X] T015 [US1] Implement state resolution for `Incomplete`, `Empty`, `Selected` and `StandardConflict` with existing vector order as fallback in `simulationroutechoice.cpp`.
- [X] T016 [US1] Integrate `SimulationRouteChoice` with `LupeForm::applySimulationSelectionChanges` in `lupeform.h` and `lupeform.cpp`, enabling processing only for a concrete route.
- [X] T017 [US1] On `Empty`, clear both route-selection marks, concrete route, preview and menu state through the common selection reset path in `lupeform.cpp`.
- [X] T018 [US1] Show duplicate-standard project errors through `LupeForm::showSimulationMessage` and keep the preview and processing disabled in `lupeform.cpp`.
- [X] T019 [US1] Add `LupeForm` integration assertions for selected route availability, processing state and no operating-state change before processing in `tests/fahrwegvorschau_integration_tests.cpp`.

**Checkpoint**: A complete pair produces exactly one concrete route or a safe blocked/empty state; this story is independently testable without alternatives or persistent Standard editing.

---

## Phase 4: User Story 2 - Zwischen passenden Fahrstraßen wechseln (Priority: P1)

**Goal**: The resolved start element offers all matching alternatives and switching replaces preview and color atomically.

**Independent Test**: A pure menu model and Win32 integration show every candidate only at the resolved start, preserve endpoint marks, update checked/standard text and replace the entire route path for Zug/Rangier transitions.

### Tests for User Story 2

- [X] T020 [P] [US2] Add menu-model tests for stored route order, checked route and standard suffix in `tests/fahrstrassenauswahl_tests.cpp`.
- [X] T021 [P] [US2] Add preview-adapter tests for Start=A, Ziel=B, path/underway Signal=AB, Gleis/Blindziel=Whole and Weiche=AB/AC in `tests/fahrstrassenauswahl_tests.cpp`.
- [X] T022 [P] [US2] Add atomic adapter rejection tests for unknown elements, wrong route membership and invalid switch SollStellung in `tests/fahrstrassenauswahl_tests.cpp`.
- [X] T023 [P] [US2] Add integration tests for no previous contours remaining after same-type and cross-type alternatives in `tests/fahrwegvorschau_integration_tests.cpp`.

### Implementation for User Story 2

- [X] T024 [US2] Implement the pure `simulationroutepreview` adapter in `simulationroutepreview.h` and `simulationroutepreview.cpp`, citing [RoutePreviewSelection](data-model.md#routepreviewselection) and emitting an empty connection list.
- [X] T025 [US2] Feed the selected route preview atomically into the existing Feature-018 controller from `LupeForm::applyRouteChoice` in `lupeform.cpp`.
- [X] T026 [US2] Add typabhängige preview style selection for Zug green and Rangier blue in `lupeform.h`, `lupeform.cpp` and the existing `lupe/fahrwegvorschaurenderer.cpp`.
- [X] T027 [US2] Add a public, minimal dynamic selection-frame color setter in `lupe/lupeelement.h` and implement it in `lupe/lupeelement.cpp` without changing frame geometry.
- [X] T028 [US2] Apply neutral white frames to incomplete selection and selected-route color to both endpoints in `lupeform.cpp`.
- [X] T029 [US2] Build a UI-neutral alternative menu model with local route command IDs, checked state and `(Standard)` caption marker in `simulationroutechoice.h` and `simulationroutechoice.cpp`.
- [X] T030 [US2] Append the dynamic route menu group only when `ShowContextMenu` targets the resolved start element in `lupeform.cpp`, preserving BB/SB filtering for existing commands.
- [X] T031 [US2] Resolve a selected dynamic menu command back to its route ID, replace the complete preview/color/menu state and retain both endpoint marks in `lupeform.cpp`.
- [X] T032 [US2] Invalidate dynamic menu command mappings after closing or clearing the popup in `lupeform.h` and `lupeform.cpp`.

**Checkpoint**: Route alternatives are independently selectable and every path/color transition removes the previous visual state.

---

## Phase 5: User Story 3 - Standardfahrstraße dauerhaft projektieren (Priority: P1)

**Goal**: The editor persists one optional Standard flag per route through Local CSV, MariaDB and mrdb.

**Independent Test**: Legacy and new route rows roundtrip `Standard`, the editor changes it, and validation detects multiple standards per Start/Ziel across route types.

### Tests for User Story 3

- [X] T033 [P] [US3] Add `Fahrstrasse.Standard` change detection and editor tests in `tests/fahrstrassen_tests.cpp`.
- [X] T034 [P] [US3] Add validation tests for zero, one and multiple standards across Zug/Rangier in one Start-Ziel group in `tests/validate_tests.cpp`.
- [X] T035 [P] [US3] Add Local CSV five/six-field compatibility and write/reload tests in `tests/mrdb_tests.cpp`, following [Fahrstrasse.Standard](data-model.md#fahrstrasse) and [Format compatibility](data-model.md#format-compatibility).
- [X] T036 [P] [US3] Add mrdb legacy five-column schema, upgraded six-column roundtrip and rollback tests in `tests/mrdb_tests.cpp`.

### Implementation for User Story 3

- [X] T037 [US3] Include `Fahrstrasse.Standard` in equality/change comparisons and route dialog updates in `fahrstrassenpersistence.cpp`, `fahrstrasseneditor.h` and `fahrstrasseneditor.cpp`.
- [X] T038 [US3] Add a Boolean Standard control to the Fahrstrasse create/edit dialog and pass it through its acceptance callback in `fahrstrassenform.h` and `fahrstrassenform.cpp`.
- [X] T039 [US3] Update `FahrstrassenEditor::add` and `updateSelected` for the Standard value and initialize new routes to `false` in `fahrstrasseneditor.cpp`.
- [X] T040 [US3] Extend CSV route loading to accept exactly five or six fields and default missing field to `false` in `aktionen.cpp`.
- [X] T041 [US3] Add a route-only Local CSV persist capability and atomic save of `fahrstrassen.csv` plus `fahrstrassenelemente.csv` without enabling general element editing in `datasource.h` and `aktionen.cpp`.
- [X] T042 [US3] Extend all MariaDB route SELECT, INSERT and UPDATE paths plus capability-checked additive `standardfahrstrasse` schema migration in `sql.h` and `aktionen.cpp`.
- [X] T043 [US3] Extend mrdb `Mapping<Fahrstrasse>`, legacy decode allowance and journaled five-to-six-column upgrade in `mrdbstore.cpp`.
- [X] T044 [US3] Add typübergreifende Standard-conflict grouping to `isvalid_estwdata` and route invalid-ID output in `validate.cpp`.
- [X] T045 [US3] Ensure `validateFahrstrassenChanges` includes the conflict result without turning nonblocking fachliche warnings into technical save failures in `fahrstrassenpersistence.cpp`.
- [X] T046 [US3] Update route list/detail conversions to preserve and optionally display the Standard value without changing stable row IDs in `converts.cpp` and `datensatzdetails.cpp`.

**Checkpoint**: Standard can be edited and survives all supported persistence paths; duplicate standards are reported and no source silently loses the value.

---

## Phase 6: User Story 4 - Ausschließlich die vorgestellte Fahrstraße verarbeiten (Priority: P1)

**Goal**: Processing requests exactly the currently previewed route and performs cleanup after either outcome.

**Independent Test**: A selected route is requested by stable ID, the pair resolver is not invoked, and accepted/rejected results both retain existing diagnosis output and clear the state.

### Tests for User Story 4

- [X] T047 [P] [US4] Add tests for exact ID resolution and unknown ID rejection without pair resolution in `tests/rangierstrassen_tests.cpp` and `tests/zugstrassen_tests.cpp`.
- [X] T048 [P] [US4] Add integration checks that previewing a currently inadmissible route creates no admission or operating-state changes in `tests/fahrwegvorschau_integration_tests.cpp`.
- [X] T049 [P] [US4] Add positive and negative processing tests for complete selection reset in `tests/fahrwegvorschau_integration_tests.cpp`.

### Implementation for User Story 4

- [X] T050 [US4] Add the concrete route-ID request methods to `estw/estw.h` and `estw/estw.cpp`, delegating directly to `Fs::requestActivationWithResult()`.
- [X] T051 [US4] Replace pair-based route re-resolution in `LupeForm::button_verarbeiten_click` with the stored selected route ID in `lupeform.cpp`.
- [X] T052 [US4] Preserve existing route-name, rejection and diagnosis output while removing the pre-processing route-name enumeration in `lupeform.cpp`.
- [X] T053 [US4] Apply the shared clear operation after both accepted and rejected ID requests and redraw exactly once in `lupeform.cpp`.

**Checkpoint**: The displayed route and requested route are identical; preview remains non-operative and cleanup is result-independent.

---

## Phase 7: User Story 5 - Auswahl in allen Abbruchwegen bereinigen (Priority: P2)

**Goal**: Every endpoint removal, reset, close, mode or project transition removes all transient selection state.

**Independent Test**: Each lifecycle path leaves zero endpoint marks, route state, preview contours, dynamic menu mappings and processing availability, while unrelated editor markings remain unchanged.

### Tests for User Story 5

- [X] T054 [P] [US5] Add shared-clear tests for endpoint removal, cancel, reset and processing in `tests/fahrwegvorschau_integration_tests.cpp`.
- [X] T055 [P] [US5] Add lifecycle tests for simulation close, edit-mode switch, Fahrstraßeneditor switch, project close and reopened project in `tests/fahrwegvorschau_integration_tests.cpp`.
- [X] T056 [P] [US5] Add K1/M100 and editor-marking independence regressions around shared clearing in `tests/mqtt_marking_tests.cpp`.

### Implementation for User Story 5

- [X] T057 [US5] Consolidate selection, route, preview, frame color, menu mapping and button reset into one `clearSimulationRouteSelection` path in `lupeform.h` and `lupeform.cpp`.
- [X] T058 [US5] On removal of either endpoint, clear route/preview/menu state and recolor the remaining endpoint neutral white in `lupeform.cpp`.
- [X] T059 [US5] Invoke the common clear path on reset, cancel, form closing, destructor, mode exit and project/session replacement in `lupeform.cpp`.
- [X] T060 [US5] Keep the remaining selection route-role-incomplete while preserving unrelated general/editor markings during clear in `lupeform.cpp`.

**Checkpoint**: No temporary Feature-019 state survives any lifecycle boundary and no unrelated mark is removed.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Complete documentation, regression verification and remaining acceptance evidence.

- [X] T061 [P] Update the Local CSV, MariaDB, mrdb, Fahrstraßeneditor and LupeForm documentation for `Standard`, alternative menu, type colors and reset behavior in `.agents/datenstrukturen.md`, `.agents/lademechanismus_daten.md`, `.agents/fahrstrasseneditmodus.md`, `.agents/lupeform.md` and `.agents/index.md`.
- [X] T062 [P] Update public route-list and `Standard` detail expectations without changing unrelated columns in `tests/detail_tests.cpp` and `tests/projekt_tests.cpp`.
- [X] T063 Build the application and all Feature-019 test targets with `cmake --build build/feature019 --parallel 4` as documented in `specs/019-fahrstrassenauswahl-vorschau/quickstart.md`.
- [X] T064 Run the focused CTest selection from `specs/019-fahrstrassenauswahl-vorschau/quickstart.md` and record actual results plus failures in `specs/019-fahrstrassenauswahl-vorschau/quickstart.md`.
- [X] T065 Run full affected regressions including `validation`, `mrdb`, `rangierstrassen`, `zugstrassen`, `mqtt_markierung` and all `fahrwegvorschau_*` tests, then document the real result in `specs/019-fahrstrassenauswahl-vorschau/quickstart.md`.
- [ ] T066 [P] Perform and document manual Windows checks for menu labeling, all type/color transitions, zooms and regular-state visibility in `specs/019-fahrstrassenauswahl-vorschau/quickstart.md`.
- [X] T067 [P] Perform or explicitly leave open the real MariaDB legacy-schema roundtrip test with no productive database access in `specs/019-fahrstrassenauswahl-vorschau/quickstart.md`.
- [X] T068 Run `git diff --check` and verify no productive KVS, mrdb or external database data was modified, documenting the command results in `specs/019-fahrstrassenauswahl-vorschau/quickstart.md`.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on Setup and blocks all user stories.
- **US1 (Phase 3)**: Depends on Foundational and is the suggested MVP.
- **US2 (Phase 4)**: Depends on US1 route choice and preview integration.
- **US3 (Phase 5)**: Depends on the foundational `Fahrstrasse.Standard`; can execute in parallel with US2 after Foundation, but editor validation benefits from US1 fixtures.
- **US4 (Phase 6)**: Depends on US1 concrete route selection and US2 atomic replacement.
- **US5 (Phase 7)**: Depends on US1, US2 and US4 so the complete transient state is defined.
- **Polish (Phase 8)**: Depends on all stories intended for the release.

### User Story Dependency Graph

```text
Foundation
   ├── US1 ── US2 ── US4
   ├── US3
   └── US1 + US2 + US4 ── US5
                          └── Polish
```

US3 is independently testable as persistence/editor work even if US2 rendering is still in progress. US4 requires a concrete route but not persistence; UI integration uses in-memory fixture routes.

### Within Each Story

- Tests first and expected to fail before implementation.
- Pure value/model work before UI integration.
- Persistence validation before UI save claims.
- Feature behavior before regression/polish.
- A story checkpoint completes before moving to the next dependent story.

## Parallel Opportunities

- After T001, T002 and T003 can proceed in parallel.
- T007, T008 and T009 are independent fixture suites.
- US1 tests T011 to T013 can run in parallel on one new test source.
- US2 tests T020 to T023 can run in parallel across pure, rendering and integration files.
- US3 tests T033 to T036 can run in parallel across editor, validation and mrdb files.
- US4 tests T047 to T049 can run in parallel across route mechanics and integration.
- US5 tests T054 to T056 can run in parallel across integration and MQTT-marking files.
- US3 implementation can proceed in parallel with US2 after Foundation, provided changes to shared `structs.h` are complete.
- Documentation, real UI and MariaDB manual checks are parallelizable once code verification is green.

## Parallel Example: User Story 1

```text
T011: tests/fahrstrassenauswahl_tests.cpp - endpoint orientation/no match
T012: tests/fahrstrassenauswahl_tests.cpp - Standard and fallback rules
T013: tests/fahrstrassenauswahl_tests.cpp - blocked processing/no side effects

After model scaffolding:
T014: simulationroutechoice.cpp - candidate extraction
T015: simulationroutechoice.cpp - deterministic resolver
T019: tests/fahrwegvorschau_integration_tests.cpp - Lupe integration fixture
```

## Parallel Example: User Story 3

```text
T033: tests/fahrstrassen_tests.cpp        editor/change detection
T034: tests/validate_tests.cpp           standard conflict validation
T035: tests/mrdb_tests.cpp               CSV compatibility
T036: tests/mrdb_tests.cpp               mrdb migration/rollback
```

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phases 1 and 2.
2. Complete US1 through T019.
3. Build `fahrstrassenauswahl`, run pure tests and verify no route activation before processing.
4. Stop and validate deterministic no/one/many-match behavior.

### Incremental Delivery

1. Add US2 for visible alternatives and type-colored preview.
2. Add US3 for durable Standard projection and validation.
3. Add US4 for exact route processing.
4. Add US5 for lifecycle cleanup.
5. Complete cross-cutting regressions and separate manual/automated evidence.

### Parallel Team Strategy

With three workers:

1. Worker A: US1 route choice → US2 selection/menu integration.
2. Worker B: US3 validation and all persistence migrations.
3. Worker C: test harnesses, US4 ESTW integration and US5 lifecycle.

Shared `simulationselection.h`, `structs.h`, `lupeform.cpp` and `CMakeLists.txt` changes must be coordinated sequentially.

## Notes

- [P] tasks use different files or independently writable regions; coordinated merges are still required for shared central files.
- [Story] labels map tasks to the five user stories in [spec.md](spec.md).
- Every constrained field implementation cites the canonical [data-model.md](data-model.md), especially `Fahrstrasse.Standard`.
- `PreviewUpdate.connections` remains empty by design; no automatic topology search task is implied.
- Existing pair-based ESTW request APIs remain compatible; the new ID request is additive.
- Local CSV write support is limited to the Fahrstraßen editor and does not enable general project or element writing.
- Actual builds, CTests and manual acceptance must be reported separately; planned tests are not evidence of execution.

