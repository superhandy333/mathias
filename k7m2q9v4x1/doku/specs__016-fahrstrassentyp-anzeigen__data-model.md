# Datenmodell: Fahrstraßentyp-Anzeige

Bezug: [spec.md](spec.md), [research.md](research.md). Keine Persistenz- oder Stammdatenänderung.

## Fahrstraße

Bestehende Entität; keine Feldänderung.

| Feld | Bestehende Bedeutung | Anzeigeverwendung |
| --- | --- | --- |
| `Id` | Stabile Fahrstraßen-ID | Weiterhin ListView-`RowID` und `FS-ID` |
| `ProjektId` | Zugehöriges Projekt | Bestehende Spalte `Proj-ID` |
| `TypId` | Fachlicher Fahrstraßentyp 1 oder 2 | Quelle der neuen Typanzeige |
| `Bezeichnung` | Fahrstraßenname | Bestehende Spalte `Bezeichnung` |
| `Beschreibung` | Beschreibung | Bestehende Spalte `Beschreibung` |

## Fahrstraßentypanzeige

Abgeleitete, flüchtige Anzeigeeigenschaft.

| Quelle `TypId` | Anzeigetext | Persistiert? | Editierbar? |
| --- | --- | --- | --- |
| 1 | `Rangier` | Nein | Nein |
| 2 | `Zug` | Nein | Nein |

Andere Werte sind durch die bestehende Validierung ausgeschlossen. Der Konverter darf keinen dritten Anzeigetext oder numerischen Fallback definieren.

## Fahrstraßen-Listenzeile

Kanonische Spalten-/Zellenreihenfolge:

1. `Proj-ID`
2. `Projekt`
3. `FS-ID`
4. `Typ`
5. `Bezeichnung`
6. `Beschreibung`

`RowID` bleibt unabhängig von den Zellenpositionen und entspricht `Fahrstrasse.Id`.

## Zustandsregeln

- Anzeigen: `TypId` wird beim Aufbau der `ListViewData` in den Textwert umgesetzt.
- Aktualisieren: Nach einer gültigen Detailänderung werden alle vorhandenen Zellen mit derselben Konvertierung neu erzeugt.
- Auswählen: Auswahl und Doppelklick verwenden weiterhin `RowID`.
- Persistieren: Die neue Typanzeige erzeugt keine Datenänderung und keinen Schreibvorgang.
- Projektfilter: Wird nach Konvertierung anhand der stabilen `RowID` angewandt; Typzelle beeinflusst den Filter nicht.

## Keine Persistenzänderung

Kein neues Datenbankfeld, keine CSV-Spalte, keine Änderung an `structs.h`, Validierung, MariaDB, mrdb oder Detail-PropertyGrid. Die neue Typanzeige existiert ausschließlich in der ListView-Zeile.
