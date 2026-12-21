# Tasks: Alternative Fahrstraße im Simulationsmodus auswählen

**Input**: Entwurfsdokumente aus `specs/020-alternative-fahrstrasse/`.

**Prerequisites**: [spec.md](spec.md), [plan.md](plan.md), [research.md](research.md), [data-model.md](data-model.md), [UI-Vertrag](contracts/alternative-fahrstrasse.md), [quickstart.md](quickstart.md).

**Tests**: Die Spezifikation verlangt im Abschnitt „Umfang und Verifikation“ den Nachweis der vollständigen Bediensequenz; Plan und Prüfanleitung konkretisieren ihn durch Zustandstests, echte Produktions-LupeForm und gesonderte Sichtabnahme. Diese Prüfaufgaben sind Bestandteil der Umsetzung. Der reproduzierende Integrationstest T006 soll vor der Produktivkorrektur fachlich fehlschlagen; neue Helfertests werden mit Vorliegen der Helferschnittstelle ausführbar.

**Organization**: Vier Story-Phasen, zuerst drei P1-Stories, danach die P2-Bestandserhaltung. Bestehende Komponenten werden weiterverwendet; keine Neuimplementierung allein wegen ihrer Referenzierung.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Gelesen wurden [Projektanweisungen](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md), die Originalabschnitte zur [Auswahl](../../.agents/lupeform.md#fahrstraßenauswahl), [Fahrstraßenlogik](../../.agents/fahrstrasse.md#einschalten-und-zulassungsprüfung), [Rangierzulassung](../../.agents/rangierstrasse.md#1-zulassungsprüfung), [Zugzulassung](../../.agents/zugstrasse.md#zulassungsprüfung), [Datenstrukturen](../../.agents/datenstrukturen.md#fahrstrassen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-fahrstrassen), [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) und [Menükatalog](../../.agents/kontextmenues.md#menükatalog) sowie die in spec.md referenzierten Features 013/017/018/019. Aktuelle Quellen und die ausdrücklich späteren 019-Regeln bleiben maßgeblich; historische Prüfstände ersetzen keine neue Verifikation. Originaldokumente werden nicht inhaltlich umgeschrieben; verpflichtende Katalogeinträge bleiben zu pflegen.

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder bereits vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001 | T007, T008; bestehender Erstwahlresolver | T005, T020: Erstwahl, Reihenfolge, Paarbezug und Fehlerzustände bleiben erhalten. |
| FR-002 | Bestehendes `simulationRouteMenuItems` in `simulationroutechoice.cpp`, Integration T009 | T005, T006, T027: alle Bezeichnungen, genau ein aktuelles Häkchen, unabhängiger Standardzusatz. |
| FR-003 | Bestehender Popupaufbau in `lupeform.cpp`, Integration T009 | T006, T027: Startsignal/Simulation/Mehrfachauswahl und Gruppentrenner korrekt. |
| FR-004 | T008, T009 | T005, T006, T010: B bleibt nach Menüende, Wiederöffnen und erneuter Wahl erhalten. |
| FR-005 | Bestehender Vorschauadapter und vollständige Anwendung; Erhalt T013 | T011, T012, T014: keine alten Konturen, gemeinsame Elemente mit neuem Verlauf. |
| FR-006 | Bestehende Typfarben aus 019; Erhalt T013 | T012, T014, T027: beide Typwechsel und Wechsel gleichen Typs korrekt. |
| FR-007 | T008, T009 | T005, T006, T010, T015, T019: unveränderte Abgleiche ersetzen keine aktuelle ID. |
| FR-008 | T018; vorhandene ESTW-ID-Anforderung und Zulassung | T015–T017, T019: nur letzte Route, kein Ersatz bei Ablehnung oder ungültiger ID. |
| FR-009 | Bestehende zustandsneutrale Auswahl/Vorschau; Erhalt T013, T018 | T012, T016, T019: vollständige Betriebswerte unverändert bis Verarbeiten; zusätzlicher transitiver Pfadnachweis T012/T029 schließt Vorabzulassung aus. |
| FR-010 | Bestehender gemeinsamer Clear nach Verarbeitung; Erhalt T018 | T015, T016, T019: positive/negative Verarbeitung räumt nur die UI-Auswahl auf. |
| FR-011 | T023; bestehende Abwahl-/Clear-Pfade | T020–T022, T024, T027: Lifecycle korrekt, einzelne Markierung weiß, Reset-Abbruch wirkungslos. |
| FR-012 | Unveränderte Stammdaten und Standardkennzeichnung; T007, T008, T023 | T005, T020, T024: keine Persistenz/Standardänderung, neue Auswahl beginnt mit regulärer Vorwahl. |
| FR-013 | Bestehende BB/SB-Filter, K1/M100 und Editor-Unabhängigkeit; T009, T023 | T006, T022, T026, T027: beide Sichtstellungen und Auswahlarten ohne Regression. |
| BEST-001 | Bestehende Markierungsgrenzen, Paarbezug T008 | T005, T006, T020–T022: keine dritten Markierungen, Blindziel nie Start, Wahlreihenfolge bleibt ohne Bedeutung. |
| BEST-002 | Bestehende Vorwahl und Standards; T007, T008 | T005, T020: kein neuer Standard, Konflikt wird nicht umgangen. |
| BEST-003 | Bestehende Geometrie, Farb-/Vorschaupfade; T013 | T011, T012, T014, T026, T027: nur gültiger neuer Verlauf in vorhandener Typfarbe. |
| BEST-004 | Bestehende ID-Anforderung, Zulassung und Diagnose; T018 | T012, T015–T017, T019, T026: zustandsneutral bis Verarbeitung, danach nur konkrete Route. |
| BEST-005 | Bestehendes Signalmenü und SB-Filter; T009 | T006, T026, T027: statische Befehle unverändert; Alternativen unabhängig von SB-Sichtoption. |
| BEST-006 | Bestehendes Modell, Validierung und Laden; T007 | T005, T020, T028, T029: eindeutige Identitäten/Bezeichnungen erhalten, kein Persistenzschema geändert. |
| BEST-007 | Vorhandener Clear sowie lokale/K1-Auswahl; T018, T023 | T015, T016, T021, T022, T024, T027: vollständiges Rücksetzen und Editor-Unabhängigkeit. |

## Format: `[ID] [P?] [Story] Description`

Alle Aufgaben beginnen mit einer offenen Checkbox und einer eindeutigen fortlaufenden ID. Story-Aufgaben tragen genau ein `[USn]`. `[P]` markiert ausschließlich Aufgaben in verschiedenen Dateien, die nach ihren gemeinsamen Voraussetzungen unabhängig bearbeitet werden können; es hebt Abhängigkeiten nicht auf. Es ist keine Anweisung, Agenten zu starten.

## Path Conventions

Dateipfade sind relativ zum Repository `D:/csharp/CPP/estw/estw3`. Quellen liegen direkt im Projekt sowie unter `lupe/`, `estw/` und `tests/`. Alle Felder werden über das kanonische [Datenmodell](data-model.md#bestehende-entitäten) referenziert. Bezeichner in den Aufgaben sind vollständig qualifiziert; bestehende Feldregeln werden nicht dupliziert.

## Phase 1: Setup

**Purpose**: Arbeitsstand, Toolchain und tatsächlichen Baseline-Umfang erfassen; kein neues Projekt, Framework oder Schema anlegen.

- [X] T001 Vor Änderungen Arbeitsstand und betroffene Aufrufer in `simulationroutechoice.cpp`, `lupeform.cpp` und `tests/fahrwegvorschau_integration_tests.cpp` gegen `specs/020-alternative-fahrstrasse/plan.md` prüfen; fremde bestehende Änderungen erhalten und Abweichungen im Prüfprotokoll `specs/020-alternative-fahrstrasse/quickstart.md` festhalten.
- [X] T002 Separaten Testbuild `build/feature020` gemäß `specs/020-alternative-fahrstrasse/quickstart.md` konfigurieren, bestehende Auswahl-/Integrationstestziele aus `CMakeLists.txt` bauen und Baseline für `fahrstrassenauswahl` und `fahrwegvorschau_integration` ausführen; tatsächliche Resultate und Port-/Toolchainblocker in derselben Prüfanleitung protokollieren.

## Phase 2: Foundational

**Purpose**: Gemeinsame Testbeobachtung und valide Projektfixtures als Voraussetzung für alle Stories vorbereiten.

- [X] T003 Im vorhandenen `LupeFormPreviewTestAccess` in `tests/fahrwegvorschau_integration_tests.cpp` ausschließlich Testzugriffe auf den echten Auswahlabgleich, reale ESTW-Fahrstraßen, vorhandene Commandline-Diagnose und vorhandenen Verarbeiten-/Menüzustand ergänzen; den bestehenden Friend in `lupeform.h` nutzen, keine neue öffentliche LupeForm-API oder Nachbildung von Produktionslogik einführen.
- [X] T004 Die Fixture-Helfer in `tests/fahrwegvorschau_integration_tests.cpp` um gültige Alternativen A/B/C mit vollständigen Pflichtrollen, passenden Programmfällen und unterscheidbaren Wegen ergänzen; zulässige Positivfälle und einen B-spezifischen Ablehnungsfall bei zulässigem A nach `specs/020-alternative-fahrstrasse/quickstart.md#produktions-lupeform-sequenz` getrennt vorbereiten, ohne den später zu prüfenden Formularzustand vorab einzuschalten.

**Checkpoint**: Bestehende Testziele bleiben nutzbar; Beobachtungen laufen über Produktionsobjekte. US1–US4 dürfen danach ihre Regressionen ergänzen.

## Phase 3: User Story 1 – Alternative am Startsignal wählen (Priority: P1)

**Goal**: Die aktuelle Alternative bleibt über Menüende und unveränderte Abgleiche erhalten; Menükennzeichnung und Standard bleiben unterscheidbar.

**Independent Test**: A als Standard beziehungsweise ersten Datensatz vorwählen, B wählen, nachgelagerten Produktionsabgleich mehrfach ausführen und Menümodell erneut lesen: B bleibt einzige Wahl, A nur Standard. Endpunkte in beiden Reihenfolgen prüfen.

### Tests

- [X] T005 [P] [US1] In `tests/fahrstrassenauswahl_tests.cpp` Vertragsfälle für erhaltenden Abgleich und Menümodell gemäß `specs/020-alternative-fahrstrasse/contracts/alternative-fahrstrasse.md#vorwahl-und-abgleich` ergänzen: Standard/ohne Standard, wiederholter Abgleich, A→B→C, umgekehrtes Paar, erneute Wahl desselben Kandidaten, neue Paare, Standardkonflikt und entfallene aktuelle ID ohne Ersatzwahl sowohl mit verbleibenden Kandidaten als auch ohne jeden Kandidaten; den Unterschied `nullopt` gegenüber `Empty` bei neuer Auswahl nach der kanonischen Fallpriorität aus `specs/020-alternative-fahrstrasse/data-model.md#abgleichergebnis` prüfen; Datenbestand vor/nach Wahl auf Gleichheit prüfen.
- [X] T006 [P] [US1] In `tests/fahrwegvorschau_integration_tests.cpp` die reale Sequenz Alternative wählen → nach Menüende verwendeten Abgleich aufrufen → nochmals abgleichen einschließlich leerer K1-Änderung und ignoriertem drittem Klick prüfen; den Rückfall auf A vor der Korrektur reproduzieren sowie Menümodell, zulässigen Startmenüort und unveränderte BB/SB-Abgrenzung für beide Sichtstellungen absichern; native Popupdarstellung bleibt T027.

### Implementation

- [X] T007 [US1] In `simulationroutechoice.cpp` die gemeinsame Kandidatenermittlung für Erstwahl und Abgleich intern wiederverwenden, ohne das vorhandene Matching zu ändern; kanonische Vorgaben aus `specs/020-alternative-fahrstrasse/data-model.md#bestehende-entitäten` für `SimulationSelection.elements()`, `MatchingFahrstrasse.routeId`, `MatchingFahrstrasse.startElementId`, `MatchingFahrstrasse.targetElementId`, `MatchingFahrstrasse.type`, `MatchingFahrstrasse.name`, `MatchingFahrstrasse.standard` und `MatchingFahrstrasse.dataIndex` erhalten; keine neuen Stammdatenfelder einführen (FR-001, FR-012; BEST-001, BEST-002, BEST-006).
- [X] T008 [US1] `reconcileSimulationRouteChoice` in `simulationroutechoice.h` und `simulationroutechoice.cpp` gemäß `specs/020-alternative-fahrstrasse/data-model.md#abgleichergebnis` implementieren und die kanonischen Felder `SimulationRouteChoice.state`, `SimulationRouteChoice.matches`, `SimulationRouteChoice.selectedRouteId`, `SimulationRouteChoice.startElementId` und `SimulationRouteChoice.targetElementId` aus `specs/020-alternative-fahrstrasse/data-model.md#bestehende-entitäten` übernehmen; Konfliktvorrang, gleichen ungeordneten Paarbezug und ungültige konkrete Wahl ohne Ersatz behandeln, ohne Manuell-Flag oder neuen Enum-Zustand (FR-004, FR-007; BEST-001, BEST-002).
- [X] T009 [US1] In `lupeform.cpp` den erhaltenden Abgleich zentral in `refreshSimulationRouteChoice` einbinden und alle bestehenden Aufrufer für Menüende, leere Markierungsänderung und Synchronisierung darüber führen; `nullopt` über den vorhandenen Clear-Pfad behandeln und unveränderte gültige Wahl nicht erneut vorwählen; den bestehenden Menü-/Befehlspfad mit den kanonischen Feldern `SimulationRouteMenuItem.commandId`, `SimulationRouteMenuItem.routeId`, `SimulationRouteMenuItem.caption` und `SimulationRouteMenuItem.checked` aus `specs/020-alternative-fahrstrasse/data-model.md#bestehende-entitäten` weiterverwenden statt ein zweites Menümodell einzuführen (FR-002–FR-004, FR-007, FR-013; BEST-005).
- [X] T010 [US1] Die erweiterten CTests `fahrstrassenauswahl` und `fahrwegvorschau_integration` für den US1-Stand aus `build/feature020` ausführen und Reproduktion/Korrekturergebnis sowie Grenzen der Popup-Nachbildung in `specs/020-alternative-fahrstrasse/quickstart.md` dokumentieren.

**Checkpoint / MVP**: Alternative B bleibt nach dem tatsächlichen Produktionsabgleich aktuell; das ursprüngliche Überschreiben ist reproduzierbar behoben. Die vollständige Freigabe erfordert zusätzlich den Verarbeitungsnachweis aus US3 und die Sichtabnahme.

## Phase 4: User Story 2 – Vorschau vollständig auf die Alternative umstellen (Priority: P1)

**Goal**: Genau ein neuer Fahrweg mit konsistenter Typfarbe; keine Konturreste und keine betrieblichen Nebenwirkungen.

**Independent Test**: A/B mit gemeinsamen und unterschiedlichen Abschnitten, gemeinsamem Weichenkörper AB/AC und beiden Fahrstraßentypen wechseln; aktive Zustände und reale Betriebswerte vergleichen.

### Tests

- [X] T011 [P] [US2] In `tests/fahrstrassenauswahl_tests.cpp` Vorschauzuordnungsfälle für identische Elementmengen mit geänderter Weichensollstellung sowie für nur vorher/nur nachher verwendete Fahrwegabschnitte ergänzen; die kanonischen Vorschauinvarianten aus `specs/020-alternative-fahrstrasse/data-model.md#vorschauinvarianten` als Erwartung verwenden, ohne die Zuordnungsimplementierung im Test nachzubauen.
- [X] T012 [P] [US2] In `tests/fahrwegvorschau_integration_tests.cpp` nach Alternativwechseln und anschließendem Abgleich exakte aktive Vorschauzustände, neue AB/AC-Auswahl, beide Typwechsel, Wechsel gleichen Typs, beide Rahmenfarben und idempotente Wahl prüfen; tatsächliche Betriebswerte vollständig vor/nach Auswahl vergleichen statt nur deren Anzahl, gemäß `specs/020-alternative-fahrstrasse/quickstart.md#produktions-lupeform-sequenz`; zusätzlich den transitiven Produktionspfadnachweis für null Zulassungsversuche einschließlich Rückrufen gemäß `specs/020-alternative-fahrstrasse/quickstart.md#nachweis-ohne-vorabzulassung` mit tatsächlichen Codefundstellen in dieser Prüfanleitung erstellen, da unveränderte Betriebswerte allein einen erfolglosen Zulassungsaufruf nicht ausschließen (FR-009, SC-005).

### Integration und Verifikation

- [X] T013 [US2] Den neuen Abgleich in `lupeform.cpp` an die vorhandene vollständige Anwendung in `applySimulationRouteChoice` anbinden und deren unveränderten Vorschau-/Cache-/Farbpfad bei tatsächlichem Wechsel erhalten; die kanonischen Felder `ElementPreviewState.elementId`, `ElementPreviewState.active` und `ElementPreviewState.selection` aus `specs/020-alternative-fahrstrasse/data-model.md#bestehende-entitäten` sowie die dort verlinkten Vorschauinvarianten berücksichtigen; bestehende Adapter/Renderer nur bei durch T011/T012 belegter Abweichung gezielt korrigieren (FR-005, FR-006, FR-009; BEST-003, BEST-004).
- [X] T014 [US2] Die betroffenen Auswahl-, Vorschauintegrations-, Geometrie- und Renderingtests aus `build/feature020` nach `specs/020-alternative-fahrstrasse/quickstart.md` ausführen und die US2-Ergebnisse einschließlich nicht automatisch geprüfter Sichtaspekte in dieser Datei protokollieren.

**Checkpoint**: Neu gewählte ID, Verlauf und Typfarbe stimmen nach jedem Abgleich überein; gemeinsame Elemente sind kein Grund, alte Strangauswahlen zu behalten.

## Phase 5: User Story 3 – Zuletzt gewählte Fahrstraße verarbeiten (Priority: P1)

**Goal**: Nur die zuletzt gewählte reale Fahrstraße wird mit den vorhandenen Zulassungs- und Einschaltregeln angefordert.

**Independent Test**: A vorwählen, B beziehungsweise B und C wählen, Produktionsabgleich und echten Buttonhandler ausführen. Positive Fälle identifizieren die allein eingeschaltete Route; negative Fälle belegen die B-spezifische Ablehnung bei weiterhin ausgeschaltetem A.

### Tests

- [X] T015 [US3] In `tests/fahrwegvorschau_integration_tests.cpp` positive Fälle A→B→Abgleich→Verarbeiten und A→B→C→Verarbeiten für die zulässigen Fixtures ergänzen; über reale ESTW-Objekte nachweisen, dass nur B beziehungsweise C eingeschaltet wurde und nach dem UI-Clear eingeschaltet bleibt; nicht nur den leeren Auswahlzustand prüfen (FR-008, FR-010; BEST-004, BEST-007).
- [X] T016 [US3] In `tests/fahrwegvorschau_integration_tests.cpp` B mit einer B-spezifischen Zulassungsablehnung bei zulässigem A verarbeiten; bestehenden Diagnoseinhalt und inaktive Alternativfahrstraßen nachweisen sowie vor Verarbeiten die Voranzeige von B ohne Betriebsänderung prüfen (FR-008–FR-010; BEST-004).
- [X] T017 [US3] In `tests/fahrwegvorschau_integration_tests.cpp` das Ungültigwerden der konkreten ID bei unverändertem Paar vor Verarbeiten sowohl mit anderen verbleibenden Kandidaten als auch ohne jeden Kandidaten prüfen; vorhandene Auswahl muss aufgehoben und ein Betriebsaufruf für A oder einen anderen Ersatz ausgeschlossen werden, gemäß `specs/020-alternative-fahrstrasse/contracts/alternative-fahrstrasse.md#verarbeiten` (FR-007, FR-008).

### Integration und Verifikation

- [X] T018 [US3] In `lupeform.cpp` den echten `button_verarbeiten_click` mit dem erhaltenden Abgleich verbinden und den vorhandenen ID-Aufruf, Diagnosepfad und gemeinsamen Clear nach positiver/negativer Bearbeitung erhalten; ausschließlich belegte Abweichungen korrigieren, `estw/estw.cpp` und `estw/fs.cpp` als bestehenden Zulassungs-/Einschaltmechanismus weiterverwenden und keine neue Vorabprüfung oder Endpunktsuche einführen (FR-008–FR-010; BEST-004, BEST-007).
- [X] T019 [US3] Die Produktions-Verarbeitungsfälle in `build/feature020` über `fahrwegvorschau_integration` sowie die bestehenden `rangierstrassen`-/`zugstrassen`-Regressionen ausführen und die tatsächlich angeforderten IDs, positive/negative Ergebnisse und Clear-Nachweise in `specs/020-alternative-fahrstrasse/quickstart.md` dokumentieren.

**Checkpoint**: Der Nachweis unterscheidet den früher möglichen falschen Anforderungsweg zuverlässig; ein erfolgreicher Clear allein genügt nicht.

## Phase 6: User Story 4 – Einzeltreffer und Aufheben beibehalten (Priority: P2)

**Goal**: Unveränderte einfache Auswahlfälle, neue reguläre Vorwahl nach Aufheben und vollständiger Lebenszyklus ohne persistierte Alternative.

**Independent Test**: Einzeltreffer verarbeiten; B wählen und durch jeden bestehenden Aufhebungsweg entfernen; danach dasselbe Paar neu wählen und wieder A gemäß Vorwahl erwarten.

### Tests

- [X] T020 [P] [US4] In `tests/fahrstrassenauswahl_tests.cpp` Einzeltreffer, keine Treffer, Standardkonflikt, neue Paare und Clear→erneute Auswahl ergänzen; unveränderte Standard-/Stammdatenwerte vor/nach Alternativwahl prüfen und sicherstellen, dass eine vor Clear gewählte B nicht als Präferenz wiederkehrt (FR-001, FR-011, FR-012; BEST-002, BEST-006).
- [X] T021 [P] [US4] In `tests/fahrwegvorschau_integration_tests.cpp` lokalen Endpunktentzug, Abbrechen, Reset bestätigen/ablehnen sowie Simulation-/Projekt-/Fensterlebensende anhand vorhandener Produktionspfade prüfen; konkrete Route, Vorschau, Menüzustand und Verarbeiten nach Clear leer sowie verbleibenden einzelnen Rahmen weiß und Neuwahl wieder regulär erwarten (FR-010–FR-012; BEST-007).
- [X] T022 [US4] In `tests/fahrwegvorschau_integration_tests.cpp` denselben Endpunktentzug über den vorhandenen K1-Empfangspfad einschließlich tatsächlicher M100-Übergänge sowie die Unabhängigkeit allgemeiner Editor-Markierungen absichern; vorhandene Loopback-Testhilfen aus dieser Datei verwenden, keine neue Telegrammsemantik definieren (FR-011, FR-013; BEST-001, BEST-007).

### Integration und Verifikation

- [X] T023 [US4] In `lupeform.cpp` den Abgleich bei Endpunktabwahl, fehlenden Referenzen und bestehenden Clear-/Lifecycle-Pfaden so integrieren, dass keine frühere Alternative wieder eingesetzt wird; bestehende lokale/K1-Markierungen, Editor-Unabhängigkeit und Clear-Semantik erhalten, ausschließlich durch T020–T022 belegte Integrationsabweichungen korrigieren (FR-011–FR-013; BEST-001, BEST-006, BEST-007).
- [X] T024 [US4] Die Einzeltreffer-, Lifecycle- und K1/M100-Fälle über die bestehenden Auswahl-/Integrationsziele in `build/feature020` ausführen und Resultate beziehungsweise verbliebene native Bedienabnahmen in `specs/020-alternative-fahrstrasse/quickstart.md` separat eintragen.

**Checkpoint**: Bestehende Bestandsfälle bleiben korrekt; keine neue dauerhafte Wahl und keine Änderung an Datenformaten oder Markierungsverträgen.

## Phase 7: Polish & Cross-Cutting Concerns

- [X] T025 Den abschließenden Anwendungs- und Testbuild aller in `specs/020-alternative-fahrstrasse/quickstart.md#konfiguration-und-build` genannten vorhandenen Ziele aus `CMakeLists.txt` in `build/feature020` durchführen und tatsächliche Befehle sowie Warnungen in der Prüfanleitung dokumentieren; keine bereits laufende Hauptbuild-Anwendung überschreiben.
- [X] T026 Nach T025 die acht fokussierten CTests gemäß `specs/020-alternative-fahrstrasse/quickstart.md#konfiguration-und-build` ausführen und Anzahl, Ergebnisse sowie Umgebungsblocker dort festhalten; ungeprüfte/übersprungene Integration nicht als bestanden markieren.
- [ ] T027 Die echte Popup-/Sicht- und Bedienabnahme für alle vier Stories gemäß `specs/020-alternative-fahrstrasse/quickstart.md#manuelle-sicht--und-bedienabnahme` durchführen beziehungsweise Benutzerbestätigung einholen und jeden ausgeführten beziehungsweise noch offenen Fall dort getrennt dokumentieren; historische Sichtfreigaben von 017/019 nicht übernehmen.
- [X] T028 Dokumentationsstand in `specs/020-alternative-fahrstrasse/quickstart.md`, `specs/020-alternative-fahrstrasse/spec.md`, `.agents/index.md` und `AGENTS.md` auf tatsächlich umgesetzte/geprüfte Ergebnisse aktualisieren; offene manuelle Abnahmen sichtbar lassen und fachliche Quellen nicht ungefragt bereinigen.
- [X] T029 Abschließenden Diff, relative Links, Feldzitate sowie vollständige Abdeckung von FR-001–FR-013, BEST-001–BEST-007 und SC-001–SC-007 gegen `specs/020-alternative-fahrstrasse/tasks.md`, `specs/020-alternative-fahrstrasse/plan.md` und Constitution prüfen; insbesondere den Pfadnachweis aus T012 nach `specs/020-alternative-fahrstrasse/quickstart.md#nachweis-ohne-vorabzulassung` am finalen Code gegenprüfen und unaufgelöste Aufrufe als offene Nachweislücke statt als Erfolg dokumentieren; tatsächlichen Abschlussstand ohne unbeauftragte Fremdänderungen in `specs/020-alternative-fahrstrasse/quickstart.md` dokumentieren.

## Dependencies & Execution Order

### Phase Dependencies

```text
T001 → T002 → T003 → T004
                    │
                    └→ US1 (T005–T010)
                         ├→ US2 (T011–T014)
                         ├→ US3 (T015–T019)
                         └→ US4 (T020–T024)
US1 + US2 + US3 + US4 → T025 → T026 → T027 → T028 → T029
```

Alle Stories benötigen die Grundlagen T001–T004. US2–US4 verwenden die durch US1 korrigierte Auswahlbasis; sie benötigen untereinander keine neue Fachfunktion. Wegen gemeinsamer Dateien empfiehlt sich nach US1 die dargestellte Reihenfolge US2 → US3 → US4. Fachlich getrennte Testfälle erlauben unabhängige Abnahme, aber keine gleichzeitigen unkoordinierten Schreibzugriffe auf dieselbe Datei.

### Abhängigkeiten innerhalb der Stories

- US1: T005 und T006 nach T004 unabhängig vorbereitbar; T007 → T008 → T009; T010 nach T005–T009. Der neue Helfer darf nicht als neuer, vom Formular unbenutzter Nebenpfad enden.
- US2: T011 und T012 nach US1 parallel vorbereitbar; T013 nach beiden; T014 nach T013. Ein bereits korrekter Vorschau-/Rendererpfad erzeugt keine zusätzliche Reparaturaufgabe.
- US3: T015 → T016 → T017 (gemeinsame Integrationsdatei), dann T018 → T019. Diese Fälle verwenden die gültigen Fixtures aus T004; sie benötigen keine neue Betriebslogik aus US2.
- US4: T020 und T021 nach US1 unabhängig vorbereitbar; T022 nach T021; T023 nach T020–T022; T024 danach. Keine parallele Bearbeitung von T021/T022 und US2-/US3-Integrationstests.
- T025/T026 sind abschließende Prüfungen nach Integration aller Storyänderungen, nicht unnötige Wiederholungen eines unveränderten finalen Prüfstands. Falls ein Storylauf bereits exakt denselben finalen Stand vollständig prüft, dessen Ergebnis referenzieren statt ohne Anlass wiederholen.
- Ist T027 technisch nicht vollständig ausführbar, bleiben die betreffenden Fälle ausdrücklich offen; T028/T029 dürfen ihren Stand dokumentieren, aber T027 nicht als bestanden behandeln. Implementierung und ausgeführte automatisierte Verifikation bleiben separat berichtbar.

### Parallel Opportunities und Beispiele pro Story

| Story | Mögliches paralleles Aufgabenpaar | Voraussetzung / Grenze |
| --- | --- | --- |
| US1 | T005: Zustand-/Menütests in `tests/fahrstrassenauswahl_tests.cpp`; T006: Produktionssequenz in `tests/fahrwegvorschau_integration_tests.cpp` | T004 abgeschlossen; Produktivkorrektur folgt danach. |
| US2 | T011: Projektierungs-/Strangtests in `tests/fahrstrassenauswahl_tests.cpp`; T012: Szenen-/Betriebswerte in `tests/fahrwegvorschau_integration_tests.cpp` | US1 abgeschlossen; keine gemeinsame Schreibdatei. |
| US3 | Kein unabhängiges schreibendes Aufgabenpaar innerhalb dieser Story | T015–T017 teilen dieselbe Integrationsdatei; sequenziell bearbeiten. Nur lesende Prüfung von `estw/estw.cpp` kann begleitend erfolgen, ohne eine zusätzliche Aufgabe vorzutäuschen. |
| US4 | T020: reine Clear-/Neuwahlfälle in `tests/fahrstrassenauswahl_tests.cpp`; T021: Lifecycle-Prüfung in `tests/fahrwegvorschau_integration_tests.cpp` | US1 abgeschlossen; spätere K1-Integration T022 folgt T021. |

Parallelisierbarkeit ist hier eine Eigenschaft der Aufgaben, keine Zusage paralleler Agentenarbeit. Produktivintegration in `lupeform.cpp` bleibt sequenziell.

## Implementation Strategy

### MVP First

1. Grundlagen T001–T004 und US1 T005–T010 abschließen.
2. Mit dem reproduzierenden Produktionsabgleich nachweisen, dass B über Menüende und erneutes Öffnen erhalten bleibt.
3. Dies ist das kleinste prüfbare Inkrement. Die vollständige Bedienfunktion erst nach US2–US4 und dem Nachweis der tatsächlich angeforderten Route aus US3 freigeben; insbesondere keine Freigabe allein wegen erfolgreichem UI-Clear.

### Incremental Delivery

US1 stabilisiert die Auswahl. US2 sichert Weg, Typfarbe und Zustandsneutralität. US3 belegt die konkrete Betriebsanforderung mit positiven und negativen Fällen. US4 sichert den Lebenszyklus und Bestand. Danach Build-/Laufzeitprotokoll, echte Popupabnahme und dokumentierter Abschluss.

## Notes und Validierungsstand der Aufgabenableitung

- 29 offene Aufgaben: 2 Setup, 2 Foundation, US1 6, US2 4, US3 5, US4 5, 5 Abschlussaufgaben.
- Alle Aufgaben besitzen Checkbox, fortlaufende ID und konkrete Dateipfade; Storylabels ausschließlich in Storyphasen. Sechs `[P]`-Aufgaben bilden drei konfliktfreie Dateipaare bei erfüllten Voraussetzungen.
- Kanonische Feldzitate der tatsächlichen Integrationsaufgaben: T007 für Auswahlquelle und Kandidatenfelder, T008 für alle Choice-Felder und Abgleichergebnis, T009 für alle Menüfelder, T013 für alle Vorschauzustandsfelder. Kein bestehender Feldvertrag wird zur neuen Stammdatenimplementierung erklärt.
- Vertragsabschnitte sind US1 (Vorwahl/Menü), US2 (Darstellung), US3 (Verarbeiten), US4 (Aufheben/Lebensdauer) und T027 (native Bedienung) zugeordnet. SC-001: T005/T006/T027; SC-002: T011–T014/T027; SC-003: T005/T006/T015/T019; SC-004: T016–T019; SC-005: T005/T012/T020/T029; SC-006: T015/T016/T021–T024; SC-007: T020–T027.
- Dieser Befehl erzeugt ausschließlich Aufgaben und aktualisiert Dokumentationsverweise. Keine Implementierung, kein Build und kein Laufzeittest bei der Aufgabenableitung; alle Implementierungs- und Abnahmecheckboxen bleiben offen.
