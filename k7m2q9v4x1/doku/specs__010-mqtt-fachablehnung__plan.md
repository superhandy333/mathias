# Implementation Plan: MQTT-Kommandos fachlich ablehnen

**Branch**: `master` | **Date**: 2026-12-13 | **Spec**: [spec.md](spec.md)

**Input**: `specs/010-mqtt-fachablehnung/spec.md`

Das Setup meldet `010-mqtt-fachablehnung` als Feature-Auswahl; `git branch --show-current` bestätigt `master`. Es wird kein Branch angelegt oder gewechselt.

## Summary

Formal gültige K1–K8/K13 mit unbekannter Element-ID erhalten bei QoS 1 PUBACK und lassen die Verbindung offen. Eine separate M999-Antwort enthält ID, ursprüngliche Action und Fehlerkennung. Der Broker entscheidet anhand seiner synchronisierten ID-Mengen, ohne Simulationsobjekte zu lesen. Ein privater, begrenzter Ereignisversand ergänzt den vorhandenen Retain-Versand; bestehende öffentliche Brokerschnittstellen und Modelloperationen bleiben erhalten.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Gelesen wurden [Projektanweisungen](../../AGENTS.md), [Katalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md) und die folgenden Quellen. Originaldokumente bleiben unverändert.

| Quelle / Status | Entwurfsbezug |
| --- | --- |
| [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat), [Kommandos/Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen), [Aktionen](../../.agents/telegramme.md#aktionen): fachliche Originalquelle | BEST-001/002; M999 mit zusätzlichem `command_action` ist die ausdrückliche Erweiterung aus Feature 010 FR-007. |
| [MQTT-Vertrag](../../.agents/MQTT.md#telegrammvertrag), [Empfang](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs), [Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung): Transport-/Betriebsquelle | BEST-003/004/006; QoS, Duplikate, Threadgrenze, Kapazitäten und Lebensdauer erhalten. |
| [Elementtypen](../../.agents/datenstrukturen.md#elementtypen), [Elementvalidierung](../../.agents/rules_isvalid_estwdata.md#in-element), [Laden](../../.agents/lademechanismus_daten.md): Querschnittsvorgaben | BEST-005; `Element.Id`, `ProjektId`, `TypId` mit `structs.h` abgeglichen. Nur aktive ID-Mengen, keine Datenmigration. |
| [Lupe-Simulation](../../.agents/lupeform.md#simulation), [Projektüberblick](../../.agents/estw.md#1-überblick-über-estw3): Lebenszyklus und Bedienung | Stop/Reset und vorhandene Diagnoseübergabe verwenden. |
| [Feature 009](../009-restliche-telegrammaktionen/spec.md#functional-requirements): umgesetzte Feature-Spezifikation | Aktuell freigegebene K1–K8/K13 und bestehende Modellprüfungen erhalten. |

Die Originaltexte enthalten ältere Aussagen zur vollständigen PUBLISH-Abweisung, zur alleinigen K1-Freigabe und zu Signal-Actions 20/21. Die später ausdrücklich spezifizierten Features 005–009 konkretisieren diese Erweiterungen; Feature 010 ändert nur den unbekannte-ID-Pfad und ergänzt M999. Die ältere Behauptung, Empfang sei nicht implementiert, ist kein aktueller Implementierungsauftrag. Die M999-Lücke der Aktionstabelle und die Abweichung vom bisherigen Verbindungsabbruch sind durch die geklärte Feature-Spezifikation gedeckt. Historische Prüfstände belegen keinen Test dieser neuen Planung.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001–004; BEST-003/005 | `Impl::handlePublish`: erst Flags/Parser/Freigabe, dann getrennte Adressklassifikation. Unbekannt: PUBACK bei QoS 1, keine Kommandowirkung, kein `client.dead`. | Beide QoS, exakte Paket-ID, PING und gültiges Folgekommando auf derselben Verbindung; kein ausführbares Queueereignis. |
| FR-005–007; BEST-001/002 | Privater Antwortdatensatz und eigener Serializer für genau vier Ganzzahlfelder, Topic `estw3/antworten/<id>/999`. | Alle freigegebenen Actions einschließlich K13; JSON numerisch vergleichen, Topic, Ausschluss als Eingabe. |
| FR-008; BEST-003 | Bestehendes `acceptedPacketIds` auch bei unbekannter ID vor Antwortaufnahme setzen; vorhandenen DUP-Pfad behalten. | DUP erneut PUBACK, keine zweite M999; Nicht-DUP mit gleicher Paket-ID ist neues Ereignis. |
| FR-009; BEST-006 | Parser, Größenprüfung, nicht freigegebene und retained Eingaben unverändert. Bekannte ID falschen Typs bleibt bisheriger Abweisungsfall. | Negativmatrix einschließlich M999 als Eingabe, keine M999 auf diese Fälle. |
| FR-010; BEST-004 | Separate Antwortqueue maximal 4096; Fehlerdiagnose und Überlaufzähler, keine Rücknahme der Annahme. Ereignisse nie retained oder periodisch. | Deterministische Queuegrenze, Fehlerbehandlung, Late Subscribe, Wiederholung, Reset/Stop/Restart. |

## Technical Context

**Language/Version**: C++20, gemäß übergeordneter AGENTS.md; right const, trailing return types, RAII.

**Primary Dependencies**: Vorhandene Win32Form-Bibliothek, Winsock, Windows-IP-Helper, vorhandenes nlohmann JSON aus `../../tools/json.hpp`; keine neue Bibliothek.

**Storage**: Nur flüchtige brokerinterne Antwortqueue; CSV/MariaDB/mrdb und persistente Strukturen unverändert.

**Testing**: Bestehende C++-Testprogramme und CTest `mqtt`, `mqtt_markierung`; interne Queuehelfer für deterministische Kapazitäts-/Fehlerprüfung.

**Target Platform**: Windows, bestehendes CMake-/Ninja-/Clang-Buildverzeichnis `build`.

**Project Type**: Desktopanwendung mit eingebettetem MQTT-3.1.1-Broker.

**Performance Goals**: Bestehende Grenzwerte erhalten; keine zusätzliche Latenzzusage. PUBACK hängt nicht vom UI-Tick oder der Antwortzustellung ab. Keine Warteschleifen oder unbegrenzte Nachlieferung.

**Constraints**: 63 Clients, 128 Filter/Client, 1024 Inflight-Nachrichten/Client, 1 MiB Ein-/Ausgabepuffer, je höchstens 4096 Anwendungs-Sende-, Empfangs- und Antwortqueueeinträge. Topic maximal 64, Kommando-JSON maximal 512 Byte. Kein Socket-I/O im UI-Thread, keine Simulationsobjekte im Netzwerkthread.

**Scale/Scope**: Ein aktives Projekt pro Broker; K1–K8/K13; ausschließlich unbekannte ID als Fehlerwert 1. Keine Erfolgsantworten, weiteren Fehlercodes, neuen Berechtigungen oder Paneländerungen.

## Constitution Check

*Vor Phase 0 und nach Phase 1 geprüft.*

| Prinzip / Gate | Vor Forschung | Nach Entwurf |
| --- | --- | --- |
| I: Quellen gelesen, Widersprüche benannt, keine ungeklärte fachliche Entscheidung | PASS | PASS: Quellen und Abweichungen oben, Entscheidungen in research.md. |
| II: Begrenzter Umfang, BEST-Regeln, Aufruferprüfung, öffentliche Schnittstellen | PASS | PASS: Änderungen privat; vorhandene Overloads und bekannte Typfehler bleiben erhalten. |
| III: C++20, RAII, bestehendes target-basiertes CMake | PASS | PASS: keine neue Besitzarchitektur oder Compilerfestlegung. |
| IV: Architektur und Datenverträge | PASS | PASS: ID-Snapshots, getrennte Threads, kein Persistenzwechsel; M999 ausdrücklich spezifiziert. |
| V: Nachvollziehbare Verifikation | PASS | PASS: Agenten-Builds/Laufzeittests vorgesehen; manuelle Panelabnahme getrennt. |

Keine Ausnahme erforderlich. Keine offenen `NEEDS CLARIFICATION`-Punkte.

## Project Structure

### Documentation (this feature)

```text
specs/010-mqtt-fachablehnung/
├── spec.md
├── plan.md
├── tasks.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/mqtt-m999.md
└── checklists/requirements.md
```

Die [Aufgabenliste](tasks.md) wurde mit `speckit-tasks` abgeleitet; ihre Erstellung ist kein Implementierungsnachweis.

### Source Code (repository root)

```text
mqttbroker.cpp          # Empfang, Antwortqueue, Zustellung, Lebenszyklus
mqttbroker.h            # vorhandene öffentliche API bleibt bestehen
mqtttelegram.h/.cpp     # interne M999-Konstanten und Serialisierung
mqttmarking.h/.cpp      # vorhandener Kommando-Parser; Action-Zuordnung berücksichtigen
mqttresponsequeue.h     # geplanter interner, deterministisch prüfbarer Queuehelfer
mqttsignalqueue.h       # bestehender Retain-Zustandsversand bleibt erhalten
lupeform.cpp            # bestehende Freigabe, Diagnose, Reset und Stop: Aufruferprüfung
structs.h               # bestehende ID-/Typquelle; keine Schemaänderung
tests/mqtt_tests.cpp    # Drahtvertrag, QoS, Duplikate, Queue und Lebenszyklus
tests/mqtt_marking_tests.cpp # bestehende Markierungsregression
CMakeLists.txt          # vorhandene Ziele nutzen
```

**Structure Decision**: Bestehendes Einzelprojekt erweitern. Ein neuer privater Queuehelfer ist nur für Antwortaufnahme und deren Fehlerfälle vorgesehen; keine öffentliche Antwort-API oder zusätzliche Anwendung.

## Phase 0: Forschung

[research.md](research.md) dokumentiert die Quellcodeuntersuchung einschließlich Forschung durch einen gemäß Skill beauftragten Forschungsagenten. Aufgelöst sind Adressklassifikation, Drahtaktionsabbildung, PUBACK/DUP-Reihenfolge, Ereignisversand, Überlauf und Lebenszyklus. Lokaler Quellcode und Projektverträge genügen; keine neue Technologieentscheidung.

## Phase 1: Design und Verträge

1. [Datenmodell](data-model.md): privater Antwortdatensatz, aktive ID-Mengen und Zustandsübergänge.
2. [MQTT-Vertrag](contracts/mqtt-m999.md): M999, QoS, Abonnements, Duplikate und Überlastgrenzen.
3. [Prüfanleitung](quickstart.md): ausführbare Build-/CTest-Befehle und überprüfbare Szenarien.

Die bestehende Diagnoseübergabe über `ElementEvent` bleibt; neue Antwortüberläufe erhalten eine unterscheidbare Diagnose. Die UI stellt keine M999 selbst zu. Die Implementierung muss Reset/Stop und Übergabe an Clientpuffer unter demselben Mutex serialisieren; bloßes Leeren der Queue genügt nicht.

## Complexity Tracking

Keine Constitution-Verletzung. Eine eigene private Ereignisqueue vermeidet den Umbau aller bestehenden Zustands- und Signalqueueaufrufer. Die zusätzlichen maximal 4096 kleinen Datensätze sind begrenzt und werden nicht persistent gespeichert.
