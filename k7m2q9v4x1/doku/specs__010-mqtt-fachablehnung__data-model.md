# Data Model: Fachliche MQTT-Ablehnung

**Datum**: 2026-12-13 | [Spezifikation](spec.md) | [Entscheidungen](research.md)

## Bestehendes Kommando

`mqttdetail::ElementCommand` bleibt das formal geprüfte Kommando: `id` (`int`, nicht 0), optionaler ganzzahliger `value`, `ElementCommandAction` und `generation` (`uint64_t`). MQTT-QoS und Paket-ID verbleiben beim Netzwerkclient; sie sind keine persistenten Eigenschaften des Elements. Die bestehenden Parserregeln bestimmen, welche Werte je Action erlaubt sind. Topic und Nutzlast müssen übereinstimmen.

## Fachliche Adressierung

Die unter dem Brokermutex gehaltenen Mengen stammen aus der aktiven Simulation und enthalten ausschließlich IDs, keine Modellobjekte. `Element.Id`, `ProjektId` und `TypId` aus `structs.h` sind die maßgeblichen Stammdaten; sie werden nicht erweitert.

| Zielklasse | Erlaubte Kommando-Actions | Menge |
| --- | --- | --- |
| Signal/Blindziel | K1 | `markingElementIds` |
| Weiche | K2–K5 | `weichenElementIds` |
| Alle aktiven Laufzeitelemente | K6 | `allElementIds` |
| Signal | K7/K8/K13 | `signalElementIds` |

Die Menge bekannter IDs ist die Vereinigung dieser vier Mengen. Das erhält auch die vorhandenen Overloads, die nur Markierungs-/Weichenmengen übergeben. Im Normalpfad übergibt LupeForm bereits die vollständige Menge für K6. Eine außerhalb dieser Vereinigung liegende ID gilt als unbekannt. Eine bekannte ID außerhalb ihrer actionbezogenen Zielmenge ist ein vorhandener Typfehler und erhält keine M999/1.

## Geplanter privater Antwortdatensatz

Der Entitätsbezeichner für die Feldreferenzen der Aufgabenliste ist
`CommandRejection`; er bezeichnet den folgenden projektinternen Antworttyp.

| Feld | Typ / Wert | Beziehung / Prüfung |
| --- | --- | --- |
| `id` | `int`, nicht 0 | Ursprüngliche unbekannte Kommando-ID; kein Fremdschlüssel auf ein vorhandenes Element erforderlich. |
| `commandAction` | `int`, 1–8 oder 13 | Explizit aus der geprüften Kommando-Action abgebildet; JSON-Name `command_action`. |
| `generation` | `uint64_t` | Aktuelle Simulationsepoche, nur intern. |
| `action` | Fester Drahtwert 999 | Keine frei wählbare Eingabe. |
| `value` | Fester Drahtwert 1 | Unbekannte Element-ID; keine weiteren Gründe definiert. |

Topic und JSON entstehen aus demselben Datensatz. Die Nutzlast enthält genau `id`, `action`, `value`, `command_action` als Ganzzahlen. Generation, Paket-ID, Freitext und ursprünglicher Kommandowert werden nicht übertragen. Der bestehende Typ `Telegram` und sein Serializer für Zustandsmeldungen bleiben unverändert.

## Antwortqueue und Diagnose

Private `deque` mit höchstens 4096 Antwortdatensätzen, geschützt durch den bestehenden Mutex. Aufnahme erzeugt entweder genau einen Eintrag oder eine diagnostizierte Verwerfung. Kein unbegrenzter Retryspeicher und kein Snapshot je ID. Die vorhandene Anwendungssendequeue und Empfangsqueue behalten jeweils ihre bisherigen Grenzen.

Der vorhandene Diagnoseweg nutzt `ElementEvent` ohne `command`, mit ursprünglicher `elementId` und begrenztem Text. Für Antwortüberlauf kommt ein eigener saturierender `uint64_t`-Zähler hinzu, damit eine volle Diagnosequeue den Überlauf nicht unsichtbar macht. Bei `takeElementEvents` wird die aggregierte Antwortdiagnose zusätzlich zur bisherigen Empfangsüberlaufdiagnose entnommen und der Zähler zurückgesetzt. Reset und Stop löschen ihn ebenfalls. Ein DUP erzeugt keinen weiteren fachlichen Eintrag und zählt nicht als erneuter Antwortversuch.

## Zustandsübergänge

| Zustand / Bedingung | Folgezustand | MQTT / Fachwirkung |
| --- | --- | --- |
| Ungültige Flags, Paket-ID, Syntax, Größen, Action oder keine Empfangsfreigabe | Bestehende Protokollabweisung | Keine M999, keine Modellwirkung. |
| Bekanntes QoS-1-DUP gemäß bestehender Paket-ID-Merkung | Bereits angenommener Empfang | Erneutes PUBACK, kein neues Kommando und keine Antwort. |
| Formal gültig und erlaubte bekannte Ziel-ID | Bestehende Kommandoreihung | Bestehende Queue- und PUBACK-Regeln bleiben. |
| Bekannte, aber typfalsche Ziel-ID | Bestehende Typabweisung | Keine M999/1 und keine Modellwirkung. |
| Formal gültig und unbekannte ID | Transport angenommen | QoS 1: Merksetzung und PUBACK; QoS 0: kein ACK. Kein ausführbares Ereignis. |
| Angenommen, Antwortqueue frei | Antwort ausstehend | Genau ein M999-Datensatz und Diagnose der unbekannten ID. |
| Angenommen, Antwortqueue voll / geprüfter Aufnahmefehler | Diagnostizierte Antwortverwerfung | Annahme bleibt, kein zusätzlicher Verbindungsabbruch und kein DUP-Retry. |
| Antwort gültiger Generation, Empfang weiterhin freigegeben | In MQTT-Zustellung | Passende Abonnenten, RETAIN=0, QoS gemäß Abonnement. |
| Kein passendes Abonnement | Ereignis abgearbeitet | Keine Speicherung für spätere Abonnenten. |
| Generation ungültig / Stop vor Übergabe | Antwort verworfen | Keine nachträgliche Übergabe an Clientpuffer. |
| Ausgangs-QoS 1 unbestätigt | Bestehende Inflight-Wiederholung | Gleiche Ausgangspaket-ID mit DUP nach fünf Sekunden; kein neues fachliches Ereignis. |
| Reset | Neue Generation | Antworten und Überlauf löschen; Prüfung und Clientpufferübergabe gegen Reset serialisieren. |
| Stop / Simulationsende | Empfang aus / neue Generation | Appantworten löschen; anschließende Brokerzerstörung beendet Clients und Inflight. |

## Lebensdauer und Invarianten

- M999 gelangt nie in `retained`, periodische Zustandswiederholung oder Kommandowirkung.
- Socket-I/O bleibt im Worker; der Mutex schützt nur Daten und kurze Aufnahme in Clientpuffer.
- Reset/Stop und die letzte Generationprüfung einschließlich Übergabe in Clientpuffer bilden eine serialisierte Grenze. Ein ungeschützter Drain nach vorherigem Queue-Swap ist unzulässig.
- Bereits vor Reset an Clientpuffer übergebene oder gesendete MQTT-Pakete lassen sich nicht aus einem TCP-Strom zurücknehmen. Simulationsende verwirft mit dem Broker sämtliche verbleibenden Übertragungen.
- Empfangs- und Ausgangspaket-IDs sind voneinander unabhängig. Korrelation erfolgt nur über ursprüngliche ID und Action; parallele gleichartige Kommandos besitzen keinen zusätzlichen Request-Token.
- Keine dauerhaften Tabellen, Dateien, Migrationen oder Änderungen an CSV/MariaDB/mrdb.
