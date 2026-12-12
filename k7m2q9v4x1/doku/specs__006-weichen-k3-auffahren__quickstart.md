# Quickstart und Prüfanleitung: K3/K4/M102

Stand: 2026-12-12. Phase-1-Prüfentwurf.

## Voraussetzungen

- CMake/Ninja-Build mit `ESTW_BUILD_TESTS=ON`.
- Aktive Simulation mit mindestens einer Weiche und Zugriff auf MQTT über einen Testclient.
- Verträge: [mqtt-k3-k4-m102.md](contracts/mqtt-k3-k4-m102.md) und Datenmodell [data-model.md](data-model.md).

## Automatisierte Prüfung

```powershell
cmake --build build
ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure
```

Erwartet:

- K3/K4 ohne `value` werden akzeptiert; K3/K4 mit `value`, Zusatzfeld oder fremder Action abgewiesen.
- Nur Weichen der aktiven Simulation sind adressierbar.
- K3 entspricht lokalem AUFF; K4 entspricht lokalem AWU inklusive Guards.
- M102 meldet `1`/`0` genau bei Auffahrzustandswechsel.
- M101 bleibt getrennte Stellungsmeldung.
- M102-Retain wird neu abonniert, aber nicht periodisch wiederholt.
- QoS-1-DUP, Queuegrenze, Reset und Brokerneustart behalten bestehende Lebensdauerregeln.
- Rangier- und Zugstraßenregeln für aufgefahrene Weichen bleiben grün.

## Ausgangsprüfung 2026-12-12

- `cmake --build build --target estw_mqtt_tests`: erfolgreich, keine offenen Compile-Arbeiten.
- `ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure`: 4/4 bestanden.
- `build/` ist durch die Repository-`.gitignore` abgedeckt.

## Szenario 1: K3/AUFF

1. Weiche in Endlage, anonymen MQTT-Client verbinden.
2. Auf `estw3/elemente/+/102` abonnieren.
3. `{"id":<id>,"action":3}` auf `/3` senden.

Erwartung: Weiche aufgefahren, M102 `1`; falls die Endlage verlassen wird, M101 `0`. Wiederholtes K3 erzeugt keine zusätzliche M102.

## Szenario 2: K4/AWU

1. Dieselbe Weiche ist aufgefahren.
2. `{"id":<id>,"action":4}` auf `/4` senden.

Erwartung: Auffahrzustand wird aufgehoben, M102 `0`; vorhandene WU startet. Beim Erreichen der Endlage M101 mit tatsächlichem Wert. Nicht aufgefahrene oder gesperrte Weichen bleiben unverändert und liefern Diagnose.

## Szenario 3: M102 Retain

1. Nach einer wirksamen Zustandsänderung zweiten Client auf `/102` abonnieren.
2. Mindestens fünf Sekunden warten.

Erwartung: Neuanmeldender Client erhält den letzten M102-Wert mit Retain. Danach keine periodische M102; M100 und Signalwiederholungen bleiben bestehen.

## Szenario 4: Negative Telegramme und Lebensdauer

Prüfen: vorhandenes `value`, fehlende Action/ID, falscher Typ, K3/K4 an Signal/Gleis, Topic-/Nutzlastkonflikt, retained, M101/M102 als Eingang, K5+, QoS-1-DUP, Reset, voller Queue und Brokerneustart.

Erwartung: Keine unerlaubte Modelländerung, Diagnose mit Element-ID soweit verfügbar, keine Übernahme alter K3/K4 oder M102.

## Manuelle Abnahme

- Externer LAN-Client sendet K3/K4 und beobachtet Darstellung, Melder und Fahrstraßenwirkung.
- K4 während Motorlauf, Verschluss, Besetzt und Umstellsperre prüfen.
- Portkonflikt, Schließen/Wiederöffnen und M102-Retain visuell prüfen.

## Prüfergebnis

Stand 2026-12-12:

- `cmake --build build`: erfolgreich.
- `ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure`: 4/4 bestanden.
- MQTT-Regression umfasst parameterlose K3/K4, strikte `value`-Abweisung, anonyme Aufnahme, QoS-1-DUP, Queuegrenze, Reset/Neustart, AUFF/AWU-Gründe sowie M102 `0/1`, Retain, Adapterfehler und fehlende periodische Wiederholung.
- Bestandsregressionen für Weichenmelder sowie Rangier- und Zugstraßen bestanden.

Verbleibende manuelle Abnahmen:

- K3/K4 durch externen LAN-Client und sichtbare Weichendarstellung.
- K4 unter tatsächlichem Motorlauf, Verschluss, Besetztzustand und Umstellsperre.
- Portkonflikt, Schließen/Wiederöffnen und M102-Retain an zwei realen Clients.
