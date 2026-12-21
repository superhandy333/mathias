# Datenmodell: Alternative Fahrstraße

Bezug: [Spezifikation](spec.md), [Recherche](research.md), [UI-Vertrag](contracts/alternative-fahrstrasse.md).

## Bestehende Entitäten

| Entität / Feld | Typ | Bedeutung / Validierung |
| --- | --- | --- |
| `SimulationSelection.elements()` | Sicht auf höchstens zwei `int`-IDs | Aktive Endpunkte; nur Signal/Blindziel. Klickreihenfolge ist keine Start-/Zielrolle. |
| `MatchingFahrstrasse.routeId` | int | Stabile konkrete Fahrstraßen-ID, kein Menüindex. |
| `MatchingFahrstrasse.startElementId`, `MatchingFahrstrasse.targetElementId` | int | Rollen der jeweils konkreten Fahrstraße; Start Signal, Ziel Signal/Blindziel. |
| `MatchingFahrstrasse.type` | `FahrstrassenTypId` | Rangier oder Zug; bestimmt bestehende Typfarbe. |
| `MatchingFahrstrasse.name` | string | Projektierte, im Projekt eindeutige Bezeichnung; Anzeige ohne neue Bezeichnungserzeugung. |
| `MatchingFahrstrasse.standard` | bool | Kopie der dauerhaften Kennzeichnung; Alternativwahl schreibt sie nicht. |
| `MatchingFahrstrasse.dataIndex` | size_t | Bestehende Datenreihenfolge; keine neue Sortierung. |
| `SimulationRouteChoice.state` | vorhandener Enum | `Incomplete`, `Empty`, `Selected`, `StandardConflict`; keine neue Enum-Ausprägung. |
| `SimulationRouteChoice.matches` | Kandidatenliste | Vorhandene Matching-Regeln und Reihenfolge bleiben erhalten. |
| `SimulationRouteChoice.selectedRouteId` | optional int | Genau eine aktuelle konkrete Route ausschließlich bei `Selected`. |
| `SimulationRouteChoice.startElementId`, `SimulationRouteChoice.targetElementId` | optional int | Rollen des ausgewählten Kandidaten; maßgeblich für den Menüort. |
| `SimulationRouteMenuItem.commandId` | int | Kurzlebige Popup-Command-ID; nach Popupende ungültig. |
| `SimulationRouteMenuItem.routeId` | int | Konkrete Fahrstraßen-ID des Kandidaten, zu der die Command-ID aufgelöst wird. |
| `SimulationRouteMenuItem.caption` | string | Bestehende Bezeichnung und gegebenenfalls unabhängiger Standardzusatz. |
| `SimulationRouteMenuItem.checked` | bool | Genau der Eintrag der aktuellen Route-ID ist angehakt. |
| `ElementPreviewState.elementId` | int | ID des projektierten Vorschau-Elements im vorhandenen Snapshot/PreviewUpdate. |
| `ElementPreviewState.active` | bool | Aktivierung für den aktuellen Weg; nicht mehr benötigte alte Zustände werden deaktiviert. |
| `ElementPreviewState.selection` | vorhandene `Selection` | Projektierter Strangverlauf entsprechend den Vorschauinvarianten unten; auch bei gemeinsamem Element vollständig aktualisieren. |

Keine Änderung an `Fahrstrasse`, `FahrstrassenElement`, Local CSV, MariaDB, mrdb oder KVS. Kein neues gespeichertes Manuell-Flag.

## Abgleichergebnis

Geplante projektinterne Funktion:

`reconcileSimulationRouteChoice(selectedElementIds, routes, previousChoice)` → `std::optional<SimulationRouteChoice>`.

| Rückgabe | Bedeutung | LupeForm-Reaktion |
| --- | --- | --- |
| Wert mit `Selected` | Neue Vorwahl oder erhaltene gültige ID | Konsistente Wahl übernehmen; unveränderte Route/Vorschau nicht unnötig neu aufbauen. |
| Wert mit `Incomplete` | Weniger als zwei Endpunkte | Bestehenden Vorschau-/Routenzustand entfernen; einzelne Markierung weiß, Verarbeiten aus. |
| Wert mit `Empty` | Neue vollständige Auswahl ohne Kandidat; keine frühere konkrete Wahl für dasselbe Paar | Bestehenden vollständigen Clear-Pfad verwenden. |
| Wert mit `StandardConflict` | Mehr als ein Standard | Bestehende Fehlerdiagnose und Sperre, keine Übernahme der bisherigen Route trotz Konflikt. |
| `nullopt` | Frühere konkrete Wahl bei gleichem vollständigem Paar ist nicht mehr gültig | Bestehende Auswahl vollständig aufheben; keine automatische Ersatzwahl und kein Betriebsaufruf. |

`nullopt` ist keine neue Benutzeraktion und kein Persistenzwert. Es unterscheidet den ungültig gewordenen konkreten Wunsch von einer zulässigen erstmaligen Vorwahl.

Die Fälle werden in folgender verbindlicher Reihenfolge entschieden:

1. Weniger als zwei Endpunkte: `Incomplete`.
2. Vollständiges Paar mit mehreren Standardkandidaten: `StandardConflict`; der vorhandene Konfliktvorrang bleibt erhalten.
3. Frühere konkrete Wahl für dasselbe vollständige Paar, deren ID nicht mehr genau einem passenden Datensatz entspricht: `nullopt`. Dies gilt ausdrücklich auch dann, wenn überhaupt kein Kandidat mehr vorhanden ist; `Empty` darf diesen Fall nicht überdecken.
4. Frühere weiterhin gültige konkrete Wahl desselben Paars: `Selected` mit dieser ID.
5. Übrige Fälle sind eine neue vollständige Auswahl ohne zu erhaltende konkrete Wahl: bestehende Erstwahl; ohne Kandidaten `Empty`.

Damit sind „neues Paar ohne Treffer“ (`Empty`) und „bisher gewählte Route bei unverändertem Paar entfallen, auch als letzter Kandidat“ (`nullopt`) unterscheidbar. Beide führen im Formular zum bestehenden Clear, erlauben aber keine Ersatzwahl.

## Gültigkeit und Paarbezug

- Identisches Paar bedeutet gleiche zwei verschiedenen Endpunkt-IDs, unabhängig von ihrer Reihenfolge. Der vorherige Bezug ist aus den Start-/Ziel-IDs der konkreten bisherigen Wahl ableitbar.
- Der aktuelle Projektbestand wird von der LupeForm bereitgestellt; keine projektübergreifende Suche. Projekt-/Moduswechsel löschen vorher den Auswahlzustand.
- Eine erhaltene ID muss weiterhin zu genau einem passenden Datensatz gehören. Start-/Zielrollen werden aus diesem Kandidaten übernommen, nicht aus der ersten Listenzeile.
- Gültigkeit meint Zugehörigkeit zu den projektierten Endpunkten und konsistente Auswahl, keine betriebliche Zulassung. Ein betrieblich gesperrter Weg bleibt voranzeigbar.
- Bei einer neuen Kombination oder nachdem die Auswahl aufgehoben wurde, gilt ausschließlich die bestehende Erstwahlregel. Die alte ID wird nicht als neue Präferenz mitgenommen.
- Standardkonflikte werden vor dem Erhalten einer konkreten Wahl behandelt. Kein Konflikt darf durch das Beibehalten einer alten ID umgangen werden.

## Zustandsübergänge

| Vorher / Ereignis | Nachher | Erhalten / entfernt |
| --- | --- | --- |
| Unvollständig → zweites Element | Erstwahl nach 019 | Kandidaten, konkrete Route, Vorschau, Typfarbe und Verarbeiten verfügbar. |
| Selected A → Alternative B | Selected B | Endpunktmarkierungen erhalten; Route, Häkchen, Verlauf und Typfarbe ersetzt. |
| Selected B → Menüende / unverändertes K1 / ignorierter dritter Klick / Vor-Verarbeiten-Abgleich | Selected B | Kein Rückfall auf A; keine erneute Standard-/Erstwahl. |
| Selected B → B erneut gewählt | Selected B | Wirkungsgleich, keine zweite Vorschau und keine Betriebsänderung. |
| Selected B → Endpunkt entfernt | Incomplete | Konkrete Route, Menügruppe und Vorschau weg; verbliebener Rahmen weiß. |
| Selected B → Abbrechen / bestätigter Reset / Projekt- oder Modusende | Incomplete / leer | Alle temporären Zustände und Menüzuordnungen verworfen. |
| Selected B → Verarbeitung positiv oder negativ | leer nach bestehendem Clear | Nur B wird angefordert; Clear löscht keine inzwischen eingeschaltete Betriebsfahrstraße. |
| Selected B → B fehlt bei gleichem Paar | ungültiger Abgleich → Clear | Keine Ersatzwahl aus verbleibenden Kandidaten. |

## Vorschauinvarianten

Die tatsächlich angewandte Route ist die gemeinsame Quelle von ID, Häkchen, Startmenüort, Vorschau und Typfarbe. Neue Vorschau enthält alle projektierten Zustände des neuen Wegs und deaktiviert nicht mehr benötigte alte Zustände. Ein gemeinsames Element mit anderer Strangauswahl wird aktualisiert. Der Vergleich nur der Element-ID-Menge ist unzureichend. Start A, Ziel B, ganze Gleis-/Blind-/Auflöseverläufe und Weichen AB/AC nach Sollstellung sowie ausgeschlossene Nebenrollen bleiben wie in Feature 019/018.

Zug: Grün; Rangier: Blau; einzelne unvollständige Markierung: Weiß. Numerische Farbwerte und Geometrie werden nicht verändert.
