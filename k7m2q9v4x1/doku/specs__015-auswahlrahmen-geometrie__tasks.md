# Tasks: Auswahlrahmen-Geometrie

**Input**: Design documents from `/specs/015-auswahlrahmen-geometrie/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/selection-frame-geometry.md](contracts/selection-frame-geometry.md), [quickstart.md](quickstart.md)

**Tests**: Required by FR-009 and the requested visual geometry change; automated CAD tests precede implementation, with manual visual acceptance kept separate.

**Organization**: Tasks are grouped by three independently testable user stories.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Gelesen wurden [Projektanweisungen](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl), [Namenspositionen](../../.agents/lupeform.md#position-der-namensbeschriftungen) und [Feature 013](../013-fahrstrassenauswahl-markierung/spec.md). Feature 015 korrigiert nur die Rahmengeometrie; Auswahl-, MQTT- und Markierungssemantik bleiben Bestand.

| Anforderung / Bestandsregel | Umsetzungsaufgaben | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001, FR-003; BEST-001 bis BEST-003 | T004, T007–T009 | T005–T006; enger Signalrahmen mit größerem vertikalem Freiraum |
| FR-002; BEST-001, BEST-003 | T010–T011 | T005–T006; Blindzielrahmen um Dreieck statt gesamte Gleisbreite |
| FR-004 bis FR-007; BEST-002 | T012–T014 | T005, T013, T021; Fuß/Text-Zwischenraum, Gleisabstand und stabile Transformation |
| FR-008; BEST-001 | Vorhandene Auswahl-/M100-/Markierungslogik beibehalten | T015–T017, T020; alle Bestandsregressionen bleiben grün |
| FR-009 | T005–T006, T012–T013, T019–T021 | Automatische Geometrieprüfung plus getrennte visuelle Abnahme |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel when different files and no dependency apply.
- **[Story]**: User story label required only in story phases.
- Exact repository paths are included in each task.

## Path Conventions

Single C++20 desktop project at repository root; implementation in `lupe/`, regression tests in `tests/`, documentation in `.agents/` and `specs/015-auswahlrahmen-geometrie/`.

## Phase 1: Setup (Baseline)

**Purpose**: Record the current visual/test baseline before changing geometry.

- [X] T001 Review current frame creation and signal/Blindziel symbol coordinates in `lupe/lupeelement.cpp`, `lupe/lupesignal.cpp` and `lupe/lupeblind.cpp` against `specs/015-auswahlrahmen-geometrie/research.md`
- [X] T002 [P] Record the existing `mqtt_markierung` baseline in `specs/015-auswahlrahmen-geometrie/quickstart.md`
- [X] T003 [P] Record the existing `mqtt` and `mrdb_fahrstrassen` baselines in `specs/015-auswahlrahmen-geometrie/quickstart.md`

---

## Phase 2: Foundational (Geometry Profiles)

**Purpose**: Establish one reusable frame primitive with typbezogene profiles.

**⚠️ CRITICAL**: No story implementation starts before the profile API and tests exist.

- [X] T004 Define project-internal geometry profiles for [data-model.md#auswahlrahmen](data-model.md#auswahlrahmen): `Auswahlrahmen.elementType`, `.left`, `.top`, `.width`, `.height`, `.color`, `.filled` and `.lineWidth` in `lupe/lupeelement.h`
- [X] T005 Add a failing geometry helper/test matrix in `tests/mqtt_marking_tests.cpp` for distinct Signal/Blindziel widths, positive height, element-cell containment and unchanged visibility behavior
- [X] T006 Add protected frame-geometry application support without altering selection state in `lupe/lupeelement.h` and `lupe/lupeelement.cpp`

**Checkpoint**: Shared rectangle state remains intact; Signal and Blindziel can receive different geometry.

---

## Phase 3: User Story 1 - Eng um Signal und Dreieck (Priority: P1) 🎯 MVP

**Goal**: Signal frame and Blindziel frame horizontally surround only the visible symbol plus a small margin.

**Independent Test**: Inspect CAD rectangle dimensions for signal and Blindziel and verify neither reaches both element-cell boundaries.

### Tests for User Story 1

- [X] T007 [P] [US1] Assert Signal frame width against the static signal symbol bounds plus small margins in `tests/mqtt_marking_tests.cpp`
- [X] T008 [P] [US1] Assert Blindziel frame width against triangle bounds plus small margins and verify that the track remains inside its vertical extent in `tests/mqtt_marking_tests.cpp`

### Implementation for User Story 1

- [X] T009 [US1] Apply the Signal geometry profile from [data-model.md#signal-rahmenprofil](data-model.md#signal-rahmenprofil) using `Auswahlrahmen.left` and `.width` in `lupe/lupesignal.cpp`
- [X] T010 [US1] Apply the Blindziel geometry profile from [data-model.md#blindziel-rahmenprofil](data-model.md#blindziel-rahmenprofil) using `Auswahlrahmen.left` and `.width` in `lupe/lupeblind.cpp`
- [X] T011 [US1] Remove dependency on the old common full-width 100×50 frame profile in `lupe/lupeelement.cpp`

**Checkpoint**: Both frame types are horizontally tight to their own symbols and no longer cover the full track/cell width.

---

## Phase 4: User Story 2 - Signalabstand und Beschriftung (Priority: P1)

**Goal**: Signal frame has more vertical air and its name-side line lies between foot and label.

**Independent Test**: Compare signal rectangle, foot and name anchor in horizontal, mirrored and rotated fixtures.

### Tests for User Story 2

- [X] T012 [P] [US2] Add stable Signal profile tests for [data-model.md#signal-rahmenprofil](data-model.md#signal-rahmenprofil): `Auswahlrahmen.top` and `.height` do not change across visibility/state changes in `tests/mqtt_marking_tests.cpp`
- [X] T013 [P] [US2] Add geometry assertions that the Signal name anchor and foot lie outside/toward opposite sides of the name-side frame edge in `tests/mqtt_marking_tests.cpp`

### Implementation for User Story 2

- [X] T014 [US2] Position Signal `Auswahlrahmen.top`, `.height` and horizontal name-side edge with the larger vertical margin and foot/name gap in `lupe/lupesignal.cpp`
- [X] T015 [US2] Preserve shared element-node transformation for rotation, mirror and zoom without separate screen-coordinate calculations in `lupe/lupeelement.cpp` and `lupe/lupesignal.cpp`
- [X] T016 [US2] Ensure signal-state updates do not mutate frame geometry in `lupe/lupesignal.cpp`

**Checkpoint**: Signal frame has clear vertical air and its name-side edge runs in the foot/name gap while remaining transform-stable.

---

## Phase 5: User Story 3 - Auswahlfunktion unverändert erhalten (Priority: P2)

**Goal**: Geometry correction does not change K1/M100, selection state or general markings.

**Independent Test**: Run selection/MQTT/editor regressions while setting and clearing both frame types.

### Tests for User Story 3

- [X] T017 [P] [US3] Extend the independent-marker test to set, clear and toggle the resized frame without changing the general mark circle in `tests/mqtt_marking_tests.cpp`
- [X] T018 [P] [US3] Verify existing K1/M100 and wrong-type regression expectations remain unchanged in `tests/mqtt_tests.cpp`

### Implementation / Verification for User Story 3

- [X] T019 [US3] Confirm and, if needed, adjust only geometry access so `setFahrstrassenSelectionMarked` continues to change visibility and not dimensions in `lupe/lupeelement.cpp`
- [X] T020 [US3] Run the existing `mqtt_markierung`, `mqtt` and `mrdb_fahrstrassen` CTests and record geometry-regression results in `specs/015-auswahlrahmen-geometrie/quickstart.md`

**Checkpoint**: Existing selection, K1/M100 and general-mark behavior remains unchanged.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, full build, visual acceptance and final reporting.

- [X] T021 [P] Replace the horizontal track-inclusion wording and document close symbol framing, vertical signal gaps and foot/name gap in `.agents/lupeform.md`
- [X] T022 [P] Add Feature 015 and its final geometry contract to `.agents/index.md` and `AGENTS.md`
- [X] T023 Build application and test targets per `specs/015-auswahlrahmen-geometrie/quickstart.md`
- [X] T024 Run the focused CTests and record actual results in `specs/015-auswahlrahmen-geometrie/quickstart.md`
- [X] T025 Record the remaining manual rotation, mirror, zoom, long-name and SVG checks separately in `specs/015-auswahlrahmen-geometrie/quickstart.md`
- [X] T026 Review the final diff against FR-001–FR-009, BEST-001–BEST-003 and the Constitution in `specs/015-auswahlrahmen-geometrie/spec.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on T001–T003 and blocks stories.
- **US1 (Phase 3)**: Depends on T004–T006.
- **US2 (Phase 4)**: Depends on T004–T006 and uses the Signal profile from US1.
- **US3 (Phase 5)**: Depends on US1 and US2 implementation.
- **Polish (Phase 6)**: Depends on all desired story work.

### User Story Dependencies

- **US1 (P1)**: Suggested MVP; proves tight Signal and Blindziel widths.
- **US2 (P1)**: Builds on the Signal profile and adds name/foot/vertical requirements.
- **US3 (P2)**: Integration guard verifying no behavioral regression.

### Within Each User Story

- Tests are written before geometry implementation.
- Geometry profile changes precede end-to-end verification.
- Story checkpoints validate independent observable behavior.

## Parallel Opportunities

- T002 and T003 can run in parallel.
- T007 and T008 are marked parallel but both touch `tests/mqtt_marking_tests.cpp`; batch them into one coordinated patch.
- T012 and T013 share `tests/mqtt_marking_tests.cpp`; batch them into one patch.
- T017 and T018 affect different test files and can run in parallel.
- T021 and T022 update different documentation files and can run in parallel.

## Parallel Example: User Story 1

```text
Task: "T007 assert tight Signal frame in tests/mqtt_marking_tests.cpp"
Task: "T008 assert tight Blindziel frame in tests/mqtt_marking_tests.cpp"
```

Apply T007 and T008 together because they share the same test file.

## Parallel Example: Documentation

```text
Task: "T021 update .agents/lupeform.md geometry wording"
Task: "T022 add Feature 015 references to .agents/index.md and AGENTS.md"
```

## Implementation Strategy

### MVP First (US1)

1. Complete Setup and Foundation.
2. Implement tight Signal and Blindziel widths through T011.
3. Run `mqtt_markierung`.
4. Validate that both frames no longer span the full element width.

### Incremental Delivery

1. Foundation profiles and geometry hook.
2. US1 tight horizontal frames.
3. US2 vertical and foot/name gap.
4. US3 preservation of selection/MQTT behavior.
5. Documentation, build/CTests and manual visual acceptance.

### Parallel Team Strategy

- Developer A: Foundation plus US1.
- Developer B: US2 Signal-specific geometry after profile availability.
- Developer C: US3 regressions and docs.

## Notes

- Frame color and line width remain unchanged.
- Do not alter K1/M100, selection state, response queues or editor markers.
- Do not persist geometry profiles.
- Manuelle Zoom-/Rotation-/SVG-Abnahme wurde am 2026-12-20 mit `OK` bestätigt und im Prüfstand dokumentiert.

