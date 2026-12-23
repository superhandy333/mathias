# Vertrag: Fahrstraßenliste

## Geltungsbereich

Dieser UI-Vertrag gilt für:

- den globalen Dialog `Fahrstrassen`;
- den aus dem Dialog `Projekt` geöffneten Dialog `Fahrstrassen`.

Beide Ansichten verwenden dieselben Header- und Zellenregeln. Der Projektkontext filtert ausschließlich die angezeigten Zeilen.

## Spaltenvertrag

Die Tabellenheader sind in exakt dieser Reihenfolge vorhanden:

```text
Proj-ID | Projekt | FS-ID | Typ | Bezeichnung | Start | Ziel | Standard
```

- `Beschreibung` ist kein Header.
- `Standard` ist genau einmal vorhanden.
- `Start`, `Ziel` und `Standard` stehen unmittelbar hinter `Bezeichnung`.

## Zeilenvertrag

- `RowID` ist exakt `Fahrstrasse.Id`.
- `Start` ist die Bezeichnung des eindeutig über Rollen-ID `2` referenzierten Elements.
- `Ziel` ist die Bezeichnung des eindeutig über Rollen-ID `3` referenzierten Elements; Signal und Blindziel sind zulässig.
- `Standard` ist `x`, wenn `Fahrstrasse.Standard == true`; andernfalls ist die Zelle leer.
- Bei fehlender, mehrfacher oder nicht auflösbarer Start-/Zielreferenz ist ausschließlich die betroffene Zelle leer.

## Interaktionen

- Auswahl, Doppelklick, Filterung, Sortierung, Detailöffnung und Listenaktualisierung verwenden unverändert `RowID`.
- Die neue Anzeige darf keine Eigenschaft direkt editierbar machen.
- Eine Detailänderung mit erfolgreicher Speicherung wird in der bestehenden Liste aktualisiert.
- Die Beschreibung bleibt im Detaildatensatz verfügbar.

## Layout

- Start, Ziel und Standard müssen über horizontale Navigation erreichbar sein, wenn die Spaltensumme den sichtbaren Bereich überschreitet.
- Start- und Zielspalten müssen mit den vorhandenen Tabellenmechanismen so verbreitert werden können, dass repräsentative lange Elementnamen vollständig lesbar sind.
- Anpassungen der Spaltenbreite dürfen weder Zeilenidentität noch Interaktionen verändern.
