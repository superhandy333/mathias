# MQTT-Vertrag: K5 und M105

Stand: 2026-12-12. Vertrag zu [spec.md](../spec.md).

## K5/WUE-WUS

Topic: `estw3/elemente/<id>/5`

```json
{"id":123,"action":5,"value":0}
```

| `value` | Bedeutung |
| --- | --- |
| `0` | WUE: Umstellsperre entsperren |
| `1` | WUS: Umstellsperre sperren |

Genau `id`, `action` und `value`. WUE ist bei aufgefahrener Weiche und Stellung `0` zulässig. Wiederholtes K5 mit bereits erreichtem Zielzustand erzeugt keine Zustandsänderung.

## M105/Umstellsperre

Topic: `estw3/elemente/<id>/105`

```json
{"id":123,"action":105,"value":0}
```

| `value` | Bedeutung |
| --- | --- |
| `0` | Umstellsperre ist entsperrt |
| `1` | Umstellsperre ist gesperrt |

M105 wird nur bei tatsächlichem booleschem Übergang erzeugt.

## AWU-Folgeregel

Eine gesetzte Umstellsperre blockiert AWU. K5/WUE darf sie jedoch im Auffahrzustand auf `0` setzen. Danach kann AWU nur bei unbesetzter Weiche, Motor aus und Verschluss `0` die Auffahrzustandsaufhebung auslösen und die Weiche nach Bedienung AWU gerichtet in die Endlage rechts (`Stellung=1`) bringen. M105 `0` ist separat von M102 `0` und M101 `1`.

## Retain, Fehler und Lebensdauer

M105 wird als letzter Zustand retained und neuen Abonnenten geliefert, aber nicht periodisch wiederholt. Retained K5, eingehende M105, falsche Topics/IDs/Typen, Wert außerhalb `0/1`, K6+ und QoS-1-DUP werden ohne Sperränderung abgewiesen. PUBACK bestätigt Aufnahme, nicht Ausführung. Reset/Simulationsende verwerfen Kommandos; Simulationsende verwirft M105-Retain.
