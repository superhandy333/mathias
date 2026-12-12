---

description: "Task list for K3, K4 and M102 implementation"
---

# Tasks: Weichen per K3/K4 behandeln und M102 melden

**Input**: Design documents from `/specs/006-weichen-k3-auffahren/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/mqtt-k3-k4-m102.md, quickstart.md

**Tests**: Required by the specification, constitution and quickstart; test tasks are included.

**Organization**: Tasks are grouped by user story for independent implementation and verification.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Die [Projektanweisungen](../../AGENTS.md), der [Dokumentationskatalog](../../.agents/index.md) und die in [spec.md](spec.md) sowie [plan.md](plan.md) referenzierten Originalquellen wurden berücksichtigt. Originaldateien unter `.agents/` bleiben unverändert.

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001 bis FR-004, BEST-001 bis BEST-003 | T004-T008, T011-T015; vorhandenes `Auffahren()` | T009, T010, T016; K3 ist parameterlos, wirkt nur auf Weichen und entspricht AUFF |
| FR-005, FR-007 bis FR-009, BEST-005, BEST-006 | T017-T021; vorhandenes `AWU()` und Guards | T022-T023; K4 entspricht AWU, abgewiesene Fälle bleiben unverändert |
| FR-006, FR-007, FR-012, BEST-004, BEST-007 | T004, T028-T037; Callback am Auffahrzustandsübergang und M102-Wiederholungsfilter | T028-T031, T039-T041; M102 `0/1`, Retain, keine periodische Wiederholung |
| FR-009 bis FR-014, BEST-002, BEST-007, BEST-008 | T005-T008, T022-T027 | T023-T027, T039-T041; K1/K2 unverändert, K3/K4 begrenzt, K5+ und Meldungen abgewiesen |
| SC-001 bis SC-005 | Story-Implementierungen | T009-T011, T016-T018, T022-T024, T028-T037, T039-T041 |

## Format: `- [ ] [ID] [P?] [Story?] Description`

- **[P]**: Parallel ausführbar in anderen Dateien ohne Abhängigkeit von noch offenen Aufgaben.
- **[Story]**: User-Story-Zuordnung nur in Story-Phasen.
- Alle Dateipfade beziehen sich auf das Projektverzeichnis.

## Phase 1: Setup

**Purpose**: Bestehende K1/K2- und M101-Weichenpfade gegen unbeabsichtigte Änderungen absichern.

- [X] T001 Verify the existing command parser, broker intake, Weiche callbacks and test targets in `mqttmarking.h`, `mqttmarking.cpp`, `mqttbroker.cpp`, `estw/weiche.h`, `estw/weiche.cpp` and `CMakeLists.txt`.
- [X] T002 [P] Record the baseline K3/K4/M102 build and test commands in `specs/006-weichen-k3-auffahren/quickstart.md`.
- [X] T003 [P] Verify the current K1/K2/M101 and local AUFF/AWU regression coverage in `tests/mqtt_tests.cpp`, `tests/weiche_melder_tests.cpp`, `tests/rangierstrassen_tests.cpp` and `tests/zugstrassen_tests.cpp`.

---

## Phase 2: Foundational

**Purpose**: Gemeinsame Parser-, Ereignis- und Zustandsänderungsgrundlage für K3/K4/M102 schaffen.

**CRITICAL**: Keine User-Story-Aufgabe beginnt, bevor K1/K2/M101 unverändert bleiben.

- [X] T004 Make `ElementCommand.value` optional and extend `ElementCommandAction` for K3/AUFF and K4/AWU in `mqttmarking.h`, citing `data-model.md` (`Elementkommando.value`).
- [X] T005 Refactor `parseElementCommand()` to accept exactly two fields without `value` for actions 3/4 and preserve the required three-field contract for actions 1/2 in `mqttmarking.cpp`, citing `data-model.md` (`K3-Kommando.id`, `K3-Kommando.action`, `K4-Kommando.id`, `K4-Kommando.action`).
- [X] T006 Extend canonical topic-action validation to Actions 1 through 4 in `mqttmarking.cpp`, while rejecting M101/M102 and K5+.
- [X] T007 Route K3/K4 through the existing Weichen-ID set and preserve the K1 marking-ID set in `mqttbroker.cpp`.
- [X] T008 Add the optional M102 action constant and exact `/102` repeat-classification helper in `mqtttelegram.h` and `mqtttelegram.cpp`, citing `data-model.md` (`M102-Meldung.action`).
- [X] T009 Add parser regressions proving K1/K2 remain valid and K3/K4 are strictly parameterless in `tests/mqtt_tests.cpp`.

**Checkpoint**: K1/K2 bleiben grün; K3/K4 können typisiert, begrenzt und ohne `value` aufgenommen werden; M102 ist vom Wiederholungsfilter adressierbar.

---

## Phase 3: User Story 1 - Weiche per K3 auffahren (Priority: P1) 🎯 MVP

**Goal**: K3/AUFF setzt eine vorhandene Weiche mit denselben Folgen wie die lokale Bedienung auf aufgefahren.

**Independent Test**: Parameterloses K3 an eine Endlage senden, Auffahrzustand und Stellung prüfen; K3 wiederholen und idempotentes Verhalten prüfen.

### Tests for User Story 1

- [X] T010 [US1] Add K3 parser, topic and anonymous broker-intake cases in `tests/mqtt_tests.cpp`, citing `data-model.md` (`K3-Kommando.id`, `K3-Kommando.action`, `Elementkommando.value`).
- [X] T011 [US1] Add K3-to-`Weiche::Auffahren()` model cases for end position, no end position and repeated K3 in `tests/mqtt_tests.cpp`.

### Implementation for User Story 1

- [X] T012 [US1] Process K3 events in the existing Simulationsthread event loop in `lupeform.cpp`.
- [X] T013 [US1] Resolve only an active `Weiche` for K3 and invoke its existing `Auffahren()` operation in `lupeform.cpp`, citing `data-model.md` (`Weiche.elementId` and `Weiche.aufgefahren`).
- [X] T014 [US1] Refresh the existing Lupe presentation after K3 without changing local selection or other elements in `lupeform.cpp`.
- [X] T015 [US1] Diagnose missing, wrong-type or stale K3 targets with element ID via the existing simulation diagnostic path in `lupeform.cpp`.
- [X] T016 [US1] Verify K3 and local AUFF preserve Rangier-/Zugstraßen rejection for an aufgefahrene Weiche in `tests/rangierstrassen_tests.cpp` and `tests/zugstrassen_tests.cpp`.

**Checkpoint**: US1 ist der MVP; K3 entspricht lokaler AUFF-Bedienung und bleibt unabhängig von M102 implementierbar, obwohl M102 später denselben Zustand meldet.

---

## Phase 4: User Story 2 - Aufgefahrene Weiche per K4 zurückumstellen (Priority: P1)

**Goal**: K4/AWU verwendet die vorhandenen Guards, hebt den Auffahrzustand und startet den vorhandenen WU-Ablauf.

**Independent Test**: K4 aus zulässigem Auffahrzustand senden und anschließend bei nicht aufgefahren, Motorlauf, Verschluss, Besetzt und Umstellsperre alle Ablehnungsfälle prüfen.

### Tests for User Story 2

- [X] T017 [US2] Add K4 parser, topic and anonymous broker-intake cases in `tests/mqtt_tests.cpp`, citing `data-model.md` (`K4-Kommando.id`, `K4-Kommando.action`, `Elementkommando.value`).
- [X] T018 [US2] Add `AWU()` success, wrong-state, running-motor, locked, occupied and switching-block tests in `tests/mqtt_tests.cpp`.

### Implementation for User Story 2

- [X] T019 [US2] Process K4 events in the Simulationsthread event loop in `lupeform.cpp`.
- [X] T020 [US2] Invoke the existing `Weiche::AWU()` for K4 and detect whether the Auffahrzustand changed from true to false for diagnostics in `lupeform.cpp`, citing `data-model.md` (`Weiche.aufgefahren` and `Weiche.Motor-/Schutzzustand`).
- [X] T021 [US2] Keep AWU rejection and WU continuation behavior identical to local `AWU()` in `lupeform.cpp` without duplicating guards.

**Checkpoint**: K4 kann unabhängig geprüft werden; wirksames AWU hebt den Auffahrgrund auf, ungültige Zustände bleiben wirkungslos.

---

## Phase 5: User Story 3 - Ungültige K3/K4 wirkungslos ablehnen (Priority: P1)

**Goal**: Parameter, Actions, IDs, Typen, Retain, Meldungen, Generation und Queuegrenze können keine unerlaubte Wirkung auslösen.

**Independent Test**: Alle negativen Fälle des MQTT-Vertrags nacheinander senden und K3/K4-Zustandsinvarianz sowie Diagnose prüfen.

### Tests for User Story 3

- [X] T022 [US3] Add invalid K3/K4 JSON, present `value`, wrong field count, bool/string IDs, duplicate fields and topic/action mismatch cases in `tests/mqtt_tests.cpp`, citing `data-model.md` (`K3-Kommando.id`, `K3-Kommando.action`, `K4-Kommando.id`, `K4-Kommando.action`, `Elementkommando.value`).
- [X] T023 [US3] Add retained K3/K4, incoming M101/M102, K5+, unknown/wrong type, QoS-1 DUP and stale-generation tests in `tests/mqtt_tests.cpp`.
- [X] T024 [US3] Add shared 4096-event overflow, reset and broker-restart lifecycle cases covering K3/K4 in `tests/mqtt_tests.cpp`.

### Implementation for User Story 3

- [X] T025 [US3] Preserve precise K3/K4 parser and ID-set rejection diagnoses with element ID where available in `mqttmarking.cpp` and `mqttbroker.cpp`.
- [X] T026 [US3] Keep anonymous permission limited to K1/K2/K3/K4 and reject all other incoming actions in `mqttbroker.cpp`.
- [X] T027 [US3] Reuse reset, stop and generation invalidation for K3/K4 alongside K1/K2 in `mqttbroker.cpp` and `lupeform.cpp`.

**Checkpoint**: Nur K1/K2/K3/K4 sind freigegeben; alle Meldungen und weiteren Actions bleiben wirkungslos.

---

## Phase 6: User Story 4 - Auffahrzustand als M102 verfolgen (Priority: P1)

**Goal**: Jede tatsächliche Änderung des Auffahrzustands wird als M102 `0/1` gemeldet, einschließlich lokalem AUFF/AWU und Reset.

**Independent Test**: AUFF, K3, AWU, K4 und Reset auslösen und M102-Folge, Retain, fehlende Wiederholung sowie getrennte M101-Ausgaben prüfen.

### Tests for User Story 4

- [X] T028 [US4] Add M102 serializer and topic tests for `0/1` in `tests/mqtt_tests.cpp`, citing `data-model.md` (`M102-Meldung.id`, `M102-Meldung.action`, `M102-Meldung.value`).
- [X] T029 [US4] Add real `Weiche` callback tests for `Auffahren()`, `AWU()` and `reset()` with unchanged-state suppression in `tests/mqtt_tests.cpp`, citing `data-model.md` (`Weiche.aufgefahren`).
- [X] T030 [US4] Add M101/M102 sequence tests for K3 from end position and K4 from aufgefahren state in `tests/mqtt_tests.cpp`.
- [X] T031 [US4] Add M102 Retain, late subscription, publish-error and no-periodic-repeat tests while M100 and signal repeats remain active in `tests/mqtt_tests.cpp`.

### Implementation for User Story 4

- [X] T032 [US4] Add an optional `onAufgefahrenChanged` callback to `WeicheInitData` in `estw/weiche.h`.
- [X] T033 [US4] Notify the callback only after actual Auffahrzustandsänderungen in `Weiche::Auffahren()`, `Weiche::AWU()` and `Weiche::reset()` in `estw/weiche.cpp`.
- [X] T034 [US4] Extend the internal Weichen adapter to publish boolean M102 with Action 102 and diagnose queue failures in `mqttweichenadapter.h`.
- [X] T035 [US4] Bind M102 callbacks for simulated Weichen and publish through the existing Broker in `lupeform.cpp`.
- [X] T036 [US4] Exclude canonical M102 topics alongside M101 topics from the periodic repeat loop while retaining M102 state in `mqttbroker.cpp` and `mqtttelegram.cpp`.
- [X] T037 [US4] Keep M101 and M102 publication order tied to their respective actual model transitions and avoid command-triggered synthetic reports in `lupeform.cpp` and `estw/weiche.cpp`.

**Checkpoint**: M102 ist unabhängig abonnierbar, retained und änderungsbasiert; M101 bleibt ausschließlich Stellungsmeldung.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Dokumentation, Builds, Regressionen und C++-Konventionsprüfung abschließen.

- [X] T038 [P] Add Feature 006 to the project overview links in `AGENTS.md` and `.agents/index.md` without changing authoritative `.agents/` rules.
- [X] T039 Run the full CMake build and record the actual result in `specs/006-weichen-k3-auffahren/quickstart.md`.
- [X] T040 Run `mqtt`, `weiche_melder`, `rangierstrassen` and `zugstrassen` CTest regressions and record all outcomes in `specs/006-weichen-k3-auffahren/quickstart.md`.
- [X] T041 Perform the automated quickstart scenarios and document remaining manual LAN/UI acceptance separately in `specs/006-weichen-k3-auffahren/quickstart.md`.
- [X] T042 Run `git diff --check` and review changed C++ files for C++20, RAII, right-const, trailing return types and no manual ownership.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Keine Abhängigkeiten.
- **Foundational (Phase 2)**: Hängt von T001-T003 ab und blockiert alle User Stories.
- **US1 (Phase 3)**: Hängt von T004-T009 ab und ist der empfohlene MVP.
- **US2 (Phase 4)**: Hängt von Foundation ab; nutzt denselben Parser/Queuepfad wie US1.
- **US3 (Phase 5)**: Hängt von Foundation und K3/K4-Vertragsformen ab; kann nach T004-T008 parallel vorbereitet werden.
- **US4 (Phase 6)**: Hängt von Foundation ab; Modellcallback T032-T033 ist Voraussetzung für Broker-/Adapterprüfung T034-T037.
- **Polish (Phase 7)**: Nach allen gewünschten Stories.

### User Story Completion Order

1. **US1**: K3/AUFF als MVP.
2. **US2**: K4/AWU als Gegenoperation.
3. **US3**: Vollständige Eingangsabwehr und Lebensdauer.
4. **US4**: M102 als Istzustandsmeldung.

### Parallel Opportunities

- T002 und T003 können parallel ausgeführt werden.
- T009 und vorbereitende Story-Tests in `tests/mqtt_tests.cpp` müssen wegen desselben Files sequenziell zusammengeführt werden.
- T011, T018 und T028 modellieren unterschiedliche Storys, teilen aber `tests/mqtt_tests.cpp`; keine [P]-Markierung.
- T038 ist parallel zur abschließenden Verifikation möglich.
- Build- und CTest-Aufgaben sind sequenziell: T039 vor T040.

## Parallel Example: Setup

```text
Task: "T002 Record baseline commands in specs/006-weichen-k3-auffahren/quickstart.md"
Task: "T003 Verify existing regression coverage in tests/mqtt_tests.cpp and related test files"
```

## Implementation Strategy

### MVP First (User Story 1)

1. Phase 1 und Foundation abschließen.
2. T010-T016 umsetzen und ausschließlich K3/AUFF validieren.
3. K1/K2/M101 und lokale Auffahrfolgen als Regression bestätigen.

### Incremental Delivery

1. K3/AUFF liefern und testen.
2. K4/AWU mit allen Guards ergänzen.
3. Negative Eingangs-, DUP-, Queue- und Lebensdauerfälle härten.
4. M102 am Modellzustandsübergang ergänzen und Retain-/Wiederholungsverhalten validieren.
5. Vollständigen Build, Regressionen und manuelle Abnahmen dokumentieren.

## Notes

- Alle eingeschränkten Datenmodellfelder sind an ihren implementierenden Aufgaben zitiert.
- K3/K4 bleiben parameterlos; ein `value` ist kein Defaultwert.
- M102 entsteht nur aus tatsächlichen `aufgefahren`-Übergängen, niemals als K3-/K4-Erfolgsmeldung.
- Modellmutationen bleiben im Simulationsthread; Broker und Parser besitzen keine Modellreferenz.
