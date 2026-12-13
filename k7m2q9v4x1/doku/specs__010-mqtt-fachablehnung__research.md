# Research: MQTT-Kommandos fachlich ablehnen

**Datum**: 2026-12-13 | **Feature**: [spec.md](spec.md)

## Grundlage und Forschungsaufträge

Die Quellen aus [plan.md](plan.md#fachliche-quellen-und-bestandserhaltung-verbindlich) wurden gelesen. Untersucht wurden `mqttbroker.cpp/.h`, `mqttmarking.cpp/.h`, `mqtttelegram.h`, `mqttsignalqueue.h`, `structs.h`, die LupeForm-Aufrufer sowie die bestehenden MQTT-Tests und CMake-Ziele. Der vom Skill verlangte Forschungsagent untersuchte unabhängig Transport, Queue, DUP und Reset-Rennen; die folgenden Entscheidungen konsolidieren diese Befunde. Es handelt sich um lokale Codebefunde, nicht um bereits bestandene Laufzeittests.

## R1: Unbekannte Adresse von Typfehler und Protokollfehler trennen

**Decision**: `handlePublish` behält zuerst seine Flags-, Paket-ID-, Parser- und Freigabeprüfungen. Nach erfolgreicher Prüfung wird anhand der unter Mutex gehaltenen Mengen unterschieden: erlaubte Ziel-ID, global unbekannte ID oder bekannte ID mit falschem Zieltyp. Nur global unbekannte IDs erzeugen M999/1; bekannte typfalsche Ziele behalten ihre bestehende Abweisung.

**Rationale**: Der bisherige Block `!allowedIds.contains(command.id)` vereinigt unbekannte und unzulässige Elemente und setzt `client.dead`. FR-007 definiert nur den Grund unbekannte ID. Die globale bekannte Menge ist die Vereinigung von `allElementIds`, `markingElementIds`, `weichenElementIds` und `signalElementIds`; die älteren Ein-/Zwei-Mengen-Overloads füllen `allElementIds` nicht. LupeForm übergibt bereits alle vier Mengen. Objekte und Projektdateien werden nicht vom Netzwerkthread gelesen.

**Alternatives considered**: Alle nicht passenden Zieltypen als unbekannt melden würde den Fehlercode erweitern. UI-seitige Prüfung würde unnötig Transport und UI-Tick koppeln. Eine neue öffentliche Freigabeschnittstelle ist nicht erforderlich.

## R2: Empfangsannahme vor Antwortaufnahme festhalten

**Decision**: Für unbekannte IDs wird bei QoS 1 die bestehende Paket-ID-Merkung gesetzt und PUBACK eingereiht, bevor eine möglicherweise scheiternde Antwortaufnahme stattfindet. QoS 0 erzeugt kein PUBACK. Der bekannte-DUP-Pfad bestätigt erneut und beendet die Verarbeitung ohne weitere Antwort. Ein neues Nicht-DUP darf dieselbe Paket-ID weiterverwenden.

**Rationale**: Aktuell erfolgt die Merksetzung erst nach Kommandoreihung. Ein voller Antwortpuffer darf weder die Annahme zurücknehmen noch beim DUP eine zweite fachliche Antwort erzeugen. Die bestehenden Ausgangspuffer-/Clientgrenzen bleiben echte Transportgrenzen; eine reine Antwortqueue-Störung setzt dagegen kein `client.dead`.

**Alternatives considered**: PUBACK erst nach M999-Zustellung koppelt zwei unabhängige MQTT-Richtungen und ist ausgeschlossen. Eine persistente Deduplikation über Clean Sessions hinweg ist nicht beauftragt.

## R3: Eigenen Ereignisversand ergänzen

**Decision**: Private Antwortqueue mit höchstens 4096 typisierten Datensätzen. Der Worker serialisiert jeden Datensatz einmal und stellt ihn direkt an aktuell passende Abonnenten mit RETAIN=0 zu. Er schreibt M999 weder in `retained` noch in Signal-/Markierungssnapshots. Bestehende `publish`-Methoden bleiben unverändert.

**Rationale**: Der vorhandene Worker schreibt jeden Eintrag aus `pending` in `retained`; viele Topics werden alle fünf Sekunden erneut versendet. M999 ist ein Ereignis. Ein kleiner separater Queuehelfer erlaubt dieselbe Kapazitäts-/Fehlerbehandlung deterministisch ohne laufenden Worker zu prüfen.

**Alternatives considered**: Normales `publish()` würde M999 speichern und wiederholen. Ein allgemeines Envelope für sämtliche bestehenden Ausgaben würde den Änderungsumfang erhöhen. Topic-Sonderregeln allein modellieren Lebensdauer und Queuefehler unzureichend.

## R4: Eigener Antworttyp und explizite Action-Abbildung

**Decision**: Antwort enthält `id`, feste `action=999`, feste `value=1`, `command_action` und intern eine Generation. Separater Serializer neben dem bestehenden Telegrammserializer; dessen Drei-Feld-Vertrag bleibt unverändert. Die Abbildung aus `ElementCommandAction` auf 1–8 beziehungsweise 13 ist explizit und vollständig.

**Rationale**: Die Enum-Werte beginnen bei 0 und entsprechen nicht den Drahtwerten, besonders HaGt ist nicht 13. Ein `static_cast<int>` wäre falsch. Das ursprüngliche `value` oder ein freier Fehlertext ist für den geklärten Vertrag nicht nötig. IDs bleiben `int`, einschließlich bisher zulässiger negativer Nichtnull-IDs.

**Alternatives considered**: Generisches Zusatzfeld im bestehenden `Telegram` würde alle Zustandsmeldungen betreffen; ein freies JSON-Objekt an Aufrufer weiterzugeben schwächt den Vertrag.

## R5: Überlauf diagnostizieren und begrenzen

**Decision**: Bei voller Antwortqueue wird der neue Antwortdatensatz verworfen, ohne blockierendes Warten und ohne Wiederaufnahme auf DUP. Die unbekannte ID und Action werden soweit Kapazität besteht über den vorhandenen Diagnoseweg gemeldet. Ein eigener saturierender Antwortüberlaufzähler sichert eine aggregierte Diagnose auch bei voller Diagnosequeue. `takeElementEvents` liefert diese wie den vorhandenen Empfangsüberlauf zusätzlich zur begrenzten Ereignismenge. Geprüfte Antwortaufnahmefehler werden ebenfalls diagnostiziert und gelangen nicht als Verbindungsfehler in den äußeren Workerpfad.

**Rationale**: FR-010 erlaubt diagnostizierbare Überlastbehandlung und verbietet eine rückwirkende Änderung des Empfangs. Genau eine fachliche Antwort wird im Normalbetrieb erzeugt; bei Ressourcenmangel ist Zustellung nicht garantiert. Auch ohne Abonnement wird nichts für spätere Clients gespeichert. Ein globaler Speicherfehler kann keine erfolgreiche Diagnoseallokation garantieren; planbar sind normale Queuegrenzen und injizierbare Aufnahmefehler.

**Alternatives considered**: Unbegrenzte Nachlieferung, Trennung des sendenden Clients allein wegen Antwortüberlauf und Rücknahme des PUBACK widersprechen dem Auftrag.

## R6: Sitzungsgrenzen und Übergaberennen

**Decision**: Jede Antwort trägt `markingGeneration`. Reset leert Antworten und Antwortüberlauf und erhöht wie bisher die Generation. Stop sperrt Empfang, leert Antworten und Antwortüberlauf und invalidiert ihre Generation. Beim Drain prüft der Worker Generation und Freigabe unmittelbar unter demselben Mutex wie Reset/Stop und stellt unter dieser Sperre in Clientausgabepuffer ein. Socket-I/O bleibt außerhalb der Sperre. Ein Queue-Swap mit ungeschützter späterer Zustellung genügt nicht.

**Rationale**: Sonst könnte eine bereits entnommene Antwort nach Reset neu eingestellt werden. Bereits in MQTT-Zustellung übergebene Bytes und Inflight-Pakete gehören zur alten, schon begonnenen Übertragung; Reset kann diese nicht aus dem TCP-Strom zurückholen. Simulationsende zerstört nach `stopMarkingCommands` den Broker und verwirft auch Clients/Inflight. Ein neuer Broker übernimmt nichts. Keine neue Antwortaufnahme/-übergabe aus einer ungültigen Generation.

**Alternatives considered**: Nur Queue leeren oder nur eine frühzeitige Generationprüfung lässt ein TOCTOU-Rennen. Alle Clientverbindungen bei jedem Simulationsreset abzubrechen wäre eine unnötige Verhaltensänderung.

## R7: Verifikation

**Decision**: Vorhandene Ziele `estw3`, `estw_mqtt_tests`, `estw_mqtt_marking_tests` bauen und CTests `mqtt`/`mqtt_markierung` ausführen. Tests für alle freigegebenen Actions, exakte ACKs, PING/Folgekommando, M999, Negativeingaben, DUP, Queuegrenze, Nicht-Retain und Lebenszyklus ergänzen. Fachliche Modellregeln werden nicht geändert; vorhandene Markierungsregression und fehlende ausführbare Ereignisse sichern Wirkungslosigkeit.

**Rationale**: `tests/mqtt_tests.cpp` erwartet derzeit bei unbekannter K1-ID `expectClosed()`; diese Erwartung muss gezielt ersetzt werden. Vorhandene Raw-MQTT-Testclients vermeiden neue Laufzeitabhängigkeiten. Die Queuegrenze wird ohne zeitabhängiges Socketfluten geprüft.

**Alternatives considered**: Reine Parserprüfungen belegen weder PUBACK noch Verbindungsfortbestand. Eine echte externe Panelabnahme bleibt gesondert manuell.

Alle für diesen Entwurf relevanten technischen Unklarheiten sind aufgelöst. Zusätzliche Fehlercodes und generelle Antworten auf fachliche Sperrbedingungen bleiben außerhalb von Feature 010.


## Aufruferprüfung bei Implementierung 2026-12-13

`mqttbroker.h` behält alle vorhandenen Overloads. `LupeForm::enable...` übergibt die vier Mengen aus den aktiven Laufzeitelementen; `takeElementEvents` wird im UI-Timer verarbeitet. Beim Schließen erfolgen Stop und Brokerzerstörung. `structs.h` behält `Element.Id`, `ProjektId` und `TypId` als `int`. Die Änderung betrifft keine Datenquelle und keinen Zugriff auf Modellobjekte im Netzwerkthread. Die widersprüchlichen älteren Empfangsbeschreibungen werden wie im Plan durch die späteren Feature-Spezifikationen eingegrenzt.


## Implementierter Stand 2026-12-13

Die Entscheidungen R1–R7 sind umgesetzt. `mqttresponsequeue.h` kapselt die begrenzte Antwortaufnahme samt Rücknahme nach Teilaufnahme, DUP-/Annahmepfad, Überlaufdiagnose und Invalidierung. Der Worker drainiert die Queue vollständig unter dem bestehenden Mutex einschließlich Übergabe in Clientpuffer. Reset und Stop verwenden denselben Invalidierungshelfer; Stop erhöht nun ebenfalls die Generation. Die öffentliche Broker-API und die bestehenden Parser-/Modell-/UI-/Ladedatenpfade bleiben unverändert. Der vollständige separate Build und beide CTests sind im [abschließenden Prüfstand](quickstart.md#abschließender-prüfstand-2026-12-13) dokumentiert. Die separate Buildkonfiguration ist eine Verifikationsanpassung wegen der laufenden und gesperrten ursprünglichen EXE, keine Änderung des Entwurfs.
