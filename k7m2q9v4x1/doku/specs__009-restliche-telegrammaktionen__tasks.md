---
description: "Umsetzung der verbleibenden Telegrammaktionen"
---

# Tasks: Verbleibende Telegrammaktionen umsetzen

**Input**: Design documents from `/specs/009-restliche-telegrammaktionen/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/](./contracts/)

**Tests**: Die Projekt-Constitution verlangt fokussierte Builds und Laufzeitregressionen. Die Aufgaben erweitern bestehende Tests, ohne einen separaten TDD-Vorlauf vorzugeben.

**Organization**: Aufgaben sind nach User Story gruppiert und bilden nach der Foundation jeweils einen unabhängig prüfbaren Inkrementumfang.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001, BEST-003 | K5/M105 bleiben in `mqttmarking.cpp` und `mqttweichenadapter.h` unverändert. | T038 prüft alle vorhandenen K5-/M105-Regressionen weiterhin grün. |
| FR-002, FR-006, BEST-004, BEST-008, BEST-009 | T003–T005, T011–T016 | T007–T010, T017, T035–T037: K6 nur für vorhandene Elemente, K7/K8/K13 nur für Signale. |
| FR-003, FR-004, FR-005, BEST-007 | T016–T020 | T017, T021, T034: vorhandene Signalguards, gerichtetes K7, K8 und K13/Halt. |
| FR-007, FR-008, BEST-006 | T023–T027 | T022, T028: M103 bei tatsächlichem Motorwechsel und M104 nur an `0 ↔ >0`. |
| FR-009, FR-010, FR-011 | T015, T019–T021, T029–T032 | T018, T030–T033, T038: M106/M109/M110/M111 sowie M107/M108 korrekt. |
| FR-012, BEST-001, BEST-002 | T006, T031–T032 | T033, T038: Retain, Idempotenz, M107/M108-Wiederholung und Stille neuer Meldungen. |
| FR-013–FR-015, BEST-005 | T004–T006, T034–T036 | T035–T038: Retained/typfremd/Generation/Queue/Restart wirkungslos und diagnostiziert. |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: kann parallel in einer anderen Datei ohne Abhängigkeit ausgeführt werden
- **[Story]**: [US1] bis [US5]
- Jeder Task nennt konkrete Dateien und vermeidet offene Kontextannahmen

## Path Conventions

Projektwurzel ist `D:\csharp\CPP\estw\estw3`; alle Pfade in den Aufgaben sind relativ zu dieser Wurzel.

---

## Phase 1: Setup

**Purpose**: Bestehenden Zustand und fokussierte Prüfbasis vor Änderungen erfassen.

- [X] T001 Run the baseline MQTT and model tests with `ctest --test-dir build -R '^(mqtt|mqtt_markierung|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure` and record the actual baseline in `specs/009-restliche-telegrammaktionen/quickstart.md`
- [X] T002 Verify the existing test executables and source lists in `CMakeLists.txt` cover `mqttbroker.cpp`, `mqttmarking.cpp`, `mqtttelegram.cpp`, `estw/element.cpp`, `estw/weiche.cpp`, `estw/signal.cpp`, and `tests/mqtt_tests.cpp`

---

## Phase 2: Foundational

**Purpose**: Gemeinsame Parser-, ID-, Veröffentlichungs- und Simulationsgrenzen für alle Stories herstellen.

- [X] T003 Add actions 6, 7, 8 and 13 plus report actions 103, 104, 106, 107, 108, 109, 110 and 111 to the centralized constants in `mqttmarking.h` and `mqtttelegram.h`
- [X] T004 Extend `ElementCommandAction` and `parseElementCommand` in `mqttmarking.h` and `mqttmarking.cpp` for the new actions, resolving `data-model.md` (`Elementkommando.id`, `Elementkommando.action`, `Elementkommando.value`, and `Elementkommando.generation`)
- [X] T005 Extend `MqttBroker::enableElementCommands` and the broker's allowed-ID state in `mqttbroker.h` and `mqttbroker.cpp` with separate general-element and signal ID sets while preserving the existing marking and Weiche sets
- [X] T006 Add a shared model-state report helper in `mqtttelegram.h` and `mqtttelegram.cpp` that serializes a `Telegram` through `elementTopic`, resolves `data-model.md` (`Zustandsmeldung.id`, `Zustandsmeldung.action`, `Zustandsmeldung.value`), and reports publication failures through the caller's diagnostic callback
- [X] T007 Update `LupeForm::initializeMqttMarking` in `lupeform.cpp` to pass complete element, Weiche and Signal ID sets and retain the existing simulation-generation lifecycle, resolving `data-model.md` (`Simulationssitzung.Zustand`)
- [X] T008 Generalize repeated-state retention classification in `mqttbroker.cpp` and `mqtttelegram.cpp` so `M103/M104/M106/M109/M110/M111` are retained but excluded from the five-second repeat loop while M100/M107/M108 retain their documented behavior

**Checkpoint**: Parser, ID selection, generation, generic report transport and repeat policy are ready; story work may proceed.

---

## Phase 3: User Story 1 - Befahrbarkeitssperre gezielt steuern (Priority: P1) 🎯 MVP

**Goal**: K6 akzeptieren, alle Elementtypen gerichtet sperren/entsperren und M106 nur bei echter Änderung senden.

**Independent Test**: Ein Gleis, Signal und Weiche mit K6 `1`/`0` behandeln; jeder Zieltyp ändert nur den gewünschten booleschen Zustand und erzeugt pro echtem Übergang genau eine M106.

- [X] T009 [US1] Add idempotent Befahrbarkeitssperre change notification to `EstwElementInitData` and `EstwElement` in `estw/element.h`, resolving `data-model.md` (`Befahrbarkeitssperre.Status`)
- [X] T010 [US1] Notify the callback from `EstwElement::setBefahrbarkeitssperre` and `EstwElement::reset` only on real transitions in `estw/element.cpp`
- [X] T011 [US1] Bind M106 publication and the initial Befahrbarkeitssperre value for every simulation element in `lupeform.cpp`
- [X] T012 [US1] Dispatch K6 through `LupeForm::processMqttMarkingEvents` to `EstwElement::setBefahrbarkeitssperre` in `lupeform.cpp`, rejecting missing IDs, invalid target values and non-operable session state
- [X] T013 [P] [US1] Add parser and model regression cases for valid/invalid K6 and idempotent `Befahrbarkeitssperre.Status` transitions in `tests/mqtt_tests.cpp`
- [X] T014 [US1] Add broker integration cases for K6 action/type IDs, QoS 1 DUP, M106 Retain, late subscribe and session restart in `tests/mqtt_tests.cpp`

**Checkpoint**: US1 alone provides complete K6/M106 operation and can be demonstrated as the MVP.

---

## Phase 4: User Story 2 - Signalkommandos K7, K8 und K13 ausführen (Priority: P1)

**Goal**: K7, K8 und K13 strikt typisieren und ausschließlich über die vorhandenen fachlichen Signalpfade ausführen.

**Independent Test**: Ein Signal über K7 sperren/entsperren, K8 mit gültigem Signalzustand einschalten und K13 auf tatsächliches Halt setzen; Guards und falsche Zieltypen bleiben wirkungslos.

- [X] T015 [US2] Add state-change callbacks for Signalsperre and Ersatzsignal to `SignalInitData` in `estw/signal.h`, resolving `data-model.md` (`Signalbetriebszustand.Signalsperre` and `Signalbetriebszustand.Ersatzsignal`)
- [X] T016 [US2] Make `Signal::SetFSS` and `Signal::SetZS1` idempotent for their directed target values and notify only accepted transitions in `estw/signal.cpp`
- [X] T017 [US2] Dispatch K7, K8 and K13 in `LupeForm::processMqttMarkingEvents` in `lupeform.cpp`; route K7 to `SetFSS`, K8 to the existing Ersatzsignal guard with `true`, and K13 to `HaGT`
- [X] T018 [US2] Bind M110 and M111 publication plus initial values while constructing simulation signals in `lupeform.cpp`
- [X] T019 [US2] Ensure `Signal::HaGT` removes Ersatzsignal and emits the corresponding HSV/VSV/ersatzsignal transitions without clearing independent Sperrzustände in `estw/signal.cpp`
- [X] T020 [P] [US2] Add model regression cases for K7/K8/K13 guards, idempotent targets and M110/M111 callbacks in `tests/mqtt_tests.cpp`
- [X] T021 [US2] Add parser and broker integration cases for K7, K8 and K13, wrong `value` forms, signal-only IDs and incoming report rejection in `tests/mqtt_tests.cpp`

**Checkpoint**: K7, K8, K13 and their direct M110/M111 consequences are independently testable while K5 remains unchanged.

---

## Phase 5: User Story 3 - Weichenzustände vollständig melden (Priority: P1)

**Goal**: M103 und M104 aus tatsächlichem Motorlauf und booleschem Verschlusszustand erzeugen.

**Independent Test**: Motorstart, Richtungswechsel, Endlage, Auffahren und mehrfacher Verschluss müssen die exakten M103/M104-Zustandsfolgen ohne Wiederholung positiver Verschlusszwischenstände ergeben.

- [X] T022 [US3] Add parser-independent model regression cases for every transition in `data-model.md` (`Weichenbetriebszustand.Motorlauf` and `Weichenbetriebszustand.Verschlusszähler`) in `tests/mqtt_tests.cpp`
- [X] T023 [US3] Add optional callbacks for Motorlauf and booleschen Verschluss to `WeicheInitData` in `estw/weiche.h`, implementing `data-model.md` → `Weichenbetriebszustand.Motorlauf` and `Weichenbetriebszustand.Verschlusszähler`
- [X] T024 [US3] Centralize Motorlauf assignment in a private method in `estw/weiche.h` and `estw/weiche.cpp`, implementing `data-model.md` → `Weichenbetriebszustand.Motorlauf` while preserving the existing state fields
- [X] T025 [US3] Route all motor starts, direction changes, stops, `Auffahren`, `AWU`, and `reset` through the centralized Motorlauf assignment in `estw/weiche.cpp` without changing `data-model.md` → `Weichenbetriebszustand.Umstellsperre`, `Weichenbetriebszustand.Auffahrzustand`, or `Weichenbetriebszustand.Stellung`
- [X] T026 [US3] Notify the Verschluss callback from `setVerschluss`, `unSetVerschluss` and `reset` only for transitions between zero and positive counter values in `estw/weiche.cpp`, implementing `data-model.md` → `Weichenbetriebszustand.Verschlusszähler`
- [X] T027 [US3] Bind M103/M104 callbacks and initial `0/1` values while creating simulation Weichen in `lupeform.cpp`
- [X] T028 [US3] Extend retained-state and no-repeat tests for M103/M104 in `tests/mqtt_tests.cpp`, including multiple locks, stopping a running motor through `Auffahren`, and preservation of `data-model.md` (`Weichenbetriebszustand.Umstellsperre`, `Weichenbetriebszustand.Auffahrzustand`, and `Weichenbetriebszustand.Stellung`)

**Checkpoint**: Motorlauf and Weichenverschluss are observable independently without changing existing M101/M102/M105 behavior.

---

## Phase 6: User Story 4 - Signalzustände vollständig und mit richtiger Action melden (Priority: P1)

**Goal**: HSV/VSV als M107/M108 und alle tatsächlichen Signal-Zusatzzustände mit korrekten, gespeicherten Actions melden.

**Independent Test**: Änderungen von HSV, VSV, Wiederholungssperre, Signalsperre und Ersatzsignal erzeugen jeweils nur die passende Action; neue Abonnenten erhalten letzten Wert, ohne Wiederholung der neuen Elementmeldungen.

- [X] T029 [P] [US4] Replace the HSV/VSV constants 20/21 with 107/108 in `mqtttelegram.h` and update `mqttsignalqueue.h` to preserve atomic pair admission for changed fields, resolving `data-model.md` (`Signalbetriebszustand.HSV` and `Signalbetriebszustand.VSV`)
- [X] T030 [US4] Add the Wiederholungssperre callback to `SignalInitData` and notify it only on true `FWSP` transitions in `estw/signal.h` and `estw/signal.cpp`, resolving `data-model.md` (`Signalbetriebszustand.Wiederholungssperre`)
- [X] T031 [US4] Bind M109 plus the already established M110/M111 callbacks and initial values while constructing simulation signals in `lupeform.cpp`
- [X] T032 [US4] Classify report topics by action in `mqtttelegram.cpp` and `mqttbroker.cpp` so M107/M108 repeat, M103/M104/M106/M109/M110/M111 do not repeat, and all remain available for late subscription
- [X] T033 [P] [US4] Update JSON, topic, retained-state, pair-queue and eleven-second repeat expectations from Actions 20/21 to 107/108 in `tests/mqtt_tests.cpp`
- [X] T034 [US4] Add model and broker regressions for M109 changes caused by Fahrtanforderung and Fahrstraßenwiederholungsfreigabe in `tests/mqtt_tests.cpp`

**Checkpoint**: Every signal state defined in the action table is observable under the correct number and retention rule.

---

## Phase 7: User Story 5 - Ungültige und veraltete Telegramme wirkungslos ablehnen (Priority: P1)

**Goal**: K6–K8/K13 nur exakt, aktuell, typgerecht und innerhalb der aktiven Simulationsgeneration ausführen.

**Independent Test**: Falsche Actions, Topics, IDs, JSON-Typen, `value`-Formen, retained Kommandos, Meldungen als Eingabe, Queueüberlauf und alte Generationen dürfen keinen Modellzustand ändern.

- [X] T035 [US5] Add a complete rejection matrix for K6, K7, K8 and K13, including duplicate fields, extra fields, booleans, floats, strings, missing/forbidden `value`, topic/action mismatch and M-actions as input, in `tests/mqtt_tests.cpp`
- [X] T036 [US5] Ensure broker ID selection uses the correct general-element, Weiche or Signal set and emits a diagnosis for rejected K6/K7/K8/K13 without advancing execution state in `mqttbroker.cpp`
- [X] T037 [US5] Ensure `LupeForm::processMqttMarkingEvents` rechecks the generation, typed model lookup and action prerequisites before every new command and preserves per-element diagnostics in `lupeform.cpp`
- [X] T038 [US5] Extend queue-overflow, QoS-1-DUP, retained-command and restart tests to all four new commands while rechecking existing K1–K5 behavior in `tests/mqtt_tests.cpp`

**Checkpoint**: The enlarged write surface remains bounded and cannot replay, cross types or execute reports as commands.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Build, runtime verification, documentation and explicitly remaining manual acceptance.

- [X] T039 Build `estw3`, `estw_mqtt_tests` and `estw_mqtt_marking_tests` with `cmake --build build --target estw3 estw_mqtt_tests estw_mqtt_marking_tests` and record the actual result in `specs/009-restliche-telegrammaktionen/quickstart.md`
- [X] T040 Run `ctest --test-dir build -R '^(mqtt|mqtt_markierung|weiche_melder)$' --output-on-failure` and record actual results separately from manual acceptance in `specs/009-restliche-telegrammaktionen/quickstart.md`
- [X] T041 Run `ctest --test-dir build -R '^(rangierstrassen|zugstrassen)$' --output-on-failure` for the changed Element and Signal model paths and record actual results in `specs/009-restliche-telegrammaktionen/quickstart.md`
- [X] T042 [P] Review affected code for C++20, trailing return types, `right const`, RAII, no C-style casts and no unrelated public-interface changes in `mqttmarking.cpp`, `mqttbroker.cpp`, `lupeform.cpp`, `estw/element.cpp`, `estw/weiche.cpp`, and `estw/signal.cpp`
- [X] T043 [P] Update `mqttbroker.h`, `mqttmarking.h`, and `mqtttelegram.h` comments from K1–K5 wording to the complete supported command/report scope without changing the original `.agents/` files
- [X] T044 [P] Document the implemented command/report map and the still-manual external Panel acceptance in `specs/009-restliche-telegrammaktionen/quickstart.md`; keep automated and manual results explicitly separated

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies.
- **Foundational (Phase 2)**: depends on T001–T002 and blocks all stories.
- **US1–US5**: each depends on Phase 2; stories use the shared command/report infrastructure.
- **Polish (Phase 8)**: depends on the desired stories and must include both automated and manual status reporting.

### User Story Dependencies

- **US1 (P1)**: no story dependency; recommended MVP.
- **US2 (P1)**: can start after Foundation; reuses generic report transport but not K6 implementation.
- **US3 (P1)**: can start after Foundation; existing M101/M102/M105 are regression dependencies, not implementation dependencies.
- **US4 (P1)**: depends on US2 for M110/M111 binding completeness and can otherwise validate M107–M109 independently.
- **US5 (P1)**: should run after the command surfaces from US1–US2 exist so the rejection matrix covers final behavior.

### Within Each User Story

- Extend the model or parser before its UI/broker integration.
- Add regression cases in the existing MQTT test executable after the affected behavior is representable.
- Complete each story's transport plus model checks before declaring its checkpoint passed.

### Parallel Opportunities

- T003 and T006 can run in parallel after setup.
- Within US1, T013 can be developed in parallel with T009–T010 and merged before T014.
- Within US2, T015–T016 and T020 can proceed in parallel after the Foundation.
- US3 and US4 model work can proceed independently after Foundation except where US4 consumes M110/M111 integration from US2.
- T042–T044 can run in parallel after functional verification.

---

## Parallel Example: User Story 1

```text
Task T009: Extend EstwElement state callback in estw/element.h
Task T010: Apply transition notifications in estw/element.cpp
Task T013: Add K6 and Befahrbarkeitssperre regression cases in tests/mqtt_tests.cpp
```

## Parallel Example: Cross-Story Work

```text
Task T023: Add Weiche M103/M104 callback fields in estw/weiche.h
Task T029: Change HSV/VSV actions in mqtttelegram.h and mqttsignalqueue.h
Task T035: Build invalid-command matrix in tests/mqtt_tests.cpp
```

---

## Implementation Strategy

### MVP First: User Story 1

1. Complete Setup and Foundation.
2. Complete US1 K6/M106.
3. Build and run the K6-focused subset of the MQTT regression executable.
4. **STOP and VALIDATE**: verify K6 for all element target sets and M106 late subscription.

### Incremental Delivery

1. US1 delivers general element commands.
2. US2 adds the missing Signal commands.
3. US3 adds complete Weiche state reporting.
4. US4 completes signal-state reports and corrects M107/M108.
5. US5 closes malformed, stale and typeless write paths.
6. Final phase executes build, regressions and separate manual acceptance.

### Parallel Team Strategy

1. One worker completes Foundation.
2. After Foundation, one worker handles US1/US2 command flows, another US3 motor/closure reports, and another US4 action/retain work.
3. Merge through `tests/mqtt_tests.cpp` carefully because it is shared; apply story verification sections sequentially.
4. Run US5 rejection coverage after all command surfaces are stable.

---

## Notes

- `[P]` tasks use different files or non-conflicting sections.
- All model fields with canonical constraints are cited by exact entity and field from [data-model.md](./data-model.md).
- Existing K5/M105 behavior is verification-only in this feature and not duplicated implementation work.
- The actual manual Panel acceptance remains separate from successful automated CTest results.
