---

description: "Task list for Umstellsperre, AWU, K5 and M105"
---

# Tasks: Umstellsperre und AWU korrekt kombinieren

**Input**: Design documents from `/specs/007-umstellsperre-awu/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/mqtt-k5-m105.md, quickstart.md

**Tests**: Required by the specification, constitution and quickstart; test tasks are included.

**Organization**: Tasks are grouped by user story for independent implementation and verification.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Die [Projektanweisungen](../../AGENTS.md), der [Dokumentationskatalog](../../.agents/index.md) und die in [spec.md](spec.md) sowie [plan.md](plan.md) referenzierten Originalquellen wurden berücksichtigt. Originaldokumente unter `.agents/` bleiben unverändert.

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001 bis FR-003, BEST-001, BEST-003 | T004-T007, T012-T016 | T008-T011; WUE im Auffahrzustand, gerichtete/idempotente WUE/WUS |
| FR-004, FR-005, BEST-004, BEST-005 | T019-T021; vorhandenes `AWU()` und Guards | T017-T018; Besetzt, Sperre, Motorlauf und Verschluss richtig abgegrenzt |
| FR-006 bis FR-008, BEST-001, BEST-007 | T026-T031; Callback und M105-Adapter | T022-T025, T035; M105 `0/1`, Retain und keine periodische Wiederholung |
| FR-009, FR-010, BEST-002, BEST-007, BEST-008 | T004-T007, T032-T035 | T008-T009, T025, T035; K5 strikt, M105 als Eingang abgewiesen, Queue/Lebensdauer erhalten |
| FR-011, FR-012 | T011-T012: Motorstopp im Auffahrpfad | T011: Motor sofort aus, Stellung `0` bleibt, keine weiteren Motorschritte |
| SC-001 bis SC-006 | Story-Implementierungen | T008-T011, T017-T018, T022-T025, T032-T040 |

## Format: `- [ ] [ID] [P?] [Story?] Description`

- **[P]**: Parallel ausführbar in anderen Dateien ohne Abhängigkeit von noch offenen Aufgaben.
- **[Story]**: User-Story-Zuordnung nur in Story-Phasen.
- Alle Dateipfade beziehen sich auf das Projektverzeichnis.

## Phase 1: Setup

**Purpose**: Bestehende K1–K4-, WUS-, AWU- und M101/M102-Pfade als Ausgangsstand sichern.

- [X] T001 Verify existing K1–K4 parser, broker intake, AWU guards and Weiche test targets in `mqttmarking.h`, `mqttmarking.cpp`, `mqttbroker.cpp`, `estw/weiche.h`, `estw/weiche.cpp` and `CMakeLists.txt`.
- [X] T002 [P] Record baseline build and regression commands in `specs/007-umstellsperre-awu/quickstart.md`.
- [X] T003 [P] Verify current WUS, AWU, Weichenmelder and Fahrtstraßen coverage in `tests/mqtt_tests.cpp`, `tests/weiche_melder_tests.cpp`, `tests/rangierstrassen_tests.cpp` and `tests/zugstrassen_tests.cpp`.

---

## Phase 2: Foundational

**Purpose**: Gerichtete Sperränderung, K5-Event und M105-Callback-Grundlage schaffen.

**CRITICAL**: Keine User Story beginnt, bevor bestehende K1–K4/M101/M102-Pfade unverändert bleiben.

- [X] T004 Extend `ElementCommandAction` for K5/Umstellsperre and define Action 5 in `mqttmarking.h`.
- [X] T005 Parse K5 with exactly `id`, `action=5` and `value` 0/1 while preserving K1–K4 contracts in `mqttmarking.cpp`, citing `data-model.md` (`K5-Kommando.id`, `K5-Kommando.action`, `K5-Kommando.value`).
- [X] T006 Add M105 action and exact `/105` repeat-classification helper in `mqtttelegram.h` and `mqtttelegram.cpp`, citing `data-model.md` (`M105-Meldung.action`).
- [X] T007 Add directed Umstellsperre and WUS-toggle compatibility methods to `estw/weiche.h` and `estw/weiche.cpp`, citing `data-model.md` (`Weiche.umstellsperre`).
- [X] T008 Add parser regressions for K5 and preserve K1–K4 validity in `tests/mqtt_tests.cpp`.
- [X] T009 Add broker-intake regressions for anonymous K5 on the existing Weichen-ID set in `tests/mqtt_tests.cpp`.

**Checkpoint**: K5 ist typisiert und gerichteter Modellzustand ist verfügbar; K1–K4 bleiben kompatibel.

---

## Phase 3: User Story 1 - WUE an aufgefahrener Weiche (Priority: P1) 🎯 MVP

**Goal**: WUE entfernt die Umstellsperre auch bei aufgefahrener Weiche oder Stellung `0`, ohne andere Weichenzustände zu verändern.

**Independent Test**: WUS setzen, Weiche auffahren, WUE ausführen und Auffahrzustand, Stellung, Besetzt, Motorlauf und Verschluss vergleichen.

### Tests for User Story 1

- [X] T010 [US1] Add WUE/WUS model tests for directed values, running-motor rejection and idempotent repeated targets in `tests/mqtt_tests.cpp`; for every rejection assert a diagnostic and zero new M101, M102 and M105, citing `data-model.md` (`Weiche.umstellsperre`).
- [X] T011 [US1] Add the local-menu compatibility test for existing WUS toggle semantics and a model regression proving `Auffahren()` stops a running motor immediately and subsequent work keeps Stellung `0` in `tests/weiche_melder_tests.cpp` and `tests/mqtt_tests.cpp`.

### Implementation for User Story 1

- [X] T012 [US1] Implement WUE as a directed `false` target that is allowed while the Weiche is aufgefahren or in Stellung `0`, but rejected while the motor is running; stop motorlauf inside `Weiche::Auffahren()` before completing the Auffahrzustand change in `estw/weiche.cpp`, citing `data-model.md` (`Weiche.aufgefahren`, `Weiche.umstellsperre`).
- [X] T013 [US1] Preserve existing WUS set conditions for end position, Motorlauf and Auffahrzustand in `estw/weiche.cpp`.
- [X] T014 [US1] Route the existing local WUS menu action through a compatibility toggle wrapper in `lupe/lupeweiche.cpp` without changing menu or UI behavior.
- [X] T015 [US1] Process K5 value 0/1 in the existing Simulationsthread event loop and apply it to a resolved Weiche in `lupeform.cpp`, citing `data-model.md` (`Weiche.elementId`, `Weiche.aufgefahren`, `Weiche.umstellsperre`).
- [X] T016 [US1] Diagnose unknown/wrong-type K5 targets and model-level WUE/WUS rejections through the existing simulation diagnostic path in `lupeform.cpp`, including the element ID where available and no resulting M101, M102 or M105.

**Checkpoint**: WUE ist bei aufgefahrener Weiche wirksam; gerichtete K5-Ziele und lokaler WUS-Pfad bleiben kompatibel.

---

## Phase 4: User Story 2 - AWU nur bei unbesetzter Weiche (Priority: P1)

**Goal**: AWU bleibt bei gesetzter Umstellsperre blockiert, wird nach WUE bei unbesetzter Weiche wirksam und bei Besetzt niemals ausgeführt.

**Independent Test**: AWU mit gesetzter Sperre, nach WUE, bei Besetzt sowie bei Motorlauf und Verschluss prüfen.

### Tests for User Story 2

- [X] T017 [US2] Add AWU tests for set lock, unlocked, occupied, running motor and nonzero closure in `tests/mqtt_tests.cpp`; for every rejected case assert a diagnostic plus zero new M101/M102 and unchanged M105 state, citing `data-model.md` (`Weiche.besetzt`, `Weiche.umstellsperre`, `Weiche.Motor-/Verschlusszustand`).
- [X] T018 [US2] Add K4-after-K5 sequence tests proving WUE enables a later AWU, which reaches the end position right (`Stellung=1`) after AWU operation, but does not execute AWU itself in `tests/mqtt_tests.cpp`.

### Implementation for User Story 2

- [X] T019 [US2] Add the Besetzt guard to `Weiche::AWU()` in `estw/weiche.cpp` while retaining existing Sperre, Motorlauf, Verschluss and Auffahr guards, citing `data-model.md` (`Weiche.besetzt`, `Weiche.umstellsperre`, `Weiche.aufgefahren`, `Weiche.Motor-/Verschlusszustand`).
- [X] T020 [US2] Implement the AWU target as the right end position (`Stellung=1`) reached after AWU operation and keep M102/M101 ordering unchanged after WUE in `estw/weiche.cpp` and `lupeform.cpp`.
- [X] T021 [US2] Verify the AWU blocked-by-lock condition and subsequent WUE/AWU-to-right sequence at the K4 MQTT event path in `lupeform.cpp`, including rejection diagnosis with element ID and zero new M101/M102/M105 for rejected cases.

**Checkpoint**: AWU ist nur bei aufgefahrener, entsperrter und unbesetzter Weiche mit erfüllten Betriebsbedingungen wirksam.

---

## Phase 5: User Story 3 - Umstellsperrzustand als M105 verfolgen (Priority: P2)

**Goal**: Jede tatsächliche Sperränderung wird als M105 `0/1` gemeldet; K5 ist kein Meldungseingang.

**Independent Test**: WUE/WUS lokal, per K5 und über Reset ausführen; M105-Folge, Retain und fehlende periodische Wiederholung prüfen.

### Tests for User Story 3

- [X] T022 [US3] Add M105 serializer/topic tests in `tests/mqtt_tests.cpp`, citing `data-model.md` (`M105-Meldung.id`, `M105-Meldung.action`, `M105-Meldung.value`).
- [X] T023 [US3] Add real `Weiche` callback tests for WUE, WUS and Reset with unchanged-state suppression in `tests/mqtt_tests.cpp`, citing `data-model.md` (`Weiche.umstellsperre`).
- [X] T024 [US3] Add M105 Retain, late subscription, publish-error and no-periodic-repeat tests while M100 and signal repeats remain active in `tests/mqtt_tests.cpp`.
- [X] T025 [US3] Add incoming M105, invalid K5 values, retained K5, wrong IDs/actions/types and K6+ rejection tests in `tests/mqtt_tests.cpp`, citing `data-model.md` (`K5-Kommando.value` and `M105-Meldung.value`).

### Implementation for User Story 3

- [X] T026 [US3] Add optional `onUmstellsperreChanged` callback to `WeicheInitData` in `estw/weiche.h`.
- [X] T027 [US3] Notify M105 callback only after actual Sperrzustandschanges in directed setter, local toggle and Reset paths in `estw/weiche.cpp`.
- [X] T028 [US3] Extend the internal Weichen adapter to publish M105 Action 105 with values 0/1 and diagnose failures in `mqttweichenadapter.h`, citing `data-model.md` (`M105-Meldung.id`, `M105-Meldung.action`, `M105-Meldung.value`).
- [X] T029 [US3] Bind M105 callbacks for simulated Weichen and publish through the existing Broker in `lupeform.cpp`, citing `data-model.md` (`Weiche.elementId`, `M105-Meldung.id`, `M105-Meldung.value`).
- [X] T030 [US3] Exclude canonical M105 topics from the periodic repeat loop while preserving Retain in `mqtttelegram.cpp` and `mqttbroker.cpp`, citing `data-model.md` (`M105-Meldung.action`).
- [X] T031 [US3] Keep K5/M105 synchronization based on model transitions and avoid synthetic M105 from command intake alone in `lupeform.cpp` and `estw/weiche.cpp`.

**Checkpoint**: M105 ist retained, änderungsbasiert und getrennt von M101/M102; K5 selbst erzeugt keine Erfolgsmeldung.

---

## Phase 6: Integration & Negative-Path Polish

**Purpose**: Queue, Diagnose, Lebensdauer und Bestandsschutz vollständig integrieren.

- [X] T032 Preserve precise K5 parser/ID-set diagnoses with element ID in `mqttmarking.cpp` and `mqttbroker.cpp`.
- [X] T033 Keep anonymous permission limited to K1–K5 and reject all other incoming actions in `mqttbroker.cpp`.
- [X] T034 Reuse generation reset/stop behavior for K5 in `mqttbroker.cpp` and `lupeform.cpp`.
- [X] T035 Add shared overflow, stale generation, reset and broker-restart lifecycle cases covering K5 in `tests/mqtt_tests.cpp`.

---

## Phase 7: Polish & Validation

- [X] T036 [P] Add Feature 007 to project overviews in `AGENTS.md` and `.agents/index.md` without changing authoritative `.agents/` rules.
- [X] T037 Run the full CMake build and record the result in `specs/007-umstellsperre-awu/quickstart.md`.
- [X] T038 Run `mqtt`, `weiche_melder`, `rangierstrassen` and `zugstrassen` CTest regressions and record outcomes in `specs/007-umstellsperre-awu/quickstart.md`.
- [X] T039 Perform automated quickstart scenarios and document remaining manual LAN/UI acceptance separately in `specs/007-umstellsperre-awu/quickstart.md`.
- [X] T040 Run `git diff --check` and review changed C++ files for C++20/RAII/right-const/trailing-return rules.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup**: Keine Abhängigkeiten.
- **Foundation**: Hängt von T001-T003 ab und blockiert alle Stories.
- **US1**: Hängt von T004-T009 ab; empfohlener MVP.
- **US2**: Hängt von Foundation und dem gerichten Sperrsetter ab.
- **US3**: Hängt von Foundation; Callback T026–T027 und Adapter T028 gehen T029–T031 voraus.
- **Integration**: Hängt von K5-Ausführung und Callbackpfaden ab.
- **Polish**: Nach allen Stories.

### User Story Order

1. **US1**: WUE im Auffahrzustand und K5 als gerichtete Sperre.
2. **US2**: AWU/Besetzt und Sperrfolge.
3. **US3**: M105-Rückmeldung und Retain.

### Parallel Opportunities

- T002 und T003 können parallel laufen.
- T011, T024 und andere Tasks in `tests/mqtt_tests.cpp` beziehungsweise `weiche_melder_tests.cpp` nutzen teils verschiedene Dateien; Änderungen im selben File bleiben sequenziell.
- T036 kann parallel zur Abschlussverifikation laufen.

## Parallel Example: Setup

```text
Task: "T002 Record baseline commands in specs/007-umstellsperre-awu/quickstart.md"
Task: "T003 Verify existing test coverage in test source files"
```

## Implementation Strategy

### MVP First (User Story 1)

1. Foundation abschließen.
2. K5/WUE im Auffahrzustand implementieren und M105 zunächst außerhalb des MVP nur vorbereiten.
3. US1 unabhängig mit parser-, Modell- und Brokerfällen validieren.

### Incremental Delivery

1. US1 liefert gerichtete WUE/WUS und aufgefahrenes Entsperren.
2. US2 sichert AWU/Besetzt und die Endlage rechts nach Bedienung AWU.
3. US3 ergänzt M105.
4. Integration und Polish härten Lebensdauer, Dokumentation und Regressionen.

## Notes

- `WUS` darf nicht als Toggle über K5 implementiert werden; K5-Werte sind Zielzustände.
- WUE ändert keine Stellung, keinen Auffahrzustand und keinen Besetztzustand.
- AWU bleibt bei gesetzter Umstellsperre abgewiesen und bei besetzt zwingend wirkungslos.
