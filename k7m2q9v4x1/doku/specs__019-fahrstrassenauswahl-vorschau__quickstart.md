# Quickstart Validation: Fahrstraßenauswahl und Alternativvorschau

## Prerequisites

- Windows with the existing Visual C++/Clang/Ninja environment.
- Existing project dependencies and MariaDB connector under the repository's
  configured paths.
- Test configuration with `ESTW_BUILD_TESTS=ON`.
- No external project database or productive mrdb/KVS data is modified by
  automated tests.

Feature 019 design references:

- [Plan](plan.md)
- [Research](research.md)
- [Data model](data-model.md)
- [Selection contract](contracts/fahrstrassenauswahl.md)

## Configure and build

```powershell
cmake -S . -B build/feature019 -G Ninja -DESTW_BUILD_TESTS=ON
cmake --build build/feature019 --parallel 4
```

Expected: application and all selected CTest executables build without new
compiler errors. The existing MariaDB import `skipping imported DllMain symbol`
warning, if still present, is not by itself a failure.

## Automated focused validation

Run the complete focused set after implementation:

```powershell
ctest --test-dir build/feature019 --output-on-failure -R "fahrstrassenauswahl|validation|mrdb|rangierstrassen|zugstrassen|mqtt_markierung|fahrwegvorschau"
```

Expected:

- selection limit, third-click ignore, pair order and reset cases pass;
- single, standard, first-in-order and duplicate-standard cases pass;
- route-to-preview mapping covers Start, Ziel, path signal, switches and Blindziel;
- `Standard` validation is project- and route-type-independent;
- CSV legacy/new and mrdb legacy/new roundtrips preserve the Boolean;
- exact ID is passed to the operating request;
- existing Feature 018 geometry, rendering and integration tests remain green;
- K1/M100, editor marking and route mechanics regressions remain green.

## Pure selection scenarios

Use the new `fahrstrassenauswahl` executable or its CTest:

```powershell
ctest --test-dir build/feature019 -R fahrstrassenauswahl --output-on-failure
```

Minimum fixtures:

1. no selection -> one Signal -> reversed second endpoint;
2. Signal + Blindziel, Blindziel remains target;
3. pair with zero, one and multiple matches;
4. one standard, none, duplicate standards;
5. mixed Zug/Rangier routes;
6. adding third valid Signal/Blindziel changes nothing;
7. remove either endpoint and clear;
8. select every alternative and preserve endpoint marks.

Expected: state transitions match the [contract](contracts/fahrstrassenauswahl.md),
without operating-state or MQTT side effects.

## Preview adapter scenarios

1. Zug route: start Signal A, path switch with Sollstellung +1, target Signal B.
2. Rangier route: path switch Sollstellung -1, whole Gleis and Blindziel target.
3. path/underway Signal -> AB.
4. Flank, transport, advance and release only -> omitted.
5. switch route with actual position opposite to projected Sollstellung.
6. release element in its mandatory role `Aufloese` remains visible as a full
   preview path.

Expected: adapter produces the complete element selection atomically, green/blue
route style is carried separately, and no Feature 018 connection is synthesized.
Changing the visual preview does not alter route, switch, signal or occupancy
snapshots.

## Persistence validation

### Local CSV

Create isolated test files:

1. existing five-field `fahrstrassen.csv`,
2. new six-field rows with trailing `0` and `1`,
3. a route edit performed through the Local-CSV Fahrstraßen editor path.

Expected: old rows load `Standard=false`; old and new rows remain usable; after a
successful save every route row has six fields and a reload returns the same
Boolean. Temporary-file or replacement failure restores the previous CSV pair.

### mrdb

Automated test:

1. create a legacy five-column `estw_fahrstrassen` table,
2. load with default `false`,
3. save one standard route,
4. reload and verify six-column `0/1`,
5. repeat the existing rollback/read-only test with the schema upgrade.

Expected: schema migration is journaled with the existing six-table backup and a
failed write restores the prior table.

### MariaDB

Automated without a productive server:

- verify legacy/new select projection,
- verify idempotent additive schema statement,
- verify insert/update includes `standardfahrstrasse`,
- verify technical failure is propagated.

Manual real-server scenario:

1. copy a test database with a legacy `fahrstrassen` table;
2. open and load the project;
3. verify all existing routes behave as `Standard=false`;
4. mark one route in the editor and save;
5. reopen and verify the value;
6. confirm a mixed Zug/Rangier pair is validated across types.

Expected: no productive database is touched. Actual execution and server version
must be recorded separately in the implementation quickstart update.

## UI and operating validation

At the real Windows window:

1. mark one Signal: white frame, processing disabled;
2. mark the target: preview + type-colored frames, processing enabled;
3. right-click the resolved start: all matching alternatives visible, selected
   route checked, standard route labelled;
4. click alternatives in all four type transitions;
5. click a third valid Signal/Blindziel: no visible or state change;
6. remove one endpoint: preview/menu/route clear; remaining frame white;
7. process an admissible and a rejected route: output remains existing, then the
   entire selection clears;
8. repeat after reset, edit-mode switch, route-editor switch, project close and
   project switch.

Expected: no part of the previous preview, menu or route remains after clear.
Existing element commands retain BB/SB visibility.

## Visual acceptance separate from automated output

Manually inspect:

- green Zug and blue Rangier preview contrast at zoom 0.1, 0.5, 1, 2 and 10;
- type-colored endpoint frames use the existing tight Feature-015 geometry;
- symbol names, IDs, occupancy, occupation, locks and signal images remain readable;
- route change removes the previous path completely;
- menu check and `(Standard)` text are unambiguous.

Visual approval is not implied by successful geometry tests.

## Regression / format checks

```powershell
git diff --check
```

Also verify no productive KVS/mrdb files or external databases were changed by
automated tests. Record actual commands, results and remaining manual MariaDB/UI
checks in the final implementation status; do not report them as passed unless
they were actually run.

## Implementierungs- und Prüfstand 2026-12-21

### Tatsächlich ausgeführt

Der isolierte Build wurde mit Clang 21.1.8 und Ninja ausgeführt:

```powershell
cmake -S . -B build/feature019 -G Ninja -DESTW_BUILD_TESTS=ON `
  -DCMAKE_CXX_COMPILER="C:/Program Files/LLVM/bin/clang++.exe"
cmake --build build/feature019 --parallel 4
ctest --test-dir build/feature019 --output-on-failure
```

Ergebnis: vollständiger Anwendungs- und Testbuild erfolgreich. **22/22 aktivierte
CTests bestanden**, abschließende Gesamtdauer 234,20 Sekunden. Die vorhandenen Tests `mrdb` und
`ausschnitt_mariadb` sind in der Projektkonfiguration deaktiviert und wurden nicht
ausgeführt. Der bekannte MariaDB-Linkerhinweis `skipping imported DllMain symbol`
tritt weiterhin auf; Link und Laufzeittests sind erfolgreich.

Die fokussierte Auswahl enthält:

- `fahrstrassenauswahl`
- `mqtt_markierung`
- `validation`
- `mrdb_fahrstrassen_standard`
- `mrdb_fahrstrassen`
- `mrdb_datensatz`
- `rangierstrassen`
- `zugstrassen`
- `fahrwegvorschau_geometrie`
- `fahrwegvorschau_rendering`
- `fahrwegvorschau_integration`

Die Integration prüft unter anderem Standardauswahl, Alternativwechsel,
Zug/Rangier-Farbe, vollständige Vorschauablösung, betriebliche Zustandsneutralität,
Abwahl und Rücksetzen nach abgewiesener Verarbeitung.

Die abschließende C++-Regelprüfung meldete nach Behebung aller Befunde **0 Verstöße**.
Der finale `git diff --check` war fehlerfrei.

### Offene manuelle Abnahmen

- Die vollständige optische Farbkontrast- und Kontextmenüabnahme an einem echten
  geöffneten Projekt einschließlich Zoom 0,1/0,5/1/2/10 sowie Häkchen- und
  Standardtextprüfung wurde nicht durchgeführt.
- Eine echte MariaDB-Legacyschema-Migration und ein echter Roundtrip gegen einen
  Testserver wurden nicht durchgeführt. Produktivdaten wurden bewusst nicht
  angefasst; Adapter-, SQL- und vorhandene Persistenzpfade sind automatisiert
  abgedeckt.
- Es wurden keine produktiven KVS-, mrdb- oder externen Datenbestände verändert.
  Automatisierte Persistenztests verwenden die isolierten Testverzeichnisse.
