# Implementation Plan: Weichenkommando K2 empfangen

**Branch**: `005-weichen-k2-empfangen` | **Date**: 2026-12-12 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/005-weichen-k2-empfangen/spec.md`

## Summary

Der vorhandene, auf K1 begrenzte MQTT-Kommandoempfang wird intern um K2 für Weichen erweitert. K2 wird mit denselben Größen-, Typ-, Topic-, Nutzlast-, Generations- und Duplikatprüfungen wie K1 aufgenommen, anschließend im Simulationsthread auf die vorhandenen Weichenregeln abgebildet. WUL und WUR verwenden eine gerichtete Umstellanforderung; WU leitet das Ziel bei Verarbeitung aus der fachlichen Iststellung ab und verlangt bei Stellung `0` Rechtslauf. Tatsächliche Stellungsänderungen werden weiterhin am bestehenden Weichenänderungsereignis erfasst, jedoch als aktuelle Meldung M101 mit Action 101 statt der veralteten Action 6 veröffentlicht. Retain bleibt erhalten; regelmäßige Weichenwiederholung nicht.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Die [Projektanweisungen](../../AGENTS.md), der [Dokumentationskatalog](../../.agents/index.md), die Constitution und die in [spec.md](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich) ausgewählten Originalabschnitte wurden gelesen. Originaldokumente unter `.agents/` bleiben unverändert.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001 bis FR-003, BEST-002, BEST-003, BEST-006 | K2 nur für vorhandene Weichen der aktiven Simulation parsen und verarbeiten. WUL/WUR über `Weiche::requestStellung()`; WU aus aktuellem `getStellung()` ableiten, wobei `0` rechts ergibt. Schutz- und Motorregeln bleiben im Modell. | Parser- und Modelltests für `-1/0/1`, alle drei Ausgangsstellungen, gesperrte und aufgefahrene Weichen; bestehende Fahrstraßenregressionen. |
| FR-004 bis FR-007, BEST-001, BEST-002 | Den vorhandenen Stellungscallback beibehalten, aber Telegramm und Topic auf Action 101 umstellen. Jede tatsächliche Änderung bleibt einzeln und in Reihenfolge erhalten; keine neue Anfangsausgabe oder Fünf-Sekunden-Wiederholung. | MQTT-Regressionen für Übergänge `-1→0→1`, Rückrichtung, Auffahren, Reset, Retain und ausbleibende periodische Wiederholung. |
| FR-008 bis FR-012, BEST-004, BEST-005 | Den bestehenden K1-Empfang als gemeinsamen begrenzten Kommandoeingang erweitern. Generationsprüfung, QoS-1-Duplikaterkennung, Retain-Ablehnung, Projekt-/Typprüfung und Simulationslebensdauer gemeinsam verwenden. Nur K1 und K2 werden anonym angenommen; M101 bleibt Eingang mit Ablehnung. | Brokertransporttests für gültiges K2, falsche Action/ID/Typ/Parameter, RETAIN, QoS-1-DUP, Queuegrenze, Generation nach Reset und M101 als Eingang. |
| BEST-001, BEST-004, BEST-005, FR-011 | Fehler werden über den vorhandenen Simulationsdiagnosepfad gemeldet; Transportbestätigung bleibt von fachlicher Ausführung getrennt. Vollzogene Weichenmutationen werden bei Versandfehlern nicht zurückgenommen. | Adapter-/Queuefehlerfälle und Diagnoseprüfung; vollständiger MQTT-Testlauf. |
| Constitution Prinzip V | Agent führt nach Implementierung Build und passende CTest-Läufe aus; LAN-/UI-Abnahme bleibt getrennt ausgewiesen. | `estw_mqtt_tests`, `weiche_melder`, Rangier-/Zugstraßenregressionen und Haupt-Build. |

Der zentrale fachliche Widerspruch aus der Spezifikation ist aufgelöst: Für dieses Feature gilt ausschließlich M101/Action 101. Der bisherige Action-6-Pfad wird migriert; er bleibt kein paralleler Vertragsweg. Die anonyme Ausnahme wird nur von K1 auf K1 und K2 erweitert.

## Technical Context

**Language/Version**: C++20  
**Primary Dependencies**: Vorhandener Winsock-basierter eingebetteter MQTT-3.1.1-Server, nlohmann-json aus dem Projekt-Toolbestand, Win32/WindowTimer  
**Storage**: Keine neue Persistenz; vorhandene Broker-Retain-Map nur für die Lebensdauer der Simulation  
**Testing**: CTest/Ninja; `estw_mqtt_tests`, `weiche_melder`, vorhandene Fahrstraßenregressionen  
**Target Platform**: Windows-Desktop mit IPv4, bestehender Port 1883 und Win32-Simulation  
**Project Type**: Bestehende native C++-Desktopanwendung  
**Performance Goals**: Kommandoaufnahme mit begrenztem Verarbeitungstakt; höchstens 64 Ereignisse je bestehendem Simulationstick; keine Verzögerung oder Blockade des Weichenmodells durch Netzwerk-I/O  
**Constraints**: Maximal 4096 ausstehende Kommandoereignisse, 1-MiB-Puffer, 63 Clients, QoS 0/1, keine neue Authentisierung, Netzwerkthread ohne Modellzugriff, C++20-Regeln  
**Scale/Scope**: K1 bleibt unverändert verfügbar; genau ein zusätzlicher Empfangsfall K2 und die Migration einer bestehenden Weichenstellungsmeldung auf Action 101

## Constitution Check

*GATE: Vor Phase 0 bestanden.*

- **I. Verbindliche Quellen**: Bestätigt. Originaldokumente, relevante Querschnittsthemen und der dokumentierte Widerspruch wurden geprüft; offene fachliche Klärung besteht nicht.
- **II. Bestandserhaltung**: Bestätigt. K1, Signalversand, Schutzregeln, lokale Bedienung, Elementdaten und Lebensdauer bleiben unverändert; M101 ist eine ausdrücklich beauftragte Ablösung von Action 6.
- **III. Modernes C++20**: Bestätigt. Änderungen erfolgen nach vorhandenen RAII-, C++20- und CMake-Mustern; keine neue Besitz- oder Buildstruktur.
- **IV. Architektur und Datenverträge**: Bestätigt. JSON, Topics, Threadgrenzen, Simulationselemente und bestehende Datenvalidierung werden wiederverwendet. Keine Datenmigration.
- **V. Verifikation**: Bestätigt. Plan und Quickstart fordern Agenten-Builds und automatisierte Regressionen; manuelle LAN-/UI-Abnahme wird getrennt.

## Project Structure

### Documentation (this feature)

```text
specs/005-weichen-k2-empfangen/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── mqtt-weichenkommandos.md
└── tasks.md              # nicht durch $speckit-plan erzeugt
```

### Source Code (repository root)

```text
mqttbroker.h/.cpp          # gemeinsamer K1/K2-Empfang, Generation und Diagnose
mqttmarking.h/.cpp         # bestehende K1-Prüfung; allgemeiner Parser-/Event-Vertrag wird begrenzt erweitert
mqtttelegram.h/.cpp        # Action-101-Konstante, Elementtopic, Wiederholungsfilter
mqttweichenadapter.h       # unverändertes Muster, M101-Erzeugung
estw/weiche.h/.cpp         # vorhandene Stellungs- und Umstellmethoden bleiben Quelle des Zustands
lupeform.h/.cpp            # K1/K2-Freigabe, Abholen und Ausführung im Simulationsthread
tests/mqtt_tests.cpp       # Parser, Transport, M101, K2, Retain und Fehlerfälle
CMakeLists.txt             # nur falls für neue interne Quelldatei erforderlich
```

**Structure Decision**: Bestehende Broker-, Adapter-, Modell- und LupeForm-Schichtung beibehalten. Keine neue dauerhafte Datenkomponente oder parallele Brokerinstanz. Neue interne Hilfstypen dürfen innerhalb des vorhandenen MQTT-Kommandopfads entstehen; vorhandene K1-Verträge und Tests bleiben ausführbar.

## Complexity Tracking

Keine Constitution-Verletzung oder Abweichung erforderlich.

## Phase 0 Research Result

Alle technischen Unbekannten sind in [research.md](research.md) aufgelöst. Es verbleibt kein `NEEDS CLARIFICATION`.

## Phase 1 Design Result

- Laufzeitmodell und Zustandsübergänge: [data-model.md](data-model.md)
- K2/M101-Vertrag: [contracts/mqtt-weichenkommandos.md](contracts/mqtt-weichenkommandos.md)
- Prüfablauf: [quickstart.md](quickstart.md)

## Constitution Check (Post-Design)

- **I**: Bestandsquellen, Widerspruchsauflösung und konkrete Links sind in allen Entwurfsartefakten rückverfolgbar.
- **II**: K2 erweitert nur den beauftragten Empfang; M101 ersetzt Action 6. Alle übrigen Actions und persistenten Daten bleiben außerhalb.
- **III**: Der Entwurf verändert ausschließlich vorhandene C++20-Bestandteile und führt keine externe Abhängigkeit oder manuelle Ressourcenverwaltung ein.
- **IV**: Modellmutationen bleiben im Simulationsthread; Broker und MQTT-Parser enthalten keine Modellreferenzen. Der vorhandene Datenvertrag wird nicht erweitert.
- **V**: Parser-, Modell-, Transport-, Wiederholungs-, Build- und Fahrstraßenprüfungen sind im Quickstart konkret verankert.

**Gate result**: Bestanden; das Feature ist bereit für `$speckit-tasks`.
