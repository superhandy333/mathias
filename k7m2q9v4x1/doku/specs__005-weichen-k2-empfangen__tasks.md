---

description: "Task list for K2 switch command and M101 report"
---

# Tasks: Weichenkommando K2 empfangen

**Input**: Design documents from `/specs/005-weichen-k2-empfangen/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/mqtt-weichenkommandos.md, quickstart.md

**Tests**: Requested by the specification, constitution and quickstart; test tasks are included.

**Organization**: Tasks are grouped by user story to enable independent implementation and verification.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Die [Projektanweisungen](../../AGENTS.md), der [Dokumentationskatalog](../../.agents/index.md) und alle in [spec.md](spec.md) sowie [plan.md](plan.md) referenzierten Originalquellen wurden berücksichtigt. Originaldateien unter `.agents/` bleiben fachlich unverändert. Feature-004-Artefakte sind nur historischer Kontext für die erforderliche Ablösung von Action 6.

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001 bis FR-003 | T006-T008, T014-T016; vorhandene Weichenprüfung über `Weiche::requestStellung()` | T009-T013, T017-T019; K2 bewegt nur Weichen und WUL/WUR/WU treffen die festgelegten Ziele |
| FR-004 bis FR-007, BEST-001, BEST-002 | T020-T023; vorhandenes `onStellungChanged` und Adaptermuster | T024-T026; M101 meldet tatsächliche Änderungen, Retain und keine periodische Weichenwiederholung |
| FR-008 bis FR-012, BEST-004, BEST-005 | T004-T008, T027-T031 | T032-T035; nur K1/K2 sind Eingang, Generation, DUP, Lebensdauer und Queuegrenze erhalten |
| BEST-003, BEST-006 | Vorhandene `Weiche`-Schutzregeln, Elementtyp und Datenmodell bleiben unverändert | T013, T018, T035, T037; gesperrte Bedienung und Datenladeregressionen bleiben erhalten |
| SC-001 bis SC-005 | In allen Story-Phasen | T012, T018, T024-T026, T032-T037; alle Szenarien und messbaren Kriterien abgedeckt |

## Format: `- [ ] [ID] [P?] [Story?] Description`

- **[P]**: Parallel ausführbar in anderen Dateien ohne Abhängigkeit von noch offenen Aufgaben.
- **[Story]**: Zuordnung der User Story, nur in Story-Phasen.
- Alle Dateipfade beziehen sich auf das Projektverzeichnis.

## Phase 1: Setup

**Purpose**: Bestehenden Build- und Teststand dokumentiert als Ausgangspunkt sichern.

- [X] T001 Verify the existing configuration and baseline MQTT/Weiche test targets using `CMakeLists.txt` and record the pre-change command set in `specs/005-weichen-k2-empfangen/quickstart.md`.
- [X] T002 [P] Verify the current K1 parser, bounded command events and generation API in `mqttmarking.h`, `mqttmarking.cpp`, `mqttbroker.h` and `mqttbroker.cpp`.
- [X] T003 [P] Verify the current Weichenstellung adapter, Action-6 migration point and repeat filter in `mqttweichenadapter.h`, `mqtttelegram.h` and `mqtttelegram.cpp`.

---

## Phase 2: Foundational

**Purpose**: K1 und K2 in einer gemeinsamen, generationsgebundenen und begrenzten Kommandoinfrastruktur tragen, ohne Modellzugriffe im Netzwerkthread.

**CRITICAL**: Keine User-Story-Aufgabe beginnt, bevor K1 durch die gemeinsame Infrastruktur unverändert bleibt.

- [X] T004 Define the shared command event representation with action-specific K1/K2 variants, generation, diagnosis and optional element ID in `mqttmarking.h`, citing `data-model.md` (`K2-Kommando.generation` and `M101-Meldung.id`, `M101-Meldung.action`, `M101-Meldung.value`).
- [X] T005 Parse canonical `estw3/elemente/<id>/2` commands into the K2 variant and enforce exact JSON fields in `mqttmarking.cpp`, citing `data-model.md` (`K2-Kommando.id`, `K2-Kommando.action` and `K2-Kommando.value`).
- [X] T006 Extend `MqttBroker` command intake to select the K1 or K2 parser without accepting other incoming actions in `mqttbroker.cpp`.
- [X] T007 Store separate allowed ID sets for K1 signals/blind targets and K2 switches, and check the matching set before queueing in `mqttbroker.h` and `mqttbroker.cpp`, citing `data-model.md` (`Weiche.elementId`).
- [X] T008 Expose a bounded command enable/reset/stop API that preserves the existing K1 lifecycle and adds the K2 ID set in `mqttbroker.h`, `mqttbroker.cpp` and `lupeform.h`.
- [X] T009 Add parser and broker regression cases proving valid K1 still works and an unsupported action or report cannot enter the shared queue in `tests/mqtt_tests.cpp`.

**Checkpoint**: Gemeinsame Infrastruktur akzeptiert K1 wie zuvor, hält K2 vom Netzwerkthread aus dem Modell fern und grenzt unbekannte Actions strikt aus.

---

## Phase 3: User Story 1 - Weiche gerichtet umstellen (Priority: P1) 🎯 MVP

**Goal**: Ein gültiges K2 mit `-1` oder `1` erreicht über die vorhandenen Weichenregeln gezielt die Endlage links oder rechts.

**Independent Test**: K2 mit `value=-1` und `value=1` in der laufenden Simulation senden und die tatsächlich erreichten Endlagen sowie idempotente Wiederholung prüfen.

### Tests for User Story 1

- [X] T010 [US1] Add WUL/WUR parser cases for valid and id/action mismatches according to `contracts/mqtt-weichenkommandos.md` in `tests/mqtt_tests.cpp`, citing `data-model.md` (`K2-Kommando.id`, `K2-Kommando.action`, `K2-Kommando.value`).
- [X] T011 [US1] Add real `Weiche` model tests for directed left/right requests, protection rejection and repeated target requests in `tests/mqtt_tests.cpp`.
- [X] T012 [US1] Add broker transport coverage proving anonymous K2 reaches the bounded event queue and QoS-1 PUBACK precedes model execution in `tests/mqtt_tests.cpp`.

### Implementation for User Story 1

- [X] T013 [US1] Implement a project-internal K2 parameter-to-target helper for directed values `-1` and `1` in `mqttmarking.cpp`, citing `data-model.md` (`K2-Kommando.value`).
- [X] T014 [US1] Collect K1 and K2 allowed element IDs during active simulation initialization in `lupeform.cpp`.
- [X] T015 [US1] Process K2 events from the shared command queue in `lupeform.cpp`, resolving only `Weiche` objects through the active `Estw` model.
- [X] T016 [US1] Apply directed K2 targets through `Weiche::requestStellung()` and refresh the switch presentation in `lupeform.cpp`, citing `data-model.md` (`Weiche.Umstellzustand`).
- [X] T017 [US1] Diagnose model-level rejection or unreachable directed requests with element ID via `showSimulationMessage()` in `lupeform.cpp`.

**Checkpoint**: US1 ist als MVP unabhängig prüfbar; K2 `-1`/`1` fordert vorhandene Weichen gerichtet an, ohne K1 oder Schutzregeln zu verändern.

---

## Phase 4: User Story 2 - Weiche mit WU gegensätzlich umstellen (Priority: P1)

**Goal**: K2 mit `value=0` bestimmt aus der beim Verarbeiten gültigen Iststellung das Gegen-Ziel; Stellung `0` zielt nach rechts.

**Independent Test**: Für Stellung links, rechts und `0` jeweils WU senden und die abgeleitete Zielrichtung sowie Sperrauswirkungen prüfen.

### Tests for User Story 2

- [X] T018 [US2] Add WU model tests for starting states Links, Rechts and None and assert targets Rechts, Links and Rechts in `tests/mqtt_tests.cpp`, citing `data-model.md` (`Weiche.stellung` and `K2-Kommando.value`).
- [X] T019 [US2] Add a running-motor WU test proving the value is resolved from the current position at command processing time in `tests/mqtt_tests.cpp`.

### Implementation for User Story 2

- [X] T020 [US2] Extend the internal K2 parameter-to-target helper to resolve value `0` from current `Weiche::getStellung()` in `mqttmarking.cpp`, citing `data-model.md` (`Weiche.stellung` and `K2-Kommando.value`).
- [X] T021 [US2] Route WU through `Weiche::requestStellung()` with the derived target in the K2 event handler in `lupeform.cpp`.
- [X] T022 [US2] Keep rejection diagnosis and idempotent behavior specific to the derived WU target in `lupeform.cpp`.

**Checkpoint**: WU ist unabhängig aus allen drei Stellungen prüfbar; die Abbildung bleibt im Simulationsthread und erfindet bei `0` keine falsche Zielmeldung.

---

## Phase 5: User Story 3 - Tatsächliche Stellung als M101 verfolgen (Priority: P1)

**Goal**: Jede tatsächliche Weichenstellungsänderung wird als M101/Action 101 mit korrekter Reihenfolge, Retain und ohne periodische Weichenwiederholung gemeldet.

**Independent Test**: Eine Weiche lokal und per K2 zwischen Endlagen bewegen, Auffahren/Reset auslösen und die M101-Folge, Retain-Auslieferung sowie fehlende Wiederholung vergleichen.

### Tests for User Story 3

- [X] T023 [US3] Update telegram serialization and topic tests to expect `action=101` and `estw3/elemente/<id>/101` in `tests/mqtt_tests.cpp`, citing `data-model.md` (`M101-Meldung.id`, `M101-Meldung.action`, `M101-Meldung.value`).
- [X] T024 [US3] Add end-to-end M101 sequence tests for leaving and reaching end positions in both directions using the real `Weiche` model and adapter in `tests/mqtt_tests.cpp`.
- [X] T025 [US3] Add M101 broker tests for Retain, late subscription and suppression of the five-second repeat while M100 and signal repeats remain active in `tests/mqtt_tests.cpp`.
- [X] T026 [US3] Add Auffahren, reset, unchanged-position and publish-error cases for M101 in `tests/mqtt_tests.cpp`.

### Implementation for User Story 3

- [X] T027 [US3] Change the internal Weichenstellung report action from 6 to 101 in `mqtttelegram.h` and keep the existing adapter payload validation in `mqttweichenadapter.h`, citing `data-model.md` (`M101-Meldung.action` and `M101-Meldung.value`).
- [X] T028 [US3] Update canonical Weichenstellung topic filtering from `/6` to `/101` without excluding M100 or signal topics in `mqtttelegram.cpp`.
- [X] T029 [US3] Keep the existing per-step `Weiche` change callback and migrate every M101 publication call to the new action in `mqttweichenadapter.h` and `lupeform.cpp`.
- [X] T030 [US3] Ensure M101 remains retained but is excluded only from the periodic repeat loop in `mqttbroker.cpp`.
- [X] T031 [US3] Verify queue-error diagnosis does not roll back a completed switch mutation or invent a retry on unchanged state in `mqttweichenadapter.h` and `lupeform.cpp`.

**Checkpoint**: M101 ist unabhängig abonnierbar; Action 6 wird nicht mehr parallel ausgegeben, und tatsächliche Stellungsfolgen bleiben vollständig.

---

## Phase 6: User Story 4 - Ungültige Kommandos ohne Nebenwirkung abweisen (Priority: P2)

**Goal**: Unzulässige K2- und M101-Eingänge, fremde IDs/Typen, Duplikate, Retain-Flags, überholte Generationen und Queueüberlauf bleiben ohne Modellnebenwirkung.

**Independent Test**: Sämtliche im MQTT-Vertrag genannten Fehlerfälle gegen Broker und Simulation ausführen und keine Weichenänderung sowie keine M101-Änderung beobachten.

### Tests for User Story 4

- [X] T032 [US4] Add invalid K2 JSON, integer type, value, field count, duplicate field and topic mismatch cases in `tests/mqtt_tests.cpp`, citing `data-model.md` (`K2-Kommando.id`, `K2-Kommando.action`, `K2-Kommando.value`).
- [X] T033 [US4] Add retained K2, M101-as-input, unsupported action and QoS-1 DUP/new-packet tests in `tests/mqtt_tests.cpp`.
- [X] T034 [US4] Add unknown ID, wrong element type, stale generation and queue overflow cases in `tests/mqtt_tests.cpp`, citing `data-model.md` (`K2-Kommando.generation`).
- [X] T035 [US4] Add simulation reset/end/restart tests proving no old K2 or M101 Retain state survives in `tests/mqtt_tests.cpp`.

### Implementation for User Story 4

- [X] T036 [US4] Map K2 parsing and target-set rejection to precise event diagnoses with element ID where available in `mqttmarking.cpp` and `mqttbroker.cpp`.
- [X] T037 [US4] Reuse reset, stop and generation invalidation for K2 together with K1 and clear all pending command events on simulation end in `mqttbroker.cpp` and `lupeform.cpp`.
- [X] T038 [US4] Keep anonymous permission limited to valid K1 and K2 commands while rejecting M101 and every other incoming action in `mqttbroker.cpp`.
- [X] T039 [US4] Extend overflow and rejection reporting through the existing simulation timer without creating unbounded retry state in `lupeform.cpp` and `mqttbroker.cpp`.

**Checkpoint**: Ungültige, veraltete, fremde oder überlastete Kommandos sind ohne Wirkung; die Freigabe bleibt exakt auf K1 und K2 begrenzt.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Bestehende Regeln dokumentieren, integrieren und mit automatisierten sowie offen ausgewiesenen manuellen Prüfungen abschließen.

- [X] T040 [P] Link the completed feature-005 artifacts from the project overview in `AGENTS.md` without changing original `.agents/` technical rules.
- [X] T041 Run the main CMake build for the implemented feature and record the actual result in `specs/005-weichen-k2-empfangen/quickstart.md`.
- [X] T042 Run `mqtt`, `weiche_melder`, `rangierstrassen` and `zugstrassen` CTest regressions and record passed or failed cases in `specs/005-weichen-k2-empfangen/quickstart.md`.
- [X] T043 Perform all automated quickstart contract scenarios from `specs/005-weichen-k2-empfangen/contracts/mqtt-weichenkommandos.md` and record remaining manual LAN/UI acceptance separately in `specs/005-weichen-k2-empfangen/quickstart.md`.
- [X] T044 Run `git diff --check` and review changed files for C++20/right-const/trailing-return/RAII compliance before completion.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Keine Abhängigkeiten.
- **Foundational (Phase 2)**: Hängt von T001-T003 ab und blockiert alle Story-Phasen.
- **US1 (Phase 3)**: Hängt von T004-T009 ab; bildet den empfohlenen MVP.
- **US2 (Phase 4)**: Hängt von Foundation und T013-T017 ab, weil es denselben K2-Ausführungspfad erweitert.
- **US3 (Phase 5)**: Hängt von Foundation ab; kann nach T004-T009 parallel zu US1/US2 begonnen werden, integriert aber dessen Bewegungsprüfung für End-to-End-Szenarien.
- **US4 (Phase 6)**: Hängt von Foundation und den K2-/M101-Verträgen ab; parsernahe Testanteile können parallel nach T005 beginnen.
- **Polish (Phase 7)**: Erst nach den gewünschten Storys; Build und CTest nach Implementierung.

### User Story Completion Order

1. **US1 (MVP)**: Gerichtete K2-Anforderungen vollständig.
2. **US2**: WU als Erweiterung desselben K2-Verarbeiters.
3. **US3**: M101-Migration und Zustandsnachführung; technisch parallel möglich, fachlich für End-to-End-Abnahme erforderlich.
4. **US4**: Härten aller Ein-/Ausgangs- und Lebensdauergrenzen.

### Parallel Opportunities

- T002 und T003 können parallel laufen.
- Foundation-Tests T009 können parallel zu API/Parserarbeiten vorbereitet, aber erst nach stabiler T004/T005-Schnittstelle abgeschlossen werden.
- Innerhalb US1 können T010-T012 parallel vor der Implementierung ausgeführt werden.
- US2-Tests T018-T019 sind unabhängig voneinander und können parallel entstehen.
- US3-Tests T023-T026 decken verschiedene Dateien/Bereiche innerhalb desselben Testfiles logisch ab; sie sind im selben Arbeitsabschnitt sequenziell oder als getrennte Patches parallel zu koordinieren.
- T040 kann parallel zur abschließenden Verifikation gepflegt werden.

## Parallel Example: User Story 1

```text
Task: "T010 Add directed K2 parser cases in tests/mqtt_tests.cpp"
Task: "T011 Add directed Weiche model cases in tests/mqtt_tests.cpp"
Task: "T012 Add anonymous K2 QoS transport cases in tests/mqtt_tests.cpp"
```

Die drei Prüflogiken sind unabhängig, werden aber im gemeinsamen Testfile konfliktarm zusammengeführt.

## Implementation Strategy

### MVP First (User Story 1)

1. Phase 1 und Foundation abschließen.
2. T010-T017 umsetzen und ausschließlich US1 validieren.
3. Prüfen, dass K1 und gerichtete K2 unabhängig laufen.
4. Erst danach WU, M101-Migration und Negativpfade ergänzen.

### Incremental Delivery

1. US1 liefert gerichtetes K2.
2. US2 ergänzt WU in denselben Verarbeiter.
3. US3 liefert aktuelle M101-Rückmeldung und entfernt Action-6-Versand.
4. US4 härtet alle Fehler-, Duplikat- und Lebensdauerpfade.
5. Polish verifiziert Build, Regressionen, Dokumentation und offene manuelle Abnahmen.

## Notes

- Alle Story-Aufgaben zitieren bei eingeschränkten Datenfeldern die kanonische Definition aus `data-model.md`.
- Keine Originalvorgabe unter `.agents/` wird durch einen abgeleiteten Feature-Entwurf ersetzt.
- M101 ersetzt Action 6; ein paralleler Versand ist kein Übergangszustand.
- Modellmutationen bleiben im Simulationsthread; Brokeraufnahme und PUBACK bleiben Transport, nicht Stellungsbestätigung.
