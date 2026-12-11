# MQTT-Signaltelegramme: Umstellungsvertrag

Dieser Vertrag konkretisiert FR-001 bis FR-007 der [Spezifikation](../spec.md) für die bestehende Signalzustandsausgabe. Maßgebliche Fachquellen sind [Telegrammformat](../../../.agents/telegramme.md#datenaustauschformat), [Aktionstabelle](../../../.agents/telegramme.md#aktionen), [Topics](../../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände) sowie [MQTT-Betriebsregeln](../../../.agents/MQTT.md#telegrammvertrag). Das Dokument ersetzt diese Quellen nicht und ist kein Implementierungsnachweis.

## Transport und Richtung

estw3 ist Zustandsquelle, angebundene Panels abonnieren. MQTT 3.1.1, Clean Session, bestehende IPv4-Bindung und Port 1883 bleiben erhalten. QoS 0/1 gemäß Abonnement; QoS 2 wird weiterhin auf QoS 1 heruntergestuft. Das Feature führt keinen Empfang fremder PUBLISH-Nachrichten ein.

## Topic und Nutzlast

| Signalwert | Topic | JSON-Nutzlast für Element 123 |
| --- | --- | --- |
| HSV = 6 | `estw3/signale/123/20` | `{"id":123,"action":20,"value":6}` |
| VSV = 10 | `estw3/signale/123/21` | `{"id":123,"action":21,"value":10}` |
| HSV = -3 | `estw3/signale/123/20` | `{"id":123,"action":20,"value":-3}` |
| VSV = 0 | `estw3/signale/123/21` | `{"id":123,"action":21,"value":0}` |

Topicform: `estw3/signale/<id>/<action>`. Beide Segmente entsprechen dezimal den numerischen JSON-Feldern. Nutzlast ist ein UTF-8-JSON-Objekt mit genau `id`, `action` und für beide Signal-Actions zwingend `value`; Feldreihenfolge und Leerraum sind nicht fachlich relevant. `V` aus der Aktionstabelle steht für den tatsächlichen ganzzahligen Wert. Keine Umrechnung in km/h.

Allgemeine Formatregel: Bei einer parameterlosen Aktion entfällt `value` vollständig. Beispielsweise beschreibt `{"id":123,"action":0}` die parameterlose Form gemäß Tabelle. Dieses Strukturbeispiel führt keinen GetStatus-Sender, kein GetStatus-Topic und keinen Befehlsempfang ein.

## Abonnements

| Auswahl | Filter |
| --- | --- |
| Alle Signalzustände | `estw3/signale/+/+` |
| Beide Zustände des Elements 123 | `estw3/signale/123/+` |
| Nur HSV des Elements 123 | `estw3/signale/123/20` |
| Nur VSV des Elements 123 | `estw3/signale/123/21` |

Der bisherige Filter `estw3/signale/+` erfasst die neue zusätzliche Ebene nicht. Empfänger müssen Filter und Nutzlastauswertung anpassen. Auf `estw3/signale/<id>` erfolgt keine parallele Anwendungsausgabe; die Nutzlast `element_id/hsv/vsv` entfällt vollständig. Ein unspezifischer Filter `estw3/#` funktioniert weiterhin entsprechend den bestehenden Wildcardregeln.

## Ausgabeanlässe und Lebenszyklus

1. Anfangszustand jedes Signals: zwei Nachrichten, auch für HSV/VSV 0/0.
2. Tatsächliche Änderung nur eines Werts: nur dessen Action als Änderungsausgabe.
3. Gemeinsame Änderung beider Werte durch Halt oder Reset: je eine Nachricht für die endgültige HSV und VSV.
4. Keine tatsächliche Änderung oder fachlich abgewiesene Anforderung: keine zusätzliche Änderungsausgabe.
5. Neuabonnement: pro passendem Topic letzter bereits gespeicherter Zustand mit RETAIN=1, ohne auf den nächsten Wiederholungszyklus zu warten.
6. Alle fünf Sekunden: alle gespeicherten Zustände werden wiederholt, auch unveränderte; beide Topics bleiben erhalten. Laufende Zustellungen haben RETAIN=0.
7. QoS-1-Nachrichten werden eigenständig bestätigt; fehlendes PUBACK löst nach bestehendem Fünf-Sekunden-Intervall DUP mit gleicher Paket-ID aus.
8. Brokerende: gespeicherte Zustände und Verbindungen werden verworfen. Nach neuem Simulationsstart werden aktuelle Anfangszustände neu aufgebaut.

Kein Anspruch auf atomaren Empfang des HSV-/VSV-Paars. Empfänger ordnen Nachrichten über Element-ID und Action zu und aktualisieren diese Zustände unabhängig. Normale Wiederholung und QoS-1-DUP sind zulässige erneute Zustellungen und keine zusätzlichen fachlichen Änderungen.

## Fehlergrenzen

Anwendungsqueue und Clientpuffer behalten die Grenzen aus [MQTT.md](../../../.agents/MQTT.md#grenzen-und-prüfung). Ein vollständiges neues Zustandspaar benötigt zwei Queueplätze und zwei QoS-1-Paket-IDs je entsprechendem Abonnenten. Bei voller Anwendungsqueue wird eine neue Ausgabegruppe vollständig abgewiesen; keine verdeckte Teilaufnahme. Die bestehende Simulationsdiagnose meldet den Fehler. Ein abgewiesener Zustand ist nicht als erfolgreich versendet oder gespeichert zu betrachten.

Zu langsame Clients werden weiterhin nach bestehenden Grenzen getrennt und können nach Wiederverbindung die zuletzt gespeicherten Zustände erneut abonnieren. Das ist keine neue Lastgarantie oder automatische Reparatur nie angenommener Zustandsänderungen. Eingehende Steuertelegramme, Authentifizierungserweiterungen und andere Programme werden durch dieses Feature nicht implementiert.

## Vertragsnachweis

Automatisierte Prüfung über das bestehende Testtarget nach Benutzer-Build: Werte und Topicsegmente prüfen, Anfangszustände und Änderungspfade zählen, zwei Signale unabhängig neu abonnieren, Teilfilter prüfen, beide Werte periodisch empfangen und jeweils PUBACK senden. Die detaillierte Ausführung steht in [quickstart.md](../quickstart.md).
