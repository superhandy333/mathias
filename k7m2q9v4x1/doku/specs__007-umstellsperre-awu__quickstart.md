# Quickstart und Prüfanleitung: WUE/WUS/AWU/M105

Stand: 2026-12-12. Phase-1-Prüfentwurf.

## Automatisierte Prüfung

```powershell
cmake --build build
ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure
```

## Szenario 1: WUE im Auffahrzustand

1. Weiche in Endlage mit WUS sperren.
2. Weiche auffahren.
3. Motorstillstand sicherstellen.
4. K5 mit `value=0` auf `/5` senden.

Erwartung: M105 `0`; Stellung und Auffahrzustand bleiben unverändert.

Den gleichen WUE-Versuch bei laufendem Motor wiederholen: Erwartung ist Diagnose, weiterhin gesetzte Sperre und keine M105.

## Szenario 2: AWU-Reihenfolge

1. Aufgefahrene, gesperrte und unbesetzte Weiche mit AWU anfordern.
2. Ablehnung beobachten.
3. K5/WUE senden.
4. AWU erneut senden.

Erwartung: Vor WUE keine Auffahränderung; nach WUE AWU wirksam, M102 `0` und anschließend M101 `1` für die Endlage rechts nach Bedienung AWU. Bei besetzter Weiche bleibt AWU auch nach WUE wirkungslos.

## Szenario 2a: Auffahren während Motorlauf

1. Weiche in reguläre Umstellung versetzen und Motorlauf abwarten.
2. Vor Erreichen einer Endlage K3/AUFF oder lokale AUFF-Bedienung auslösen.
3. Mindestens einen weiteren normalen Motortakt abwarten.

Erwartung: Motor steht sofort, Auffahrzustand ist gesetzt, Stellung bleibt `0` und der Zungenwert bewegt sich danach nicht weiter.

## Szenario 3: Gerichtetes WUS/WUE

- WUE auf entsperrt: keine M105.
- WUS auf entsperrt: M105 `1`.
- WUS erneut: keine M105.
- WUE auf gesperrt: M105 `0`.

## Szenario 4: M105 Retain

Nach Änderung `/105` neu abonnieren; letzten Wert mit Retain erwarten. Fünf Sekunden warten: keine Wiederholung. M100 und Signalwiederholungen bleiben.

## Negative und manuelle Abnahme

Fehlendes/anderes `value`, falscher Typ, retained K5, M105 als Eingang, K6+, QoS-1-DUP, Queue/Reset/Neustart prüfen. Manuell K5/AWU mit realem LAN-Client, Melderdarstellung, besetzter Weiche und lokalem Menü testen.

## Prüfergebnis

## Ausgangsprüfung 2026-12-12

- Repository-Ignores: `build/` wird durch die Root-`.gitignore` ausgeschlossen.
- `ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure`: 4/4 Tests bestanden.

## Implementierungs- und Prüfstand 2026-12-12

- `cmake --build build`: erfolgreich; Ninja meldete nach dem abschließenden
  zielgerichteten Neuaufbau keine ausstehenden Arbeiten.
- `ctest --test-dir build -R '^(mqtt|weiche_melder|rangierstrassen|zugstrassen)$' --output-on-failure`:
  4/4 Tests bestanden.
- Die automatisierten Szenarien prüfen K5/WUE/WUS, Motorstopp beim Auffahren,
  AWU-Sperren und Endlage rechts, K4/K5-Diagnosen sowie M105-Retain,
  Spätabonnenten, Veröffentlichungsfehler und fehlende periodische Wiederholung.
- `git diff --check`: ohne Whitespace-Fehler; lediglich vorhandene
  Zeilenendehinweise für mehrere Arbeitskopiedateien.

## Verbleibende manuelle Abnahme

- K5/AWU mit realem LAN-Client und echter, verteilter MQTT-Nachrichtenfolge.
- Sichtprüfung von WUS/AWU-Meldern und Dialogen in der laufenden Anwendung.
- Besetzt-, Verschluss- und Menübedienung im realen Simulationsablauf.
