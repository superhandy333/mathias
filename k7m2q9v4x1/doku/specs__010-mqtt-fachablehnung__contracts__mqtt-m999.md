# MQTT-Vertrag: M999 bei unbekannter Element-ID

**Datum**: 2026-12-13 | **Status**: Implementiert und automatisiert geprüft; externe Panel-/UI-Abnahme offen. Siehe [Prüfstand](../quickstart.md#abschließender-prüfstand-2026-12-13).

Maßgeblich für diese Erweiterung ist [spec.md](../spec.md), insbesondere FR-001–010 und BEST-001–006. Das bestehende [Telegrammformat](../../../.agents/telegramme.md#datenaustauschformat) und die [MQTT-Grenzen](../../../.agents/MQTT.md#grenzen-und-prüfung) bleiben Grundlage. Die neue M999-Action und das Zusatzfeld konkretisieren die ausdrücklich geklärte Ausnahme.

## Eingehender Auslöser

Unveränderte Kommandotopics `estw3/elemente/<id>/<action>` für freigegebene K1–K8/K13. Bestehende Flags-, Feld-, Werte-, Größen- und Freigabeprüfungen müssen erfolgreich sein. Die ID ist im aktiven Projekt unbekannt, also in keiner der freigegebenen ID-Mengen vorhanden. Nur dieser Fall erzeugt M999 mit Fehlerwert 1. Bekannte IDs mit falschem Elementtyp, ungültiges JSON, Retain, unerlaubte Actions oder Größenverstöße folgen weiter ihren bestehenden Abweisungen.

Beispiel für eine in der Prüfsimulation unbekannte ID 999:

```text
Topic: estw3/elemente/999/2
QoS: 1
RETAIN: 0
Paket-ID: 7
```

```json
{"id":999,"action":2,"value":1}
```

Der Broker sendet PUBACK mit Paket-ID 7, hält die Verbindung offen und erzeugt keine Elementwirkung. QoS 0 erhält kein PUBACK. Die Antwortaufnahme und deren spätere Zustellung bestimmen den schon erreichten Transportannahmestatus nicht.

## Ausgehende Antwort

```text
Topic: estw3/antworten/<id>/999
Abonnement für alle Antworten: estw3/antworten/+/999
Abonnement für ID 999: estw3/antworten/999/999
RETAIN: 0
```

```json
{"id":999,"action":999,"value":1,"command_action":2}
```

| Feld | Verpflichtender Inhalt |
| --- | --- |
| `id` | Ursprüngliche numerische Ziel-ID, identisch zum Topicsegment. Bestehender gültiger `int`-Wertebereich ohne 0. |
| `action` | Ganzzahl 999, identisch zum letzten Topicsegment. |
| `value` | Ganzzahl 1: unbekannte Element-ID. |
| `command_action` | Ursprüngliche Drahtaktion 1–8 oder 13. |

Das Objekt enthält genau diese vier Felder. Ihre Reihenfolge und JSON-Whitespace sind nicht Bestandteil des Vertrags. Es gibt keinen freien Fehlertext, keinen ursprünglichen `value` und keine MQTT-Paket-ID in der Nutzlast. M999 ist ausschließlich eine ausgehende Meldung. Weder ein PUBLISH auf dem Antworttopic noch M999 auf einem Elementtopic wird als Kommando freigegeben oder mit einer weiteren M999 beantwortet.

## Zustellung und Duplikate

- Antworten werden an alle zum Zustellzeitpunkt passenden aktuellen Abonnenten verteilt. Der Sender muss selbst abonnieren, wenn er Antworten empfangen will. Es gibt keine implizite private Rückverbindung zum Sender.
- QoS richtet sich wie bisher nach dem passenden Abonnement: 0 oder 1, angefordertes QoS 2 wird auf 1 reduziert. Ein QoS-0-Kommando kann eine Antwort an einen QoS-1-Abonnenten auslösen.
- Ein Antwortpaket mit QoS 1 verwendet eine eigene Ausgangspaket-ID. Der Empfänger bestätigt diese mit PUBACK. Fehlende Bestätigung führt zur bestehenden Wiederholung nach fünf Sekunden mit gleicher ID und DUP; dies ist keine zweite fachliche Antwort.
- Eine bereits bestätigte eingehende QoS-1-DUP-Wiederholung erhält erneut PUBACK, erzeugt aber keine weitere Antwort oder Kommandowirkung. Ein neues Nicht-DUP mit derselben Paket-ID ist ein neues Ereignis. Deduplikation gilt innerhalb der bisherigen Clientverbindung, nicht über Clean Sessions hinweg.
- M999 wird nie retained gespeichert und nie ohne Anlass periodisch wiederholt. Ein späteres Abonnement erhält keine früheren Antworten. Ohne Abonnenten wird das Ereignis nicht nachgeliefert.
- ID und `command_action` erlauben die vereinbarte Zuordnung. Gleichartige parallel gesendete Kommandos sind damit nicht individuell unterscheidbar; ein zusätzlicher Korrelationsschlüssel gehört nicht zum Feature.

## Grenzen und Überlast

Es gelten die bestehenden Puffer-/Clientgrenzen und zusätzlich maximal 4096 private ausstehende Antwortdatensätze. Bei voller Antwortqueue wird der neue Datensatz verworfen und über den begrenzten Diagnoseweg beziehungsweise einen aggregierten Antwortüberlaufzähler sichtbar. PUBACK und Annahmemerkung bleiben erhalten, die Antwortqueue-Störung allein trennt keine Verbindung. Es gibt keine Garantie einer Antwortzustellung bei Überlast, ohne Abonnement, nach Sitzungsende oder bei tatsächlichem Verbindungsverlust. Die Forderung genau einer Antwort gilt für die normale Erzeugung je neu angenommenem unbekannte-ID-Kommando; MQTT-Wiederholung und Ressourcenverwerfung werden davon getrennt bewertet.

Ausgangspuffer- und Inflight-Überschreitungen langsamer Empfänger bleiben bestehende Transportgrenzen. Sie werden nicht in einen unbekannte-ID-Fehler umgedeutet.

## Sitzungsende

Reset und Stop invalidieren die Generation und verwerfen noch nicht an Clientpuffer übergebene Antworten. Die Prüfung einschließlich Pufferübergabe wird mit Reset/Stop serialisiert. Bereits begonnene MQTT-Zustellung kann ein Reset nicht zurückholen. Beim tatsächlichen Simulationsende wird der Broker zerstört; ausstehende Kommandos, Antworten, Verbindungen und Inflight-Nachrichten werden nicht in die neue Simulation übernommen.

## Prüfzuordnung

| Vertrag | Anforderungen | Nachweis |
| --- | --- | --- |
| Transportbestätigung und Folgekommunikation | FR-001–004, BEST-003/005 | QoS 0/1, exakte PUBACK-ID, PING und gültiges Folgekommando. |
| Vier-Feld-Antwort und Action-Abbildung | FR-005–007, BEST-001/002 | Alle neun freigegebenen Actions einschließlich K13. |
| Eingangsdeduplikation | FR-008, BEST-003 | DUP und Nicht-DUP mit wiederverwendeter Paket-ID. |
| Bestehende Negativfälle | FR-009, BEST-006 | Fehlerklassenmatrix ohne M999-Schleife. |
| Ereignis-/Queue-/Sitzungsgrenzen | FR-010, BEST-004 | Queuehelfer, Late Subscribe, Wiederholung, Reset/Stop/Restart. |
