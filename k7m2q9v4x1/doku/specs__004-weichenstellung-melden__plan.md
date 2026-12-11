# Implementation Plan: Weichenstellung mit Action 6 melden

**Branch**: `master` | **Date**: 2026-12-07 | **Spec**: [spec.md](spec.md)

**Feature-Verzeichnis**: `specs/004-weichenstellung-melden` (unabhängig vom tatsächlichen Git-Branch).

**Input**: Feature specification from `specs/004-weichenstellung-melden/spec.md`

## Summary

Tatsächliche Stellungswechsel einer Weiche erzeugen je eine Action-6-Meldung. Die vorhandene Methode `getStellung()` bleibt maßgeblich. Ein optionaler Callback meldet Änderungen nach jedem einzelnen Motorschritt sowie nach Auffahren und Reset an das LupeForm. Dieses veröffentlicht JSON über die vorhandene Broker-Queue auf `estw3/elemente/<id>/6`. Retain bleibt aktiv; die regelmäßige Brokerwiederholung überspringt gezielt diese neuen Topics. Keine Anfangsausgabe, kein neuer Empfangspfad, keine Änderungen an Fahrstraßenlogik oder persistenten Daten.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Gelesene aktuelle Quellen: [Projektanweisungen](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Weiche: Stellung](../../.agents/weiche.md#stellung), [Zungenstellung](../../.agents/weiche.md#zungenstellung), [Verschluss](../../.agents/weiche.md#verschluss-einer-weiche), [Umlaufmelder](../../.agents/weiche.md#umlaufmelder), [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat), [Aktionen](../../.agents/telegramme.md#aktionen), [Signalzustände](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände), [MQTT-Vertrag](../../.agents/MQTT.md#telegrammvertrag), [MQTT-Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung), [Elementtypen](../../.agents/datenstrukturen.md#elementtypen), [Elementvalidierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten). Quellenstatus und vollständige Zuordnung stehen in [spec.md](spec.md#verwendete-quellen). Historische Berichte sind keine Sollquellen. Die Originaldokumente bleiben unverändert.

Die Prüfung von `getStellung()` bestätigt die fachliche Quelle. Der bestehende Broker wiederholt alle gespeicherten Zustände; die neue Ausnahme für Action 6 ist eine notwendige Implementierungsänderung aus FR-007, kein Widerspruch der Bestandsquellen. Die Topic-/Retain-Annahmen der Spezifikation bleiben erhalten. Keine ungeklärten fachlichen Entscheidungen.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001, FR-003; BEST-002 | Vergleich von `getStellung()` vor/nach jedem Motorschritt, Auffahren und Reset; Konstruktion ohne Meldung | Beide Richtungen, nachgeholte Schritte, unveränderte Zwischenlage, Auffahren, Reset |
| FR-002; BEST-001 | Bestehendes `Telegram`/JSON, neuer interner Element-Topichelfer | Exakte Action, ID, Wert und Topic; alle drei Werte |
| FR-004; BEST-003, BEST-006 | Callback nur für Weichen der Simulation; vorhandene Typ-ID und Element-ID; keine Eingriffe in Guards, Daten oder Anzeige | Abgewiesene Umstellung, Editor/FS-Edit, zwei Weichen, Umbenennung; bestehende Melder-/Fahrstraßentests |
| FR-005 | Bestehende Retain-Map je vollständigem Topic, keine Zusammenfassung der FIFO | Zwei Übergänge live, letzter Wert bei neuem Abonnement, Neustart ohne alte Werte |
| FR-006; BEST-004 | Begrenzte Queue, Diagnose im LupeForm, kein Rückrollen; Timer-/Memberlebensdauer erhalten | Fehler bei Aufnahme, fortlaufende Bewegung, Portkonflikt, Schließen/Wiederöffnen |
| FR-007; BEST-005 | Nur kanonische Action-6-Elementtopics von periodischer Wiederholung ausnehmen; QoS-DUP unverändert | Mehr als zehn Sekunden ohne neue Action 6 bei bestätigtem QoS 1; parallele Signalwiederholung; DUP separat |

## Technical Context

**Language/Version**: C++20, PowerShell für bestehende Spec-Kit-Skripte.

**Primary Dependencies**: Bestehende Win32Form-/CadForm-Bibliothek, Winsock, Windows-IP-Helper-API, Standardbibliothek; keine neue Laufzeitabhängigkeit.

**Storage**: Flüchtige begrenzte Broker-FIFO und Retain-Map; keine Änderungen an CSV, MariaDB, mrdb oder `structs.h`.

**Testing**: Bestehende C++-/CTest-Regressionen `mqtt`, `weiche_melder`, `rangierstrassen`, `zugstrassen`; neue Fälle im bestehenden MQTT-Testtarget. Builds und ausführbare Tests durch den Agenten gemäß Benutzerfreigabe vom 2026-12-07.

**Target Platform**: Windows Desktop, vorhandener IPv4-MQTT-3.1.1-Broker.

**Project Type**: Desktopanwendung mit eingebetteter Zustandsausgabe.

**Performance Goals**: Pro tatsächlichem Stellungswechsel genau ein nicht zusammengefasster FIFO-Eintrag bei verfügbarem Versand; keine Socketzugriffe oder Netzwarteschleifen im UI-/Simulationsthread. Pro Motorschritt nur Vorher/Nachher-Vergleich; Serialisierung nur bei Änderung.

**Constraints**: 4096 ausstehende Anwendungstelegramme; vorhandene 63 Clients, 128 Filter, 1024 unbestätigte Nachrichten pro Client und 1-MiB-Puffer bleiben maßgeblich. Passende Builds und Laufzeittests durch den Agenten. Getter und bestehende Methoden-/Broker-Signaturen bleiben unverändert. Begrenzte optionale Init-Callback-Erweiterung für den beauftragten Versand, keine allgemeinen API-Umbauten.

**Scale/Scope**: Weichen des geöffneten Simulationsprojekts; eine Retain-Nachricht pro Weichentopic nach erster Änderung. Keine neue maximale Projektgröße oder zusätzliche Zeitgarantie. Keine Abhängigkeit von der Umsetzung von Feature 003.

## Constitution Check

*GATE: Vor Phase 0 und nach Phase 1 geprüft.*

| Prinzip | Vor Phase 0 | Nach Phase 1 / Nachweis |
| --- | --- | --- |
| I. Verbindliche Quellen | Bestanden | Originalquellen mit Abschnittslinks und Quellenstatus; keine fachlichen Originale geändert |
| II. Begrenzung / Bestand | Bestanden | FR/BEST-Matrix; `getStellung()` wiederverwenden; optionale projektspezifische Init-Anbindung statt Änderung bestehender Methodensignaturen |
| III. C++20 / RAII | Bestanden | Bestehende Ownership, `std::function`, `std::string`, Mutex/RAII; neue Methoden lowerCamelCase und trailing return types; kein manuelles Ressourcenmanagement |
| IV. Architektur / Verträge | Bestanden | Modell → UI-Adapter → FIFO → Netzwerkthread; keine Netzwerkzugriffe auf Modelle; Signalvertrag und Datenquellen unverändert |
| V. Verifikation mit Builds und Laufzeittests | Bestanden | [quickstart.md](quickstart.md) trennt statische Prüfung, Agenten-Builds/-Tests und verbleibende manuelle Abnahme |

Keine begründungspflichtigen Ausnahmen. Die bestehende Schnittstelle wird um den für den angeforderten Versand erforderlichen optionalen Init-Callback ergänzt; weder bestehende Aufrufer noch Signaturen werden ersetzt. Keine neuen öffentlichen Testzugänge.

## Project Structure

### Documentation (this feature)

```text
specs/004-weichenstellung-melden/
├── spec.md
├── plan.md
├── tasks.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/mqtt-weichenstellung.md
└── checklists/requirements.md
```

[tasks.md](tasks.md) wurde durch `$speckit-tasks` aus diesem Entwurf abgeleitet. AGENTS.md und .agents/index.md verlinken die Feature-Artefakte entsprechend dem bestehenden Spec-Kit-Katalogmuster.

### Source Code (repository root)

```text
estw/weiche.h, estw/weiche.cpp       # Callback und Änderungsvergleich
lupeform.cpp                       # Simulationsadapter und Diagnose
mqtttelegram.h, mqtttelegram.cpp    # interne Element-Topics / Wiederholungsklassifikation
mqttweichenadapter.h               # gemeinsamer interner Versand-/Diagnoseadapter für UI und Tests
mqttbroker.cpp                     # enge Ausnahme in periodischer Schleife
mqttsignalqueue.h                  # bestehende Queuegrenze/Signalhelfer erhalten
tests/mqtt_tests.cpp                # Vertrags-, Modell- und Netzwerkregressionen
tests/weiche_melder_tests.cpp       # bestehende Anzeigeregression
CMakeLists.txt                     # Weichenmodell in MQTT-Testtarget aufnehmen
```

**Structure Decision**: Vorhandene Schichten und Testtargets erweitern; keine neue Bibliothek, kein neues Subsystem. `mqttbroker.h` und öffentliche Broker-Methoden bleiben unverändert.

Ein projektinterner, headerbasierter Versandadapter in `mqttweichenadapter.h` wird von LupeForm und MQTT-Tests identisch verwendet. Er erhält die Element-ID sowie Veröffentlichungs- und Diagnosefunktionen und liefert den typisierten Stellungs-Callback. Topic-/JSON-Erzeugung und das Fangen von Veröffentlichungsfehlern liegen gemeinsam in diesem Helfer. LupeForm bindet `MqttBroker::publish()` und `showSimulationMessage()`; Tests binden kontrollierte Funktionen. Dadurch ist die produktive Fehlerbehandlung ohne Einbindung des gesamten LupeForm in das MQTT-Testtarget prüfbar. Der Header benötigt keine zusätzliche Übersetzungseinheit oder neue öffentliche Broker-API.

## Phase 0: Untersuchung abgeschlossen

[research.md](research.md) dokumentiert Entscheidungen, Begründungen und Alternativen für Getter, Mutationspunkte, Callback, Topic/Serialisierung, Brokerwiederholung, Fehlerbehandlung und Tests. Eine unabhängige read-only Forschungsprüfung bestätigt die Änderungspfade und den Konflikt mit der pauschalen Wiederholung. Alle technischen Unbekannten sind aufgelöst.

## Phase 1: Entwurf abgeschlossen

[data-model.md](data-model.md) definiert Zustandsübergänge und Ownership. [MQTT-Vertrag](contracts/mqtt-weichenstellung.md) beschreibt Topic, Nutzlast, Retain und Wiederzustellung. [quickstart.md](quickstart.md) beschreibt die Abnahme einschließlich BEST-Regressionen. Implementierungsreihenfolge für die anschließende Aufgabenableitung: interne Topic-/Filterhelfer, Modellbenachrichtigung, Broker-Ausnahme, UI-Anbindung, gezielte Regressionen und Benutzerabnahme. Bestehende Datenvalidierung und Fahrstraßenregeln sind ausschließlich zu verifizieren, nicht erneut zu implementieren.

## Complexity Tracking

Keine Verstöße gegen die Constitution und keine zusätzliche Architekturkomplexität zu rechtfertigen. Implementierung und Regressionen sind ergänzt; der aktuelle Prüfstand steht in [quickstart.md](quickstart.md#implementierungs--und-prüfstand-2026-12-07). Der interne Aufnahmehelfer `enqueueMessage()` in `mqttsignalqueue.h` wird von `publish()` und dem Queuegrenztest verwendet. Der MQTT-Timeout beträgt nun 120 Sekunden für zusätzliche echte Motorläufe und Wiederholungsprüfungen. Build und alle vier vorgesehenen automatisierten Laufzeittests sind am 2026-12-07 bestanden; die gesonderte manuelle UI-Abnahme bleibt offen.
