# Implementation Plan: Fahrstraßen-Editor für Edit und Löschen vereinfachen

**Branch**: `021-fahrstrassenedit-bedienung` | **Date**: 2026-12-21 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/021-fahrstrassenedit-bedienung/spec.md`

## Summary

Die Bearbeitungsarten „Edit“ und „Löschen“ erhalten eine modusspezifische
Bedienoberfläche: In „Edit“ bleibt die Eigenschaftsliste für eine vorhandene
Elementauswahl verfügbar, in „Löschen“ und „Edit“ wird die Typauswahl ausgeblendet.
Die Lupe markiert in beiden Modi alle und nur die Elemente der ausgewählten
Fahrstraße mit nicht ausgefüllten Kreisen; die typbezogene Füllung bleibt auf
„Neu“ beschränkt. Bestehende Auswahl-, Lösch-, Eigenschafts- und
Persistenzabläufe werden wiederverwendet.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Maßgeblich sind die in der [Spezifikation](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich)
ausgewählten Abschnitte des [Dokumentationskatalogs](../../.agents/index.md) und
die [Projektanweisungen](../../AGENTS.md). Die Originaldateien unter
`.agents/` bleiben unverändert. Die bestehende Datenstruktur und sämtliche
Datenquellen sind vom Auftrag nicht betroffen.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001, FR-002, FR-005, FR-013 | `ToolForm` berechnet Sichtbarkeit und Bedienbarkeit aller fahrstraßenbezogenen Controls aus Fahrstraßenauswahl und Bearbeitungsart. Keine öffentliche Schnittstelle oder Persistenz wird erweitert. | UI-Regression für Auswahl, Edit/Löschen-Wechsel und unveränderte Fahrstraßenverwaltung. |
| FR-003, FR-004, BEST-005 | Bestehende ID-basierte Auswahl und Eigenschaftsliste bleiben der einzige „Edit“-Pfad. Der angezeigte Typ stammt aus der ausgewählten Zuordnung; eine Typänderung ist ohne sichtbare Typauswahl nicht vorgesehen. | Bestehender Auswahltest wird um Ausblendung der Typauswahl, drei Eigenschaften und editierbare Sollstellung ergänzt. |
| FR-005, FR-006, BEST-006 | „Löschen“ verwendet weiterhin den bestehenden Klickpfad zum Entfernen genau einer Zuordnung. Eigenschaftsliste und Typauswahl werden ausgeblendet. | Modell- und UI-Prüfung für zugeordnete beziehungsweise nicht zugeordnete Klickziele. |
| FR-007–FR-010, BEST-001–BEST-003 | `LupeForm` wählt den Markierungsstil abhängig von der Bearbeitungsart: „Neu“ darf die Typfüllung verwenden; „Edit“ und „Löschen“ erzwingen für jede Zuordnung der aktuellen Fahrstraße den Umriss. Wechsel bauen die Darstellung aus dem aktuellen Arbeitsmodell neu auf. | Reine Markierungsprüfungen plus Fahrstraßen- und Moduswechsel mit unterschiedlichen Elementmengen und Typen. |
| FR-011, BEST-003 | Ohne ausgewählte Fahrstraße bleibt die bestehende leere Markierungs- und Control-Darstellung erhalten. | Regression mit leerer beziehungsweise aufgehobener Fahrstraßenauswahl. |
| FR-012, BEST-004 | Rolle, Sollstellung, Zuordnung per Klick und gefüllte Typmarkierung von „Neu“ bleiben unverändert. Intern vorhandene Rollenauswahl wird für Edit/Löschen nur visuell ignoriert. | Bestehende „Neu“- und Markierungsregressionen; zusätzlicher Wechsel zurück nach „Neu“. |
| BEST-007, FR-013 | Änderungen bleiben auf Editor-Kreise und Werkzeugfenster beschränkt; Simulationsrahmen, Fahrwegvorschau, MQTT sowie Datenquellen werden nicht berührt. | Fokussierter Anwendungsbuild und bestehende Fahrstraßen-/Validierungsregressionen; keine unabhängigen Simulationsänderungen. |
| BEST-008 | Speichern, Nur speichern, Verwerfen, Prüfung und Konfliktbehandlung bleiben unverändert. | Bestehende Testfälle für Buttons, Arbeitsdaten und Speichern. |

## Technical Context

**Language/Version**: C++20  
**Primary Dependencies**: Vorhandene Win32-Formularbibliothek und CAD-Darstellung; keine neuen Pakete  
**Storage**: Keine Änderung; bestehendes Fahrstraßen-Arbeitsmodell und vorhandene Persistenzpfade  
**Testing**: Bestehender C++-Regressionstest in `tests/fahrstrassen_tests.cpp`, ausgeführt über CTest-Ziel `mrdb_fahrstrassen`; manuelle native Fenster-/Sichtabnahme  
**Target Platform**: Windows-Desktopanwendung `estw3`  
**Project Type**: Bestehendes CMake-Projekt mit Win32-Anwendung  
**Performance Goals**: Modus- und Fahrstraßenwechsel aktualisieren die Darstellung ohne zusätzlichen externen Zugriff; bestehende einmalige Darstellungserneuerung bleibt erhalten  
**Constraints**: Keine Änderung öffentlicher APIs, Datenmodelle, Datenquellen oder Simulationslogik; C++-Projektregeln einhalten; `Neu` bleibt funktional unverändert  
**Scale/Scope**: Einzelnes Projektfenster; alle dargestellten Elemente der aktuell ausgewählten Fahrstraße; keine Hintergrundarbeit oder Netzwerkinteraktion

## Constitution Check

*GATE: Vor Phase 0 bestanden. Nach Phase 1 erneut geprüft.*

- **I. Fachliche Quellen**: Bestandsquellen, abweichende Sollvorgabe und Code-Iststand sind getrennt dokumentiert. Keine offene Fachfrage bleibt.
- **II. Bestandserhaltung**: FR-001 bis FR-013 und BEST-001 bis BEST-008 sind auf begrenzte Änderungen und Regressionen zurückgeführt. Keine öffentliche Schnittstelle muss geändert werden.
- **III. C++20-Regeln**: Geplante Änderungen bleiben klein und modern; keine Besitz-, CMake- oder Ressourcenstrukturanpassung ist erforderlich.
- **IV. Architektur und Datenverträge**: UI-Zustand, Markierungsstil und Arbeitsmodell werden auf den vorhandenen Pfaden verändert. Datenstruktur, Validierung, Persistenz und Datenanbindungen bleiben unverändert.
- **V. Verifikation**: Der Plan verlangt fokussierten Build, vorhandene CTests und eine getrennte manuelle Sichtabnahme.
- **Nach Phase 1**: Erfüllt. Datenmodell und UI-Vertrag bestätigen, dass keine Schnittstellen-, Persistenz- oder Betriebsänderung erforderlich ist.

**Gate-Ergebnis**: PASS; keine Ausnahme oder Begründung im Complexity Tracking erforderlich.

## Project Structure

### Documentation (this feature)

```text
specs/021-fahrstrassenedit-bedienung/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── checklists/
│   └── requirements.md
└── contracts/
    └── fahrstrassenedit-bedienung.md
```

### Source Code (repository root)

```text
toolform.cpp / toolform.h
    Sichtbarkeit und Bedienbarkeit der Fahrstraßen-Editor-Controls

lupeform.cpp
    Modusabhängige Auswahl des Markierungsstils und vorhandene Aktualisierung

fahrstrasseneditor.cpp / fahrstrasseneditor.h
    Bestehende Auswahl-, Typ-, Eigenschafts- und Löschzustände

lupe/lupeelement.h / lupe/lupeelement.cpp
    Bestehende Kreisstile None, Outline und Filled

tests/fahrstrassen_tests.cpp
    Modell-, Markierungs- und Win32-Control-Regressionen
```

**Structure Decision**: Das bestehende Desktop-Projekt wird direkt erweitert.
Die Trennung zwischen Control-Sichtbarkeit in `ToolForm`, Darstellungswahl in
`LupeForm` und Arbeitsdaten in `FahrstrassenEditor` bleibt erhalten. Zusätzliche
Produktionsmodule oder Datenbankobjekte sind nicht erforderlich.

## Implementation Strategy

1. Modusspezifische Sichtbarkeitsmatrix im Werkzeugfenster ergänzen.
2. Den „Edit“-Eigenschaftsbereich weiterhin nur mit gültiger Zuordnung anzeigen
   und beim Modus-/Fahrstraßenwechsel leeren.
3. Die Markierungsstilwahl in der Lupe an die Bearbeitungsart binden, ohne den
   intern gespeicherten Typzustand oder das Verhalten von „Neu“ zu entfernen.
4. Bestehende Tests um Control-Sichtbarkeit, Rollenunabhängigkeit der Kreise,
   Löschmodus und Fahrstraßenwechsel ergänzen.
5. Fokussierten Build und CTests ausführen; die physische Darstellung anschließend
   manuell abnehmen.

## Complexity Tracking

Keine Constitution-Verletzungen oder zusätzlichen Projektstrukturen.
