# Prüfanleitung: Auswahlrahmen-Geometrie

Bezug: [spec.md](spec.md), [plan.md](plan.md), [data-model.md](data-model.md), [Darstellungsvertrag](contracts/selection-frame-geometry.md).

## Voraussetzungen

- Vorhandenes Windows-C++20-/CMake-/Ninja-Setup.
- Projektverzeichnis `D:\csharp\CPP\estw\estw3`.
- `ESTW_BUILD_TESTS=ON` im verwendeten Build.
- Keine Datenbank, keine MQTT- oder Projektdatenänderung erforderlich.

## Build

```powershell
cmake --build build
```

Bei Sperre der vorhandenen `estw3.exe`:

```powershell
cmake -S . -B build/feature015 -G Ninja -DESTW_BUILD_TESTS=ON
cmake --build build/feature015
```

## Automatisierte Prüfung

```powershell
ctest --test-dir build -R '^(mqtt_markierung|mqtt|mrdb_fahrstrassen)$' --output-on-failure
```

Bei separatem Build `build/feature015` einsetzen.

Erwartete Ergebnisse:

- `mqtt_markierung`: getrennte Signal-/Blindzielprofile, enge horizontale Grenzen, stabile vertikale Maße und unabhängige Markierungszustände.
- `mqtt`: K1/M100 und M999 bleiben unverändert.
- `mrdb_fahrstrassen`: allgemeine Kreis-/Rollmarkierungen bleiben unverändert.

## CAD-Prüfung

1. Signalsymbol auswählen und Primitive des Auswahlrahmens bestimmen.
2. Linke und rechte Kante mit statischer Signalsymbolbreite vergleichen:
   - nur kleiner beidseitiger Freiraum;
   - keine 100-Einheiten-Kante und keine vollständige Gleisumschließung.
3. Obere und untere Kante gegen Symbolhöhe vergleichen:
   - sichtbar größerer Freiraum;
   - vollständige Umschließung.
4. Blindziel auswählen:
   - Rahmen eng um Dreieck;
   - keine Einbeziehung der vollen Gleisbreite.
5. Auswahl ein-/ausschalten:
   - nur Sichtbarkeit ändert sich;
   - Maße bleiben gleich.

## Manuelle visuelle Abnahme

Für mindestens ein Hauptsignal, ein Rangiersignal und ein Blindziel:

1. Rotation 0°, 90°, 180° und 270° prüfen.
2. Spiegelung aus und ein prüfen.
3. Mindestens stark verkleinert, Normalzoom und stark vergrößert prüfen.
4. Signalnamen kurz und sehr lang prüfen.
5. Bei horizontales Signal sicherstellen, dass die namenseitige senkrechte Kante zwischen Signalfuß und Text verläuft.
6. Prüfen, dass weder Name noch Symbol vom Rahmen berührt oder überstrichen wird.
7. Bei Signalbildwechsel darf der Rahmen nicht springen oder seine Maße ändern.
8. SVG-Export gegen Lupendarstellung vergleichen.
9. Allgemeinen Markerkreis und Rollmarkierung gleichzeitig sichtbar prüfen.

## Dokumentationsprüfung

Nach Umsetzung müssen [.agents/lupeform.md](../../.agents/lupeform.md), [.agents/index.md](../../.agents/index.md) und [AGENTS.md](../../AGENTS.md) klar unterscheiden: Der Rahmen bleibt horizontal symbolnah und schließt die Gleislinie vertikal ein. K1/M100-Bedeutung und vorläufige Farbe bleiben unverändert.

## Prüfstand

## Implementierungs- und Prüfstand 2026-12-20

Die Geometriekorrektur ist implementiert.

Tatsächlich ausgeführt:

- Baseline vor Änderung:
  - `mqtt`: bestanden, 107,77 Sekunden
  - `mqtt_markierung`: bestanden, 0,02 Sekunden
  - `mrdb_fahrstrassen`: bestanden, 10,13 Sekunden
- Der inkrementelle Build im vorhandenen `build`-Verzeichnis kompilierte die
  geänderten Ziele, konnte `estw3.exe` wegen der laufenden Anwendung jedoch nicht
  final linken.
- Vollständiger separater Clang-/llvm-rc-Build in `build/feature015-clang`:
  erfolgreich, einschließlich `estw3.exe` und aller Testziele.
- Prüfserie nach Änderung:
  - `mqtt`: bestanden, 107,34 Sekunden
  - `mqtt_markierung`: bestanden, 0,04 Sekunden
  - `validation`: bestanden, 0,25 Sekunden
  - `mrdb_fahrstrassen`: bestanden, 12,23 Sekunden
  - `rangierstrassen`: bestanden, 3,91 Sekunden
  - `zugstrassen`: bestanden, 5,78 Sekunden
- Fokussierte Serie im sauberen `build/feature015-clang`:
  - `mqtt`: bestanden, 108,01 Sekunden
  - `mqtt_markierung`: bestanden, 0,14 Sekunden
  - `mrdb_fahrstrassen`: bestanden, 33,50 Sekunden

Die automatisierte CAD-Prüfung bestätigt für das Signal ein Rahmenprofil von
58×49 in lokaler Position 22/42 und für das Blindziel 32×40 in 42/42.
Der Signaltest prüft zusätzlich die Abstandsrelation
`Gleislinie↔Rahmen >= Signalfuß↔Rahmen` sowie die CAD-Zeichenreihenfolge, dass
der Rahmen nach Gleis- und Symbolprimitiven erzeugt wird. Auswahlzustand, allgemeiner
Markierungskreis, K1/M100 und M999 bleiben durch die bestehenden Regressionen
abgedeckt.

## Visuelle Abnahme

Die visuelle Abnahme wurde am 2026-12-20 mit `OK` bestätigt.

Geprüft und bestätigt wurden:

- enge horizontale Symbolausdehnung,
- Einschluss der Gleislinie,
- sichtbare Lage der Rahmenlinie über der Gleislinie,
- ausreichender vertikaler Abstand zwischen Gleis- und Rahmenlinie,
- Verlauf der namenseitigen Rahmenlinie zwischen Signalfuß und
  Bezeichnungstext,
- allgemeine Lesbarkeit der resultierenden Rahmengeometrie.
