# Implementation Plan: Auswahlrahmen-Geometrie

**Branch**: `master` (Spec-Kit-Auswahl: `015-auswahlrahmen-geometrie`) | **Date**: 2026-12-20 | **Spec**: [spec.md](spec.md)

**Input**: `specs/015-auswahlrahmen-geometrie/spec.md`

Das Setup meldet den Featurepfad als Branchbezeichner. `git branch --show-current` bestätigt weiterhin `master`; `.specify/feature.json` ist maßgeblich.

## Summary

Die bestehende Fahrstraßenauswahlmarkierung behält Zustand, Farbe, K1/M100 und Unabhängigkeit der Markierungsarten. Ausschließlich die CAD-Geometrie des ungefüllten Rechteckrahmens wird korrigiert. Für Signal und Blindziel werden getrennte geometrische Profile verwendet, die horizontal eng an das jeweilige Symbol heranreichen. Beim Signal erhält der Rahmen vertikal mehr Luft, schließt weiterhin die
Gleislinie ein, und die namenseitige senkrechte Linie wird zwischen Signalfuß
und Bezeichnungstext positioniert. Alle Maße bleiben im transformierten Elementknoten, damit Rotation, Spiegelung und Zoom unverändert gemeinsam wirken.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Gelesen wurden [AGENTS.md](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md), [Fahrstraßenauswahl](../../.agents/lupeform.md#fahrstraßenauswahl), [Namenspositionen](../../.agents/lupeform.md#position-der-namensbeschriftungen), [Feature 013](../013-fahrstrassenauswahl-markierung/spec.md) und [Signalbilder](../../.agents/signalbilder-hl.md). Der Widerspruch zur früheren Umschließung des horizontalen Gleisbereichs ist in [spec.md](spec.md#widersprüche-und-offene-entscheidungen) ausdrücklich aufgelöst.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001, FR-003; BEST-001 bis BEST-003 | Das Signal erhält ein eigenes enges Rahmenprofil um das aktuelle vollständige Signalsymbol; vertikal mehr Freiraum. Keine Änderung an Auswahl-, K1- oder M100-Pfaden. | CAD-Primitive-Maße, Kombination mit allgemeinem Markerkreis, vorhandene MQTT-/Auswahlregressionen. |
| FR-002; BEST-001, BEST-003 | Das Blindziel erhält ein eigenes Rahmenprofil um das Dreieck; gemeinsame 100×50-Geometrie wird entfernt. | Primitive-Maße und Symbolkanten im Blindzieltest; bestehender `mqtt_markierung`-CTest. |
| FR-004 bis FR-007; BEST-002 | Rahmen bleibt im Element-CAD-Knoten. Die namenseitige Signal-Vertikale wird aus Symbol- und Namensbezug bestimmt; der Gleislinienabstand ist mindestens so groß wie der Signalfußabstand. Rotation/Spiegelung verwenden denselben Knoten. | Primitive-/Transformationstests für Signal und Blindziel; manuelle visuelle Prüfung aller Orientierungen. |
| FR-008; BEST-001 | Markerzustand, Farbe, Linienart und M100 bleiben unberührt. Nur geometrische Parameter werden typbezogen gesetzt. | Bestehende Auswahl-, M100-, K1-, M999- und Editor-Markierungstests erneut ausführen. |
| FR-009; BEST-003 | Automatische Geometrieregression plus getrennte manuelle Sichtprüfung. Prüfstand unterscheidet tatsächliche und offene Prüfungen. | `mqtt_markierung`, Build, relevante `mqtt`-/Editor-Regression; manuelle Zoom-/SVG-Abnahme. |

## Technical Context

**Language/Version**: C++20; vorhandenes target-basiertes CMake.

**Primary Dependencies**: Vorhandene CadForm/CadRect/CadNode-Objekte, Win32/GDI+, bestehende Testziele. Keine neue Bibliothek.

**Storage**: Keine Persistenz; Geometrie ist reiner flüchtiger Darstellungszustand.

**Testing**: `tests/mqtt_marking_tests.cpp` für CAD-Primitive und Markierungsunabhängigkeit; vorhandene `mqtt`, `mrdb_fahrstrassen` und Fahrstraßenregressionen. Manuelle Lupe-Abnahme für tatsächliche Lesbarkeit.

**Target Platform**: Windows-Desktop mit vorhandener Lupen-/CAD-Darstellung.

**Project Type**: Bestehende monolithische C++-Desktopanwendung.

**Performance Goals**: Keine wiederkehrende Berechnung; Geometrie wird bei Elementinitialisierung gesetzt und anschließend nur transformiert/sichtbar geschaltet.

**Constraints**: Rahmen bleibt ungefüllt, vorläufig Magenta, Linienstärke unverändert. Rotation, Spiegelung und Zoom dürfen nicht separat nachgerechnet werden. Auswahl- und MQTT-Logik werden nicht geändert.

**Scale/Scope**: Zwei typbezogene Geometrieprofile für Signal und Blindziel. Keine Änderung an Gleisen, Weichen, Auflöseelementen, Telegrammen oder Datenbanken.

## Constitution Check

*GATE vor Phase 0 und nach Phase 1 geprüft.*

| Prinzip | Vor Phase 0 | Nach Phase 1 |
| --- | --- | --- |
| I – verbindliche Quellen | PASS: Originaldokumente, Feature 013 und der Widerspruch wurden gelesen. | PASS: Der korrigierte Geometriebereich ist als gezielte Abweichung dokumentiert. |
| II – Bestandserhaltung | PASS: Nur Darstellungsparameter betroffen. | PASS: Auswahl-, MQTT- und Markierungszustände bleiben explizit unverändert. |
| III – C++20/RAII | PASS: vorhandene CAD-Ressourcen und bestehende API genügen. | PASS: Keine neue Ressource oder Besitzform; typbezogene Wertprofile. |
| IV – Architektur/Datenverträge | PASS: Darstellung ist vom Simulationsmodell getrennt. | PASS: Keine Daten- oder Telegrammänderung; vorhandener transformierter CAD-Knoten bleibt maßgeblich. |
| V – Verifikation | PASS: automatisierte und manuelle Prüfpfade sind vorgesehen. | PASS: Quickstart dokumentiert den erfolgreichen Build/CTest sowie die am 2026-12-20 mit `OK` bestandene visuelle Abnahme. |

Keine Gate-Verletzung.

## Project Structure

### Documentation (this feature)

```text
specs/015-auswahlrahmen-geometrie/
├── plan.md
├── spec.md
├── checklists/requirements.md
├── research.md
├── data-model.md
├── contracts/selection-frame-geometry.md
└── quickstart.md
```

`tasks.md` wird erst durch `$speckit-tasks` erzeugt.

### Source Code (repository root)

```text
lupe/lupeelement.h/.cpp
lupe/lupesignal.cpp
lupe/lupeblind.cpp
tests/mqtt_marking_tests.cpp
.agents/lupeform.md
.agents/index.md
AGENTS.md
```

**Structure Decision**: Gemeinsamen Auswahlrahmenzustand in `LupeElement` behalten, aber typbezogene Geometrieprofile bei der Initialisierung von `LupeSignal` und `LupeBlind` anwenden. Keine neue CAD-Schicht oder öffentliche API außerhalb des Projektkontexts.

## Phase 0: Untersuchung

[research.md](research.md) hält die symbolbezogenen Grenzen, den Namensbezug und die Alternative gemeinsamer versus typbezogener Geometrie fest. Keine offenen `NEEDS CLARIFICATION`.

## Phase 1: Entwurf

[data-model.md](data-model.md) definiert Geometrieprofile und Abstandsregeln. [Darstellungsvertrag](contracts/selection-frame-geometry.md) beschreibt die nach außen beobachtbaren Grenzen. [quickstart.md](quickstart.md) enthält Build-, CTest- und visuelle Prüfschritte. Die Constitution-Gates sind nach diesem Entwurf erneut bestanden.

## Complexity Tracking

Keine Constitution-Verletzung. Ein vorhandenes gemeinsames Rechteck genügt weiter; die zusätzliche typbezogene Geometrie ist deutlich kleiner als getrennte Zeichnungsimplementierungen je Signalbild oder ein neuer Darstellungsknoten.
