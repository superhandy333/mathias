# Datenmodell: Fahrstraßenlistenansicht

## Persistente Entitäten

Das Feature führt keine neue persistente Entität und kein neues Feld ein.

### Fahrstraße

| Feld | Bedeutung | Listenverwendung |
| --- | --- | --- |
| `Id` | Stabile Fahrstraßen-ID | `FS-ID` und `RowID` |
| `ProjektId` | Projektbezug | `Proj-ID` und Projektfilter |
| `TypId` | Rangier `1` oder Zug `2` | Vorhandene Spalte `Typ` |
| `Bezeichnung` | Lesbare Fahrstraßenbezeichnung | Spalte `Bezeichnung` |
| `Beschreibung` | Bestehender Detailtext | Nicht mehr in der Liste; unverändert im Detail |
| `Fahrstrassenelemente` | Eingebettete Projektsicht für `FullProjekt`; die Datensatzliste verwendet denselben Inhalt aus dem flachen Bestandsfeld | Nicht direkt von der globalen Listenprojektion als Quelle verwendet |
| `Standard` | Dauerhaftes boolesches Flag | `x` bei true, sonst leer |

### Fahrstraßenelement

| Feld | Bedeutung | Listenverwendung |
| --- | --- | --- |
| `FahrstrasseId` | Zugehörige Fahrstraße | Identifikation der relevanten Zuordnungen |
| `ElementId` | Referenziertes Element | Namensauflösung |
| `TypId` | Rolle; Start ist `2`, Ziel ist `3` | Auswahl der angezeigten Endpunkte |

Der globale `EstwData`-Bestand liefert `Fahrstrassenelemente` flach. Die
Listenprojektion gruppiert diese Datensätze über `Fahrstrassenelement.FahrstrasseId`;
die eingebettete Liste in `Fahrstrasse` bleibt davon unberührt.

### Element

| Feld | Bedeutung | Listenverwendung |
| --- | --- | --- |
| `Id` | Stabile Element-ID | Referenzauflösung |
| `TypId` | Elementtyp; Ziel kann Signal `3` oder Blindziel `4` sein | Fachliche Gültigkeit, keine Listenbeschriftung |
| `Bezeichnung` | Name des Elements | Wert in `Start` beziehungsweise `Ziel` |

## Abgeleitetes Zeilenmodell

| Spaltenindex | Überschrift | Wertquelle | Fehler-/Leerregel |
| --- | --- | --- | --- |
| 0 | `Proj-ID` | `Fahrstrasse.ProjektId` | Bestehende Darstellung |
| 1 | `Projekt` | Projektbezeichnung zur Projekt-ID | Bestehende Darstellung |
| 2 | `FS-ID` | `Fahrstrasse.Id` | Bestehende Darstellung |
| 3 | `Typ` | Abgeleitet aus `TypId` | Bestehende zwei gültigen Typwerte |
| 4 | `Bezeichnung` | `Fahrstrasse.Bezeichnung` | Bestehende Darstellung |
| 5 | `Start` | Name des eindeutig referenzierten Elements der Rolle 2 | Leer, wenn 0/mehrfach oder nicht auflösbar |
| 6 | `Ziel` | Name des eindeutig referenzierten Elements der Rolle 3 | Leer, wenn 0/mehrfach oder nicht auflösbar |
| 7 | `Standard` | `Fahrstrasse.Standard` | `x` bei true, leer bei false |

`RowID` bleibt für jede Zeile `Fahrstrasse.Id`; keine Spalte dient als neue Identität.

## Ableitungsregeln

1. Aus dem flachen `EstwData.Fahrstrassenelemente` werden nur Zuordnungen mit passender `FahrstrasseId` betrachtet.
2. Startkandidaten sind Zuordnungen mit Rolle `2`.
3. Zielkandidaten sind Zuordnungen mit Rolle `3`.
4. Genau ein Rolleninhalt wird akzeptiert.
5. Die referenzierte Element-ID muss auflösbar sein; bei mehreren gleichnamigen Elementen ist die ID, nicht der Name, maßgeblich.
6. Null, mehrere passende Rollen oder eine nicht auflösbare Referenz ergeben eine leere Zelle.
7. Die Ableitung verändert weder die betrachteten Zuordnungen noch die Elemente.

## Zustandsübergänge

Es gibt keinen neuen fachlichen Zustand. Bei Detailänderung oder Datenaktualisierung wird die bestehende Liste aus dem aktuellen Datenbestand neu projiziert.

```text
Daten geladen
  -> gemeinsame Fahrstraßenzeilen ableiten
  -> optional nach Projekt filtern
  -> ListView anzeigen

Detailänderung erfolgreich
  -> bestehende Daten aktualisieren
  -> Fahrstraßenzeilen neu ableiten
  -> RowID/Auswahl wiederherstellen
```

## Validierung

- Gültige Fahrstraßen besitzen genau eine Start- und eine Zielrolle.
- Das Zielelement darf Signal oder Blindziel sein.
- Die Anzeige selbst führt keine neue fachliche Validierung ein und blockiert keine Daten.
- Ungültige Rollen werden durch leere Zellen sichtbar, aber nicht repariert.
- Die bestehende Detailbeschreibung bleibt unabhängig von der Listenprojektion erhalten.
