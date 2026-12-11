# MQTT-Vertrag: Weichenstellung (Action 6)

Stand: 2026-12-07; Entwurf für [Feature 004](../spec.md). Maßgebliche Originalquellen: [Telegrammformat](../../../.agents/telegramme.md#datenaustauschformat), [Aktionen](../../../.agents/telegramme.md#aktionen), [Weichenstellung](../../../.agents/weiche.md#stellung). Neue Topic-/Betriebsfestlegungen konkretisieren die ausdrücklich dokumentierten Annahmen der Feature-Spezifikation.

## Richtung und Geltung

estw3 veröffentlicht ausschließlich den tatsächlichen Stellungszustand von Weichen des geöffneten Simulationsprojekts. Action 6 ist hier eine ausgehende Meldung. Dieser Vertrag führt keine eingehenden Befehle ein und verändert keine Signal- oder Markierungsactions.

MQTT 3.1.1, vorhandener eingebetteter IPv4-Server auf Port 1883; Bindung, anonyme lesende Clients und QoS-0/1-Verhalten bleiben bestehen. Edit und FS-Edit senden nichts.

## Topic und Nutzlast

Topic: `estw3/elemente/<id>/6`. `<id>` ist die kanonische Dezimaldarstellung der bestehenden Element-ID der Weiche. Kein Projektsegment, kein Anzeigename, kein zusätzliches altes Topic. Die aktive Simulation bestimmt den Projektkontext.

Filter für alle Weichenstellungsmeldungen: `estw3/elemente/+/6`. Filter für sämtliche Actions eines Elements: `estw3/elemente/123/+`.

| Feld | Typ | Bedeutung / Validierung |
| --- | --- | --- |
| `id` | JSON-Ganzzahl | Bestehende gültige Element-ID; identisch mit Topic-ID |
| `action` | JSON-Ganzzahl | Immer `6`, identisch mit letztem Topicsegment |
| `value` | JSON-Ganzzahl, erforderlich | `-1` Endlage links, `0` keine Endlage, `1` Endlage rechts |

Beispiel auf `estw3/elemente/123/6`:

```json
{"id":123,"action":6,"value":0}
```

Kein Zungenwinkel, keine Sollstellung, kein Motorlauf und kein Zeitstempel im Telegramm. Fehlendes `value`, Strings oder Bool-Werte entsprechen diesem Vertrag nicht. Die vorhandenen ID-Regeln werden nicht um eine neue Beschränkung auf positive Zahlen erweitert.

## Auslösebedingungen und Reihenfolge

- Eine tatsächliche Änderung erzeugt genau eine neue fachliche Meldung unter funktionsfähigen Versandbedingungen.
- Endlagenwechsel links nach rechts: `0`, dann `1`. Rückrichtung: `0`, dann `-1`.
- Jeder einzelne Motorschritt wird ausgewertet; gemeinsam nachgeholte Schritte dürfen Übergänge nicht verschlucken.
- Auffahren aus Endlage meldet `0`; Reset meldet nur bei verändertem Wert die tatsächlich erreichte Resetstellung.
- Konstruktion oder unveränderte Stellung erzeugen keine Meldung. Motorstart allein und abgewiesene Bedienung erzeugen keine Meldung.
- Keine zusätzliche Anfangsausgabe, kein GetStatus-Verhalten und keine regelmäßige Wiederholung unveränderter Weichenstellungen.

FIFO-Reihenfolge gilt für angenommene Veröffentlichungen. Unterschiedliche Topics werden nicht als atomare Gruppe zugesichert. Für dieselbe Weiche darf die FIFO nicht auf den letzten Wert verkürzt werden.

## Retain, Abonnements und QoS

Nach Verarbeitung einer angenommenen Meldung speichert der Broker deren vollständige Nutzlast auf dem Topic. Neue passende Abonnements erhalten den letzten Wert mit RETAIN=1. Laufende Änderungen werden mit RETAIN=0 ausgeliefert. Vor der ersten tatsächlichen Änderung existiert kein gespeicherter Weichenwert. Retain ist ein letzter Zustand und keine Ereignishistorie.

Ein Abonnement, das noch vor Verarbeitung der Queue eintrifft, kann die neueste Meldung als laufende Veröffentlichung erhalten. Für die Retain-Abnahme zuerst Verarbeitung durch Empfang einer laufenden Meldung nachweisen, dann mit einem anderen Client abonnieren.

QoS richtet sich wie bisher nach dem Abonnement. Bei QoS 1 können unbestätigte Nachrichten mit gleicher Paket-ID und DUP erneut eintreffen. Das ist keine neue Stellungsänderung. Die automatische Fünf-Sekunden-Zustandswiederholung gilt für diese Action-6-Topics nicht. Bestehende Signalwiederholungen bleiben erhalten.

## Fehler und Ende der Simulation

Die gemeinsame Anwendungssendequeue bleibt auf 4096 Einträge begrenzt. Fehler bei Aufnahme werden diagnostiziert; Weichenstellung, Bewegung und Schutzregeln laufen weiter. Eine abgewiesene Meldung überschreibt keinen gespeicherten Zustand. Unveränderte Stellung löst keinen späteren Neuversuch aus; eine dauerhafte Historie oder Nachlieferung verlorener Übergänge ist nicht zugesichert.

Schließen der Simulation beendet Verbindungen und verwirft gespeicherte Zustände. Erneutes Öffnen beginnt ohne alte Meldungen und ohne künstliche Anfangsausgabe. Ein nicht gestarteter Server verhindert die Simulation nicht.

## Vertragsprüfung

FR-001 bis FR-007 und BEST-001 bis BEST-006 werden durch die Szenarien in [quickstart.md](../quickstart.md) und die dort genannten gezielten Regressionen abgedeckt. Dieser Entwurf ist kein Nachweis bereits implementierten oder ausgeführten Verhaltens.
