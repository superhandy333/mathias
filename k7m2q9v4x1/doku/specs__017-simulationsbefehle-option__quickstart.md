# Prüfanleitung: Simulationsbefehle sichtbar steuern

Bezug: [spec.md](spec.md), [plan.md](plan.md), [data-model.md](data-model.md), [UI-Vertrag](contracts/simulation-command-visibility.md).

## Voraussetzungen

- Bestehendes Windows/C++20/CMake/Ninja-Setup.
- Testbuild mit `ESTW_BUILD_TESTS=ON`.
- Zwei Projekte oder projektbezogene KVS-Testwerte.
- Menübestand gemäß [.agents/kontextmenues.md](../../.agents/kontextmenues.md).

## Build

```powershell
cmake --build build
```

Bei Sperre der vorhandenen Anwendung einen separaten Build mit dem vorhandenen Clang-/llvm-rc-Setup verwenden.

## Automatisierte Prüfung

Fokussierte CTests:

```powershell
ctest --test-dir build -R '^(mqtt_markierung|weiche_melder|validation)$' --output-on-failure
```

Erwartet:

- Qualifikation/Filtermatrix für `Reset`, Weichen-SB und `HSV -3 Kennlicht`.
- BB-Einträge unverändert.
- Trennlinienfilter erzeugt keine führenden, doppelten oder abschließenden Separatoren.
- Default false und projektbezogene KVS-Wiederherstellung.
- CommandIDs und Ausführung bleiben unverändert.

## Manuelle UI-Abnahme

1. Simulation eines Projekts ohne gespeicherten Wert öffnen.
2. Im Menü `Ansicht` ist `Simulationsbefehle` nicht angehakt.
3. Signal-Kontextmenü öffnen:
   - `HSV -3 Kennlicht` ist verborgen.
   - `HaGT`, `SS`, übrige BB-Einträge und fachliche Trennlinien bleiben sichtbar.
4. Weichen-Kontextmenü öffnen:
   - `Besetzt`, `Vs++`, `Vs--`, `Auffahren`, BEAB- und BEAC-Zustände sind verborgen.
   - `WU`, `WUS`, `WUE` falls verfügbar und `AWU` bleiben sichtbar.
5. Allgemeines/Gleis-Kontextmenü öffnen:
   - `Reset` ist verborgen.
6. `Simulationsbefehle` anhaken und ohne Neustart erneut Kontextmenüs öffnen:
   - genau die angegebenen SB-Einträge erscheinen.
7. Option ausschalten:
   - SB-Einträge verschwinden bei nächstem Öffnen.
8. Projekt schließen und wieder öffnen:
   - letzter Wert und Häkchen sind wiederhergestellt.
9. Zweites Projekt mit anderem Wert öffnen:
   - keine Übernahme des ersten Projektzustands.

## Negativfälle

- Ein nicht aufgeführter Befehl darf nicht allein wegen simulierender Wirkung ausgeblendet werden.
- Kein SB-Eintrag darf in einem fremden Elementtyp erscheinen.
- Option darf keine Fahrstraße, Signalstellung, Weichenstellung oder Markierung ändern.

## Prüfstand

### Automatisierte Implementierungsprüfung 2026-12-20

Erfolgreich ausgeführt:

```powershell
cmake --build build --target estw3 estw_weiche_melder_tests estw_mqtt_marking_tests estw_validation_tests estw_mrdb_tests --parallel 2
ctest --test-dir build -R '^(weiche_melder|mqtt_markierung|validation)$' --output-on-failure
ctest --test-dir build -R '^mrdb_datensatz$' --output-on-failure
```

Ergebnis:

- Anwendungsbuild und vier relevante Testziele: erfolgreich.
- `weiche_melder`, `mqtt_markierung`, `validation`: 3/3 bestanden.
- `mrdb_datensatz`: 1/1 bestanden.
- SB-Matrix, Trennliniennormalisierung, Umschalten des Filterzustands,
  projektbezogene Schlüssel, Default false und Bool-Wert-Roundtrip geprüft.

Die Baseline vor der Änderung (`weiche_melder`, `mqtt_markierung`) war ebenfalls
mit 2/2 Tests grün.

### Manuelle UI-Abnahme 2026-12-20

Die gebaute Anwendung wurde mit Projekt `TEST2` im Simulationsfenster gestartet.
Die native Win32-Menü- und Kontextmenübedienung konnte über die verfügbare
UI-Automation jedoch nicht ausgeführt werden; weder Menüerweiterung noch Popup
wurden dadurch als visuell abgenommen bestätigt. Offen bleiben daher:

- Menüposition und Häkchenzustand,
- sichtbare Signal-/Weichen-/Gleis-Popups und Trennlinien,
- Umschalten ohne Neustart,
- Wiederherstellung nach Schließen/Wiederöffnen,
- Zwei-Projekt-Isolation als echte UI-Prüfung.

Die zugehörigen Filter- und Persistenzregeln sind automatisiert geprüft; die
Win32-Darstellung ist bewusst nicht als bestanden gemeldet.
