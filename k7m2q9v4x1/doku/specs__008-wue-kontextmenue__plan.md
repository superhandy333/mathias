# Implementation Plan: WUE im Weichen-Kontextmenü

**Branch**: `008-wue-kontextmenue` | **Date**: 2026-12-12 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/008-wue-kontextmenue/spec.md`

## Summary

Das Weichen-Kontextmenü erhält im Simulationsmodus den gerichteten Befehl `WUE`
unmittelbar unter `WUS`. Der vorhandene WUS-Menüeintrag wird im Simulationsmodus
ebenfalls vom Toggle zu einem gerichteten Setzen des Sperrzustands. Ein Befehl wird
als nicht ausführbar behandelt, wenn der Zielzustand bereits vorliegt oder
`Weiche::setUmstellsperre()` die fachliche Änderung ablehnt. In beiden Fällen bleibt
der Zustand unverändert und der bestehende Simulationsmeldeweg gibt exakt
`<Elementname>,WUE,abgewiesen` beziehungsweise `<Elementname>,WUS,abgewiesen` aus.
Außerhalb der Simulation bleibt das bestehende WUS-Toggle erhalten und WUE wird
nicht angeboten.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Die [Projektanweisungen](../../AGENTS.md), der [Dokumentationskatalog](../../.agents/index.md),
die Constitution und die in [spec.md](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich)
referenzierten Quellen wurden gelesen.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001, BEST-002 | `LupeWeiche::GetMenuItemList()` ergänzt ausschließlich im Simulationsmodus `WUE` direkt nach `WUS`; bestehende Einträge und ihre relative Reihenfolge bleiben. | Menülisten-Test mit WUS/WUE/AWU in exakter Reihenfolge und Regression bestehender Einträge. |
| FR-002, FR-004, BEST-004 | Im Simulationsmodus rufen WUS und WUE gerichtete Zielzustände `true` und `false` auf. Die bestehende Fachlogik von `Weiche::setUmstellsperre()` bleibt alleinige Zustandsprüfung. | Modell-/Menütests für WUE, WUS, Motorlauf und aufgefahrene Weiche. |
| FR-007, FR-008, FR-009 | Vor Aufruf wird ein bereits erreichter Zielzustand als lokale Abweisung erkannt. Jede fachliche Ablehnung und bereits erfüllter Zielzustand erzeugen genau eine Diagnose, aber keine Zustandsänderung oder M105. | Tests erfassen Diagnose-Callback und Umstellsperr-Callback; Text und Anzahl exakt prüfen. |
| FR-003, FR-005, FR-006, BEST-001, BEST-002 | Nur Weichen erhalten WUE. Außerhalb der Simulation bleibt WUE verborgen und WUS behält sein bisheriges Toggle-Verhalten, damit andere Modi unverändert bleiben. | Menü-/Ausführungstests mit simulierter und nicht simulierter Initialisierung sowie bestehende Nicht-Weichen-Regressionsprüfung. |
| Constitution I–IV | Originaldokumente bleiben unverändert; Modell, UI und Simulationsmeldung werden nur additiv gekoppelt; keine Persistenz- oder MQTT-Änderung. | Diff-Prüfung und zielgerichtete C++20-Regressionsprüfung. |
| Constitution V | Build und relevante Laufzeittests werden durch den Agenten ausgeführt; manuelle Sichtprüfung bleibt separat. | `cmake --build build`, CTest `weiche_melder` und `mqtt`, anschließend Diff-Prüfung. |

## Technical Context

**Language/Version**: C++20  
**Primary Dependencies**: Vorhandene Win32-Kontextmenüs, `LupeWeiche`, bestehendes Laufzeitmodell `Weiche` und `LupeForm::showSimulationMessage()`  
**Storage**: Keine neue Persistenz; ausschließlich Laufzeitmenü- und Weichenzustand  
**Testing**: CTest/Ninja, insbesondere `weiche_melder` und `mqtt`; manuelle Win32-Menüsichtprüfung  
**Target Platform**: Windows-Desktop-Simulation mit Win32-Formularen  
**Project Type**: Bestehende native C++-Desktopanwendung  
**Performance Goals**: Keine wahrnehmbaren zusätzlichen Verzögerungen; eine Bedienhandlung erzeugt höchstens eine Diagnose  
**Constraints**: WUE direkt unter WUS; exakte Kommata-Texte ohne Leerzeichen; WUE/WUS im Simulationsmodus gerichtet; bestehende M105-Erzeugung nur bei tatsächlicher Zustandsänderung; außerhalb der Simulation keine neue Bedienhandlung  
**Scale/Scope**: Einzelnes Weichen-Kontextmenü, bestehender Umstellsperrzustand und bestehender Simulationsmeldeweg

## Constitution Check

*GATE: Vor Phase 0 bestanden.*

- **I. Quellen**: Bestätigt. LupeForm-, Weichen- und Feature-007-Regeln wurden gelesen.
- **II. Bestandserhaltung**: Bestätigt. Nur die beauftragte Menüerweiterung sowie lokale WUS/WUE-Abweisungen werden geändert; übrige Modi und MQTT bleiben bestehen.
- **III. C++20**: Bestätigt. Ein optionaler, zustandsloser Diagnose-Callback und kleine gerichtete Ausführungshilfe genügen; keine neue Besitzform.
- **IV. Architektur**: Bestätigt. `LupeWeiche` führt Fachlogik über das vorhandene Modell aus; `LupeForm` bleibt Besitzer der sichtbaren Simulationsmeldung.
- **V. Verifikation**: Bestätigt. Menü, Diagnose, Modellwirkung und M105-Ausbleiben werden automatisiert; visuelle Popup-Abnahme wird separat ausgewiesen.

## Project Structure

### Documentation (this feature)

```text
specs/008-wue-kontextmenue/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── wue-wus-menu.md
└── tasks.md              # nicht durch $speckit-plan erzeugt
```

### Source Code (repository root)

```text
lupe/lupeweiche.h          # optionale Simulations-/Diagnosekonfiguration
lupe/lupeweiche.cpp        # Menüeintrag, gerichtete WUE/WUS-Ausführung, Abweisung
lupeform.cpp               # Bindung des Diagnosewegs an showSimulationMessage()
tests/weiche_melder_tests.cpp
                           # Menüordnung, Erfolg, Zielzustandsabweisung, Diagnose und M105-Ausbleiben
tests/mqtt_tests.cpp        # bestehender K5/M105-Vertrag als Regression
```

**Structure Decision**: Die Menüausführung bleibt bei `LupeWeiche`. Das Modell bleibt
Besitzer des Sperrzustands; eine optionale Diagnosefunktion übergibt nur Text an den
bereits vorhandenen Simulationsthread-/UI-Meldeweg. MQTT- und Brokercode werden nicht
geändert.

## Complexity Tracking

Keine Constitution-Verletzung oder Abweichung erforderlich.

## Phase 0 Research Result

Alle technischen Unbekannten sind in [research.md](research.md) aufgelöst.

## Phase 1 Design Result

- Laufzeitmodell und Zustandsübergänge: [data-model.md](data-model.md)
- UI-/Diagnosevertrag: [contracts/wue-wus-menu.md](contracts/wue-wus-menu.md)
- Prüfanleitung: [quickstart.md](quickstart.md)

## Constitution Check (Post-Design)

- **I**: Menü-, Weichen- und Feature-007-Regeln sind auf konkrete Quellen rückführbar.
- **II**: Gerichtete lokale WUS/WUE-Bedienung und exakte Abweisung sind ausdrücklich beauftragt; Nicht-Simulationsmodi und MQTT bleiben unberührt.
- **III**: Der Entwurf bleibt additiv, klein und C++20-konform.
- **IV**: Keine neue Datenhaltung oder externe Schnittstelle; die vorhandene Modell-/UI-Schicht wird respektiert.
- **V**: Automatisierte Regressionen und die getrennte manuelle Sichtprüfung sind festgelegt.

**Gate result**: Bestanden; das Feature ist bereit für `$speckit-tasks`.
