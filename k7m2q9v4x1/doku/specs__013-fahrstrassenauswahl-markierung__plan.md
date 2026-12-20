# Implementation Plan: Fahrstraßenauswahlmarkierung

**Branch**: `master` (Spec-Kit-Auswahl: `013-fahrstrassenauswahl-markierung`) | **Date**: 2026-12-20 | **Spec**: [spec.md](spec.md)

**Input**: `specs/013-fahrstrassenauswahl-markierung/spec.md`

Das Setup meldet den Featurepfad als Branchbezeichner. `git branch --show-current` bestätigt weiterhin `master`; es wurde kein Branch angelegt oder gewechselt. `.specify/feature.json` ist maßgeblich.

## Summary

K1 und M100 werden von einem eigenständigen MQTT-Zustand auf die gemeinsame Fahrstraßenauswahl ausgerichtet. Lokale Klickauswahl und K1 verwenden dieselbe begrenzte Auswahloperation, dieselbe Darstellung und dieselben Zustandsübergänge. Die bisherige allgemeine Markierung aus Edit-/Fahrstraßen-Edit bleibt als separater Zustand erhalten. K1 an einem vorhandenen falschen Elementtyp wird unter Beibehaltung des Transportannahmepfads über M999 mit `value=2` abgewiesen. Signale und Blindziele erhalten einen transformierten Rechteckrahmen; Magenta dient bis zur späteren fachlichen Farbfestlegung als austauschbare vorläufige Farbe.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Gelesen wurden [Projektanweisungen](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md) und alle in [spec.md](spec.md#verwendete-quellen) aufgeführten Originalabschnitte. Maßgeblich sind insbesondere [Telegramme](../../.agents/telegramme.md#kommandos-und-meldungen), [MQTT-Empfang](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs), [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl), [Fahrstraßen-Edit](../../.agents/fahrstrasseneditmodus.md#toolform), [Elementtypen](../../.agents/datenstrukturen.md#elementtypen) und [Fahrstraßenlogik](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung). Feature 003 und 010 beschreiben den aktuellen Istvertrag; die ausdrücklich beauftragte Sollabweichung ist in der Feature-Spezifikation festgehalten.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001, FR-010; BEST-005 | `LupeElement` behält `marked`/Kreis für allgemeine Markierung und erhält einen klar benannten, unabhängigen Fahrstraßenauswahlmarker. Lokale Editorpfade bleiben unberührt. | Direktes Setzen/Löschen beider Zustände an Signal und Blindziel; vorhandene Edit-/Fahrstraßen-Edittests. |
| FR-002, FR-006, FR-008, FR-009; BEST-004 | `SimulationSelection` wird zum gemeinsamen fachlichen Auswahlzustand. Eine zentrale Operation liefert hinzugefügte und entfernte IDs; lokaler Klick und K1 verwenden dieselbe Operation. | Auswahlgrenzen, Reihenfolge, drittes Element, Verarbeitenstatus, idempotente K1-Zustände und M100-Übergänge. |
| FR-003 bis FR-005; BEST-006 | Zulässige K1-IDs bleiben Signale und Blindziele. Alle bekannten Element-IDs werden für die Typklassifikation benötigt; fremde Typen gelangen nicht als ausführbare K1 in die Auswahl. | Parameter-/Typmatrix für alle vorhandenen Elementtypen; 0 und 1 in beide Richtungen. |
| FR-007; BEST-003 | Broker klassifiziert bekannten falschen Typ als formale Annahme mit fachlicher Ablehnung. `CommandRejection` erhält einen variablen Fehlerwert; M999 `1` bleibt unbekannte-ID-Fall, `2` steht nur für K1 mit unzulässigem Elementtyp. | QoS 0/1, PUBACK, offene Verbindung, genau ein M999, keine Elementwirkung, M999 nicht retained. |
| FR-008, FR-014; BEST-001, BEST-002, BEST-007 | M100 wird ausschließlich aus echten Auswahlübergängen veröffentlicht. Anfangszustand, Retain und vorhandene Fünf-Sekunden-Wiederholung bleiben erhalten. Ein dritter Klick erzeugt mehrere zulässige tatsächliche Übergänge in korrekter Reihenfolge. | Initiales M100=0, Setzen/Entfernen, lokales und K1-Setzen, idempotente Wiederholung, Reset und Retain-/Late-Subscribe-Pfad. |
| FR-011 bis FR-013 | Der bestehende separate Rechteckmarker wird als Fahrstraßenauswahlrahmen umbenannt und typgerecht positioniert; eine zentrale vorläufige Farbkonstante hält die spätere Änderung lokal. Transformation/Sichtbarkeit erfolgen durch den vorhandenen Element-CAD-Node. | Primitive-Geometrie, Sichtbarkeit, Rotation/Spiegelung im CAD-Test; manuelle Zoom-/Symbolabnahme. |
| FR-015, FR-016; BEST-001 bis BEST-007 | Dokumentationsänderungen betreffen Telegramm-, MQTT-, Lupen- und Editregeln sowie Test-/Prüfstand. Builds und relevante CTests führt der Agent aus; visuelle GUI-Abnahme bleibt manuell. | Agenten-Build, `mqtt`, `mqtt_markierung`, `mrdb`/Fahrstraßen-Editorpfad, anschließend manueller Prüfnachweis. |

## Technical Context

**Language/Version**: C++20; modernes target-basiertes CMake; bestehende Windows-Desktopstruktur.

**Primary Dependencies**: Vorhandene Win32Form-, CadForm-/GDI+- und MQTT/Winsock-Komponenten, nlohmann JSON aus `../../tools/json.hpp`, Standardbibliothek. Keine neue externe Bibliothek.

**Storage**: Ausschließlich flüchtige Auswahl- und Darstellungszustände der aktiven Simulation; Broker-Retainzustände bis zum Simulationsende. Keine Änderung an `structs.h`, CSV, MariaDB, mrdb oder Schema.

**Testing**: Bestehende C++-CTest-Programme. Parser/Broker/M999 werden in `tests/mqtt_tests.cpp`, Auswahl-/Darstellungszustände in `tests/mqtt_marking_tests.cpp`, gemeinsame lokale Bedien- und Fahrstraßen-Editorregeln in bestehenden MRDB-/Fahrstraßen-Tests geprüft. Visuelle Zoom-/Orientierungsabnahme erfolgt zusätzlich manuell.

**Target Platform**: Windows-Desktop, vorhandenes Clang/Ninja/LLVM-RC-Setup.

**Project Type**: Bestehende monolithische Desktopanwendung mit eingebettetem MQTT-3.1.1-Broker und CAD-gestützter Lupendarstellung.

**Performance Goals**: Auswahländerungen synchron im Simulationstakt verarbeiten; je K1 einen bestimmten Zielzustand und höchstens die durch die bestehende Zwei-Element-Regel notwendigen M100-Übergänge erzeugen. Kein zusätzlicher Polling- oder Animationstimer.

**Constraints**: Höchstens 64 Ereignisse pro Tick, 4096 Eingangs-/Antwortereignisse, Topic 64 Byte, K1-Nutzlast 512 Byte. Keine Simulations- oder Darstellungsobjekte im Netzwerkthread. Auswahl bleibt auf zwei IDs begrenzt. M100 bleibt Retain-/Wiederholungsmeldung. Allgemeine Markierung und Fahrstraßenauswahl müssen unabhängig löschbar sein.

**Scale/Scope**: Zwei Markierungsarten je Lupenelement; Fahrstraßenauswahl nur für vorhandene Signale/Blindziele. Eine neue M999-Variante für K1/falschen Typ. Keine neue Action, Persistenz oder Datenquelle.

## Constitution Check

*GATE vor Phase 0 und nach Phase 1 erneut geprüft.*

| Prinzip | Vor Phase 0 | Nach Phase 1 |
| --- | --- | --- |
| I – verbindliche Quellen | PASS: Katalog, Originale, Constitution und der ausdrücklich dokumentierte Widerspruch zu Feature 003 wurden gelesen. | PASS: Kein ungeklärter fachlicher Punkt; Quellstatus und Abweichung in Plan/Research genannt. |
| II – Bestandserhaltung | PASS: Allgemeine Markierung, Fahrstraßenlogik, MQTT-Lebenszyklus und M999 sind als `BEST-*` begrenzt. | PASS: Nur projektinterne Zustands-/Fehlerwert-Erweiterungen und Darstellung, keine unbeauftragte Broker- oder Datenmodellumstrukturierung. |
| III – C++20/RAII | PASS: Vorhandene C++20- und CAD-/MQTT-Architektur ist nutzbar. | PASS: Wertobjekte/Enums/Callbacks in bestehender RAII-Struktur; kein manueller Besitz oder Tool-Import. |
| IV – Architektur/Datenverträge | PASS: Active-Simulation-ID-Mengen, FIFO, Threadgrenze und CAD-Transformationsknoten sind vorhanden. | PASS: Keine Datenmigration; Broker kennt Typklassen, UI bleibt einzige Stelle der Simulations-/Darstellungsänderung. |
| V – Verifikation | PASS: Automatisierte und manuelle Prüfung ist in der Spezifikation vorgesehen. | PASS: Quickstart trennt ausführbare Agenten-Prüfungen von manueller Zoom-/UI-Abnahme. |

Keine unbegründete Gate-Verletzung.

## Project Structure

### Documentation (this feature)

```text
specs/013-fahrstrassenauswahl-markierung/
├── spec.md
├── checklists/
│   └── requirements.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
└── contracts/
    └── mqtt-k1-m100.md
```

`tasks.md` wird erst durch `$speckit-tasks` erzeugt.

### Source Code (repository root)

```text
simulationselection.h              # zentraler zweiwertiger Auswahlzustand und Übergänge
lupe/lupeelement.h/.cpp            # getrennte allgemeine und Fahrstraßenauswahlmarkierung
lupe/lupesignal.cpp                  # visuelle Symbol-/Rahmenbeziehung verifizieren
lupe/lupeblind.cpp                   # visuelle Dreieck-/Rahmenbeziehung verifizieren
lupeform.h/.cpp                      # lokaler/K1-Dispatcher, M100, Reset, Auswahlrahmen
mqttbroker.cpp                       # Typklassifikation und M999(value=2)
mqttresponsequeue.h                  # fachlicher Ablehnungsversand für variable Fehlerwerte
mqtttelegram.h/.cpp                  # M999-Vertrag und variabler Fehlerwert
tests/mqtt_tests.cpp                 # Parser, Broker, QoS, M999, M100-Vertrag
tests/mqtt_marking_tests.cpp         # unabhängige Markierungszustände und CAD-Primitive
tests/fahrstrassen_tests.cpp         # bestehender Fahrstraßen-Editpfad
CMakeLists.txt                       # vorhandene Testziele wiederverwenden
.agents/telegramme.md, .agents/MQTT.md, .agents/lupeform.md,
.agents/fahrstrasseneditmodus.md, .agents/index.md, AGENTS.md
                                     # beauftragte Dokumentationsnachführung
```

**Structure Decision**: Bestehende flache Projektstruktur und vorhandene Testziele weiterverwenden. Keine neue Markierungsschicht oder Datenquelle einführen; die fachliche Auswahlmenge liegt weiterhin in `SimulationSelection`, während die Darstellung in `LupeElement` verbleibt.

## Phase 0: Forschung

[research.md](research.md) dokumentiert die Entscheidungen zu Auswahlübergängen, K1-Dispatcher, M100-Erzeugung, M999(value=2), unabhängigen Zuständen, Rechteckrahmen, Transformation, Dokumentation und Tests. Alle technischen Unklarheiten wurden anhand des vorhandenen Codes aufgelöst.

## Phase 1: Entwurf

[data-model.md](data-model.md) definiert Auswahlzustand, Übergänge, Markierungsarten und M100/M999-Ereignisse. [MQTT-Vertrag](contracts/mqtt-k1-m100.md) beschreibt K1, M100, falsche Typen und Lebenszyklus. [quickstart.md](quickstart.md) enthält Build-, CTest-, Broker- und manuelle visuelle Prüfabläufe. Die Constitution-Gates sind nach diesem Entwurf erneut bestanden.

## Complexity Tracking

Keine Constitution-Verletzung. Ein minimaler variabler Fehlerwert in der vorhandenen M999-Wertstruktur ist erforderlich, damit unbekannte ID (`1`) und vorhandener falscher Typ (`2`) maschinenlesbar getrennt bleiben. Eine neue Antwort-Action oder ein paralleler Fehlerkanal würde Bestandsverträge unnötig erweitern.
