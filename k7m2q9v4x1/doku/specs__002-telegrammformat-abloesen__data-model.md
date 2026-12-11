# Datenmodell des Versandentwurfs

Bezug: [Spezifikation](spec.md), [Entscheidungen](research.md), [maßgebliches Telegrammformat](../../.agents/telegramme.md#datenaustauschformat). Alle hier beschriebenen neuen Objekte sind flüchtige interne Versanddaten. Keine Tabellen-/Dateimigration und keine Änderungen an `structs.h`.

## Telegramm

Vorgesehen im internen Formatmodul `mqtttelegram.h/.cpp`; kein neuer persistenter Projektdatensatz.

| Attribut | C++-Repräsentation | Bedeutung und Regeln |
| --- | --- | --- |
| `id` | `int` | Bestehende Element-ID aus `Element::Id`; gemäß bestehender Projektvalidierung ungleich 0. Kein neuer Schlüssel und keine Umnummerierung. |
| `action` | `int` | Verbindliche numerische Aktionskennung aus [Aktionen](../../.agents/telegramme.md#aktionen). Im umgestellten Signalpfad ausschließlich 20 oder 21; diese als benannte Konstanten definieren. |
| `value` | `std::optional<int>` | Parameter als Zahl; bei vorhandenem Wert einschließlich 0 serialisieren, ohne Parameter das Feld vollständig weglassen. |

Die Formatfunktion schreibt ausschließlich `id`, `action` und gegebenenfalls `value`. Kein `element_id`, `hsv`, `vsv`, Tabellenname oder `V`-Platzhalter wird ausgegeben. Felder werden als JSON-Ganzzahlen geschrieben; `std::to_string` liefert auch für negative Werte eine eindeutige Darstellung. Keine Einheitenumrechnung oder fachliche Zustandsänderung.

Für die Signal-Topicbildung werden ID und Action desselben Telegramms verwendet. Dadurch ist `estw3/signale/<id>/<action>` mit der Nutzlast konsistent. Die Topicbildung dieses Features gilt nur für Signalzustände; für die übrigen dokumentierten Befehle werden keine Topics oder ausführbaren Empfangspfade erfunden.

## Signalzustand

| Attribut | Repräsentation | Fachquelle |
| --- | --- | --- |
| Element-ID | `int` | [Elemente](../../.agents/datenstrukturen.md#elemente); Master `structs.h`. |
| HSV | `int` | [Hauptsignalgeschwindigkeit](../../.agents/signale.md#hauptsignalgeschwindigkeit), fachlich -3 bis 16. |
| VSV | `int` | [Vorsignalgeschwindigkeit](../../.agents/signale.md#vorsignalgeschwindigkeit), fachlich 0 bis 16. |

Der vorhandene Signal-Callback liefert das vollständige tatsächliche Wertepaar. Die Versandlogik ändert weder diese Signatur noch die fachliche Zulässigkeitsprüfung. Die bestehende fehlende Range-Prüfung in `SetVSV` ist als Abweichung in [research.md](research.md#7-quellenabweichung-bei-vsv) dokumentiert; die Serialisierung führt keine stille Korrektur tatsächlicher Werte ein.

## Letzter erfolgreich eingereihter Signalzustand

Brokerintern, beispielsweise `std::map<int, SignalSnapshot>` im Pimpl; Eigentümer ist der Broker. Zugriff ausschließlich unter dem vorhandenen Queue-Mutex. Der Eintrag ist ein Vergleichsstand der Producerseite, kein Nachweis einer empfangenen Nachricht.

| Zustand vorher | Neuer Aufruf | Ausgabegruppe | Zustand nach erfolgreicher Aufnahme |
| --- | --- | --- | --- |
| Kein Eintrag | Beliebiges gültiges Paar, auch 0/0 | Action 20 und 21 | Neues Paar |
| Paar vorhanden | Unverändert | Keine Änderungsausgabe | Unverändert |
| Paar vorhanden | Nur HSV geändert | Nur Action 20 | Neues Paar |
| Paar vorhanden | Nur VSV geändert | Nur Action 21 | Neues Paar |
| Paar vorhanden | Beide geändert | Je einmal Action 20 und 21 | Neues Paar |
| Beliebiger Zustand | Queue voll, Broker beendet oder Aufnahme schlägt fehl | Gruppe wird nicht angenommen; keine verbleibende Teilgruppe | Bisheriger Eintrag beziehungsweise weiterhin kein Eintrag |

Queueaufnahme und Fortschreiben müssen als Einheit erfolgreich sein; bei Ausnahme keine Teilergebnisse behalten. Lebensdauer endet mit dem Broker. Simulationsreset löscht diesen Vergleichsstand nicht künstlich, sondern erzeugt bei tatsächlicher Zustandsänderung neue Werte über den vorhandenen Callback. Ein neuer Broker startet ohne Vergleichseinträge und nimmt deshalb wieder beide Anfangswerte an.

## Ausstehende Ausgabegruppe

Temporär null bis zwei vorbereitete MQTT-Bodies pro `publishSignal`-Aufruf. Die 4096-Grenze zählt einzelne Nachrichten, keine Paare. Platzprüfung, Einreihung und Vergleichsstand werden unter einem Lock koordiniert; vorbereitende Serialisierung braucht keine Socketoperation. Bereits erfolgreich angenommene Gruppen bleiben FIFO in der Queue. Keine atomare Zustellung über MQTT zugesichert.

## Gespeicherter Netzwerkzustand

Vorhandene `MqttBroker::Impl::retained`, `std::map<std::string,std::string>`, weiterhin ausschließlich im Netzwerkthread.

| Schlüssel | Inhalt |
| --- | --- |
| `estw3/signale/<id>/20` | Letzte angenommene und durch den Worker verarbeitete HSV-Nachricht des Elements. |
| `estw3/signale/<id>/21` | Letzte angenommene und durch den Worker verarbeitete VSV-Nachricht des Elements. |

Ein SUBSCRIBE auf beide Topics liefert beide gespeicherten Werte mit RETAIN. Eine einseitige Änderung ersetzt nur ihren eigenen Eintrag. Der Worker wiederholt weiterhin alle gespeicherten Einträge alle fünf Sekunden; kein producerseitiger Differenzfilter wird auf diese Wiederholung angewandt. Brokerende verwirft alle Einträge und Verbindungen. Keine Retain-Löschmigration nötig, da keine persistente Brokerdatenbank existiert.

## Beziehungen und Größe

Ein Element hat einen producerseitigen Vergleichseintrag und zwei gespeicherte Signal-Action-Topics. N Signale erzeugen 2N gespeicherte Nachrichten. Jede QoS-1-Zustellung hat ihre eigene Paket-ID und Bestätigung; die Zuordnung zum Element ergibt sich aus Topic und Nutzlast, nicht aus Reihenfolge oder Paket-ID. Bestehende Ressourcen-/Clientgrenzen bleiben erhalten.
