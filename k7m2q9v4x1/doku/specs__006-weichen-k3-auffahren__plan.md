# Implementation Plan: Weichen per K3/K4 behandeln und M102 melden

**Branch**: `006-weichen-k3-auffahren` | **Date**: 2026-12-12 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/006-weichen-k3-auffahren/spec.md`

## Summary

Der bestehende K1/K2-Elementkommandoempfang wird um die parameterlosen Weichenkommandos K3/AUFF und K4/AWU erweitert. Der Parser unterscheidet weiterhin strikt nach Action und Ziel-ID, akzeptiert für K3/K4 ausschließlich `id` und `action` ohne `value` und führt beide nur für Weichen der aktiven Simulation über den vorhandenen Simulationsthread aus. K3 ruft den vorhandenen Auffahrvorgang auf; K4 ruft den vorhandenen AWU-Vorgang mit allen vorhandenen Guards auf. Zusätzlich erhält die Weiche eine optionale Benachrichtigung ausschließlich bei tatsächlichen Änderungen ihres Auffahrzustands; diese wird als M102 auf Action 102 veröffentlicht. M101 bleibt die getrennte Meldung für Stellungsänderungen. M102 wird mit Retain gespeichert, aber nicht periodisch wiederholt.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Die [Projektanweisungen](../../AGENTS.md), der [Dokumentationskatalog](../../.agents/index.md), die Constitution und die in [spec.md](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich) referenzierten Originalabschnitte wurden gelesen. Originaldokumente unter `.agents/` bleiben unverändert.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001 bis FR-004, BEST-001 bis BEST-003 | K3 streng parameterlos parsen und in der Simulation ausschließlich auf eine vorhandene Weiche mit dem vorhandenen `Auffahren()` anwenden. Keine neuen AUFF-Guards oder Sollzustände. | Parser-, Typ-, Modell- und Brokertests; M101-Übergang aus Endlage nach `0`; idempotentes erneutes K3. |
| FR-005, FR-007 bis FR-009, BEST-003, BEST-005, BEST-006 | K4 streng parameterlos parsen und den vorhandenen `AWU()`-Ablauf samt Guards verwenden. Nicht aufgefahren, Motorlauf, Verschluss, Besetzt oder Umstellsperre führen zur Abweisung. | AWU-Modell-/UI-Queueprüfung, Blockierfälle und Fahrstraßenregressionen. |
| FR-006, FR-007, FR-012, BEST-004, BEST-007 | Optionale Auffahrzustandsbenachrichtigung an Weiche binden; M102 `0/1` bei tatsächlichem Übergang, auch durch lokale Bedienung, Reset oder AWU. Retain, keine Anfangsmeldung und keine Fünf-Sekunden-Wiederholung. | Broker-/Adaptertests für 0/1, beide Ursachenpfade, Reset, Retain/late subscribe und Wiederholungsfilter. |
| FR-009 bis FR-014, BEST-002, BEST-007, BEST-008 | Gemeinsamen K1/K2-Parser und die generationsgebundene Queue auf Actions 3/4 erweitern. K3/K4 teilen dieselbe Weichen-ID-Menge und anonyme Empfangsfreigabe; M101/M102 sowie K5+ bleiben Eingänge mit Ablehnung. | JSON-/Topic-/QoS-1-/Retain-/Generation-/Queuefehler und Lebensdauerfälle im MQTT-Test. |
| Constitution Prinzip V | Agent-Build, MQTT-Test sowie Weichen-, Rangier- und Zugstraßenregressionen ausführen und getrennt von manueller UI/LAN-Abnahme dokumentieren. | Vollständiger isolierter Build bei EXE-Sperre; CTest `mqtt`, `weiche_melder`, `rangierstrassen`, `zugstrassen`. |

Der bestehende Widerspruch zwischen historischer Dokumentation „nur K1“ und Feature 005/der Implementierung wird als aktuelle Bestandserweiterung behandelt. K3 und K4 erweitern genau diese begrenzte Ausnahme; andere Empfangsactions bleiben ausgeschlossen.

## Technical Context

**Language/Version**: C++20  
**Primary Dependencies**: Vorhandener Winsock-MQTT-3.1.1-Broker, nlohmann-json aus dem Projekt-Toolbestand, Win32-Form/WindowTimer  
**Storage**: Keine neue Persistenz; M102-Retain nur für die Lebensdauer des Brokers  
**Testing**: CTest/Ninja, bestehende `mqtt`, `weiche_melder`, `rangierstrassen`, `zugstrassen`  
**Target Platform**: Windows-Desktop mit IPv4 und bestehender eingebetteter Brokerbindung  
**Project Type**: Bestehende native C++-Desktopanwendung  
**Performance Goals**: Keine Netzwerk-I/O im Simulationsthread; höchstens 64 Ereignisse je Tick aus der bestehenden maximal 4096 Einträge großen Queue  
**Constraints**: K3/K4 strikt ohne `value`; keine Modellzugriffe im Netzwerkthread; keine öffentliche AWU-Signaturänderung; keine Anfangs- oder periodische M102-Wiederholung; vorhandene AWU- und AUFF-Guards unverändert  
**Scale/Scope**: K1/K2 unverändert; zwei zusätzliche Weichenkommandos K3/K4 und eine zusätzliche Zustandsmeldung M102

## Constitution Check

*GATE: Vor Phase 0 bestanden.*

- **I. Verbindliche Quellen**: Bestätigt. Telegramm-, Weichen-, MQTT-, Daten- und Fahrstraßenquellen wurden gelesen; M102 und K4 sind ausdrücklich auftraglich.
- **II. Bestandserhaltung**: Bestätigt. K1/K2, Signal-, M101-, Daten- und Fahrstraßenverhalten bleiben unverändert; AUFF/AWU-Logik wird wiederverwendet.
- **III. Modernes C++20**: Bestätigt. Nur additive interne Callback-/Enum-/Parsererweiterungen; keine neue Besitzform oder externe Bibliothek.
- **IV. Architektur und Datenverträge**: Bestätigt. Parser/Broker enthalten keine Modellreferenz; Simulation verarbeitet Kommandos, Callback erzeugt nur Veröffentlichung. Keine Schemaänderung.
- **V. Verifikation**: Bestätigt. Automatisierte Parser-, Broker-, Modell-, Fahrstraßen-, Build- und Laufzeittests sowie getrennte manuelle UI/LAN-Abnahme sind vorgesehen.

## Project Structure

### Documentation (this feature)

```text
specs/006-weichen-k3-auffahren/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── mqtt-k3-k4-m102.md
└── tasks.md              # nicht durch $speckit-plan erzeugt
```

### Source Code (repository root)

```text
mqttmarking.h/.cpp         # K1/K2/K3/K4-Parser und typisierte Elementkommandos
mqttbroker.h/.cpp          # gemeinsame Queue, Freigabe, K3/K4-Transport und Diagnose
mqtttelegram.h/.cpp        # M102-Action, Topic und periodische Wiederholungsgrenze
mqttweichenadapter.h       # M101- und M102-Erzeugungsadapter
estw/weiche.h/.cpp         # optionaler Auffahrzustands-Callback an AUFF/AWU/Reset
lupeform.h/.cpp            # K3/K4-Ausführung im Simulationsthread, M102-Bindung
tests/mqtt_tests.cpp       # Parser, AWU/Reset, M102, Retain, Fehler und Lebensdauer
```

**Structure Decision**: Bestehende MQTT- und Weichenarchitektur erweitern, keine neue öffentliche Broker- oder Modellschicht. Die bestehende gemeinsame Elementkommando-Queue bleibt die einzige Aufnahme. M102 wird wie M101 über einen projektinternen Adapter erzeugt.

## Complexity Tracking

Keine Constitution-Verletzung oder Abweichung erforderlich.

## Phase 0 Research Result

Alle technischen Unbekannten sind in [research.md](research.md) aufgelöst. Es verbleibt kein `NEEDS CLARIFICATION`.

## Phase 1 Design Result

- Laufzeitmodell und Zustandsübergänge: [data-model.md](data-model.md)
- K3/K4/M102-Vertrag: [contracts/mqtt-k3-k4-m102.md](contracts/mqtt-k3-k4-m102.md)
- Prüfanleitung: [quickstart.md](quickstart.md)

## Constitution Check (Post-Design)

- **I**: K3/K4/M102 sind aus der Aktionstabelle rückverfolgbar; fachliche und historische Quellen sind getrennt.
- **II**: K3/K4 ändern nur den ausdrücklich erweiterten Empfang. AUFF/AWU, Fahrstraßen- und Darstellungseffekte bleiben beim vorhandenen Modell.
- **III**: Der Entwurf erweitert vorhandene C++20-Strukturen additiv und ohne manuelle Ressourcenverwaltung.
- **IV**: Modellmutationen bleiben im Simulationsthread; M101/M102 sind rein ausgehende Zustandsmeldungen; Datenhaltung bleibt unverändert.
- **V**: Parser-, Modell-, Broker-, M101/M102-, Fahrstraßen-, Build- und manuelle Abnahmen sind im Quickstart getrennt.

**Gate result**: Bestanden; das Feature ist bereit für `$speckit-tasks`.
