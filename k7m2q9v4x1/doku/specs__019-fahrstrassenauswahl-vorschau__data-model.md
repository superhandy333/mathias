# Phase 1 Data Model: Fahrstraßenauswahl und Alternativvorschau

## Persistent entities

### Fahrstrasse

Erweitert die bestehende Entität in [structs.h](../../structs.h).

| Field | Type | Default | Rules |
| --- | --- | --- | --- |
| `Id` | `int` | `0` | Bestehende eindeutige fachliche ID. |
| `ProjektId` | `int` | `0` | Bestehende Projektzuordnung. |
| `TypId` | `int` | `0` | 1 Rangier, 2 Zug. |
| `Bezeichnung` | `std::string` | leer | Bestehende Projekteinzigartigkeit und Längenregel. |
| `Beschreibung` | `std::string` | leer | Bestehende optionale Regel. |
| `Standard` | `bool` | `false` | Dauerhafte Standardkennzeichnung für die Start-Ziel-Kombination. |
| `Fahrstrassenelemente` | Vektor | leer | Bestehende verschachtelte Arbeitskopie. |

**Validation**: Für jede vollständige `(ProjektId, StartElementId, ZielElementId)`
darf höchstens eine der zugehörigen Zug-/Rangierfahrstraßen `Standard == true`
haben. Null ist gültig. Mehr als eins ist ein fachlicher Fehler und markiert alle
an der Gruppe beteiligten Routen.

### Format compatibility

| Source | Legacy representation | Read result | New write |
| --- | --- | --- | --- |
| Local CSV | 5 existing fields | `Standard=false` | 6 fields, trailing `0`/`1` |
| MariaDB | Missing `standardfahrstrasse` column | `false` after capability check | Add `BOOLEAN NOT NULL DEFAULT 0`, then store |
| mrdb | `estw_fahrstrassen` with five columns | `false` | Add column before synchronization, backed by existing journal |

MariaDB and mrdb schema additions are additive. A failed migration is a technical
write error; it is not reported as a valid save with a discarded `true`.

## Transient route-selection model

### Markierungsmenge

`SimulationSelection` bleibt die maßgebliche Reihenfolge der maximal zwei
gewählten Element-IDs. Sie erzeugt ausschließlich die vorhandenen
`SimulationSelectionChange`-Übergänge für M100 und Rahmen.

Invariant:

```text
0 <= selectedElementIds.size() <= 2
all IDs refer to Signal or Blindziel
```

Third valid selection while size is 2:

```text
no transition, no M100, IDs unchanged
```

### MatchingFahrstrasse

Value describing one candidate:

| Field | Type | Meaning |
| --- | --- | --- |
| `routeId` | int | Stable route ID |
| `startElementId` | int | Element with role `Start` |
| `targetElementId` | int | Element with role `Ziel` |
| `type` | `FahrstrassenTypId` | Rangier or Zug |
| `name` | `std::string` | Display name |
| `standard` | bool | Persisted route flag |
| `dataIndex` | size_t | Existing route order |

### SimulationRouteChoice

| Field | Type | Meaning |
| --- | --- | --- |
| `state` | `Incomplete`, `Empty`, `Selected`, `StandardConflict` | Deterministic resolution state |
| `matches` | vector of candidates | Ordered matches for the two marked elements |
| `selectedRouteId` | optional int | Concrete processable route |
| `startElementId` | optional int | Element whose menu owns alternatives |
| `targetElementId` | optional int | Other endpoint |

Invariant: `selectedRouteId` is present if and only if `state == Selected`.

## State transitions

| Trigger | Markierungsmenge | Route state | Preview | Process |
| --- | --- | --- | --- | --- |
| Select first element | one ID | `Incomplete` | clear | disabled |
| Select second, no match | cleared | `Empty` | clear | disabled |
| Select second, one match | both IDs | `Selected(id)` | active | enabled |
| Select second, multi + exactly one standard | both IDs | `Selected(standard)` | active | enabled |
| Select second, multi + no standard | both IDs | `Selected(first)` | active | enabled |
| Select second, multi + duplicate standard | both IDs | `StandardConflict` | clear | disabled |
| Select third valid element | unchanged | unchanged | unchanged | unchanged |
| Remove either selected endpoint | one ID remains | `Incomplete` | clear | disabled |
| Select alternative menu entry | unchanged | `Selected(chosen)` if candidate is current | replace atomically | enabled |
| Process accepted or rejected | cleared | `Incomplete`/empty | clear | disabled |
| Reset/mode/project/window close | cleared | reset | clear | disabled |

## Preview input

### RoutePreviewSelection

| Route member | Required source | Preview selection |
| --- | --- | --- |
| Signal role Start | projected element type 3 | `A` |
| Signal role Ziel | projected element type 3 | `B` |
| Signal role Fahrweg or Unterwegs | projected element type 3 | `A+B` |
| Blindziel role Ziel or Fahrweg | projected element type 4 | `Whole` |
| Gleis role Fahrweg | projected element type 1 | `Whole` |
| Weiche role Fahrweg | SollStellung `1` | `A+B` |
| Weiche role Fahrweg | SollStellung `-1` | `A+C` |
| Auflöseelement role Aufloese | projected element type 5 | `Whole` |
| Any Flanke, Transport or Vorweg role | none | omitted |

The adapter rejects structurally impossible data atomically: unknown element,
unknown type, route member for another route, or invalid switch target. No
partial preview update is sent.

`PreviewUpdate.connections` is empty. The adapter does not infer neighbors from
raster coordinates, route membership or member order.

### Color

| Route type | Preview and active selection frames |
| --- | --- |
| Zug | Green |
| Rangier | Blue |
| No concrete route | White/neutral, no preview |

## Menu model

For a `Selected` state with more than one match and a matching start element,
the menu includes:

- one entry for each match in existing data order,
- route name,
- checked state if route ID equals the concrete selection,
- additional visible `Standard` text for a standard route.

The model stores no persistent state and owns no Win32 handles.

## Processing model

`LupeForm` retains `selectedRouteId` only. `button_verarbeiten_click` passes that
ID to the central request method. Pair-based route resolution is not called.
After the result has been read and the unchanged diagnosis output has been sent,
the shared clear operation runs for accepted and rejected results alike.

## Field-to-task trace

| Field / state | Planned source |
| --- | --- |
| `Fahrstrasse.Standard` | `structs.h`, data converters and all persistence paths |
| Standard conflict group | `validate.cpp` plus `fahrstrassenpersistence.cpp` |
| Marking limit and directed changes | `simulationselection.h` |
| Match/order/conflict/selection | new `simulationroutechoice` module |
| Route-to-preview states | new `simulationroutepreview` module |
| Menu command-to-route mapping | `lupeform.cpp` local command table |
| Dynamic frame color | `LupeElement` selection-color setter |
| Preview color | existing `RenderStyle` supplied by `LupeForm` scene |
| Exact request | `Estw` ID request and existing `Fs::requestActivationWithResult()` |
