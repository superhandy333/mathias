# MQTT-Vertrag: Weichenkommando K2 und Meldung M101

Stand: 2026-12-12. Entwurf zu [spec.md](../spec.md). Maßgebliche Quellen: [Datenaustauschformat](../../../.agents/telegramme.md#datenaustauschformat), [Aktionen](../../../.agents/telegramme.md#aktionen), [Weichenstellung](../../../.agents/weiche.md#stellung), [MQTT-Empfang](../../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs).

## Geltungsbereich

MQTT 3.1.1, vorhandener eingebetteter IPv4-Broker, anonyme Clients wie bei K1 und bestehende QoS-0/1-Regeln. Nur die geöffnete Simulation stellt K1/K2-Gültigkeitsmengen bereit. K2 gilt ausschließlich für vorhandene Weichen des aktiven Projekts.

M101 ist eine ausgehende Meldung und darf niemals als eingehendes Kommando wirken. Andere als K1 und K2 freigegebene eingehende Actions werden abgewiesen. Retained Kommandos werden nicht ausgeführt oder gespeichert.

## K2-Weichenkommando

Topic: `estw3/elemente/<id>/2`

| Feld | Typ | Validierung / Bedeutung |
| --- | --- | --- |
| `id` | JSON-Ganzzahl | Bestehende ID; identisch mit Topic-ID; Ziel muss eine Weiche der aktiven Simulation sein |
| `action` | JSON-Ganzzahl | Genau `2`; identisch mit letztem Topicsegment |
| `value` | JSON-Ganzzahl, erforderlich | `-1` WUL: links; `0` WU; `1` WUR: rechts |

Beispiel auf `estw3/elemente/123/2`:

```json
{"id":123,"action":2,"value":0}
```

Das Objekt enthält genau `id`, `action` und `value`. Doppelte Felder, Zeichenketten, Bool-Werte, Fließkommazahlen, fehlendes oder zusätzliches Feld, unkanonische ID, Topic-/Nutzlastabweichung sowie andere Werte werden abgewiesen.

### Parametersemantik

| Parameter | Ziel |
| --- | --- |
| `-1` | Endlage links unabhängig von aktueller Stellung |
| `1` | Endlage rechts unabhängig von aktueller Stellung |
| `0`, Iststellung `-1` | Endlage rechts |
| `0`, Iststellung `1` | Endlage links |
| `0`, Iststellung `0` | Endlage rechts |

Das Telegramm fordert eine Umstellung an; es bestätigt weder Motorstart noch erreichte Endlage. Fachliche Sperren und bestehende Motorregeln entscheiden über die Ausführung.

## M101-Stellungsmeldung

Topic: `estw3/elemente/<id>/101`

| Feld | Typ | Bedeutung |
| --- | --- | --- |
| `id` | JSON-Ganzzahl | ID der betroffenen Weiche; identisch mit Topic-ID |
| `action` | JSON-Ganzzahl | Immer `101`; identisch mit letztem Topicsegment |
| `value` | JSON-Ganzzahl, erforderlich | `-1` Endlage links, `0` keine Endlage, `1` Endlage rechts |

Beispiel:

```json
{"id":123,"action":101,"value":0}
```

Filter für alle Stellungsmeldungen: `estw3/elemente/+/101`.

M101 enthält keinen Zungenwinkel, keine Sollstellung, keinen Motorlauf und keine Auftragsnummer. Jede tatsächliche Zustandsänderung erzeugt genau eine fachliche Ausgabe; Zwischenbewegung mit weiterhin `0` erzeugt keine zusätzliche Meldung.

## Reihenfolge und idempotentes Verhalten

- Wechsel links nach rechts: `0`, dann `1`.
- Wechsel rechts nach links: `0`, dann `-1`.
- K2 auf bereits erreichtem Ziel und ruhendem Motor: idempotent; keine neue M101.
- Auffahren aus Endlage: einmal `0`; erneutes Auffahren ohne Wertwechsel: keine Meldung.
- Reset meldet nur eine tatsächlich geänderte Endlage; keine erfundene Zwischenstellung.
- Mehrere gültige K2-Kommandos behalten Annahmereihenfolge, können jedoch aufgrund bestehender Modellregeln unterschiedlich wirksam werden.

## Retain, Wiederholung und QoS

Nach Verarbeitung wird die letzte M101-Nutzlast pro Weichentopic gespeichert und bei neuem Abonnement mit Retain geliefert. Vor der ersten tatsächlichen Änderung existiert keine gespeicherte M101. M101-Topics werden nicht in die periodische Fünf-Sekunden-Wiederholung aufgenommen.

QoS richtet sich nach dem Abonnement. Eine QoS-1-Transportwiederholung ist keine neue Stellungsänderung. Bei eingehendem QoS-1-K2 wird ein bereits akzeptiertes Paket mit identischer Paket-ID und DUP nicht erneut angewandt; PUBACK bestätigt Aufnahme, nicht erreichte Weichenstellung.

## Fehler- und Sitzungsgrenzen

- K2 und K1 teilen eine begrenzte Kommando-FIFO von 4096 Ereignissen.
- Ungültige, unbekannte, nicht zulässige oder retained Kommandos verändern keine Weiche.
- Eine volle Aufnahme oder ein Diagnoseüberlauf kann Kommandos abweisen; die Modellmutation wird nicht teilweise ausgeführt.
- Fehler bei M101-Aufnahme werden diagnostiziert und rollen die bereits vollzogene Weichenänderung nicht zurück.
- Schließen der Simulation oder Reset verwirft ausstehende Kommandos beziehungsweise erhöht die Generation; ein neuer Lauf übernimmt keine alten Kommandos oder M101-Retainwerte.

## Kompatibilitätsgrenze

Der ältere Action-6-Vertrag für Weichenstellung wird durch M101 ersetzt. Ein paralleler Versand auf Action 6 oder ein paralleler Empfang von M101 ist nicht zulässig. K1, M100 und bestehende Signaltopics bleiben unverändert.
