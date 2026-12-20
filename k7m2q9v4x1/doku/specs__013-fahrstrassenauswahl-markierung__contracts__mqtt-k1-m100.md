# MQTT-Vertrag: K1/M100 für Fahrstraßenauswahl

Bezug: [spec.md](../spec.md), [Datenmodell](../data-model.md), [research.md](../research.md). Dieser Vertrag konkretisiert den geänderten Bedeutungsumfang von [telegramme.md](../../../.agents/telegramme.md#kommandos-und-meldungen); die Bestandsregeln für MQTT-Betrieb bleiben maßgeblich.

## Topic und Nutzlast

| Richtung | Topic | Nutzlastbeispiel | Bedeutung |
| --- | --- | --- | --- |
| Client → estw3 | `estw3/elemente/123/1` | `{"id":123,"action":1,"value":1}` | Element 123 zur Fahrstraßenauswahl hinzufügen/gesetzt lassen |
| Client → estw3 | `estw3/elemente/123/1` | `{"id":123,"action":1,"value":0}` | Element 123 aus der Fahrstraßenauswahl entfernen/entfernt lassen |
| estw3 → Client | `estw3/elemente/123/100` | `{"id":123,"action":100,"value":1}` | Element 123 ist tatsächlich für eine Fahrstraße ausgewählt |
| estw3 → Client | `estw3/elemente/123/100` | `{"id":123,"action":100,"value":0}` | Element 123 ist nicht für eine Fahrstraße ausgewählt |

K1 und M100 gelten nur für vorhandene Signale und Blindziele der aktiven Simulation. Topic-ID und `id`, Topic-Action und `action` müssen übereinstimmen. Die Nutzlast enthält genau `id`, `action` und `value`.

## K1-Eingangsvertrag

- MQTT 3.1.1, QoS 0 oder 1, RETAIN=0.
- `action=1`, `value` ausschließlich JSON-Ganzzahl 0 oder 1.
- K1 ist ein gerichteter Zielzustand, keine Negation.
- Unbekannte IDs behalten den bisherigen fachlichen M999-Fall `value=1`.
- Bekannte Gleis-, Weiche-, Auflöseelement-, Test- oder sonstige Nicht-Auswahltypen bleiben unverändert und erhalten M999 `value=2`.
- Signale dürfen in der Auswahl sowohl Start- als auch Zielkandidat sein; die konkrete Rolle wird aus projektierter Fahrstraße bestimmt.
- Blindziele dürfen nur Zielkandidat sein.
- Eine neue `value=1`-Auswahl folgt der bestehenden Zwei-Element-Regel. Bei bereits zwei anderen IDs werden beide entfernt, und die neue ID wird einzige Auswahl.
- `value=0` bei nicht ausgewählter ID und `value=1` bei bereits ausgewählter ID sind idempotent.
- K1 ändert allgemeine Markierungen nicht und löst keine Fahrstraße selbstständig aus.

## Typfehler als M999

Vorhandener, aber für K1 unzulässiger Elementtyp:

```text
estw3/antworten/456/999
```

```json
{"id":456,"action":999,"value":2,"command_action":1}
```

Unbekannte Element-ID bleibt:

```json
{"id":999,"action":999,"value":1,"command_action":1}
```

M999-Fälle sind nicht retained. QoS 1 bestätigt das formal gültige PUBLISH transportseitig; die fachliche Ablehnung geschieht separat. Parserfehler, falsche oder zusätzliche Felder, falsche Action, ungültige Werte, retained K1 und nicht freigegebene Actions werden weiterhin nach den bestehenden Protokollregeln behandelt und nicht als `value=2` beantwortet.

## M100-Zustandsvertrag

| Eigenschaft | Festlegung |
| --- | --- |
| Topic | `estw3/elemente/<id>/100` |
| Action | 100 |
| Wert | 0 oder 1 aus tatsächlicher Fahrstraßenauswahl |
| Anfang | M100=0 je vorhandenem Signal/Blindziel |
| Änderung | Eine Meldung je tatsächlichem Auswahlübergang |
| Idempotenz | Kein zusätzlicher M100-Wechsel bei unverändertem Zielzustand |
| Retain | Letzter Zustand pro Element-Topic bleibt in der Simulation gespeichert |
| Wiederholung | Bestehender Fünf-Sekunden-Zyklus; periodische Wiederholung ist kein neuer Zustandswechsel |
| Abonnement | `estw3/elemente/+/100` |

Lokale Auswahl, K1, drittes Element, Abwählen, Abbrechen, Verarbeiten und Reset erzeugen M100 nur für tatsächlich geänderte Auswahlzustände. Eine Änderung der allgemeinen Editor- oder Rollendarstellung erzeugt kein M100.

## Reihenfolge und Drittauswahl

Gegeben Auswahl `[A, B]` und K1/lokaler Auswahl `C=1`:

1. Auswahl wird auf leer zurückgesetzt.
2. M100(A,0) und M100(B,0) werden für die tatsächlichen Übergänge angeboten.
3. C wird ausgewählt.
4. M100(C,1) wird angeboten.
5. Der Verarbeiten-Button ist bis zur zweiten Auswahl deaktiviert.

Die konkrete Reihenfolge der beiden Entfernungen folgt der bestehenden geordneten Auswahl. Fachlich maßgeblich sind die drei tatsächlichen Endzustände; M100-Consumer dürfen sich nicht auf die grafische Reihenfolge verlassen.

## Duplikate, Queue und Sitzung

- Eingangszustellung, QoS-1-PUBACK und DUP-Erkennung bleiben unverändert.
- K1-DUP mit bereits angenommener Paket-ID führt zu PUBACK und nicht zu einer zweiten Auswahloperation.
- Ein Nicht-DUP mit derselben Paket-ID ist ein neuer Auftrag.
- Maximal 64 Ereignisse pro UI-Tick und 4096 Eingangs-/Antwortereignisse bleiben bestehen.
- Netzwerkthread ändert weder Auswahl noch CAD; UI/Simulation bleibt die einzige Ausführungsstelle.
- Reset verwirft alte Ereignisse über die bestehende Generation und meldet tatsächliche 1→0-Auswahlwechsel.
- Simulationsende verwirft ausstehende K1, Antworten und M100-Sitzungszustände.

## Sichtbare Darstellung

M100 spiegelt ausschließlich den Rahmenzustand eines Signals oder Blindziels. Der Rahmen ist ungefüllt und umschließt bei Signal beziehungsweise Blindziel Symbol und horizontalen Gleisbereich. Er ist von allgemeinen Editor-/Rollenkreisen getrennt. Die anfängliche Farbe ist vorläufig Magenta und fachlich noch nicht festgelegt; spätere Farbänderung darf die K1-/M100-Semantik nicht verändern.

## Prüfzuordnung

| Vertragsteil | Nachweis |
| --- | --- |
| K1 0/1 an Signal/Blindziel | Parser-/Broker-/Auswahltests einschließlich idempotenter Zielzustände |
| Falscher vorhandener Typ | M999(value=2), keine Wirkung, PUBACK und offene Verbindung |
| Unbekannte ID | Bestehender M999(value=1)-Pfad |
| M100 aus lokaler Auswahl und K1 | Tatsächliche Übergänge, Retain, Late Subscribe, Reset |
| Unabhängigkeit der Markierungen | `mqtt_markierung` und bestehende Editor-/Fahrstraßen-Tests |
| Darstellung | CAD-Primitive sowie manuelle Zoom-/Dreh-/Spiegelungsprüfung |
