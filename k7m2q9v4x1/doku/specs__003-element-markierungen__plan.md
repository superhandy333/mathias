# Implementation Plan: Elementmarkierungen per MQTT

**Branch**: `master` (tatsächlicher Git-Branch; aktives Feature `003-element-markierungen`) | **Date**: 2026-12-06 | **Spec**: [spec.md](spec.md)

**Input**: `specs/003-element-markierungen/spec.md`; Antworten Q1 A, Q2 B, Q3 B sind verbindlich.

## Summary

Action 1 mit Parameter 0/1 wird für vorhandene Signale und Blindziele der aktiven Simulation als Kommando empfangen. Eine eigene, von der Fahrstraßenauswahl getrennte MQTT-Markierung wird ausschließlich im Fensterthread geändert und als Action 2 auf einem Element-Topic gemeldet. Empfang erfolgt über eine begrenzte Wertdaten-FIFO; ein eigener UI-Timer entnimmt kleine Batches. Vorhandenes JSON-Headerwerkzeug und numerischer Serializer werden wiederverwendet. Initialzustände, Retain und Fünf-Sekunden-Wiederholung ergänzen den bestehenden Signalversand ohne dessen Änderung. Alle bestehenden anonymen Clients dürfen genau diese Action-1-Kommandos senden.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Gelesen: [AGENTS.md](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md) und die folgenden Originalabschnitte. Sie bleiben beim Entwurf an ihrem Ort; die Feature-Artefakte konkretisieren die Umsetzung und ersetzen keine fachliche Originalquelle.

| Quelle und Abschnitt | Quellenstatus / Bedeutung |
| --- | --- |
| [Telegramme: Kommandos/Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen), [Format](../../.agents/telegramme.md#datenaustauschformat), [Aktionen](../../.agents/telegramme.md#aktionen) und [Signal-Topics](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände) | Aktuelle Sollvorgabe: Richtungen, Parameter, unabhängiger Zustand, anonyme Clients und getrennte Topics. |
| [MQTT: Empfangsvorbereitung](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs), [Vertrag](../../.agents/MQTT.md#telegrammvertrag), [Netzwerkbindung](../../.agents/MQTT.md#netzwerkbindung-und-lan-betrieb), [Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung) | Aktuelle Betriebs-/Empfangsvorgaben; ausdrücklich beschlossene Ausnahme für Action 1 von Authentifizierung/gesonderter Sendeberechtigung. |
| [LupeForm: Simulation](../../.agents/lupeform.md#simulation), [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl), [Auflöseelemente](../../.agents/lupeform.md#auflöseelemente) | Aktuelle lokale Bedienregeln; MQTT-Markierung erweitert sie um einen unabhängigen Zustand. |
| [Fahrstraße: Einschalten/Zulassung](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung) | Aktuelle fachliche Vorgabe: reine Markierung fordert keine Fahrstraße an und ersetzt keine Zulassungsprüfung. |
| [Datenstrukturen: Elementtypen](../../.agents/datenstrukturen.md#elementtypen), [Elemente](../../.agents/datenstrukturen.md#elemente), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element), [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle Querschnittsvorgaben; `structs.h` bleibt Master, keine Persistenz-/Schemaänderung. |

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001, FR-002 | `mqttmarking.h/.cpp`: strenger Parser für genau Action 1 und value 0/1, Aufnahme ausschließlich für registrierte IDs von Signalen und Blindzielen. | Parsergrenzen, Empfang für Signal und Blindziel sowie Ablehnung anderer Typen. |
| FR-003 / BEST-003 | Broker-Wertdatenqueue und eigener 50-ms-UI-Timer mit Batchgrenze 64; keine Form-/Elementpointer im Worker. | Netzwerkannahme allein ändert keinen Marker; GUI-Adapter arbeitet auf dem Fensterthread; Überlauf bleibt begrenzt. |
| FR-004 / BEST-004 | Eigenes `mqttMarked` samt getrenntem Rahmen in `lupe/lupeelement.h/.cpp`; vorhandene lokale Auswahl unverändert. | Alle vier Kombinationen beider Marker; Abbrechen/Verarbeiten/Kontextmenü überschreiben MQTT-Zustand nicht; Auflöseelement bleibt fachlich unverändert. |
| FR-005, FR-006 / BEST-001 | Tatsächliche Änderungen und Anfangsbericht über bestehenden Serializer; neues Topic /2 in bestehender Retain-/Repeat-Map. | Anfang 0 je Element, idempotente Kommandos, genau eine normale Änderungsausgabe, Retain/Wiederverbindung und regelmäßige Wiederholung. |
| FR-007, FR-008 | Eingehendes Topic /1 strikt vom ausgehenden /2 und Signal-Topics trennen; QoS 0/1, keine retained Kommandos, feste DUP-Historie je Verbindung. | Kein Relay des Kommandos; Ablehnung anderer Actions, Typfehler und Topickonflikte; DUP nach Gegenkommando/Reset nicht neu ausführen. |
| FR-009 | Bestehende anonyme CONNECT-Regeln erhalten; nur gültige Action-1-PUBLISH freigeben, kein neuer Setup-/Anmeldedialog. | Anonymer Client kann markieren; andere Actions bleiben gesperrt. |
| FR-010 | 4096 Eingangsereignisse und begrenzte Diagnosen; Überlaufzähler statt unbegrenzter Fehlerqueue. | Volle Queue nimmt nicht auf; keine positive Transportbestätigung für abgewiesenes Kommando, UI-Diagnose mit auswertbarer ID. |
| FR-011 / BEST-002 | Empfang erst nach UI-Initialisierung freigeben; Resetgeneration und Dialogsperre; Timer und Broker vor Elementen beenden. | Bestätigter/abgebrochener Reset, offene Dialoge, Close/Neustart, kein Nachlaufen alter Kommandos; Edit/FS-Edit unverändert. |
| FR-012 | Originaldokumente nach Implementierung gezielt um tatsächlichen Status ergänzen; Featureplan und Katalog verlinken. | Links, Richtungen, Parameter und Ausnahme konsistent; ungetestete Umsetzung nicht als abgenommen melden. |
| BEST-005 | ID aus vorhandenem Elementmodell übernehmen, Netzwerk prüft eine Kopie tatsächlich vorhandener IDs; UI löst erneut auf. | Keine umnummerierten IDs, keine Änderungen an `structs.h`, Datenquellen, Validator oder Loader. |

Die widersprüchliche Negationszeile wurde bereits gemäß Q2 entfernt. Die frühere pauschale Empfangsablehnung und Berechtigungsvorgabe werden nur im ausdrücklich beauftragten Umfang geändert. Aktuell besitzt der Code noch keinen Empfangspfad; diese Planung ist kein Implementierungsnachweis.

## Technical Context

**Language/Version**: C++20, vorhandenes CMake ab 3.28.

**Primary Dependencies**: Standardbibliothek, Winsock, Windows-IP-Helper, `Threads::Threads`, vorhandene Win32Form-/CadForm-/WindowTimer-Hilfen. Bereits vorhandenes externes Headerwerkzeug `../../tools/json.hpp` unverändert lesend einbinden; keine neue Laufzeitbibliothek, kein Paketdownload.

**Storage**: Flüchtige Empfangs-FIFO, feste Paket-ID-Bitmenge pro Client, unabhängiges Markierungsbool pro Lupenelement, bestehende topicbasierte Retain-Map. Keine Speicherung in Local CSV, MariaDB oder mrdb.

**Testing**: Vorhandene Prüfreihe `mqtt` um Parser/Empfang erweitern; fokussierte neue Prüfreihe `mqtt_markierung` für gemeinsamen Marker und UI-Adapter. Vorhandene Auswahltests in `tests/fahrstrassen_tests.cpp` als Bestandsschutz. Build, CTest und vollständige manuelle Abnahme ausschließlich durch Benutzer; Agent prüft statisch.

**Target Platform**: Windows-Desktop, IPv4, MQTT 3.1.1/Clean Session; gleiche Netzwerkbindung und Port 1883.

**Project Type**: Desktopanwendung mit eingebettetem MQTT-Server und UI-seitiger Simulation.

**Performance Goals**: UI-Abholung alle 50 ms, maximal 64 Ereignisse je Tick; keine Socket-I/O auf dem UI-Thread. Zustände weiter alle fünf Sekunden wiederholen. Keine harte Latenzzusage bei blockierter Windows-Nachrichtenschleife.

**Constraints**: Kommandopayload maximal 512 Byte, Topic maximal 64 Byte, Eingangsfifo maximal 4096 Ereignisse. Je Verbindung 65536 Paket-ID-Bits, Bit 0 unbenutzt. Bestehende Ausgangsqueue 4096, Puffer 1 MiB, 1024 ausgehende unbestätigte QoS-1-Nachrichten, 128 Filter und üblicherweise 63 Clients bleiben erhalten. Nur Parameter 0/1; kein Negieren, keine neuen anderen Actions, keine Authentifizierung für Action 1.

**Scale/Scope**: S vorhandene Signale und B vorhandene Blindziele erzeugen S + B Markierungszustände zusätzlich zu 2S bestehenden Signalzuständen. Die IDs von Signalen und Blindzielen werden nach erfolgreicher Darstellung registriert.

## Constitution Check

*Gate vor Phase 0 geprüft und nach Phase 1 erneut geprüft. Alle Gates bestanden; keine Ausnahme von der Constitution erforderlich.*

| Prinzip | Vor Phase 0 | Nach Phase 1 | Nachweis |
| --- | --- | --- | --- |
| I. Verbindliche Quellen | Bestanden | Bestanden | Originale gelesen, Q1–Q3 dokumentiert; Originaldateien bleiben beim Entwurf erhalten. |
| II. Bestandserhaltung | Bestanden | Bestanden | Nur Action 1/2, additive Empfangs-/Markierungsschnittstellen; bestehende Auswahl, Signalsetter und Versand-APIs erhalten. |
| III. Modernes C++20 | Bestanden | Bestanden | RAII, Pimpl, `std::string`, `std::optional`, begrenzte Container; neue Methoden lowerCamelCase/right const/trailing return types; kein manuelles new/delete. |
| IV. Architektur/Datenverträge | Bestanden | Bestanden | Netzwerk erhält nur Werte/ID-Kopie; UI besitzt Marker; keine Persistenzänderung. Berechtigungsausnahme ist ausdrücklich vom Benutzer beschlossen. |
| V. Verifikation ohne Build | Bestanden | Bestanden | Testentwurf und Prüfanleitung vorhanden; kein Agenten-Build, keine behauptete Laufzeitabnahme. |

## Project Structure

### Documentation (this feature)

```text
specs/003-element-markierungen/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── mqtt-markierungen.md
└── checklists/
    └── requirements.md
```

`tasks.md` wird erst mit `$speckit-tasks` erzeugt.

### Source Code (repository root)

```text
mqttmarking.h/.cpp              # Neu: Empfangsdatensätze, Parser und begrenzte Aufnahme
mqtttelegram.h/.cpp             # Vorhandenen Serializer um Action-Konstanten/Element-Topichelfer ergänzen
mqttbroker.h/.cpp               # Additive Empfangs-/Abhol-/Lebenszyklusfunktionen und Action-2-Ausgabe
lupe/lupeelement.h/.cpp         # Eigener Zustand und eigenständiger MQTT-Marker
lupeform.h/.cpp                # UI-Abholung, Anwendung, Initialzustand, Reset und Close
windowtimer.h                  # Vorhanden, unverändert wiederverwenden
simulationselection.h          # Bestehende lokale Auswahl unverändert erhalten
tests/mqtt_tests.cpp            # Parser-, Transport-, Zustands- und Überlaufregressionen
tests/mqtt_marking_tests.cpp    # Neu: Marker/GUI-Adapter und Typprüfung
tests/fahrstrassen_tests.cpp    # Bestehende Auswahlregressionen erhalten
CMakeLists.txt                 # Module/gezielten Testtarget einbinden
```

**Structure Decision**: Vorhandene flache Architektur erweitern. Ein internes Modul bündelt den begrenzten Kommandopfad; ein fokussiertes GUI-Testtarget isoliert CAD-/UI-Abhängigkeiten von den bisherigen Netzwerktests. Falls die UI-Abholung für Tests isoliert wird, erhält der produktiv verwendete Adapter ein internes `mqttmarkingdispatcher.h/.cpp`, ohne eine zweite Logik oder öffentliche Testschalter einzuführen. Bestehende Methoden werden nicht umbenannt oder entfernt; notwendige additive APIs sind Teil des ausdrücklich beauftragten Empfangsfeatures.

## Phase 0: Untersuchung und Entscheidungen

Abgeschlossen in [research.md](research.md). Geklärt sind Parserwahl, Duplikaterkennung, getrennte Darstellung, Initialisierung, Modalität, Lebensdauer und Fehlergrenzen. Die Recherche verwendet tatsächlichen Repositorycode einschließlich unverändertem JSON-Header; keine ungeklärte technische Auswahl und keine zusätzliche externe Recherche notwendig.

## Phase 1: Design und Verträge

- [data-model.md](data-model.md): genaue Feldidentitäten, Containergrenzen, Markierungs-/Empfangs-/Lebenszyklusregeln.
- [contracts/mqtt-markierungen.md](contracts/mqtt-markierungen.md): Topics, Payload, QoS, Ablehnungsverhalten und additive interne Schnittstellen.
- [quickstart.md](quickstart.md): überprüfbare Szenarien und Benutzerbefehle nach Implementierung/Build.

### Empfang und Ausführung

Der Broker bleibt bis zur vollständigen Elementinitialisierung für Kommandos gesperrt. Danach registriert LupeForm die IDs der vorhandenen Signale und Blindziele. Der Worker validiert MQTT-Rahmen, Topic, JSON und ID; er nimmt unter dem Mutex einen kompakten Ereignisdatensatz samt Generation auf. PUBACK bedeutet nur Aufnahme. Ein bekannter QoS-1-DUP wird erneut bestätigt, ohne einen zweiten Datensatz anzulegen. Kommandos werden niemals in der Zustands-Retain-Map gespeichert oder an Panelabonnenten gespiegelt.

Ein eigener UI-Timer entnimmt höchstens 64 Ereignisse. Eine Reentranz-/Dialogsperre verhindert Verarbeitung in modalen Reset-/Schließschleifen. Der UI-Thread prüft Generation/ID erneut, ändert nur den eigenen MQTT-Marker und meldet ausschließlich den erreichten Zustand. Bestehende Auswahl- und Fahrstraßenfunktionen werden dabei nicht aufgerufen. Setter und Diagnose dürfen keine unbehandelten Ausnahmen über den WindowTimer-Callback hinausreichen.

### Initialzustand, Ausgabe und Rückstau

Nach Erzeugung/Initialisierung jedes Signals und Blindziels eigenen Marker mit false bereitstellen und Action 2 mit 0 anbieten. Nach wirksamer Änderung genau einmal publizieren; bei gleicher Anforderung keine zusätzliche Änderungsausgabe. Der vorhandene Worker übernimmt Retain und Wiederholung ohne neuen Wiederholungstimer. Fehler bei Ausgabeaufnahme werden diagnostiziert und durch eine auf IDs von Signalen und Blindzielen begrenzte Menge aktueller Neuversuche aufgefangen. Dabei keine veralteten Nutzlasten nach Reset wiederverwenden und keine unbegrenzte Historie anlegen. Unter Ressourcenerschöpfung wird kein erfolgreicher Versand jedes Zwischenzustands zugesichert; nach Freigabe wird der aktuelle Istzustand erneut angeboten.

### Reset und Beenden

Bestätigter Reset setzt unter der Verarbeitungssperre eine neue Empfangsgeneration und verwirft davor aufgenommene Kommandos. Bereits aus der Queue entnommene alte Batches werden anhand der Generation unwirksam. Danach eigene MQTT-Marker auf false setzen, Änderungen melden und lokale Auswahl nach Bestand löschen. Neu danach aufgenommene Kommandos dürfen nach Freigabe ausgeführt werden. Eingangs-Paket-ID-Historie nicht löschen, solange die Clientverbindung besteht.

Bei bestätigtem Schließen Annahme sperren, Empfangstimer sowie bestehende Simulations-/Anzeigetimer stoppen, Queue verwerfen und Broker ausdrücklich zerstören/joinen, bevor UI-Elemente oder ToolForm freigegeben werden. Damit können auch bestehende Signal-Callbacks keinen bereits zerstörten Broker erreichen. Ein abgelehnter Dialog verändert keine Generation und keine Markierung. Neue Simulation bedeutet neue Broker-/Elementinstanzen, neue Anfangszustände und keine übernommenen Ereignisse.

### Verifikation und Abgrenzung

Parser- und Queuefehler deterministisch ohne laufenden Worker prüfen. Netzwerkregressionen nutzen temporäre lokale Ports und einen aktualisierten Testclient mit eingehendem QoS 0/1. DUP-Test muss ein zwischenliegendes Gegenkommando sowie Reset einschließen, damit bloße Idempotenz nicht als Duplikaterkennung durchgeht. GUI-Tests decken Signal und Blindziel, Rotation/Spiegelung und die vier Auswahl-/MQTT-Kombinationen ab; produktiver Adapter und Tests verwenden dieselbe Logik. Zusätzlich vollständiger LupeForm-Ablauf mit Dialogen und zwei Clients manuell durch Benutzer.

CMake bindet das neue Modul in Anwendung/Netzwerktests und den fokussierten UI-Testtarget ein. Keine Änderungen an `/cpp/tools/`, Schema, Loader oder `structs.h`. Nach Implementierung Originaldokumente gezielt auf tatsächlichen Stand bringen; kein neues allgemeines Befehlsframework, keine automatische Ausführung weiterer Actions und keine Änderung bestehender Signalzulassungsregeln.

## Complexity Tracking

Keine Constitution-Verletzung. Zusätzliche Komplexität ist durch zwei Threads, unabhängige Marker, explizite Empfangsgrenzen und sichere Lebensdauer begründet. Ein neuer gezielter Testtarget hält GUI-Abhängigkeiten aus der vorhandenen Netzwerkregression heraus. Berechtigungen werden ausschließlich im ausdrücklich genehmigten Umfang geändert.
