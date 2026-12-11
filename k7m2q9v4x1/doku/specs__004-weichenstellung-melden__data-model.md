# Datenmodell: Weichenstellung melden

Stand: 2026-12-07. Entwurf zu [spec.md](spec.md), Entscheidungen in [research.md](research.md).

## Laufzeitobjekt Weiche

| Kanonisches Feld / Bestandteil | Typ / Herkunft | Regel |
| --- | --- | --- |
| `Weiche.elementId` — Element-ID | vorhandenes `int`, `EstwElement::getId()` | Bestehende gültige Element-ID; keine neue ID-Erzeugung oder Positivitätsanforderung |
| `Weiche.zungenstellung` — Zungenstellung | vorhandenes `int` in Weiche | Gültiger Bereich einschließlich Grenzen `-10..10` |
| `Weiche.stellung` — Stellung | abgeleitetes `WeicheStellung` | Ausschließlich `getStellung()`: `-10 → 1`, `10 → -1`, sonst `0` |
| `Weiche.onStellungChanged` — Änderungsempfänger | optionaler `std::function<void(WeicheStellung)>` in `WeicheInitData` | Nur bei Simulationsbroker gesetzt; keine Initialmeldung; kein persistenter Zustand |

Die kanonischen Feldnamen dienen der Rückverfolgbarkeit in tasks.md; sie führen keine zusätzlichen gespeicherten C++-Felder ein.

Kein zusätzlicher Iststellungs-Snapshot im Modell. Vorwert ist eine lokale Kopie von `getStellung()` unmittelbar vor einer Mutation. Nach vollständiger Mutation wird erneut gelesen und nur bei Unterschied benachrichtigt. Der Callback trägt die neue Stellung; die Identität bindet das LupeForm aus dem geladenen Element.

## Zustandsübergänge

| Vorher | Ereignis | Nachher | Neue fachliche Meldungen |
| --- | --- | --- | --- |
| noch kein Objekt | Konstruktion, gegebenenfalls PSSR | `-1` oder `1` | keine |
| `-1` | erster wirksamer Schritt Richtung rechts | `0` | `0` |
| `0` | Zwischenbewegung / Richtungswechsel | `0` | keine |
| `0` | Erreichen rechter Endlage | `1` | `1` |
| `1` | erster wirksamer Schritt Richtung links | `0` | `0` |
| `0` | Erreichen linker Endlage | `-1` | `-1` |
| Endlage | Auffahren | `0` | `0` |
| `0` | erneutes Auffahren | `0` | keine |
| beliebig | Reset | `PSSR ? 1 : -1` | neuer Wert nur bei Unterschied |
| beliebig | abgewiesene Anforderung / anderer Zustand | unverändert | keine |

Mehrere nachgeholte Motorschritte behalten diese Reihenfolge; ein direkter Reset von Endlage zu Endlage erfindet keine Zwischenstellung. WU/AWU/Fahrstraßenanforderung nutzen weiterhin die bestehenden Zulässigkeitsprüfungen.

## Meldung und Brokerzustand

`mqttdetail::Telegram` bleibt `id:int`, `action:int`, `value:optional<int>`. Für dieses Feature ist `action=6` und `value` zwingend einer der Werte `-1`, `0`, `1`; trotz optionalem allgemeinem Feld fehlt es hier niemals. Topic und Nutzlast werden aus derselben ID erzeugt; Topicformat steht im [Vertrag](contracts/mqtt-weichenstellung.md).

| Kanonisches Feld | Definition / Zuordnung |
| --- | --- |
| `Telegram.id` | Vorhandenes Ganzzahlfeld; identisch mit `Weiche.elementId` und der Topic-ID |
| `Telegram.action` | Vorhandenes Ganzzahlfeld; für dieses Feature die oben festgelegte Action |
| `Telegram.value` | Allgemein optionales Ganzzahlfeld, für Stellungsmeldungen gemäß obiger Regel zwingend belegt |
| `Broker.pending` | Bestehende FIFO gemäß nachfolgender Definition „FIFO“ |
| `Broker.retained` | Bestehende Topic-Map gemäß nachfolgender Definition „Retain“ |
| `Broker.repeatEligible` | Abgeleitete Wiederholungsberechtigung gemäß nachfolgender „Wiederholungsklassifikation“; kein neues gespeichertes Feld |
| `Client.inflight` | Bestehende QoS-1-Paketverwaltung gemäß nachfolgendem „Clientzustand“ und MQTT-Vertrag; unverändert |

- **FIFO**: Bestehende `deque<string>` enthält vollständig serialisierte Veröffentlichungen in Aufnahmereihenfolge. Jede angenommene Änderung besitzt ihren eigenen Eintrag. Maximale Anzahl bleibt 4096. Kein Zusammenfassen von `0` und Endlage.
- **Retain**: Bestehende `map<string,string>` im Worker speichert nach Verarbeitung den letzten Eintrag je Topic. Neue erfolgreiche Änderung überschreibt nur den eigenen Weichenwert. Fehlgeschlagene Aufnahme lässt Queue und Retain unverändert.
- **Wiederholungsklassifikation**: Ein interner Helfer erkennt ausschließlich kanonische `estw3/elemente/<id>/6`-Topics mit dezimaler, vom vorhandenen ID-Typ darstellbarer Nichtnull-ID. Diese Topics werden bei der periodischen Zustandswiederholung übersprungen; andere Topics behalten das vorhandene Verhalten. Keine Veränderung an QoS-1-In-flight-Nachrichten.
- **Clientzustand**: Bestehende Subscriptions und Paket-IDs; keine zusätzlichen persistenten Sessions oder Empfangskommandos.

## Ownership und Threadgrenzen

Weichen gehören über vorhandene gemeinsame Modellreferenzen zu Estw und LupeElementen. LupeForm besitzt den Broker exklusiv. Der Callback wird im UI-/Simulationsthread aufgerufen und kopiert nur ID und Stellungswert in die begrenzte Versandqueue; er übergibt keine Modellreferenz an den Netzwerkthread. Der projektinterne Header `mqttweichenadapter.h` erzeugt diesen Callback aus der Element-ID sowie einer Veröffentlichungsfunktion für Topic/Nutzlast und einer Diagnosefunktion für den Fehlertext. Der gemeinsame Helfer übernimmt Topic-/JSON-Erzeugung und fängt Veröffentlichungsfehler vom Typ `std::exception`; nach einem Diagnoseaufruf kehrt er ohne erneutes Werfen des Veröffentlichungsfehlers zurück. Die Diagnosefunktion muss für diesen Pfad ohne Ausnahme zurückkehren. Die erfolgte Mutation wird nicht zurückgenommen; spätere Schritte dürfen weiterlaufen.

LupeForm bindet `publish()` und `showSimulationMessage()`. MQTT-Tests verwenden denselben Adapterheader mit kontrollierten Funktionen, um Veröffentlichungsfehler, genau einen Diagnoseaufruf und die anschließende Fortsetzung am echten Weichenmodell nachzuweisen. Es gibt keine getrennte Testimplementierung der Fehlerbehandlung und keine neue öffentliche Broker-Schnittstelle. Der Adapter führt weder neue gespeicherte Fachfelder noch eigene Queue oder Retain-Map ein.

UI-Timer werden im LupeForm-Destruktor vor Memberabbau gestoppt. Der Broker ist vor den Modell-Membern deklariert und wird deshalb danach zerstört. Kein Callback im Weichen-Destruktor. Diese Reihenfolge bleibt erhalten. Bei Simulationsende fallen sämtliche Queue-, Retain- und Clientzustände weg.

## Persistenz und Validierung

Keine Änderungen an `structs.h`, Datenquellen, Schema, Programmfallvalidierung oder Laden. Weichen werden weiterhin ausschließlich anhand `ElementTypId::Weiche` erkannt. Numerische Werte dürfen nicht aus Namen, Darstellung, Motorlauf oder Sollstellung abgeleitet werden. Ungültige Telegrammkonstruktion wird im internen Adapter/Test geprüft; neue Eingabevalidierung für fremde PUBLISH-Nachrichten ist nicht Gegenstand dieses Features.
