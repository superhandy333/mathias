# Datenmodell: Elementmarkierungen

Bezug: [spec.md](spec.md), [research.md](research.md), [Originalvertrag](../../.agents/telegramme.md#kommandos-und-meldungen). Ausschließlich flüchtige Laufzeitdaten; `structs.h`, Projektdateien und Datenbankschemata bleiben unverändert.

## MarkingCommand

Validierter interner Empfangsdatensatz; nur die ersten drei Felder stammen aus dem JSON. Kein Pointer auf Form, CAD oder Simulationsmodell.

| Feld | Typ | Kanonische Einschränkung |
| --- | --- | --- |
| `id` | `int` | Vorhandene ID der aktiven Simulation, ungleich 0; keine zusätzliche Positivitätsforderung. Muss der kanonischen dezimalen Topic-ID entsprechen. |
| `action` | `int` | Genau 1. |
| `value` | `int` | Genau 0 oder 1; verpflichtend. Keine Negation und kein fehlender Parameter. |
| `generation` | `std::uint64_t` | Vom Broker bei erfolgreicher Aufnahme gesetzte Empfangsgeneration; UI verarbeitet nur die aktuelle Generation. Nicht aus dem JSON übernehmen. |

Die Reihenfolge der Befehle ist die FIFO-Aufnahmereihenfolge im Broker, auch zwischen verschiedenen Clients. Mehrere Befehle für ein Element werden in dieser Reihenfolge angewandt. Gleicher Zielzustand ist idempotent und erzeugt keine zusätzliche Änderungsausgabe.

## ElementMarking

Gemeinsamer Zustand in `LupeElement`; die lokale Auswahl bleibt das vorhandene Feld `marked` mit unveränderten `GetMarked`/`SetMarked`-Methoden.

| Feld | Typ | Kanonische Einschränkung |
| --- | --- | --- |
| `elementId` | `int` | Referenz auf bestehende Element-ID; keine neue Identität oder Umnummerierung. |
| `mqttMarked` | `bool` | Anfang false; ausschließlich Action 1 oder Simulationsreset ändern diesen Zustand. Lokale Auswahländerung, Abbrechen, Verarbeiten und Elementkontextmenü ändern ihn nicht. |

Die additive Methode `setMqttMarked(bool)` liefert zurück, ob eine echte Änderung erfolgte; GUI-Aufrufe ausschließlich im Fensterthread. `getMqttMarked()` liefert den tatsächlichen MQTT-Zustand, nicht die Auswahlmarkierung. Für MQTT sind ausschließlich vorhandene Signale und Blindziele zugelassen.

| Lokale Auswahl | MQTT-Markierung | Darstellung / Action 2 |
| --- | --- | --- |
| false | false | Kein Auswahlkreis, kein MQTT-Rahmen; value 0 |
| true | false | Bestehender grüner Auswahlkreis; value 0 |
| false | true | Eigenständiger MQTT-Rahmen; value 1 |
| true | true | Beide Marker gleichzeitig erkennbar; value 1 |

Entwurfsdarstellung: ungefüllter magentafarbener Rahmen innerhalb des Elementfelds, eigener Marker-Node. Nach Abschluss der typabhängigen Symbolinitialisierung anlegen und Transformation/Sichtbarkeit des Elements übernehmen. Der Marker darf keine zusätzliche Bedienaktion oder Änderung der bestehenden Hit-/Tag-Zuordnung verursachen.

## MarkingReport

Nutzt das vorhandene Telegramm-Wertmodell aus `mqtttelegram.h` und dessen JSON-Serialisierung; kein neues Nachrichtenformat.

| Feld | Typ | Kanonische Einschränkung |
| --- | --- | --- |
| `id` | `int` | ID des tatsächlich vorhandenen und gemeldeten Elements. |
| `action` | `int` | Genau 2. |
| `value` | `int` | Immer vorhanden, genau 0 oder 1, aus dem tatsächlichen `ElementMarking.mqttMarked` abgeleitet. |

Ein Anfangsbericht mit 0 je vorhandenem Signal und Blindziel; anschließend genau eine Änderungsausgabe pro wirksamer Änderung im Normalbetrieb. Bloße Auswahländerung und unveränderte Kommandos erzeugen keine Änderungsausgabe. Der Broker speichert den letzten Bericht topicweise und wiederholt ihn alle fünf Sekunden. Vorhandene Signalberichte 20/21 behalten Format, Topics und Verhalten.

## IncomingEvent

Wertdatensatz für die gemeinsame begrenzte Eingangsfifo; kein beliebiger JSON-/Nutzlasttext wird gespeichert.

| Feld | Typ | Kanonische Einschränkung |
| --- | --- | --- |
| `kind` | Enum `Command` oder `Rejected` | Nur Command kann einen Zustand ändern; Rejected wird ausschließlich diagnostiziert. |
| `generation` | `std::uint64_t` | Generation bei Aufnahme; ältere Kommandos nach Reset/Ende nicht ausführen. |
| `command` | `std::optional<MarkingCommand>` | Genau bei Command vorhanden. |
| `reason` | Begrenzter Fehlercode | Bei Rejected vorhanden; feste anwendungsseitige Diagnose ohne Übernahme unbeschränkter Clienttexte. |
| `elementId` | `std::optional<int>` | Bei Diagnose soweit auswertbar; nicht als gültige Ziel-ID interpretieren. |

## ReceiveState

Broker-Pimpl verwaltet diese Daten unter demselben Eingangsmutex; Zugriff des UI-Threads ausschließlich über additive Abhol-/Sperrfunktionen.

| Feld | Typ | Kanonische Einschränkung |
| --- | --- | --- |
| `enabled` | `bool` | Anfang false; erst nach vollständiger UI-/Elementinitialisierung true; bei bestätigtem Schließen false. |
| `elementIds` | `std::set<int>` | Kopie der IDs aller vorhandenen Signale und Blindziele; innerhalb einer geöffneten Simulation unverändert. Kein Zugriff des Workers auf UI-Elemente. |
| `generation` | `std::uint64_t` | Beginnt beim neuen Broker bei 1; bestätigter Reset erhöht die Generation und verwirft davor aufgenommene Kommandos. |
| `events` | `std::deque<IncomingEvent>` | Höchstens 4096 Einträge, FIFO. Voll bedeutet keine Aufnahme und keine positive QoS-1-Bestätigung des Kommandos. |
| `overflowRejected` | `std::uint64_t` | Sättigender Zähler für bei voller FIFO abgewiesene Ereignisse; liefert bei nächster Abholung eine zusammengefasste Diagnose, keine zweite unbeschränkte Queue. |

Eine Abholung liefert höchstens 64 Ereignisse und die aktuelle Generation beziehungsweise Überlaufdiagnose. Keine externen Clients ändern diese Verwaltungsfelder über JSON. Die vorhandene Ausgangsqueue und deren 4096-Grenze sind davon getrennt und werden nicht erhöht.

## ClientReceipt

Ausschließlich im Netzwerkthread und je verbundener Clientinstanz, unabhängig von der vorhandenen ausgehenden QoS-1-Inflight-Map.

| Feld | Typ | Kanonische Einschränkung |
| --- | --- | --- |
| `acceptedPacketIds` | `std::bitset<65536>` | Anfang leer; Bit 0 unbenutzt. Nach angenommener QoS-1-Nachricht die ID markieren. DUP=1 und bereits markierte ID: erneut PUBACK, keine zweite Aufnahme. DUP=0: neuer Auftrag, auch bei wiederverwendeter ID. |

Ungültige beziehungsweise nicht aufgenommene Kommandos markieren keine ID. Der Verlauf bleibt bei Reset derselben Verbindung erhalten und wird bei Verbindungsende vollständig verworfen. Ein neuer Client/eine neue Verbindung hat eine neue Historie; keine globale Identität anhand der frei gewählten Client-ID ableiten. QoS 0 hat weder Paket-ID noch PUBACK.

## UiDispatch

| Feld | Typ | Kanonische Einschränkung |
| --- | --- | --- |
| `ready` | `bool` | Erst nach vollständigem Element-/Markeraufbau true. |
| `paused` | `bool` | Während Reset-/Schließbestätigung oder bewusster UI-Sperre keine Kommandos anwenden. |
| `processing` | `bool` | Reentranzwache; verschachtelte Timeraufrufe wenden keinen zweiten Batch an. |
| `pendingReports` | Menge vorhandener Element-IDs | Nur nach fehlgeschlagener Ausgabeaufnahme vormerken; maximal ein aktueller Wiederholungsbedarf je vorhandenem Element. Beim Neuversuch den tatsächlichen Zustand lesen, keinen veralteten Nutzlastwert aufbewahren. |

Eigener UI-`WindowTimer` mit 50 ms Intervall, höchstens 64 Eingangsereignisse je Tick. Dies ist ein technischer Verarbeitungsrahmen, keine harte Windows-Latenzgarantie bei blockiertem UI. Keine Netzwerk- oder Socketoperation im Fensterthread.

## Zustands- und Lebenszyklusregeln

- Start: Broker mit gesperrtem Empfang → Elemente und beide unabhängigen Marker bereit → Anfangsmeldungen anbieten → IDs registrieren und Empfang freigeben → UI-Timer starten.
- Kommando: Rahmen/JSON prüfen → erlaubte ID/Empfangsgeneration unter Lock prüfen → FIFO aufnehmen → gegebenenfalls PUBACK → UI-Abholung → Generation/ID prüfen → eigenen Marker ändern → bei Änderung tatsächlichen Zustand melden.
- Ablehnung: keine Elementänderung, kein Kommando-Retain und keine Weiterleitung; Diagnose in der Simulation. Bei voller Queue oder ungültigem PUBLISH Verbindung beenden; niemals Erfolg der Ausführung behaupten.
- Reset bestätigt: Verarbeitungssperre → neue Empfangsgeneration/alte wartende Kommandos verwerfen → lokale Auswahl nach Bestand löschen und MQTT-Markierungen separat auf false setzen → geänderte Zustände melden → Verarbeitung wieder freigeben. Neue nach der Grenze angenommene Kommandos dürfen danach laufen; alte QoS-1-DUPs nicht neu anwenden.
- Reset/Schließen abgelehnt: keine Generation ändern, keine Markierung löschen; normale Verarbeitung fortsetzen.
- Schließen bestätigt: Empfang sperren und Empfangs-/Simulations-/Anzeigetimer stoppen → wartende Ereignisse verwerfen → Broker stoppen/joinen → Elemente und ToolForm zerstören. Keine spätere Verarbeitung in einer neuen Simulation.
- Ressourcenfehler bei Ausgabe: Diagnose und ID des Signals oder Blindziels in `pendingReports` aufnehmen. Neuversuch bietet den aktuellen Zustand an; insbesondere Reset darf keine veralteten Einsmeldungen erneut anbieten. Kein unbegrenzter Verlauf aller fehlgeschlagenen Zwischenzustände.

## Eingabegrenzen

Kommandotopic höchstens 64 Byte, UTF-8-JSON-Nutzlast höchstens 512 Byte, genau drei eindeutige Schlüssel und ausschließlich ganzzahlige skalare Werte im C++-int-Bereich. Kein Array, kein verschachteltes Objekt, kein null/bool/String/Float. Topic-ID kanonisch dezimal, Actionsegment genau 1. Vorhandene MQTT-Paket-/Clientpuffer bleiben auf 1 MiB begrenzt; QoS 2 und RETAIN=1 auf Kommandos werden abgewiesen.
