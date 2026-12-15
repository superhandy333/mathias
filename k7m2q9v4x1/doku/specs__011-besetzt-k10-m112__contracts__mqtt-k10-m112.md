# MQTT-Vertrag: K10 „Besetzt“ und M112 „Besetzt“

**Datum**: 2026-12-14 | **Status**: Implementiert und automatisiert geprüft; externe/UI-Abnahme offen

Maßgeblich sind [Telegramme](../../../.agents/telegramme.md#belegungszustand-k10-und-m112) und [Feature 011](../spec.md). Dieser Vertrag konkretisiert die umgesetzte Erweiterung; der [Prüfstand](../quickstart.md#abschließender-prüfstand-2026-12-14) dokumentiert den Nachweis. MQTT 3.1.1, vorhandene Bindung/Portkonfiguration und anonyme Clients bleiben bestehen; kein zusätzlicher Broker.

## K10 – Zustand setzen

| Eigenschaft | Vertrag |
| --- | --- |
| Richtung | Client → estw3, ausschließlich aktive Simulation. |
| Topic | `estw3/elemente/<id>/10` |
| Nutzlast | JSON-Objekt mit genau `id`, `action`, `value` gemäß bestehendem striktem Kommandoparser. |
| ID | Vorhandener ganzzahliger Wertebereich, ungleich null; kanonisches dezimales Topicsegment, identisch zu JSON-`id`. |
| Action | JSON-Ganzzahl `10`. |
| Wert | Erforderliche JSON-Ganzzahl: `0` frei, `1` besetzt; gerichteter Zielzustand. |
| Elemente | Alle tatsächlich vorhandenen Elemente der aktiven Simulation, unabhängig vom Typ. |
| QoS | 0 oder 1 nach bestehenden Regeln; QoS 1 wird transportseitig per PUBACK bestätigt. |
| RETAIN | Muss 0 sein; retained Kommandos werden nicht gespeichert oder ausgeführt. |
| Berechtigung | Dieselben anonym verbundenen Clients wie bei bestehenden freigegebenen Kommandos; nur K10 zusätzlich öffnen. |

Beispiel auf `estw3/elemente/123/10`:

```json
{"id":123,"action":10,"value":1}
```

K10 wirkt unmittelbar auf den gemeinsamen Belegungszustand des Elements. Es wird nicht zwischen Signalhälften oder einzelnen Gleismeldern unterschieden. Fachliche Folgeprüfungen, Weichenbedingungen und Fahrstraßenüberwachung verwenden unverändert diesen Zustand.

Ein fehlendes `value`, Werte wie `-1`, `2`, `true`, `"1"`, `1.5` oder `null`, doppelte/fremde Felder, falsche Action oder Topic-/Nutzlastwiderspruch folgen der bestehenden formalen Ablehnung. Das gilt auch für nichtkanonische Topic-IDs wie `01`, zusätzliche Topicsegmente und Größenüberschreitungen. Die bestehenden Parser-/Protokollregeln bleiben maßgeblich; Fehler werden nicht in unbekannte-ID-Antworten umgedeutet.

## M112 – Tatsächlichen Zustand melden

| Eigenschaft | Vertrag |
| --- | --- |
| Richtung | estw3 → Client, ausschließlich Meldung; eingehend nicht ausführbar. |
| Topic | `estw3/elemente/<id>/112` |
| Nutzlast | `id` und `action=112`, erforderliches ganzzahliges `value=0/1`. |
| Auslöser | Jede tatsächliche Änderung, einschließlich K10, interner Frei-/Besetztmeldung, lokaler Bedienung und Reset. |
| Gleichwertiges Setzen | Keine zusätzliche Änderungsmeldung. |
| Initialisierung | Kein zusätzlicher Anfangswert allein durch Erzeugung eines freien Elements. |
| Speicherung | Letzter bereits gemeldeter Zustand pro Element und Action retained in derselben Sitzung. |
| Live-Zustellung | RETAIN=0; QoS gemäß bestehendem Abonnement, höchstens QoS 1. |
| Neues Abonnement | Letzter gespeicherter Wert mit RETAIN=1, sofern schon eine Änderung gemeldet wurde. |
| Wiederholung | Keine periodische Veröffentlichung; bestehende QoS-1-Transportwiederholung bis PUBACK bleibt erlaubt. |

Beispiel auf `estw3/elemente/123/112`:

```json
{"id":123,"action":112,"value":1}
```

Filter für alle Belegungszustände: `estw3/elemente/+/112`. Filter für ein Element: `estw3/elemente/123/112`.

Die Folge frei → besetzt → frei erzeugt live nacheinander `1`, `0`, auch innerhalb eines Anzeigezyklus. Nachfolgende Abonnenten erhalten den letzten Wert `0`. Eine Wiederholung von K10/0 erzeugt dann keine neue Änderungsausgabe. Ein Reset eines besetzten Elements erzeugt `0`; ein Reset eines freien Elements erzeugt keine M112.

## Unbekannte ID und Transportannahme

Ein formal gültiges K10 für ein nicht in der aktiven Simulation vorhandenes Ziel wird entsprechend [Feature 010](../../010-mqtt-fachablehnung/contracts/mqtt-m999.md) transportseitig angenommen. Bei QoS 1 erfolgt PUBACK mit der eingegangenen Paket-ID, bei QoS 0 kein PUBACK. Die Verbindung bleibt für Folgekommunikation offen. Es entsteht keine Elementänderung und keine M112, sondern genau eine fachliche Antwort auf `estw3/antworten/<id>/999`:

```json
{"id":987654,"action":999,"value":1,"command_action":10}
```

M999 ist weder retained noch periodisch; bestätigte Eingang-DUPs erzeugen keine zweite fachliche Antwort. Ein neues Nicht-DUP mit wiederverwendeter Paket-ID ist nach bestehenden Regeln eine neue Anforderung. Die wireseitige Action ist ausdrücklich 10, unabhängig von der Position im internen Enum.

## Lebenszyklus und Fehler

Betriebsarten-, Generation-, Größen- und Queuegrenzen entsprechen dem [Datenmodell](../data-model.md#lebensdauer-und-fehlergrenzen). Ein Reset beendet nicht die Simulation: Er invalidiert alte Kommandos und meldet anschließend tatsächliche Freisetzungen. Schließen und Neuöffnen übernimmt keine Kommandos oder gespeicherten Zustände.

Bei unterbrochener Verbindung, voller Queue oder beendetem Broker gibt es keine unbegrenzte Zustellgarantie. Aufnahme-/Versandfehler werden über den bestehenden Diagnoseweg sichtbar, ohne die tatsächliche Belegung zurückzusetzen. Bestehende Meldungsactions und deren Wiederholungsverhalten ändern sich durch K10/M112 nicht.
