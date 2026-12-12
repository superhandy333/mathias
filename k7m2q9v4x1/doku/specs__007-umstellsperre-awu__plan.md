# Implementation Plan: Umstellsperre und AWU korrekt kombinieren

**Branch**: `007-umstellsperre-awu` | **Date**: 2026-12-12 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/007-umstellsperre-awu/spec.md`

## Summary

Der vorhandene WUS-Toggle der Weiche wird fachlich in gerichtete WUE/WUS-Zielzustände getrennt, ohne die lokalen Bestandskommandos zu entfernen. WUE wird dadurch bei stehender Weiche auch bei aufgefahrener Weiche oder Stellung `0` möglich; bei laufendem Motor wird WUE abgewiesen. WUS behält die vorhandenen Setzbedingungen für Endlage, Motor und Auffahrzustand bei. Der Auffahrvorgang wird präzisiert: Er stoppt einen laufenden Motor sofort und hält Stellung `0`. AWU hebt den Auffahrzustand nur bei entsperrter, unbesetzter Weiche sowie stehendem Motor und ohne Verschluss auf und stellt anschließend nach Bedienung AWU gerichtet die Endlage rechts (`Stellung=1`) ein. Auf MQTT-Ebene wird K5 mit `value=0/1` in den gemeinsamen Elementkommandoempfang aufgenommen. Jede tatsächliche Änderung der Umstellsperre erzeugt M105 auf Action 105; Retain bleibt bestehen, periodische Wiederholung entfällt.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Die [Projektanweisungen](../../AGENTS.md), der [Dokumentationskatalog](../../.agents/index.md), die Constitution und die in [spec.md](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich) referenzierten Quellen wurden gelesen.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001 bis FR-003, BEST-001, BEST-003 | Gerichteten K5-Wert `0/1` auf vorhandene Weiche anwenden. Interne setterorientierte Sperränderung verwenden; lokale WUS-Bedienung erhält kompatiblen Toggle-Wrapper. WUE darf bei Stellung `0`/Auffahren entsperren. | Parser-, Modell- und MQTT-Tests für WUE/WUS, idempotente Wiederholung, aufgefahrene Weiche und bestehende WUS-Endlagenregel. |
| FR-011, FR-012 | `Auffahren()` setzt Motorlauf auf `aus`, bevor der Auffahrzustand wirksam wird, und verhindert nachfolgende Motorbewegung bis zu einem neuen zulässigen AWU/WU. | Modelltest mit laufendem Motor und anschließendem Work-Zyklus; M101/M102 nur gemäß tatsächlichem Zustandswechsel. |
| FR-004, FR-005, BEST-004, BEST-005 | AWU weiterhin über `Weiche::AWU()` und dessen bestehende Umstellsperren-, Motor-, Verschluss- und Auffahrguards; Besetzt bleibt zwingender Guard. Nach erfolgreichem AWU wird gerichtet die Endlage rechts (`Stellung=1`) angefordert. | AWU-Tests für besetzt, gesperrt, Motorlauf, Verschluss und erreichte Endlage rechts; bestehende M101/M102-Sequenzen. |
| FR-006 bis FR-008, BEST-001, BEST-006 | Optionalen Umstellsperr-Callback am Modellzustandsübergang binden; M105 `0/1`, Retain und kein Fünf-Sekunden-Repeat. | Adapter-, Callback-, Retain-, late-subscribe- und Wiederholungsfiltertests. |
| FR-009, FR-010, BEST-002, BEST-006, BEST-007 | K5 in gemeinsame Weichen-ID-Menge und anonyme Empfangsfreigabe integrieren; M105 und K6+ abweisen; Generation/Queue/Lebensdauer unverändert. | JSON-/Topic-/QoS-1-/DUP-/Queue-/Reset-/Neustarttests und Datenvalidierungsregression. |
| Constitution Prinzip V | Agent-Build und passende CTest-Läufe ausführen; manuelle UI/LAN-Abnahme separat ausweisen. | Vollständiger Build, `mqtt`, `weiche_melder`, `rangierstrassen`, `zugstrassen`. |

Der Auftrag beseitigt keine Bestands-Umstellsperrenprüfung für AWU: Eine gesetzte Sperre bleibt AWU-Blocker. Geändert wird die Möglichkeit, sie im aufgefahrenen Zustand vor AWU per WUE zu entfernen.

## Technical Context

**Language/Version**: C++20  
**Primary Dependencies**: Vorhandener Winsock-MQTT-Broker, nlohmann-json, bestehender Elementkommando- und Weichenadapterpfad  
**Storage**: Keine neue Persistenz; M105-Retain nur für Brokerlebensdauer  
**Testing**: CTest/Ninja, `mqtt`, `weiche_melder`, `rangierstrassen`, `zugstrassen`  
**Target Platform**: Windows-Desktop, vorhandene Simulation und IPv4-MQTT-Broker  
**Project Type**: Bestehende native C++-Desktopanwendung  
**Performance Goals**: Maximal 64 Kommandoereignisse pro Simulationstick; bestehende Queuegrenze 4096; keine Modellzugriffe im Netzwerkthread  
**Constraints**: K5 mit exakt einem `value` aus `0/1`; gerichtete Sperränderung; WUE unabhängig vom Auffahrzustand, aber bei laufendem Motor abgewiesen; Auffahren stoppt Motor sofort und hält Stellung `0`; AWU blockiert bei Sperre, Besetzt, Motorlauf oder Verschluss; keine periodische M105-Wiederholung  
**Scale/Scope**: K5 und M105 ergänzen den bestehenden K1–K4-Elementempfang; keine weitere Action

## Constitution Check

*GATE: Vor Phase 0 bestanden.*

- **I. Quellen**: Bestätigt. Telegramm-, Weichen-, MQTT- und Datenquerschnittsquellen sowie Feature 006 wurden gelesen.
- **II. Bestandserhaltung**: Bestätigt. AWU, Stellungs-/Auffahrmeldungen, Motorlauf-, Verschluss- und Fahrstraßenregeln bleiben; nur WUE-Ausnahme, Besetzt-Guard, K5/M105 werden ergänzt.
- **III. C++20**: Bestätigt. Additive Callback-, Parser- und Wrapper-Erweiterungen, keine neue Besitzform.
- **IV. Architektur**: Bestätigt. Netzwerkthread parst nur; Modellzustand und Darstellung bleiben im Simulationsthread. Keine Persistenzänderung.
- **V. Verifikation**: Bestätigt. Parser, Modell, Broker, Retain, Fahrstraßen, Build und manuelle Abnahme sind vorgesehen.

## Project Structure

### Documentation (this feature)

```text
specs/007-umstellsperre-awu/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── mqtt-k5-m105.md
└── tasks.md              # nicht durch $speckit-plan erzeugt
```

### Source Code (repository root)

```text
mqttmarking.h/.cpp         # K5-Action, Wert 0/1, typisierter Event
mqttbroker.h/.cpp          # K5 in Weichen-ID-Menge, Diagnose und Queue
mqtttelegram.h/.cpp        # Action 105 und Wiederholungsfilter
mqttweichenadapter.h       # M105-Adapter
estw/weiche.h/.cpp         # gerichteter Sperrzielzustand, Motorstopp beim Auffahren, AWU-Guard, Callback
lupeform.h/.cpp            # K5-Ausführung und M105-Bindung
lupe/lupeweiche.cpp        # lokale WUS-Bedienung über kompatiblen Toggle-Pfad
tests/mqtt_tests.cpp       # K5/M105, WUE bei Auffahren, AWU/Besetzt, Retain und Fehler
```

**Structure Decision**: Bestehende K1–K4-Elementkommandoarchitektur erweitern. Die Weiche bleibt Besitzer des Sperrzustands; MQTT erzeugt keine Kopie. M105 entsteht am tatsächlichen Modellübergang.

## Complexity Tracking

Keine Constitution-Verletzung oder Abweichung erforderlich.

## Phase 0 Research Result

Alle technischen Unbekannten sind in [research.md](research.md) aufgelöst.

## Phase 1 Design Result

- Laufzeitmodell: [data-model.md](data-model.md)
- K5/M105-Vertrag: [contracts/mqtt-k5-m105.md](contracts/mqtt-k5-m105.md)
- Prüfanleitung: [quickstart.md](quickstart.md)

## Constitution Check (Post-Design)

- **I**: K5/M105 und die Feature-006-Abgrenzung sind auf konkrete Quellen rückführbar.
- **II**: Gerichtete Sperränderung ist ausdrücklich beauftragt; AWU-/Fahrstraßen-/Anzeigeverhalten bleibt.
- **III**: Der Entwurf bleibt additiv und C++20-konform.
- **IV**: Modellzustand wird nur im Simulationsthread verändert; keine Datenmigration.
- **V**: Automatisierte und manuelle Prüfpfade sind getrennt und messbar.

**Gate result**: Bestanden; das Feature ist bereit für `$speckit-tasks`.
