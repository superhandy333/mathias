# MQTT Contract: K6–K8, K13 und verbleibende Meldungen

## Allgemein

Das Nutzformat ist UTF-8-JSON:

```json
{"id":123,"action":6,"value":1}
```

`value` fehlt vollständig bei parameterlosen Kommandos. Alle ID- und Action-Werte
in Topic und Nutzlast müssen übereinstimmen. Retained eingehende Kommandos werden
nicht ausgeführt.

## Kommandos

### K6: Befahrbarkeitssperre

- Topic: `estw3/elemente/<id>/6`
- Ziel: jedes vorhandene Element der aktiven Simulation
- Nutzlast:

```json
{"id":123,"action":6,"value":0}
{"id":123,"action":6,"value":1}
```

- `0`: BEFE, entsperrt
- `1`: BEFS, gesperrt

### K7: Signalsperre

- Topic: `estw3/elemente/<id>/7`
- Ziel: vorhandenes Signal
- Nutzlast:

```json
{"id":123,"action":7,"value":0}
{"id":123,"action":7,"value":1}
```

- `0`: SE, entsperrt
- `1`: SS, gesperrt

### K8: Ersatzsignal ein

- Topic: `estw3/elemente/<id>/8`
- Ziel: vorhandenes Signal
- Nutzlast:

```json
{"id":123,"action":8}
```

### K13: HaGT

- Topic: `estw3/elemente/<id>/13`
- Ziel: vorhandenes Signal
- Nutzlast:

```json
{"id":123,"action":13}
```

## Meldungen

### Elementthemen

| Action | Name | Wert | Topic |
| --- | --- | --- | --- |
| 103 | Motorlauf | `-1` Linkslauf, `0` aus, `1` Rechtslauf | `estw3/elemente/<id>/103` |
| 104 | Verschluss | `0` unverschlossen, `1` verschlossen | `estw3/elemente/<id>/104` |
| 106 | Befahrbarkeitssperre | `0` ungesperrt, `1` gesperrt | `estw3/elemente/<id>/106` |
| 109 | Wiederholungssperre | `0` aus, `1` gesetzt | `estw3/elemente/<id>/109` |
| 110 | Signalsperre | `0` entsperrt, `1` gesperrt | `estw3/elemente/<id>/110` |
| 111 | Ersatzsignal | `0` aus, `1` ein | `estw3/elemente/<id>/111` |

Beispiel:

```json
{"id":123,"action":103,"value":-1}
{"id":123,"action":109,"value":1}
```

### Signalgeschwindigkeitsthemen

| Action | Name | Wertebereich | Topic |
| --- | --- | --- | --- |
| 107 | Hauptsignalgeschwindigkeit | `-3..16` | `estw3/signale/<id>/107` |
| 108 | Vorsignalgeschwindigkeit | `0..16` | `estw3/signale/<id>/108` |

```json
{"id":123,"action":107,"value":6}
{"id":123,"action":108,"value":10}
```

Actions 20 und 21 werden nicht mehr als Ersatzvertrag versendet.

## Zustellung und Lebensdauer

- Die Meldungen spiegeln nur tatsächlich erreichte Zustände.
- Der letzte Wert je Topic bleibt innerhalb der laufenden Simulation mit Retain
  gespeichert und wird neuen Abonnenten geliefert.
- M107/M108 behalten die bestehende regelmäßige Wiederholung.
- M103/M104/M106/M109/M110/M111 werden nicht regelmäßig wiederholt.
- Bei Simulationsende entfallen alle gespeicherten Meldungen und ausstehenden
  Kommandos dieser Sitzung.
- QoS-0-Kommandos besitzen keine Replay-Garantie. QoS-1 wird nach Annahme bestätigt;
  bekannte DUP-Paket-IDs werden nicht erneut in die Kommandoqueue eingeordnet.

## Abweisungen

Abgelehnt werden insbesondere:

- Action/ID-Konflikt zwischen Topic und JSON
- zusätzliche, doppelte, fehlende oder falsch typisierte Felder
- `value` bei K8/K13
- anderer `value` als `0/1` bei K6/K7
- retained Kommando
- unbekannte ID oder falscher Elementtyp
- eingehende Meldungs-Action
- Kommando außerhalb einer freigegebenen Simulationssitzung

Abweisungen sind diagnostizierbar und verändern keinen Zustandswert.
