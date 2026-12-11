# Implementation Plan: Bisheriges Telegrammformat ablösen

**Branch**: `master` (tatsächlicher Git-Branch; aktives Feature `002-telegrammformat-abloesen`) | **Date**: 2026-12-06 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/002-telegrammformat-abloesen/spec.md`

## Summary

Die bisherige gemeinsame Signalnutzlast wird durch einzelne JSON-Telegramme gemäß `telegramme.md` ersetzt: HSV als Action 20 und VSV als Action 21 auf `estw3/signale/<id>/<action>`. Beide Werte bleiben unabhängig mit Retain gespeichert. Ein internes Formatmodul erzeugt konsistente Nutzlasten; `MqttBroker::publishSignal` erhält seine Signatur und filtert gegenüber dem zuletzt erfolgreich eingereihten Zustand je Signal. Anfangsausgabe und gemeinsame Änderungen werden vollständig in die bestehende Queue aufgenommen. Brokerlebensdauer, Signal-Callback, Netzwerkschicht und fachliche Zustandslogik bleiben erhalten.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Einstieg: [AGENTS.md](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md). Quellen wurden vor dem Entwurf gelesen. Bestehende Originaldokumente werden in dieser Planungsphase nicht umgeschrieben oder durch Kopien ersetzt. Die folgenden Designdokumente konkretisieren dieses Feature und sind keine konkurrierenden fachlichen Originalquellen.

| Quelle und Abschnitt | Status und Auswirkung |
| --- | --- |
| [Telegramme: Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat), [Aktionen](../../.agents/telegramme.md#aktionen), [Topics](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände), [Ablösung](../../.agents/telegramme.md#ablösung-des-bisherigen-telegrammvertrags) | Maßgebliche aktuelle Versandvorgabe: Felder, feste Actions, optionale Parameter und geklärte Topics. |
| [MQTT: Telegrammvertrag](../../.agents/MQTT.md#telegrammvertrag), [Netzwerkbindung](../../.agents/MQTT.md#netzwerkbindung-und-lan-betrieb), [Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung), [Empfang](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) | Aktuelle Betriebsregeln; alter Payload und gemeinsames Topic ausdrücklich abgelöst. |
| [Signale: Zustandslogik](../../.agents/signale.md#zustandslogik), [HSV](../../.agents/signale.md#hauptsignalgeschwindigkeit), [VSV](../../.agents/signale.md#vorsignalgeschwindigkeit) | Aktuelle fachliche Werte und Zustandsbedeutungen; keine Änderung der Setter oder Fahrstraßenprüfungen. |
| [LupeForm: Simulation](../../.agents/lupeform.md#simulation) | Aktuelle Vorgabe für Brokerstart/-ende und Simulationsdiagnosen. |
| [Datenstrukturen: Elemente](../../.agents/datenstrukturen.md#elemente), [Validierung: In Element](../../.agents/rules_isvalid_estwdata.md#in-element), [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle Querschnittsvorgaben; `structs.h` bleibt Master des Datenmodells. ID wird übernommen, keine Migration. |

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001, FR-002, FR-005 | Internes Modul `mqtttelegram.h/.cpp`: `id`, `action`, optionales `value`, keine Altformatfelder; benannte feste Signal-Actions. | JSON-Vertragsfälle für Zahlen, 0, negative Werte und fehlenden Parameter; keine Altformatfelder. |
| FR-003, FR-004 / BEST-002 | `publishSignal` erkennt ersten und geänderten Zustand je ID; erster Aufruf sendet beide, Folgeaufrufe nur veränderte Felder; bestehender Callback unverändert. | Signal-/Brokerintegration für Anfang 0/0, Einzeländerungen, HaGT, reset und unveränderte/abgewiesene Anforderungen. |
| FR-006, FR-007 / BEST-003 | Zwei Topics je Signal; bestehende Retain-Map, Subscribe- und Repeat-Logik weiterverwenden. Queueaufnahme einer Ausgabegruppe unter einem Lock. | Zwei Signale ergeben vier Retain-Einträge; selektive Filter, Wiederverbindung, Wiederholung, PUBACK/DUP und Kapazitätsablehnung ohne Teilaufnahme. |
| FR-008 | Dokumente bereits auf neuen Fachvertrag ausgerichtet; nach Implementierung Beispiele und Umstellungsstatus abschließend prüfen. | Verlinkung, Topicfilter und Trennung von Sollformat und Implementierungsstand prüfen. |
| BEST-001 | Brokerkonstruktion, Bindungsoptionen und Simulationslebensdauer erhalten. | Vorhandene Bindungs-/Port-/Neustarttests an neues Format anpassen; Edit/FS-Edit manuell prüfen. |
| BEST-003, BEST-004 | Winsock-/MQTT-Protokollpfade und Empfangsablehnung behalten; kein neues PUBLISH-Handling. | Bestehende Protokollregressionen; gezielte Prüfung, dass fremdes PUBLISH weiterhin abgewiesen wird. |
| BEST-005 | `Element::Id` bleibt `int`; keine Änderungen an `structs.h`, Datenquellen, Schema, Loader oder Validator. | Änderungsumfang statisch prüfen; bestehende Fach-/Datenmodelle referenzieren statt neu implementieren. |

Die vorherige Feature-Spezifikation `001-mqtt-telegramme` beschreibt einen früheren Dokumentationsauftrag; dessen Aufschub der Umstellung ist durch den aktuellen Auftrag abgelöst. Zum Planungszeitpunkt sendete der Code das alte Format; der aktuelle Umsetzungs- und Prüfstand steht in [tasks.md](tasks.md). Die gefundene Abweichung von `Signal::SetVSV` zum dokumentierten Bereich 0..16 ist in [research.md](research.md#7-quellenabweichung-bei-vsv) ausdrücklich dokumentiert und wird durch dieses Feature nicht zur Sollvorgabe oder zu einer unbeauftragten Validierungsänderung.

## Technical Context

**Language/Version**: C++20, vorhandene CMake-Konfiguration ab 3.28.

**Primary Dependencies**: C++-Standardbibliothek, Winsock (`ws2_32`), Windows-IP-Helper (`iphlpapi`), `Threads::Threads`, vorhandene Win32Form-/CadForm-Bibliotheken für die Anwendung. MariaDB-Connector bleibt vorhandene Buildabhängigkeit der Anwendung; MQTT benötigt keine neue Laufzeitbibliothek.

**Storage**: Flüchtige Queue und Retain-Map im Broker; neuer producerseitiger Vergleichsstand je Element. Keine dauerhafte Speicherung oder Datenbankmigration.

**Testing**: Bestehendes C++-Target `estw_mqtt_tests`, CTest `mqtt`, temporäre lokale Ports, Timeout 45 Sekunden. Build und Laufzeittests ausschließlich durch den Benutzer. Agent prüft Dokumente, Links und Änderungsumfang statisch.

**Target Platform**: Windows-Desktop, IPv4, MQTT 3.1.1 mit Clean Session; keine Änderung der unterstützten Plattformen.

**Project Type**: Desktopanwendung mit eingebettetem MQTT-Server.

**Performance Goals**: Bestehende Änderungsausgabe ohne Socket-I/O im UI-Thread; Wiederholung aller gespeicherten Werte alle fünf Sekunden; beide Werte nach SUBSCRIBE als Retain verfügbar. Keine zusätzliche harte Latenzzusage.

**Constraints**: 4096 ausstehende Anwendungstelegramme, 1024 unbestätigte QoS-1-Nachrichten pro Client, 1 MiB je Ein-/Ausgabepuffer, 128 Filter und üblicherweise 63 Clients bleiben erhalten. Zwei getrennte Nachrichten zählen zweimal. Keine Altformat-Doppelausgabe, kein Telegrammempfang, kein Eingriff in Signalvalidierung oder externe Programme. Keine Builds durch den Agenten.

**Scale/Scope**: Vorhandene Signalzustandsausgabe; N Signale ergeben 2N gespeicherte Action-Topics. Wiederholungen und vollständige Anfangsausgabe erzeugen 2N Nachrichten. Bestehende Lastgrenzen bleiben wirksam; keine neue pauschale Signalanzahlzusage.

## Constitution Check

*Gate vor Phase 0 geprüft; nach Phase 1 erneut geprüft. Alle Gates bestanden, keine Ausnahme erforderlich.*

| Prinzip | Vor Untersuchung | Nach Entwurf | Nachweis |
| --- | --- | --- | --- |
| I. Fachliche Quellen | Bestanden | Bestanden | Originalabschnitte gelesen; Entscheidungen mit FR-/BEST-Bezug; bekannte VSV-Abweichung ausdrücklich dokumentiert. |
| II. Bestandserhaltung | Bestanden | Bestanden | Änderung auf Format, Topic und zugehörige Sendefilterung begrenzt; vorhandene öffentlichen Broker-/Signal-Signaturen bleiben erhalten. |
| III. Modernes C++20 | Bestanden | Bestanden | `std::string`, `std::optional<int>`, RAII, Pimpl, bestehender Mutex; neue nicht-void-Funktionen mit trailing return type, right const und lowerCamelCase; kein manuelles new/delete. |
| IV. Architektur/Datenverträge | Bestanden | Bestanden | UI produziert nur Werte; Netzwerkthread besitzt Retain und führt I/O aus; bestehende Modell-/Lade-/Validierungsregeln und Empfangsgrenzen bleiben erhalten. |
| V. Verifikation ohne Agenten-Build | Bestanden | Bestanden | Vorhandene Tests gezielt erweitern; ausführbare Abnahme in quickstart.md eindeutig dem Benutzer zugewiesen. |

## Project Structure

### Documentation (this feature)

```text
specs/002-telegrammformat-abloesen/
├── spec.md
├── plan.md
├── tasks.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── mqtt-signaltelegramme.md
└── checklists/
    └── requirements.md
```

`tasks.md` wird mit `$speckit-tasks` gepflegt; die Aufgabenableitung ist eine eigene Phase nach dem Entwurf.

### Source Code (repository root)

```text
mqtttelegram.h/.cpp       # Neu: projektinternes Zahlen-/JSON- und Topicformat
mqttsignalqueue.h         # Interner Aufnahmehelfer; deterministisch pruefbare Ruecknahme
mqttbroker.h              # Bestehende öffentliche Signaturen erhalten
mqttbroker.cpp            # Signal-Differenzierung, gruppierte Queueaufnahme
lupeform.cpp              # Vorhandenen Callback/Initialaufruf erhalten und prüfen
estw/signal.h/.cpp        # Fachliche Zustandslogik unverändert
mqttsettings.h/.cpp       # Bestehende Bindungsregeln unverändert
tests/mqtt_tests.cpp      # Vorhandene Regressionen erweitern/anpassen
CMakeLists.txt            # Formatmodul in estw3 und estw_mqtt_tests aufnehmen
```

**Structure Decision**: Bestehendes flaches C++-Projekt erweitern; kein neues Subsystem, Netzwerkframework oder Testtarget. Das Formatmodul ist intern und erzeugt keine neue installierte API. Bestehende Simulations-/Datenmodellmodule bleiben unberührt.

Umsetzungskonkretisierung: Die in T012 vorgesehene interne Prüfmöglichkeit ist
als kleiner Helfer mit parametrisierter Einreihoperation in `mqttsignalqueue.h` isoliert.
Broker und Regressionen verwenden dieselbe Aufnahmefunktion; damit lassen sich
Fehler beim zweiten Einreihen ohne Worker-Rennen oder öffentliche Testschalter
auslösen. Mutex und Zustand bleiben im Broker-Pimpl.

## Phase 0: Untersuchung und Entscheidungen

Abgeschlossen: [research.md](research.md). Repository und fachliche Quellen beantworten die technischen Fragen. Signal-Callback und Initialaufruf liefern bereits die benötigten Istwerte. Topicentscheidung wurde mit dem Benutzer geklärt. Bestehendes Brokerprotokoll kann die getrennten Retain-Zustände ohne Änderung der Zustellmechanik verwalten. Keine offene technische Rückfrage.

## Phase 1: Entwurf

1. [Datenmodell](data-model.md): temporäres Telegramm, zuletzt eingereihter Signalzustand und vorhandener Retain-Zustand; keine Änderungen an persistenten Structs.
2. [MQTT-Vertrag](contracts/mqtt-signaltelegramme.md): Beispiele, Topic-/Nutzlastkonsistenz, Auswahlfilter, Retain und Fehlergrenzen; verweist für fachliche Aktionsdefinitionen auf das Original.
3. [Prüfanleitung](quickstart.md): überprüfbare Szenarien und bestehender Testaufruf, ausschließlich nach Implementierung und Benutzer-Build.

### Verarbeitung und Fehlergrenzen

`publishSignal` vergleicht unter dem vorhandenen Broker-Mutex mit dem letzten vollständig angenommenen Zustand. Ohne Cacheeintrag entstehen zwei Telegramme; sonst null bis zwei. Alle benötigten Bodies werden vor einer sichtbaren Queueänderung vorbereitet. Brokerstatus und Platz für die vollständige Ausgabegruppe werden unter demselben Lock geprüft. Queue und Cache werden gemeinsam erfolgreich fortgeschrieben; bei einer Ausnahme wird eine begonnene Gruppe zurückgenommen. Ein Fehler lässt den bisherigen Vergleichsstand bestehen und folgt dem vorhandenen Diagnosepfad. Dadurch verhindert ein erfolgloser Auftrag keinen späteren erneuten Versuch desselben neuen Zustands.

Die Gruppierung ist lediglich eine producerseitige Ausnahme-/Kapazitätsgarantie. Netzwerkzustellung bleibt je Nachricht mit eigenständiger QoS-1-ID und PUBACK; Empfänger dürfen keine atomare Paarzustellung voraussetzen. Der Worker erhält nur serialisierte Bodies, aktualisiert `retained[topic]` und liefert auf passenden Abonnements aus. Sein Wiederholungspfad arbeitet unabhängig vom producerseitigen Differenzfilter.

### Umsetzungsschnitt und Verifikation

Zuerst Formatmodul und gezielte Vertragsfälle, danach Brokervergleich/Queueaufnahme und Integrationstests, dann bestehende Transporttests auf zwei Nachrichten je vollständigem Zustand umstellen. Abschließend Dokumentationsbeispiele und Umstellungsstatus prüfen. Das ist eine Entwurfsreihenfolge, keine erzeugte Aufgabenliste.

Die gezielten Tests müssen den Unterschied zwischen Änderungsnachricht, periodischer Wiederholung und DUP-Wiederholung erkennen. QoS-1-Nachrichten nach Topic zuordnen und jeweils bestätigen. Tests dürfen eine zufällige Empfangsreihenfolge verschiedener Signale nicht voraussetzen. Negative Prüfungen innerhalb eines kurzen Fensters vor der nächsten regulären Wiederholung durchführen. Grenz-/Ausnahmefälle der gruppierten Queueaufnahme über eine interne deterministische Prüfmöglichkeit testen, ohne neue öffentliche Testschalter oder zeitabhängiges Rennen gegen den Worker einzuführen.

## Complexity Tracking

Keine Constitution-Verletzung. Zusätzlicher Zustand ist auf ein Wertepaar je Signal und die bereits fachlich beschlossenen zwei Action-Topics begrenzt. Keine zusätzliche Dienst-, Datenbank- oder Transportebene.
