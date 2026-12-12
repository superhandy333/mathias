# MQTT-Vertrag: K3, K4 und M102

Stand: 2026-12-12. Vertrag zu [spec.md](../spec.md).

## Gemeinsame Regeln

MQTT 3.1.1, eingebetteter Broker, bestehende anonyme Kommando-Clientgruppe und QoS 0/1. K3/K4 sind nur für vorhandene Weichen der aktiven Simulation gültig. Topic-ID, JSON-ID und Action müssen jeweils übereinstimmen. Retained Kommandos werden abgewiesen; eingehende M101/M102 sind keine Befehle.

## K3/AUFF

Topic: `estw3/elemente/<id>/3`

```json
{"id":123,"action":3}
```

Genau `id` und `action`; kein `value`, keine zusätzlichen Felder. Wirksame Ausführung entspricht lokaler AUFF-Bedienung.

## K4/AWU

Topic: `estw3/elemente/<id>/4`

```json
{"id":123,"action":4}
```

Genau `id` und `action`; kein `value`, keine zusätzlichen Felder. AWU ist nur wirksam, wenn die Weiche aufgefahren ist, der Motor steht und kein Verschluss, Besetztzustand oder Umstellsperre vorliegt. Danach gilt die vorhandene WU-Regel.

## M102/Aufgefahren

Topic: `estw3/elemente/<id>/102`

```json
{"id":123,"action":102,"value":1}
```

| `value` | Bedeutung |
| --- | --- |
| `0` | Weiche ist nicht mehr aufgefahren |
| `1` | Weiche ist aufgefahren |

M102 wird nur bei tatsächlichem Auffahrzustandswechsel erzeugt. Wiederholtes K3 im Zustand `1` erzeugt keine neue M102. K4 erzeugt bei erfolgreicher Aufhebung M102 `0`; die spätere tatsächliche Endlage bleibt M101.

## Reihenfolge und idempotentes Verhalten

- K3 aus Endlage: M102 `1` und M101 `0` nur bei den jeweiligen tatsächlichen Zustandswechseln.
- K4 von aufgefahren: M102 `0`; anschließend vorhandener WU-Ablauf; M101 erst bei Endlage.
- Reset von aufgefahren: M102 `0` und nur bei Stellungsänderung zusätzlich M101.
- K4 auf nicht aufgefahrener oder gesperrter Weiche: Ablehnung, keine M102/M101 allein aus dem Kommando.
- Gleiches QoS-1-DUP: keine erneute Kommandowirkung; neues Paket kann wirksam sein.

## Retain und Wiederholung

M102 wird mit Retain als letzter Zustand gespeichert und bei passendem neuen Abonnement geliefert. Es gibt keine Anfangsmeldung ohne Änderung. Unveränderte M102 wird nicht in der Fünf-Sekunden-Schleife wiederholt. M100 und Signalzustände behalten ihr bisheriges Wiederholungsverhalten.

## Fehler und Lebensdauer

Ungültige JSON-Typen, zusätzliche Felder, vorhandenes `value`, falsche Topic-/Nutzlastidentität, fremde ID/Typ, retained K3/K4, K5+ und eingehende M101/M102 werden ohne Modelländerung abgewiesen und diagnostiziert. QoS-1 PUBACK bestätigt Aufnahme, nicht Ausführung. Reset und Simulationsende verwerfen ausstehende Kommandos; Simulationsende verwirft Retain-Zustände.
