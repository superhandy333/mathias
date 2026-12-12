# Technische Untersuchung: Umstellsperre und AWU

Stand: 2026-12-12. Phase-0-Untersuchung zu [spec.md](spec.md).

## 1. Gerichtete Sperränderung am Modell

**Decision**: Den vorhandenen boolean Sperrzustand mit einem gerichteten Setter erhalten; WUE setzt `false`, WUS setzt `true`. Die lokale bestehende WUS-Bedienung verwendet einen kleinen Toggle-Wrapper, damit ihr bisheriger Tast-/Menüpfad kompatibel bleibt. Die Zustandsmutation meldet nur echte Übergänge.

**Rationale**: K5 ist in der Aktionstabelle gerichtet. Ein ungerichteter Toggle würde ein wiederholtes WUS von gesetzt nach entsperrt verändern und ist damit fachlich falsch.

**Alternatives considered**: Zwei öffentliche Methoden ohne Wrapper wären breiter als nötig. Nur UI-seitiges Umschalten würde MQTT und lokale Bedienung auseinanderziehen.

## 2. WUE im Auffahrzustand

**Decision**: WUE ist nur bei stehendem Motor wirksam. Bei Motor aus erlaubt WUE auch Stellung `0` und `aufgefahren=true`, wenn die Umstellsperre von `true` auf `false` wechseln soll. Idempotentes WUE bei bereits `false` bleibt wirkungslos. WUS behält die vorhandene Einschränkung auf Endlage, Motor aus und nicht aufgefahren.

**Rationale**: Die Sperre darf im Auffahrzustand nicht dauerhaft unlösbar sein. Der Auffahrzustand selbst ist von der Sperre getrennt und darf durch WUE nicht verändert werden.

**Alternatives considered**: Allgemeine Toggle-Regel bei Auffahren zu lockern würde WUS in diesem Zustand erlauben, was der Auftrag nicht verlangt.

## 3. AWU-Bedingungen

**Decision**: `AWU()` behält Sperre, Motorlauf, Verschluss und Nicht-Auffahrzustand als Ablehnungsgründe und ergänzt Besetzt als zwingenden Guard. Die Reihenfolge wird nicht in `LupeForm` nachgebaut.

**Rationale**: AWU ist ein Modellkommando und Feature 006 verweist darauf. Zentrale Guard-Duplikation im UI würde divergieren. Besetzt wurde im Auftrag ausdrücklich festgelegt und fehlt im aktuellen Guard.

**Alternatives considered**: Besetzt nur im MQTT-K4-Pfad zu prüfen würde lokale AWU anders behandeln. Vorabentsperren durch AWU würde die gesetzte Sperre ignorieren und FR-005 verletzen.

## 4. M105 am Zustandsübergang

**Decision**: `WeicheInitData` erhält einen optionalen `onUmstellsperreChanged`-Callback. Der gerichtete Setter, Reset und kompatible lokale Toggle rufen die Benachrichtigung nur bei echtem booleschen Wechsel auf. `mqttweichenadapter.h` erzeugt M105.

**Rationale**: M105 muss lokale Bedienung, MQTT-K5 und Reset abdecken. Ein Versand direkt aus K5 würde Reset/lokale Änderungen auslassen.

**Alternatives considered**: Polling im Timer kann Zwischenzustände verlieren. Snapshot im Broker wäre eine zweite Zustandswahrheit.

## 5. K5 im gemeinsamen Kommandoempfang

**Decision**: Action 5 und `ElementCommandAction::Umstellsperre` erweitern denselben Parser/Queuepfad wie K1–K4. K5 verlangt genau `id`, `action=5`, `value=0/1`; es verwendet die bestehende Weichen-ID-Menge.

**Rationale**: Gleiche Queue-, Generation-, Retain- und Diagnosegrenzen bleiben unverändert. K6+ und M105 als Eingang bleiben ausgeschlossen.

**Alternatives considered**: Neue Queue oder Broker-Sonderpfad wäre redundanter Lebensdauer- und Overflowsichtbarkeitsaufwand.

## 6. M105 Retain und Wiederholung

**Decision**: M105 verwendet `estw3/elemente/<id>/105`, wird mit Retain gespeichert und zusammen mit M101/M102 von periodischer Fünf-Sekunden-Wiederholung ausgeschlossen. M100/Signalzustände bleiben wiederholbar.

**Rationale**: Spezifikation fordert letzten Zustand ohne kontinuierliche Wiederholung. Nur die Weichenstatus-Topics werden ausgenommen.

**Alternatives considered**: Alle Elementtopics auszuschließen würde M100 verändern. M105 ohne Retain verletzt den late-subscribe-Fall.

## Ergebnis

Keine fachlichen oder technischen Unbekannten. Implementierung kann additiv auf bestehende K5-freie Modell-/MQTT-Pfade erfolgen.
