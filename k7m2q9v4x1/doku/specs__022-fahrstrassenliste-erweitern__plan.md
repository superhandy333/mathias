# Implementation Plan: Fahrstraßenliste mit Start, Ziel und Standard erweitern

**Branch**: `master` | **Date**: 2026-12-23 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/022-fahrstrassenliste-erweitern/spec.md`

## Summary

Die gemeinsame Fahrstraßenlisten-Konvertierung wird so erweitert, dass sie aus den flachen `Fahrstrassenelemente`-Daten die eindeutigen Elementnamen der Rollen Start und Ziel gegen die vorhandenen `Elemente` ableitet. Die vorhandene Spalte `Standard` wird zwischen `Ziel` und Listenende platziert und von `J`/`N` auf `x`/leer umgestellt. `Beschreibung` entfällt ausschließlich aus der Liste. Die bestehende gemeinsame Nutzung durch globale und projektbezogene Aufrufe bleibt erhalten; Detaildarstellung, RowID und Persistenz werden nicht verändert.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Maßgeblich sind [AGENTS.md](../../AGENTS.md), der [Dokumentationskatalog](../../.agents/index.md), die in [spec.md](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich) ausgewählten Originalquellen sowie die Constitution. Die Originaldokumente unter `.agents/` bleiben unverändert.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001 bis FR-003, BEST-001 | `convert_fahrstrassen_to_listviewdata` bleibt der einzige Spaltenaufbau für global und projektbezogen. Projektfilterung erfolgt weiterhin nach dem gemeinsamen Aufbau. | Exakte acht Header in globaler und gefilterter Liste vergleichen; keine zweite `Standard`-Spalte. |
| FR-004, FR-006 bis FR-009, BEST-004 | Start und Ziel werden ausschließlich aus den Rollen 2 und 3 des flachen `EstwData.Fahrstrassenelemente`-Bestands je `FahrstrasseId` ermittelt und gegen `Elemente` auf Namen aufgelöst. Nur genau eine passende Rolle und genau eine auflösbare Element-ID liefern einen Namen; sonst leere Zelle. | Tests für Startsignal, Zielsignal, Blindziel, keine Rolle, doppelte Rolle, ungültige oder doppelte Element-ID. |
| FR-005, BEST-003 | Das bereits vorhandene `Fahrstrasse.Standard` wird nur für die Zellanzeige `x` oder leer ausgewertet; keine Duplizierung der Spalte oder Schreiblogik. | Beide Bool-Werte, Detailänderung und unveränderte Persistenzdaten prüfen. |
| FR-010, BEST-005 | `Beschreibung` wird aus Header und Zeile entfernt, bleibt aber Teil von `Fahrstrasse` und `detailProperties`. | Listenheader ohne Beschreibung; Detailgrid weiterhin mit ursprünglichem Wert und editierbar gemäß Datenquelle. |
| FR-011, FR-012, FR-013, BEST-002, BEST-005 | Beide Aufrufwege, stabile `RowID`, Doppelklick, Filter und Aktualisierung bleiben bestehen. Der vorhandene Form- und Detailfluss wird nicht verzweigt. | Bestehende Detailregressionen plus global/projektbezogene Listenprüfung und ID-Auflösung. |
| FR-014 | Die Anfangsbreiten werden auf insgesamt 650 Pixel begrenzt (`Projekt` 100, `Bezeichnung` 110, `Start`/`Ziel` je 100), damit `Standard` im normalen Dialog sofort sichtbar ist; vorhandene Spaltenbreitenanpassung bleibt für lange Namen erhalten. | Automatisch die exakten Anfangsbreiten und Gesamtsumme prüfen; manuell sofortige Sichtbarkeit von `Standard` sowie nachträgliche Verbreiterung abnehmen. |
| FR-015 | Reine Darstellung; keine Mutationen in Konvertierung, Liste oder Elementauflösung. | Vor-/Nach-Datenvergleich und bestehende Persistenztests. |

## Technical Context

**Language/Version**: C++20  
**Primary Dependencies**: Vorhandene Win32Form-/ListView-Komponenten, C++-Standardbibliothek  
**Storage**: Keine neue Speicherung; bestehende Fahrstraßen-, Element- und Zuordnungsdaten aus Local CSV, MariaDB oder mrdb  
**Testing**: Bestehende C++-Regressionen in `tests/detail_tests.cpp`, gebündelt in CTest `mrdb_datensatz`; CMake-Anwendungsbuild  
**Target Platform**: Windows-Desktopanwendung `estw3`  
**Project Type**: Bestehendes monolithisches C++20-Desktopprojekt  
**Performance Goals**: Keine wahrnehmbare Verzögerung beim Öffnen oder Aktualisieren der bestehenden Listen  
**Constraints**: Keine neuen persistenten Felder, keine Daten-/Detailänderung; Dialoggröße begrenzt; bestehende horizontale Tabellenbedienung und Spaltenbreitenanpassung erhalten  
**Scale/Scope**: Änderung an gemeinsamer Fahrstraßenlistenprojektion, deren Konvertierungsaufruf und fokussierten Regressionen

## Constitution Check

*GATE: Muss vor Phase 0 bestehen und wird nach Phase 1 erneut geprüft.*

- **I. Verbindliche Quellen**: Bestanden. Datenstrukturen, Validierung, Fahrstraßenlogik, Detailbedienung und bestehende Features 016/019 sind referenziert.
- **II. Bestandserhaltung**: Bestanden. `BEST-001` bis `BEST-005` werden erhalten; ausschließlich Listenanzeige ändert sich.
- **III. Modernes C++20**: Bestanden. Kleine Änderungen bleiben idiomatisch, C++20-konform und berühren keine öffentliche Nutzung außerhalb des vorhandenen Konvertierungsvertrags. Eine Signaturanpassung darf ausschließlich alle internen Aufrufer konsistent versorgen.
- **IV. Architektur und Datenverträge**: Bestanden. Keine Persistenz-, MQTT-, Datenquellen- oder Betriebslogik wird verändert; vorhandene Struktur- und Rollenverträge werden wiederverwendet.
- **V. Nachvollziehbare Verifikation**: Bestanden. Fokusregressionen, Anwendungbuild und getrennte manuelle Sichtabnahme sind vorgesehen.

Keine Gate-Verletzung oder Begründung nach Complexity Tracking erforderlich.

## Project Structure

### Documentation (this feature)

```text
specs/022-fahrstrassenliste-erweitern/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── fahrstrassenliste.md
└── tasks.md
```

`tasks.md` wird erst durch den nachgelagerten `$speckit-tasks`-Schritt erstellt.

### Source Code (repository root)

```text
converts.h                       Ergänzte interne Konvertierungssignatur
converts.cpp                     Header-, Start-, Ziel- und Standard-Darstellung
datensatzdetails.cpp             Übergabe von Element- und Zuordnungsdaten an die Konvertierung
tests/detail_tests.cpp           Konvertierungs-, Fehlerfall- und Aufrufwegregressionen
```

**Structure Decision**: Die bestehende gemeinsame Projektion unter `converts.cpp` wird erweitert. Eine zweite projektspezifische Darstellung wird nicht eingeführt. `datensatzdetails.cpp` bleibt die gemeinsame Schnittstelle zwischen Datenbestand und ListView, `tests/detail_tests.cpp` ist die vorhandene fokussierte Prüfstelle.

## Phase 0: Research Results

Alle Entwurfsfragen sind in [research.md](research.md) als Entscheidungen festgehalten. Es verbleiben keine `NEEDS CLARIFICATION`.

## Phase 1: Design Results

- Darstellungs- und Fehlerregeln: [data-model.md](data-model.md)
- Tabellenvertrag: [contracts/fahrstrassenliste.md](contracts/fahrstrassenliste.md)
- Verifikation und manuelle Abnahme: [quickstart.md](quickstart.md)

## Post-Design Constitution Check

- **I–II**: Bestanden; Quellen, FR-/BEST-Zuordnung und gemeinsame Ansicht sind im Entwurf nachvollziehbar.
- **III–IV**: Bestanden; die Änderung bleibt auf Listenprojektion und interne Aufrufer begrenzt, ohne neue Persistenz oder Architektur.
- **V**: Bestanden; automatische Daten-/UI-Modellprüfungen und getrennte sichtbare Listenabnahme sind festgelegt.

Die Planung ist ohne weitere fachliche Klärung implementierungsbereit, solange die Spezifikation 022 maßgeblich bleibt.

## Complexity Tracking

Keine Constitution-Verletzungen.
