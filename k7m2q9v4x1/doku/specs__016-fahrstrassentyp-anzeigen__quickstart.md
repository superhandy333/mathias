# Prüfanleitung: Fahrstraßentyp in der Liste

Bezug: [spec.md](spec.md), [plan.md](plan.md), [data-model.md](data-model.md), [UI-Vertrag](contracts/route-list-row.md).

## Voraussetzungen

- Bestehendes Windows/C++20/CMake/Ninja-Setup.
- Testbuild mit `ESTW_BUILD_TESTS=ON`.
- Testdaten enthalten mindestens eine Rangierstraße (`TypId=1`) und eine Zugstraße (`TypId=2`).

## Automatisierter Build

```powershell
cmake --build build
```

Bei Sperre der vorhandenen Anwendung einen separaten Build mit dem vorhandenen Clang-/llvm-rc-Setup verwenden.

## Fokussierte Tests

- Konvertierung der globalen Fahrstraßenliste:
  - Header exakt `Proj-ID, Projekt, FS-ID, Typ, Bezeichnung, Beschreibung`.
  - Typ-ID 1 liefert `Rangier`.
  - Typ-ID 2 liefert `Zug`.
  - `RowID` bleibt Fahrstraßen-ID.
- Projektbezogene Liste:
  - Filter erhält dieselben `RowID`-Zuordnungen.
  - Typwerte und Reihenfolge entsprechen dem globalen Kontext.
- Detail-/Doppelklickregression:
  - Ausgewählte Zeile öffnet dieselbe Fahrstraße.
  - Typ-ID wird weiterhin im PropertyGrid als vorhandener editierbarer Wert behandelt.
  - Speichern/Aktualisieren verändert keine zusätzliche Anzeigequelle.

Vorhandene relevante CTests:

```powershell
ctest --test-dir build -R '^(mrdb_fahrstrassen|validation)$' --output-on-failure
```

## Manuelle UI-Abnahme

1. Globalen Dialog „Fahrstrassen“ öffnen.
2. Spaltenreihenfolge prüfen: `Proj-ID`, `Projekt`, `FS-ID`, `Typ`, `Bezeichnung`, `Beschreibung`.
3. Rangier- und Zugzeile vergleichen: `Typ` zeigt `Rangier` beziehungsweise `Zug`.
4. Eine Zeile markieren und per Doppelklick öffnen; richtige Fahrstraße muss erscheinen.
5. Nach gültiger Detailänderung Liste aktualisieren; Typwert bleibt korrekt.
6. Projektdialog öffnen und dessen Fahrstraßenliste mit denselben Regeln prüfen.
7. Prüfen, dass `Rangier` vollständig lesbar ist und alle alten Spalten erhalten bleiben.

## Nicht prüfbare beziehungsweise unzulässige Fälle

Ungültige Typ-ID 3 darf nicht als neuer Typ angezeigt werden. Sie bleibt ein Fehlerfall der bestehenden Validierung. Eine erfundene Beschriftung ist in der manuellen Prüfung als Fehler zu bewerten.

## Prüfstand

## Implementierungs- und Prüfstand 2026-12-20

Die Änderung ist implementiert. Die bestehende Fahrstraßen-Listenkonvertierung
erhält ausschließlich Header `Typ` und eine abgeleitete lesbare Zelle; `RowID`,
Detailpfad und Persistenz bleiben unverändert.

Tatsächlich ausgeführt:

- Baseline vor Änderung: `validation` und `mrdb_fahrstrassen` bestanden.
- Fail-first: `mrdb_datensatz` schlug vor der Umsetzung erwartungsgemäß wegen
  der fehlenden Typ-Spalte fehl.
- Nach Umsetzung:
  - `validation`: bestanden, 0,32 Sekunden
  - `mrdb_fahrstrassen`: bestanden, 23,16 Sekunden
  - `mrdb_datensatz`: bestanden, 36,27 Sekunden
- Anwendungs- und Testziele wurden im vorhandenen Clang-/Ninja-Build erfolgreich
  gebaut; die bestehende MariaDB-Linkerwarnung blieb erhalten.

Die Tests prüfen Headerreihenfolge, `Rangier`/`Zug`, stabile RowID,
projektbezogene Filterung, Detailaktualisierung und die Abweisung eines
erfundenen Fallbacks bei ungültigem Typ.

Manuelle UI-Abnahme bleibt offen:

- globale Fahrstraßenliste,
- projektspezifische Fahrstraßenliste,
- vollständige Lesbarkeit von `Rangier`,
- visuelle Spaltenbreiten und unveränderte Bedienung.
