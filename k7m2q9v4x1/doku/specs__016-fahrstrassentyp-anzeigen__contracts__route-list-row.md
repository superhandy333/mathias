# UI-Vertrag: Fahrstraßen-Listenzeile

Bezug: [spec.md](../spec.md), [data-model.md](../data-model.md). Der Vertrag beschreibt die beobachtbare ListView-Ausgabe.

## Spaltenüberschriften

Die Fahrstraßenliste enthält exakt die bestehende Reihenfolge mit einer eingefügten Spalte:

| Position | Überschrift |
| --- | --- |
| 1 | Proj-ID |
| 2 | Projekt |
| 3 | FS-ID |
| 4 | Typ |
| 5 | Bezeichnung |
| 6 | Beschreibung |

`Typ` steht unmittelbar zwischen `FS-ID` und `Bezeichnung`.

## Zelleninhalt

Für eine Fahrstraße gelten:

| Zelle | Inhalt |
| --- | --- |
| Proj-ID | Projekt-ID |
| Projekt | bestehende Projektbezeichnung |
| FS-ID | Fahrstraßen-ID |
| Typ | `Rangier` bei Typ-ID 1; `Zug` bei Typ-ID 2 |
| Bezeichnung | bestehende Fahrstraßenbezeichnung |
| Beschreibung | bestehende Fahrstraßenbeschreibung |

Die Zelle `Typ` ist ausschließlich lesend.

## Identität und Bedienung

- `RowID` = Fahrstraßen-ID.
- Einfachauswahl, Doppelklick und Detailöffnung verwenden `RowID`, nicht Zellindex oder Typtext.
- Filterung nach Projekt und Aktualisierung der Liste bleiben unverändert.
- Eine Änderung anderer Fahrstraßenfelder darf die Zeilenidentität nicht verändern.

## Ungültige Daten

Die Validierung erlaubt nur Typ-ID 1 oder 2. Für andere Typwerte wird kein UI-Text erfunden. Sie bleiben fachliche Datenfehler und werden durch bestehende Validierungs-/Fehlerpfade behandelt.

## Nicht Bestandteile

- kein neues Datenmodellfeld,
- keine Schreiboperation über die Typzelle,
- keine Änderung an Detail-PropertyGrid,
- keine Änderung an Editor oder Fahrstraßenlogik,
- keine Datenquellenänderung.
