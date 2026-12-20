# Prüfanleitung: Fahrstraßenauswahlmarkierung

Diese Prüfanleitung gehört zu [spec.md](spec.md), [plan.md](plan.md), [data-model.md](data-model.md) und [MQTT-Vertrag](contracts/mqtt-k1-m100.md). Sie trennt automatisierbare Prüfungen von manueller visueller Abnahme.

## Voraussetzungen

- Windows-Umgebung mit dem vorhandenen CMake-/Clang-/Ninja-Setup.
- Repository-Root ist `D:\csharp` beziehungsweise in der Shell der aktuelle Projektkontext.
- Bestehende Testoptionen bleiben aktiviert (`ESTW_BUILD_TESTS=ON`).
- Für MQTT-Transporttests werden temporäre lokale Ports verwendet.
- Keine Änderungen an `/cpp/tools/` oder Datenbankdaten erforderlich.

## Automatischer Build

Aus dem Projektverzeichnis:

```powershell
cmake -S . -B build -G Ninja -DESTW_BUILD_TESTS=ON
cmake --build build
```

Falls die laufende Anwendung die bestehende `build\estw3.exe` sperrt, einen separaten Buildpfad verwenden:

```powershell
cmake -S . -B build/feature013 -G Ninja -DESTW_BUILD_TESTS=ON
cmake --build build/feature013
```

Erwartet: Konfiguration, Anwendungs- und Testziel bauen ohne neue Compiler-/Linkerfehler.

## Relevante CTests

Zuerst die engsten Fachprüfungen:

```powershell
ctest --test-dir build -R '^(mqtt|mqtt_markierung)$' --output-on-failure
```

Danach die Bestandsprüfung:

```powershell
ctest --test-dir build -R '^(mrdb_fahrstrassen|rangierstrassen|zugstrassen|validation)$' --output-on-failure
```

Bei separatem Build jeweils `build/feature013` einsetzen.

Erwartete Zuordnung:

- `mqtt`: K1-Parser, Signale/Blindziele, falsche Typen, M999(value=1/2), QoS/PUBACK/DUP, Retain/M100.
- `mqtt_markierung`: unabhängige allgemeine und Fahrstraßenauswahlzustände, Signal-/Blindzielrahmen, idempotentes Setzen/Löschen.
- `mrdb_fahrstrassen`: unveränderte Fahrstraßen-Editkreise, Rollen, Bearbeitung und Löschung.
- `rangierstrassen` und `zugstrassen`: keine neue automatische Fahrstraßenaktivierung durch Markierung und bestehende Zulassung.
- `validation`: keine Stammdaten-/Validierungsregression.

## Broker-/Telegrammprüfung

1. Simulation mit mindestens einem Signal, einem Blindziel, einem Gleis, einer Weiche und einem Auflöseelement starten.
2. Client auf `estw3/elemente/+/100` und `estw3/antworten/+/999` abonnieren.
3. Für Signal K1(value=1) senden:
   - Rahmen wird sichtbar.
   - M100=1 wird erzeugt.
   - Verarbeiten-Button bleibt bei nur einer Auswahl deaktiviert.
4. Dasselbe K1 erneut senden:
   - Keine neue M100-Änderung.
5. Blindziel K1(value=1) senden:
   - Beide Elemente sind Auswahl.
   - Verarbeiten ist aktiviert.
6. Drittes Signal K1(value=1) senden:
   - Beide alten Elemente melden M100=0.
   - Das dritte Signal meldet M100=1.
   - Nur das dritte Element ist ausgewählt.
7. Drittes Signal K1(value=0) senden:
   - M100=0, Auswahl leer, Verarbeiten deaktiviert.
8. K1 an Gleis, Weiche und Auflöseelement senden:
   - Jeweils M999 `value=2`, `command_action=1`.
   - Keine Auswahl-, Signal-, Weichen-, Fahrstraßen- oder allgemeine Markierungsänderung.
9. Formal gültige K1 mit unbekannter ID senden:
   - M999 `value=1` bleibt erhalten.

## Unabhängigkeit der Markierungsarten

1. Im Fahrstraßen-Editmodus ein Signal oder Blindziel allgemein/rollenbezogen markieren.
2. Bestehende Kreis-/Rollendarstellung notieren.
3. Fahrstraßenauswahlmarkierung in einer Simulation setzen und entfernen.
4. Prüfen: allgemeine Markierung und Editorrolle bleiben unverändert.
5. Umgekehrt eine allgemeine Editor-/Auswahlnummer setzen und entfernen.
6. Prüfen: nur der Kreis ändert sich; M100 und Fahrstraßenauswahlrahmen bleiben unverändert.

## Manuelle visuelle Abnahme

Automatisierte Primitive- und Zustandsprüfung ersetzt diese Abnahme nicht.

Für Signal und Blindziel separat prüfen:

1. Rotation 0°, 90°, 180° und 270°.
2. Spiegelung aus und ein.
3. Mindestens drei vorhandene Zoomstufen: stark herausgezoomt, Normalansicht, stark hineingezoomt.
4. Rahmen vollständig sichtbar und nicht abgeschnitten.
5. Rahmen umfasst:
   - Signalsymbol beziehungsweise Blindzieldreieck,
   - die horizontale Gleislinie über die erforderliche Breite.
6. Allgemeiner Auswahl-/Rollenkreis kann gleichzeitig sichtbar sein und bleibt optisch unterscheidbar.
7. Bei ausgeschalteter Fahrstraßenauswahl bleibt der Rahmen unsichtbar.
8. Bei geänderter Signalstellung und nach SVG-Export bleibt die Rahmendarstellung konsistent.
9. Vorläufige Magenta-Farbe ist ausreichend sichtbar; ihre fachliche Endfestlegung bleibt offen.

## Dokumentationsprüfung

Nach Implementierung müssen mindestens folgende Quellen konsistent sein:

- [telegramme.md](../../.agents/telegramme.md)
- [MQTT.md](../../.agents/MQTT.md)
- [lupeform.md](../../.agents/lupeform.md)
- [fahrstrasseneditmodus.md](../../.agents/fahrstrasseneditmodus.md)
- [index.md](../../.agents/index.md)
- [AGENTS.md](../../AGENTS.md)

Prüfen, dass frühere Aussagen „K1/M100 unabhängig von lokaler Fahrstraßenauswahl“ nicht weiterhin als aktuelles Soll erscheinen.

## Prüfstand

## Implementierungs- und Prüfstand 2026-12-20

Die Implementierung ist abgeschlossen. Tatsächlich ausgeführt wurden:

- Baseline vor Änderung: `mqtt`, `mqtt_markierung` und `mrdb_fahrstrassen`
  bestanden; Gesamtdauer 121,85 Sekunden.
- Vollständiger inkrementeller Build im vorhandenen `build`-Verzeichnis mit
  Anwendung und allen Testzielen: erfolgreich. Der Linker meldete nur die
  bestehende MariaDB-`DllMain`-Hinweiswarnung.
- Relevante Regression nach Änderung:
  - `mqtt`: bestanden, 106,11 Sekunden
  - `mqtt_markierung`: bestanden, 0,04 Sekunden
  - `validation`: bestanden, 0,25 Sekunden
  - `mrdb_fahrstrassen`: bestanden, 13,73 Sekunden
  - `aufloese_melder`: bestanden, 0,10 Sekunden
  - `rangierstrassen`: bestanden, 3,26 Sekunden
  - `zugstrassen`: bestanden, 5,69 Sekunden

Alle sieben relevanten CTests der abschließenden Prüfserie sind bestanden.
Die automatisierten CAD-Prüfungen prüfen Signal und Blindziel mit Rotation
beziehungsweise Spiegelung, die Rahmengeometrie, die unabhängige allgemeine
Markierung sowie gerichtete Auswahlübergänge. Die Brokerprüfungen decken
M999 `value=1` und `value=2`, PUBACK, offene Folgekommunikation und keine
ausführbare Wirkung für falsche K1-Typen ab.

Manuell verbleiben:

- visuelle Abnahme aller vier Drehungen und beider Spiegelungszustände bei
  mindestens drei Zoomstufen,
- Sichtprüfung von Symbol-/Gleisumschließung bei realen Signalbildern und
  Blindzielen,
- Vergleich des Rahmens mit gleichzeitig sichtbaren Editor-/Rollenkreisen,
- SVG-Exportabnahme,
- externe Panel-/MQTT-Gegenstellenprüfung.

Diese manuellen Punkte wurden nicht als bestanden angenommen.
