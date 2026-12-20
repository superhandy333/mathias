# Tasks: Fahrstraßenauswahlmarkierung

**Input**: Design documents from `/specs/013-fahrstrassenauswahl-markierung/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/mqtt-k1-m100.md](contracts/mqtt-k1-m100.md), [quickstart.md](quickstart.md)

**Tests**: Requested explicitly by FR-016 and the user input; test tasks precede the implementation of each story where practical.

**Organization**: Tasks are grouped by user story. Setup and foundational work establish the shared selection transitions and M999 representation; each story then remains independently testable.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Die [Projektanweisungen](../../AGENTS.md), der [Dokumentationskatalog](../../.agents/index.md), die Constitution und alle in [spec.md](spec.md#verwendete-quellen) aufgeführten Originalabschnitte sind vor der Aufgabenableitung gelesen. Feature 003 bleibt historischer Vorgänger; dessen frühere Unabhängigkeit von K1/M100 wird durch den aktuellen Auftrag ausdrücklich ersetzt. Originaldateien unter `.agents/` werden erst in der Implementierungsphase aktualisiert.

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001, FR-010; BEST-005 | T006–T010, T020–T022, T033–T034 | T005, T018–T019, T032; allgemeiner Marker bleibt bei Auswahländerungen unverändert. |
| FR-002, FR-005, FR-006, FR-008, FR-009; BEST-001, BEST-004, BEST-007 | T004, T011–T015 | T002–T003, T016–T017; lokaler und K1-Zielzustand erzeugen genau die tatsächlichen M100-Übergänge. |
| FR-003, FR-004; BEST-006 | T026–T028, vorhandene Elementtypen in `structs.h` | T024–T025; nur Signal/Blindziel werden markiert, Blindziel bleibt Zielkandidat. |
| FR-007; BEST-002, BEST-003 | T007–T010, T027–T029 | T024–T030; M999 value 1/2, PUBACK, offene Verbindung und keine Elementwirkung. |
| FR-011 bis FR-013 | T020–T022 | T018–T019, T023; Rahmen umfasst Symbol/Gleis und folgt Transform und Zoom. |
| FR-014; BEST-002 | T014–T015, T027–T029 und vorhandener Brokerlebenszyklus | T016, T030, T039–T040; Queue, DUP, Retain und Reset bleiben erhalten. |
| FR-015 | T035–T038 | T041–T042; alle fachlichen Originaldokumente und Feature-Artefakte sind widerspruchsfrei. |
| FR-016; BEST-005 | T002–T003, T005, T018–T019, T024–T025, T032, T039–T042 | Agenten-Build/CTests sowie getrennte manuelle visuelle Abnahme. |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on incomplete tasks).
- **[Story]**: User story label required only in user-story phases.
- Exact repository paths are included in every task.

## Path Conventions

The repository is a single C++20 desktop project. Source files and CMake are at repository root; automated tests are under `tests/`.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Establish the current baseline and test entry points before changing behavior.

- [X] T001 [P] Review the current mark/fahrstraßenauswahl call sites in `lupeform.cpp`, `lupeform.h`, `lupe/lupeelement.cpp` and `simulationselection.h` against `plan.md`
- [X] T002 [P] Record the existing `mqtt` CTest baseline with `ctest --test-dir build -R '^mqtt$' --output-on-failure` and note any pre-existing failures in `specs/013-fahrstrassenauswahl-markierung/quickstart.md`
- [X] T003 [P] Record the existing `mqtt_markierung` and `mrdb_fahrstrassen` baselines in `specs/013-fahrstrassenauswahl-markierung/quickstart.md`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Create shared canonical transition data and extensible M999 reasons before story implementation.

**⚠️ CRITICAL**: No user-story implementation may begin until this phase is complete.

- [X] T004 Implement canonical transitions in `simulationselection.h` resolving [data-model.md#simulationselection](data-model.md#simulationselection): `SimulationSelection.ids`, `SimulationSelection.Elementtyp`, `SimulationSelection.contains(id)` and `SimulationSelection.ready()`
- [X] T005 Add deterministic transition tests in `tests/mqtt_marking_tests.cpp` for [data-model.md#simulationselection](data-model.md#simulationselection): `SimulationSelection.ids`, `SimulationSelection.Elementtyp`, `SimulationSelection.contains(id)` and `SimulationSelection.ready()`
- [X] T006 Rename or add a project-internal separate route-selection marker API while retaining `SetMarked` for the general marker in `lupe/lupeelement.h`
- [X] T007 Extend `CommandRejection` in `mqtttelegram.h` resolving [data-model.md#fachliche-ablehnung-m999-für-k1](data-model.md#fachliche-ablehnung-m999-für-k1): `Fachliche Ablehnung M999 für K1.id`, `.action`, `.value`, `.command_action` and `.generation`
- [X] T008 Update M999 serialization and validation to emit the canonical `CommandRejection.value` while preserving the exact four-field JSON contract in `mqtttelegram.cpp`
- [X] T009 Add a bounded response helper for non-unknown-ID rejection values while preserving existing queue, generation and overflow behavior in `mqttresponsequeue.h`
- [X] T010 Preserve and test backward-compatible aggregate initialization/defaults for existing M999 value 1 call sites in `tests/mqtt_tests.cpp`

**Checkpoint**: Shared selection transitions and variable M999 values are ready; existing M999 unknown-ID behavior remains intact.

---

## Phase 3: User Story 1 - Gemeinsame Fahrstraßenauswahl (Priority: P1) 🎯 MVP

**Goal**: Local selection and K1 manipulate the same bounded start/target selection and M100 reports actual transitions.

**Independent Test**: Select and remove a signal and blind target alternately by local action and K1; verify the two-element limit, Verarbeiten state, idempotence and one M100 per real transition.

### Tests for User Story 1

- [X] T011 [P] [US1] Add selection transition tests in `tests/mqtt_marking_tests.cpp` for [data-model.md#k1-kommando](data-model.md#k1-kommando): `K1-Kommando.id`, `.action`, `.value` and `.generation`
- [X] T012 [P] [US1] Add M100 transition, retained-state and local/K1 parity tests in `tests/mqtt_tests.cpp` for [data-model.md#m100-meldung](data-model.md#m100-meldung): `M100-Meldung.id`, `.action` and `.value`
- [X] T013 [P] [US1] Add K1/M100 contract cases for topics `/1` and `/100`, exact id/action/value fields and idempotent repeated state in `tests/mqtt_tests.cpp`

### Implementation for User Story 1

- [X] T014 [US1] Implement directed set/remove and clear operations returning actual transitions, without changing `GetMarked`, in `simulationselection.h`
- [X] T015 [US1] Replace local simulation toggle writes with one shared apply-selection-transition path in `lupeform.cpp`; publish M100 for every actual local transition and synchronize the Verarbeiten button without changing frames
- [X] T016 [US1] Apply K1 through the same selection path in `lupeform.cpp`, resolving [data-model.md#k1-kommando](data-model.md#k1-kommando) and publishing M100 from [data-model.md#m100-meldung](data-model.md#m100-meldung) exactly for actual transitions
- [X] T017 [US1] Change abort, process and reset clear paths to publish M100 for actual removals without touching general marker state in `lupeform.cpp`

**Checkpoint**: Signal/Blindziel can be selected locally or via K1 as one shared state; M100 and the Verarbeiten button are correct; no visual rectangle is required yet to test US1.

---

## Phase 4: User Story 2 - Rechteckdarstellung (Priority: P1)

**Goal**: Selected signals and blind targets show an orientation-safe rectangle distinct from circles and roll markers.

**Independent Test**: Activate selection for a signal and blind target, inspect the rectangle together with a general marker, and repeat across rotation/mirror states.

### Tests for User Story 2

- [X] T018 [P] [US2] Add CAD primitive tests for visibility, dimensions, color and separation from the general mark circle in `tests/mqtt_marking_tests.cpp`
- [X] T019 [P] [US2] Add signal and blind target geometry tests in `tests/mqtt_marking_tests.cpp` for [data-model.md#fahrstraßenauswahlmarkierung](data-model.md#fahrstraßenauswahlmarkierung): `Fahrstraßenauswahlmarkierung.elementId`, `.selectedForFahrstrasse` and `.frameVisible`

### Implementation for User Story 2

- [X] T020 [US2] Introduce the centrally replaceable provisional route-selection color and implement the API for [data-model.md#fahrstraßenauswahlmarkierung](data-model.md#fahrstraßenauswahlmarkierung) fields `elementId`, `selectedForFahrstrasse` and `frameVisible` in `lupe/lupeelement.h`
- [X] T021 [US2] Implement [data-model.md#fahrstraßenauswahlmarkierung](data-model.md#fahrstraßenauswahlmarkierung) `elementId`/`selectedForFahrstrasse`/`frameVisible` as an independent rectangle state and geometry without changing the general mark circle in `lupe/lupeelement.cpp`
- [X] T022 [US2] Drive [data-model.md#fahrstraßenauswahlmarkierung](data-model.md#fahrstraßenauswahlmarkierung) `selectedForFahrstrasse`/`frameVisible` from `SimulationSelection`, not from `SetMarked`, in `lupeform.cpp`
- [X] T023 [US2] Verify in `lupe/lupesignal.cpp` and `lupe/lupeblind.cpp` that the frame fully encloses symbol and horizontal track at all four rotations, with mirroring and supported zoom transformations

**Checkpoint**: Route selection has a distinct frame for Signal and Blindziel, including rotation/mirror transformation, while circles remain unchanged.

---

## Phase 5: User Story 3 - Unzulässige K1-Elementtypen ablehnen (Priority: P1)

**Goal**: Known non-selection element types receive a separate M999 rejection without state changes or connection errors.

**Independent Test**: Send K1 values 0 and 1 for each non-allowed type and verify M999(value=2), unchanged UI/model state, PUBACK for QoS 1 and a reusable connection.

### Tests for User Story 3

- [X] T024 [P] [US3] Extend broker tests with known Gleis, Weiche, Auflöseelement and generic non-selection IDs for K1 values 0/1 in `tests/mqtt_tests.cpp`
- [X] T025 [P] [US3] Add transport tests for QoS 0/1, exact PUBACK, follow-up command and M999 value 2 contract in `tests/mqtt_tests.cpp`

### Implementation for User Story 3

- [X] T026 [US3] Make `enableElementCommands` retain the distinction between all active IDs and route-selection IDs for K1 type classification in `mqttbroker.cpp`
- [X] T027 [US3] Classify a known ID outside the route-selection ID set as K1 M999(value=2), preserving the current unknown-ID M999(value=1) branch in `mqttbroker.cpp`
- [X] T028 [US3] Ensure K1 on a wrong type never enters the command queue or changes selection/general marker state in `mqttbroker.cpp` and `lupeform.cpp`
- [X] T029 [US3] Serialize and deliver M999(value=2) through the existing bounded response queue without retaining, looping or generating an outgoing topic collision in `mqtttelegram.cpp` and `mqttresponsequeue.h`
- [X] T030 [US3] Add duplicate/reset/queue-overflow cases for the new rejection value without changing existing K1 DUP and generation behavior in `tests/mqtt_tests.cpp`

**Checkpoint**: Wrong-type K1 is transport-accepted but machine-readably rejected as M999(value=2) with no state effect.

---

## Phase 6: User Story 4 - Markierungsarten unabhängig halten (Priority: P2)

**Goal**: General editor markers and route-selection markers can be set and cleared independently.

**Independent Test**: Put both marker types on one signal, clear each separately, and verify the other marker plus M100 remains unchanged.

### Tests for User Story 4

- [X] T031 [P] [US4] Add all four set/clear combinations for general marker and route-selection marker in `tests/mqtt_marking_tests.cpp`
- [X] T032 [P] [US4] Extend the Fahrstraßen-Editor test path to verify route selection changes do not alter filled/outline role circles in `tests/fahrstrassen_tests.cpp`

### Implementation for User Story 4

- [X] T033 [US4] Audit and remove any direct `SetMarked` use from route-selection synchronization, abort, process and reset paths in `lupeform.cpp`
- [X] T034 [US4] Ensure replacement/rebuild of Lupe elements transfers only the appropriate general marker and recomputes route-selection visibility from `SimulationSelection` in `lupeform.cpp`

**Checkpoint**: General markers and route-selection frames coexist and can be removed independently.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, full verification and final reporting.

- [X] T035 [P] Update K1/M100 wording, M999 value 2 and removal of the old independent-MQTT-marking claim in `.agents/telegramme.md`
- [X] T036 [P] Update the K1/M100 semantics, anonymous command exception, rejection behavior and frame distinction in `.agents/MQTT.md`
- [X] T037 [P] Update local selection and rectangle-display wording, including provisional color, in `.agents/lupeform.md` and `.agents/fahrstrasseneditmodus.md`
- [X] T038 [P] Add Feature 013 to the documentation catalog and implementation list in `.agents/index.md` and `AGENTS.md`
- [X] T039 Build the application and test targets with the existing or separate feature build per `specs/013-fahrstrassenauswahl-markierung/quickstart.md`
- [X] T040 Run `mqtt` and `mqtt_markierung` CTests and record actual results in `specs/013-fahrstrassenauswahl-markierung/quickstart.md`
- [X] T041 Run `mrdb_fahrstrassen`, `rangierstrassen`, `zugstrassen` and `validation` CTests and record actual results in `specs/013-fahrstrassenauswahl-markierung/quickstart.md`
- [X] T042 Document the remaining manual Signal/Blindziel rotation, mirror, zoom and SVG visual acceptance separately in `specs/013-fahrstrassenauswahl-markierung/quickstart.md`
- [X] T043 Review all diffs against FR-001–FR-016, BEST-001–BEST-007 and the Constitution in `specs/013-fahrstrassenauswahl-markierung/spec.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on T001–T003; blocks all story implementation.
- **US1 (Phase 3)**: Depends on T004–T010.
- **US2 (Phase 4)**: Depends on T006 and T004; can proceed after US1 data integration is specified, in parallel with the US3 broker work.
- **US3 (Phase 5)**: Depends on T007–T010; can proceed independently of US2.
- **US4 (Phase 6)**: Depends on US1 and US2 because both marker kinds must be observable.
- **Polish (Phase 7)**: Documentation T035–T038 can start after interfaces stabilize; build/tests T039–T043 wait for implementation completion.

### User Story Dependencies

- **US1 (P1)**: First independently testable behavior and suggested MVP.
- **US2 (P1)**: Independent from broker rejection semantics; requires the shared selection model and marker foundation.
- **US3 (P1)**: Independent from visual rendering; requires extensible M999 and active-ID classification.
- **US4 (P2)**: Verifies integration of the first two stories and preserves the existing editor behavior.

### Within Each User Story

- Story tests are written before implementation and are expected to fail for the missing behavior.
- State/model changes precede UI/Broker dispatch.
- Broker acceptance/rejection remains separate from UI execution.
- Story checkpoint must pass before moving to dependent work.

## Parallel Opportunities

- T001–T003 are independent setup probes.
- T011, T012 and T013 touch different parts of two test files; coordinate T012/T013 in `tests/mqtt_tests.cpp` or merge them as one patch to avoid same-file conflicts.
- T018 and T019 are in the same test file and should be batched despite independent assertions.
- T024 and T025 are in `tests/mqtt_tests.cpp` and can be drafted together but applied as one patch.
- US2 rendering work and US3 broker rejection work can proceed concurrently after foundation.
- T035–T038 update different documentation files and may proceed in parallel after behavior is stable.

## Parallel Example: User Story 1

```text
Task: "T011 selection transition/K1 target tests in tests/mqtt_marking_tests.cpp"
Task: "T012 M100 transition/retain expectations in tests/mqtt_tests.cpp"
Task: "T013 K1/M100 contract cases in tests/mqtt_tests.cpp"
```

T012 and T013 should be edited in one coordinated patch because they share `tests/mqtt_tests.cpp`.

## Parallel Example: P1 Broker vs Rendering

```text
Task: "T021 implement route-selection rectangle in lupe/lupeelement.cpp"
Task: "T027 classify wrong-type K1 and enqueue M999(value=2) in mqttbroker.cpp"
```

## Implementation Strategy

### MVP First (US1)

1. Complete Phase 1 and Foundation.
2. Complete US1 through T017.
3. Run the focused selection and MQTT regressions.
4. Validate that local/K1 selection and M100 are one state.

### Incremental Delivery

1. Foundation ready.
2. US1: shared local/K1 selection and M100.
3. US2: distinct rectangle rendering.
4. US3: wrong-type rejection/M999.
5. US4: explicit coexistence and editor preservation.
6. Documentation, full build/CTests and manual visual acceptance.

### Parallel Team Strategy

- Developer A: US1 plus later US4 integration.
- Developer B: US2 rendering after foundation.
- Developer C: US3 broker/M999.
- Documentation owner: T035–T038 after interfaces stabilize.

## Notes

- Do not persist route-selection or general marker state in project data.
- M999 `value=1` remains unknown ID; `value=2` is limited to K1 on a known wrong element type.
- M100 action/topic is 100; K1 remains action/topic 1.
- The rectangle color remains a provisional central constant until a later specification.
- Builds and automated CTests are performed by the agent; visual rotation/mirror/zoom acceptance remains explicitly manual.

