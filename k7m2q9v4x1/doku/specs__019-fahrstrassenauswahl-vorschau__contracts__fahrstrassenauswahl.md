# Contract: Fahrstraßenauswahl, Alternatives Menu and Preview

## Scope

This is the internal UI/state contract between `SimulationSelection`,
`SimulationRouteChoice`, `LupeForm`, the Feature 018 preview controller and the
existing ESTW route mechanism. It does not define an external network protocol or
change K1/M100 telegram formats.

## Selection resolution

Input:

1. ordered selected element IDs from `SimulationSelection`,
2. current project routes and their members.

Output:

```text
state               Incomplete | Empty | Selected | StandardConflict
matches             all routes matching either orientation, in stored route order
selectedRouteId     present only for Selected
startElementId      present only when state can determine a route start
targetElementId     present only when state can determine a route target
```

Resolution rules are atomic:

- no complete pair: `Incomplete`;
- pair complete and no match: `Empty`, then caller clears both marks;
- one match: `Selected`;
- multiple matches and one standard: select that route;
- multiple matches and no standard: select first match;
- multiple standards: `StandardConflict`, no selected route.

No resolution call may activate a route or perform an operating-state read.

## Marking transitions

`SimulationSelection` keeps its directed changes:

```text
SimulationSelectionChange {
  elementId,
  selected
}
```

Local and K1 changes use the same method. A request to add a third valid element
returns an empty transition vector and does not emit M100. A request to remove one
selected element retains the other ID and emits exactly its true-to-false
transition.

## Route-to-preview mapping

The adapter produces:

```text
PreviewUpdate {
  changes: one state for each projected route-path element
  connections: empty
}
```

Every update for a concrete route is a complete desired path. It replaces the old
preview only after the complete mapping has validated. Invalid data leaves the
previous preview unchanged and blocks processing.

Signal and switch mapping:

| Role/type | Selection |
| --- | --- |
| Signal Start | A |
| Signal Ziel | B |
| Signal Fahrweg/Unterwegs | AB |
| Fahrweg Gleis/Blindziel/Auflöseelement or Blindziel target | Whole |
| Auflöseelement role Aufloese | Whole |
| Fahrweg Weiche, Sollstellung +1 | AB |
| Fahrweg Weiche, Sollstellung -1 | AC |

Flank, transport and advance roles are omitted. The mandatory release role is
included and therefore cannot interrupt the preview band. No explicit neighbor
connections are synthesized.

## Preview and frame colors

When a concrete route is active:

| Route type | Color |
| --- | --- |
| Zug | Green |
| Rangier | Blue |

The active preview and both endpoint frames are updated as one UI operation.
Without a concrete route, no preview is shown; an incomplete single selection
uses the neutral/white frame.

Changing route type or route path must not leave prior contour cache, frame color
or selected-menu mark from the old route.

## Alternative menu

The dynamic route menu is present only when:

- a concrete route is selected,
- at least two routes match the endpoint pair,
- the menu target is exactly the resolved start element.

For each match, in stored order:

```text
caption = route name
checked = route ID equals selectedRouteId
suffix  = " (Standard)" when route.Standard is true
command = local dynamic menu ID mapped to route ID
```

The group is separated from regular element commands. Existing BB/SB filtering
runs unchanged for all regular commands. Selecting a dynamic entry replaces the
route choice, preview and endpoint frame color without changing endpoint marks.

The dynamic mapping is recreated for each menu opening and becomes invalid after
the menu closes.

## Processing

Input to the operating request:

```text
selectedRouteId
```

The UI must not call the pair-based resolver during `Verarbeiten`.
Unknown/missing ID, no concrete route and standard conflict are rejected before an
operating request and leave `Verarbeiten` disabled.

For a valid ID:

1. `Estw` resolves the route by stable ID.
2. Existing `Fs::requestActivationWithResult()` performs the single existing
   structure/admission check.
3. UI preserves the existing result/diagnosis output.
4. UI runs the common selection clear path regardless of accepted/rejected result.

## Common clear operation

The common clear operation must finish all of the following:

- remove both route-selection marks,
- publish existing M100 transitions for actual mark removals,
- clear concrete route and candidate menu state,
- clear Feature 018 preview state,
- reset endpoint frame color,
- disable `Verarbeiten`,
- invalidate dynamic menu command mapping.

Clear is used after process, cancel, reset, endpoint removal, mode/project/window
close and no-match resolution.
