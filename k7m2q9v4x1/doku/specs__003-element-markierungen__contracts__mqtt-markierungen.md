# MQTT-Vertrag: Markierungskommando und Zustandsmeldung

Bezug: [spec.md](../spec.md), [data-model.md](../data-model.md). Maßgeblich bleiben [Kommandos und Meldungen](../../../.agents/telegramme.md#kommandos-und-meldungen) sowie die ausdrücklich beschlossene Ausnahme in [MQTT.md](../../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs). Der Vertrag beschreibt die geplante Erweiterung; der aktuelle Empfangscode ist noch nicht implementiert.

## Richtung, Topics und Beispiele

| Richtung | Topic für Element 123 | Nutzlast | Bedeutung |
| --- | --- | --- | --- |
| Client → estw3 | `estw3/elemente/123/1` | `{"id":123,"action":1,"value":1}` | Eigenständige MQTT-Markierung setzen |
| Client → estw3 | `estw3/elemente/123/1` | `{"id":123,"action":1,"value":0}` | Eigenständige MQTT-Markierung entfernen |
| estw3 → Client | `estw3/elemente/123/2` | `{"id":123,"action":2,"value":1}` | MQTT-Markierung ist tatsächlich gesetzt |
| estw3 → Client | `estw3/elemente/123/2` | `{"id":123,"action":2,"value":0}` | MQTT-Markierung ist tatsächlich entfernt |

Action 1 adressiert ausschließlich vorhandene Signale und Blindziele der aktiven Simulation. Action 2 wird ausschließlich für diese beiden Elementtypen veröffentlicht. Typ und Anzeigename werden nicht im Telegramm benötigt. Die ID aus dem Topic muss der ID im JSON entsprechen; Actionsegment und JSON-Action müssen übereinstimmen. Kommandos werden nicht an Zustandsabonnenten gespiegelt; ausschließlich der tatsächliche Zustand wird als Meldung veröffentlicht.

## Eingangsvertrag

- MQTT 3.1.1, Clean Session, bestehende anonyme Verbindungen ohne neue Anmeldung oder Clientfreigabe. Diese Berechtigung gilt ausschließlich für Action 1 auf dem Kommandotopic. Keine neue TLS-, Will- oder persistente Session-Unterstützung.
- PUBLISH mit QoS 0 oder 1 und RETAIN=0. QoS 2 sowie retained Kommandos werden abgewiesen; QoS 0 mit DUP=1 wird als unzulässiger Rahmen abgewiesen. QoS-1-Paket-ID muss zwischen 1 und 65535 liegen.
- Topic höchstens 64 Byte, exakt `estw3/elemente/<id>/1` mit kanonischer dezimaler ID ungleich 0. Keine Wildcards, Pluszeichen oder führenden Nullen. Bereits gültige negative Element-IDs werden nicht allein wegen ihres Vorzeichens abgelehnt.
- UTF-8-JSON-Nutzlast höchstens 512 Byte. Genau ein flaches Objekt mit genau drei eindeutigen Feldern `id`, `action`, `value`. Feldreihenfolge und erlaubter JSON-Leerraum sind unerheblich.
- Alle drei Werte sind JSON-Ganzzahlen im C++-int-Bereich. Bool, Strings, null, Floats einschließlich 1.0, fehlende/zusätzliche/doppelte Schlüssel und verschachtelte Strukturen sind unzulässig. `action` genau 1, `value` genau 0 oder 1. Es gibt keine Negation.
- Die ID muss nach abgeschlossener Initialisierung einem vorhandenen Signal oder Blindziel der aktiven Simulation zugeordnet sein. In Edit und FS-Edit entsteht kein Empfangspfad. Empfang vor Freigabe und nach Sperrung wird abgewiesen.

## Aufnahme, Bestätigung und Ablehnung

Ein gültiges Kommando wird als Wertdatensatz mit Generation in die begrenzte Eingangsfifo aufgenommen. QoS 1 erhält erst danach PUBACK. Die Bestätigung bedeutet Aufnahme zur späteren Verarbeitung; sie ist keine Bestätigung der bereits geänderten Darstellung. Action 2 meldet den tatsächlich erreichten Zustand.

Ungültige beziehungsweise wegen voller Queue oder gesperrter Simulation nicht aufgenommene Kommandos verändern keine Elemente und erhalten kein positives PUBACK. Die Verbindung wird beendet; eine Diagnose mit Grund und soweit auswertbar Element-ID wird an die Simulation übergeben. QoS 0 hat keine positive Transportbestätigung. Keine neuen Fehlertelegramme oder Rückmeldetopics erfinden.

Die Eingangsfifo enthält höchstens 4096 Kommandos/Diagnosen. Bei voller FIFO wird zusätzlich nur ein sättigender Überlaufzähler geführt und bei nächster UI-Abholung zusammengefasst diagnostiziert. Bestehende Puffer- und Clientgrenzen bleiben erhalten. Ein bereits früher angenommener QoS-1-DUP kann auch bei voller FIFO erneut bestätigt werden, da er keine erneute Aufnahme benötigt.

## Duplikate und Reihenfolge

Je Clientverbindung wird gespeichert, welche eingehenden Paket-IDs angenommen wurden. DUP=1 mit bereits angenommener ID führt zu erneutem PUBACK, ohne einen zweiten Auftrag einzureihen. DUP=0 bezeichnet einen neuen Auftrag und darf eine frühere ID wiederverwenden. DUP=1 ohne bekannten angenommenen Vorgänger wird wie eine erste Zustellung geprüft und aufgenommen.

Die Historie bleibt während einer Verbindung auch nach Simulationsreset bestehen. Ein alter DUP darf nach Reset oder nach einem neueren Gegenkommando keinen Zustand zurückspielen. Bei Verbindungsende wird die Historie gelöscht; frei gewählte Client-IDs sind keine globale Befehlsidentität. Eine neue Verbindung darf Setzen/Entfernen wiederholen; die Operationen sind idempotent. Verbindungsübergreifende Erkennung derselben Absicht ist ohne neue Kennung nicht zugesagt.

Angenommene neue Kommandos werden in gemeinsamer FIFO-Reihenfolge verarbeitet. Ein doppeltes Setzen bei bereits gesetztem Zustand verändert nichts und erzeugt keine zusätzliche Änderungsausgabe.

## Zustandsmeldungen

| Eigenschaft | Festlegung |
| --- | --- |
| Topic | `estw3/elemente/<id>/2` |
| Payload | id/action/value, Action 2, value 0 oder 1 aus tatsächlichem MQTT-Zustand |
| Anfang | Ein Zustand mit 0 je tatsächlich erzeugtem Element |
| Änderung | Genau eine normale Änderungsausgabe je wirksamem MQTT-Zustandswechsel |
| Unverändert | Keine zusätzliche Änderungsausgabe |
| Retain | Letzter Zustand je Element-Topic gespeichert |
| Wiederholung | Alle fünf Sekunden auch ohne Änderung |
| Zustellqualität | QoS 0/1 nach bestehendem Abonnement; vorhandenes PUBACK-/DUP-Verhalten bleibt erhalten |
| Filter für Signale und Blindziele | `estw3/elemente/+/2` |
| Bestehende Signalwerte | Unverändert `estw3/signale/<id>/20` und `/21` |

Lokale Fahrstraßenauswahl ist kein MQTT-Markierungszustand. Ein lokal ausgewähltes, per MQTT unmarkiertes Signal meldet 0. Abbrechen, Verarbeiten, Kontextmenü und Auflöseelement-Linksklick ändern die MQTT-Markierung nicht. Beide sichtbaren Marker bleiben bei gleichzeitiger Aktivität unterscheidbar.

Ausgabefehler werden diagnostiziert. Ein begrenzter, an IDs vorhandener Signale und Blindziele gebundener Neuversuch bietet später den aktuellen Istzustand an; kein erfolgreicher Versand jedes Zwischenzustands unter Ressourcenerschöpfung wird behauptet. Insbesondere dürfen nach Reset keine veralteten Einsmeldungen erneut angeboten werden.

## Reset, Dialoge und Ende

Während Reset-/Schließbestätigungen keine Kommandos anwenden. Bei „Nein“ ohne Zustands-/Generationsänderung weiterarbeiten. Bei bestätigtem Reset werden vor der Resetgrenze angenommene, noch nicht ausgeführte Kommandos verworfen, MQTT-Marker entfernt und tatsächliche 1→0-Wechsel gemeldet. Die Grenze ist die brokerseitige Erhöhung der Empfangsgeneration; danach angenommene neue Kommandos dürfen nach Freigabe wirken.

Bei bestätigtem Schließen wird die Annahme gesperrt, die UI-Abholung beendet und der Broker vor Zerstörung der Elemente gestoppt. Neue Simulationen erhalten neue Zustände, Verbindungen und Empfangshistorien. Es werden keine Markierungen persistiert.

## Additive projektinterne Schnittstellen

Geplante Erweiterungen; bestehende Konstruktoren, `publish` und `publishSignal` bleiben erhalten. Benennung und Zuständigkeit sind Teil des Entwurfs, keine veröffentlichte externe Bibliotheks-API.

| Komponente / Operation | Vertrag |
| --- | --- |
| `MqttBroker::enableMarkingCommands(ids)` | UI übergibt die Kopie der tatsächlich initialisierten IDs; aktiviert Aufnahme und liefert aktuelle Generation zurück. |
| `MqttBroker::takeMarkingEvents(maxCount)` | Liefert höchstens 64 FIFO-Ereignisse, aktuelle Generation und begrenzte Überlaufdiagnose; kein UI-Callback im Worker. |
| `MqttBroker::resetMarkingCommands()` | Erhöht unter Lock die Generation, verwirft wartende alte Kommandos und liefert neue Generation; bestehende Empfangs-Paket-ID-Historien nicht löschen. |
| `MqttBroker::stopMarkingCommands()` | Sperrt Aufnahme und verwirft wartende Kommandos; anschließende Brokerzerstörung joint Worker vor UI-Freigabe. |
| `MqttBroker::publishMarking(id, marked)` | Serialisiert tatsächlichen Zustand auf /2 und nutzt vorhandene geschützte Ausgangsqueue; keine Netzwerkarbeit im Aufrufer. |
| `LupeElement::getMqttMarked()` / `setMqttMarked(bool)` | Eigener Zustand und Rahmen; Setter liefert echte Änderung zurück und berührt keine lokale Auswahl. |
| UI-Adapter in `lupeform.cpp` oder internem Dispatcher | Holt Ereignisse, prüft Generation/ID und Sperren, ändert Marker und bietet tatsächliche Zustandsmeldung an. |

Der konkrete Datentyp und sämtliche Feldgrenzen stehen in [data-model.md](../data-model.md). Die spätere Aufgabenliste muss diese Definitionen für Umsetzung und Tests referenzieren.
