# Tasks: Fahrstraßenliste mit Start, Ziel und Standard erweitern

**Input**: Design documents from `/specs/022-fahrstrassenliste-erweitern/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/fahrstrassenliste.md, quickstart.md

**Tests**: Fokussierte Regressionen in `tests/detail_tests.cpp` sind Bestandteil der Anforderungen und des Verifikationsplans. Vor Implementierung sollen die neuen Assertions am bisherigen Istzustand fehlschlagen.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Maßgeblich sind [Projektanweisungen](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), die Quellen in [spec.md](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich) und die Entwurfsentscheidungen in [plan.md](plan.md).

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder bereits vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001 bis FR-003, BEST-001 | T003, T005 bis T007 | T005, T011: exakte acht Header, nur ein `Standard`, identisch nach Projektfilter |
| FR-004, FR-006 bis FR-009, BEST-004 | T003, T006, T007 | T005: eindeutige Namen; leer bei fehlender, mehrfacher oder ungültiger Referenz; Blindziel |
| FR-005, BEST-003 | T006, T007 | T005, T008, T012: `x`/leer und keine Datenmutation |
| FR-010, BEST-005 | T010 | T009: keine Listenspalte, Beschreibung im Detail erhalten |
| FR-011 bis FR-013, BEST-002 | Gemeinsamer bestehender Pfad; konsistent angepasst in T003, T004, T005, T010 | T011, T012: beide Aufrufwege, stabile RowID und Aktionen |
| FR-014 | T014, T016 | T015, T020: 100/110-px-Anfangsbreiten, sofort sichtbares `Standard` und anpassbare Lesbarkeit |
| FR-015, BEST-003, BEST-005 | T006, T007 und unveränderte Persistenzpfade | T008, T012: Datenvergleich und bestehende Tests |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel when marked
- **[Story]**: Which user story this task belongs to
- Every task includes an exact file path

## Phase 1: Setup

**Purpose**: Bestehenden Prüflauf und unveränderten Ausgangspunkt sichern.

- [X] T001 Run the existing focused CTest `mrdb_datensatz` in `CMakeLists.txt` against the current build and record the baseline in `specs/022-fahrstrassenliste-erweitern/quickstart.md` before editing
- [X] T002 Inspect the existing fixtures and list/detail assertions in `tests/detail_tests.cpp` and identify the smallest fixture extensions needed for Start, Ziel, Blindziel and invalid-role cases

---

## Phase 2: Foundational — Gemeinsamer Listen-Eingabevertrag

**Purpose**: Die gemeinsame Konvertierung erhält alle vorhandenen Daten, die jede Story für die reine Anzeige benötigt.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [X] T003 Extend `convert_fahrstrassen_to_listviewdata` declaration and all callers in `converts.h`, `datensatzdetails.cpp` and `tests/detail_tests.cpp` so the shared conversion receives existing `Elemente` and `Fahrstrassenelemente` without introducing project-specific duplicate rendering
- [X] T004 Add reusable fixture helpers for unique, missing, duplicate and unresolved endpoint roles in `tests/detail_tests.cpp`, without yet changing production behavior

**Checkpoint**: Der gemeinsame Konvertierungsvertrag kann alle benötigten Anzeigen ableiten, ohne Daten zu ändern.

---

## Phase 3: User Story 1 — Start, Ziel und Standard direkt erkennen (Priority: P1) 🎯 MVP

**Goal**: Gültige und fehlerhafte Fahrstraßen zeigen Endpunktnamen und eine eindeutige Standardkennzeichnung im vertraglichen Spaltenblock.

**Independent Test**: Eine Fahrstraße mit Startsignal/Zielsignal, eine mit Blindziel und Fälle mit Standard true/false sowie fehlerhafter Rollenzuordnung in `detailListData` prüfen.

### Tests for User Story 1

- [X] T005 [US1] Extend `tests/detail_tests.cpp` with failing contract assertions for the exact header order, exactly one `Standard`, start/target names, Blindziel target, `x`/empty standard cells and empty cells for zero/multiple/unresolved role references, citing [data-model.md](data-model.md#abgeleitetes-zeilenmodell)

### Implementation for User Story 1

- [X] T006 [US1] Add a pure internal role-resolution helper in `converts.cpp` for exactly one route member per role and exactly one resolvable element; cite `data-model.md` fields `Fahrstrassenelement.FahrstrasseId`, `Fahrstrassenelement.ElementId`, `Fahrstrassenelement.TypId`, `Element.Id`, `Element.TypId` and `Element.Bezeichnung`
- [X] T007 [US1] Reorder and populate the list headers and row cells in `converts.cpp` as `Proj-ID`, `Projekt`, `FS-ID`, `Typ`, `Bezeichnung`, `Start`, `Ziel`, `Standard`; keep the conversion read-only and preserve `Fahrstrasse.Id` as RowID, following `data-model.md` fields `Fahrstrasse.Standard`, `Fahrstrasse.Id`, `Fahrstrasse.TypId`, `Fahrstrassenelement.TypId`, `Element.TypId` and `Element.Bezeichnung`
- [X] T008 [US1] Adjust the existing detail-update assertions in `tests/detail_tests.cpp` for the new cell indices and validate that route/member/element data stay unchanged after conversion while Standard remains `x` or empty

**Checkpoint**: US1 ist als eigenständiger MVP funktionsfähig und automatisiert prüfbar.

---

## Phase 4: User Story 2 — Beschreibung nur in den Details verwenden (Priority: P1)

**Goal**: `Beschreibung` verschwindet nur aus der Tabellenübersicht und bleibt im Detaildatensatz erhalten.

**Independent Test**: Headerprüfung ohne `Beschreibung` und Detailmodellprüfung mit vollständigem ursprünglichem Beschreibungstext.

### Tests for User Story 2

- [X] T009 [US2] Extend `tests/detail_tests.cpp` to assert that the route list has no `Beschreibung` header/cell while `detailProperties` still exposes the unchanged description text, following `data-model.md` field `Fahrstrasse.Beschreibung`

### Implementation for User Story 2

- [X] T010 [US2] Remove only the `Beschreibung` header and row cell from `converts.cpp`; leave route data and the existing description property in `datensatzdetails.cpp` unchanged

**Checkpoint**: US2 funktioniert unabhängig; Listenüberblick und Detailbeschreibung entsprechen dem Vertrag.

---

## Phase 5: User Story 3 — Tabellenänderung an allen Aufrufstellen sehen (Priority: P1)

**Goal**: Globale und projektbezogene Fahrstraßenlisten liefern identische Spalten und Werte; nur die Zeilenmenge wird gefiltert.

**Independent Test**: Dieselbe Fahrstraße global und mit Projekt-ID über `detailListData` vergleichen, dann stabile RowID und Detailpfad prüfen.

### Tests for User Story 3

- [X] T011 [US3] Extend `tests/detail_tests.cpp` to compare global and project-filtered headers, cells and RowIDs and assert foreign projects are removed without changing the shared column contract
- [X] T012 [US3] Extend `tests/detail_tests.cpp` to verify detail opening and post-change refresh still target the same `Fahrstrasse.Id`, with no write caused by list conversion, following `data-model.md` field `Fahrstrasse.Id`

### Implementation for User Story 3

- [X] T013 [US3] Verify and, only if needed, adjust the shared call in `datensatzdetails.cpp` so global and project-filtered dialogs both use the updated conversion while retaining the existing post-conversion project row filter

**Checkpoint**: Beide Aufrufwege sind gemeinsam abgedeckt und funktional identisch.

---

## Phase 6: User Story 4 — Breite Liste weiterhin bedienen (Priority: P2)

**Goal**: Neue Spalten sind bei begrenzter Dialogbreite erreichbar und Inhalte können gelesen werden.

**Independent Test**: Headerbreiten und native Tabellenbedienung im ListView prüfen; horizontale Erreichbarkeit und lange Namen manuell abnehmen.

### Tests for User Story 4

- [X] T014 [US4] Add assertions in `tests/detail_tests.cpp` for the final initial widths of 100 pixels for both `Start` and `Ziel`, 650 pixels total width, and unchanged RowID after native column-width interaction where the existing Win32Form test controls permit it
- [X] T015 [US4] Document the required manual width/scroll acceptance steps and remaining visual-only checks in `specs/022-fahrstrassenliste-erweitern/quickstart.md`

### Implementation for User Story 4

- [X] T016 [US4] Choose initial `Start` and `Ziel` widths in `converts.cpp` that display representative names and preserve access to `Standard` through existing horizontal navigation and column resizing

**Checkpoint**: Automatisch prüfbare Layoutdaten und manuell prüfbare Lesbarkeit sind abgedeckt.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Build-, Regression- und Dokumentationsabschluss über alle Stories.

- [X] T017 Build the application and focused test target using `CMakeLists.txt` with CMake from the repository root, resolving only errors caused by this feature
- [X] T018 Run `ctest --test-dir build -R mrdb_datensatz --output-on-failure` and record pass/fail separately from any manual UI acceptance in `specs/022-fahrstrassenliste-erweitern/quickstart.md`
- [X] T019 [P] Record the final implemented header order, Standard/end-point behavior and verification status in `specs/022-fahrstrassenliste-erweitern/quickstart.md`; leave the original `.agents/` documents unchanged
- [X] T020 Perform the manual global and project-dialog acceptance scenarios from `specs/022-fahrstrassenliste-erweitern/quickstart.md`, including long-name resizing and horizontal access, and record executed results and any remaining gap separately

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on T001-T002 and blocks all user stories.
- **User Story 1 (Phase 3)**: Depends on Phase 2 and is the MVP.
- **User Story 2 (Phase 4)**: Shares `converts.cpp` with US1; begin after T007 or coordinate the same edit to avoid conflicts.
- **User Story 3 (Phase 5)**: Depends on the shared conversion from US1 and the description removal from US2 for final cell expectations.
- **User Story 4 (Phase 6)**: Depends on the final header/cell layout from US1-US3.
- **Polish (Phase 7)**: Depends on all desired stories.

### User Story Dependencies

- **US1 (P1)**: Independently delivers endpoint and Standard visibility.
- **US2 (P1)**: Can be validated independently after the final header is established; preserves detail behavior.
- **US3 (P1)**: Validates the same result at both existing entry points.
- **US4 (P2)**: Cross-cutting acceptance of the final US1-US3 layout.

### Within Each User Story

- Write and run focused assertions first.
- Implement only the bounded list projection and shared caller change.
- Run the focused CTest before moving to the next story.
- Preserve `RowID`, detail behavior and all persistent data.

## Parallel Opportunities

- T005, T008, T009, T011, T012 and T014 target the same `tests/detail_tests.cpp` file and must be sequenced to avoid conflicting edits.
- T009 and T011 can be prepared in parallel with US1 implementation but applied sequentially to `tests/detail_tests.cpp`.
- T019 can run in parallel with build and automated validation after implementation is stable.
- US2 and US3 design checks can run in parallel, but the shared source and test files must not be edited concurrently.

## Parallel Example: User Story 1

```text
Task: "Add US1 table-contract assertions in tests/detail_tests.cpp"
Task: "Verify conversion remains read-only and stable by RowID in the same test fixture"
```

Because both tasks modify `tests/detail_tests.cpp`, execute them sequentially in one controlled edit rather than concurrently.

## Implementation Strategy

### MVP First (US1)

1. Complete Setup and the shared conversion input foundation.
2. Add failing US1 assertions for header, names, Blindziel and Standard.
3. Implement the US1 role resolution and column block.
4. Run `mrdb_datensatz`.
5. Stop and validate US1 independently.

### Incremental Delivery

1. US1: endpoint and Standard display.
2. US2: remove description while preserving details.
3. US3: prove global/project parity and stable actions.
4. US4: tune and manually validate width/navigation.
5. Build, focused test and separate visual acceptance.

## Notes

- `[P]` indicates a genuinely parallelizable task.
- Every story task has an exact file path and `[USn]` label.
- No task creates a new persistent field or changes data storage.
- Any unexpected changes to application behavior outside the table projection require reassessment against the specification.

## Phase 8: Convergence

- [X] T021 Reconcile the completed T014 width-verification wording with the current 100-pixel `Start`/`Ziel` and 650-pixel total width contract that keeps `Standard` immediately visible; update the affected traceability or verification artifacts without changing application behavior per tasks:T014 and SC-007 (contradicts)
