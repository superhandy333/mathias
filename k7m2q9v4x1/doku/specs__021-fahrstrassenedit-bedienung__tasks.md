---

description: "Task list for Fahrstraßen-Editor mode-specific controls and markings"
---

# Tasks: Fahrstraßen-Editor für Edit und Löschen vereinfachen

**Input**: Design documents from `specs/021-fahrstrassenedit-bedienung/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/](contracts/), [quickstart.md](quickstart.md)

**Tests**: Regressionen werden in `tests/fahrstrassen_tests.cpp` ergänzt, weil die Spezifikation überprüfbare Bedien- und Markierungsszenarien sowie die Projekt-Constitution passende Laufzeittests verlangt.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Maßgeblich sind die [Projektanweisungen](../../AGENTS.md), der
[Dokumentationskatalog](../../.agents/index.md) sowie die in
[spec.md](spec.md#fachliche-quellen-und-bestandserhaltung-verbindlich) und
[plan.md](plan.md#fachliche-quellen-und-bestandserhaltung-verbindlich)
referenzierten Originalabschnitte. Originaldateien unter `.agents/` bleiben
unverändert.

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder bereits vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001, FR-013 | T005 grenzt alle sichtbaren Änderungen auf den Fahrstraßen-Editor ein; vorhandene Daten- und Betriebslogik bleibt unberührt. | T022 prüft fokussiert den Build und die bestehenden Validierungsregressionen. |
| FR-002, FR-003, FR-004, BEST-005 | T005–T006 erhalten Eigenschaftsauswahl und Sollstellungsbearbeitung und blenden die Typauswahl in Edit aus. | T003, T004, T007 und T021: Eigenschaften nur mit gültiger Zuordnung, Typ nicht sichtbar, keine Auswahl bei ungültigem Klick. |
| FR-005, FR-006, BEST-006 | Bestehender Löschpfad bleibt vorhanden; T008–T011 synchronisieren Oberfläche und Rücksetzverhalten. | T007 und T009: ausschließlich vorhandene Zuordnung wird entfernt; Controls bleiben verborgen. |
| FR-007, FR-008, FR-009, FR-010, BEST-001, BEST-002, BEST-003 | T002 stellt eine modusfähige Markierungsentscheidung bereit; T015–T016 wenden sie auf Lupe und Wechsel an. | T011–T014 und T017: ausschließlich Kreise der aktuellen Fahrstraße, immer nicht ausgefüllt. |
| FR-011, BEST-003 | T005 und T014 erhalten die leere Darstellung ohne Fahrstraßenauswahl. | T006 und T017. |
| FR-012, BEST-004 | Bestehender Neu-Pfad bleibt unverändert; T013 begrenzt die Typfüllung ausdrücklich auf Neu. | T018 und T020: Typauswahl, Sollstellung, Zuordnung und ausgefüllter Kreis bleiben bestehen. |
| BEST-007 | Keine Änderung an Simulationsauswahl oder Vorschau; T022 prüft den Anwendungsumfang. | T021 und manuelle Abnahme aus T023. |
| BEST-008 | Bestehende Speichern-/Verwerfen-/Prüffunktionen erhalten; keine neue Aufgabe verändert sie. | T019 und T022. |

## Format: `[ID] [P?] [Story?] Description`

- **[P]**: Parallel ausführbar, sofern keine unvollständigen Vorgänger in anderen Dateien bestehen.
- **[Story]**: Zuordnung zu US1, US2, US3 oder US4 aus [spec.md](spec.md).
- Jede Beschreibung nennt mindestens einen konkreten Dateipfad.

## Phase 1: Setup

**Purpose**: Bestehenden Prüfpfad und Arbeitsstand vor Änderungen feststellen.

- [X] T001 Prüfe den aktuellen Ausgangsstand des fokussierten Fahrstraßen-Tests mit `ctest --test-dir build -R mrdb_fahrstrassen --output-on-failure` und dokumentiere den tatsächlichen Stand in `specs/021-fahrstrassenedit-bedienung/quickstart.md`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Gemeinsame, von den Modus- und Markierungsprüfungen benötigte Entscheidung einführen.

**⚠️ CRITICAL**: Keine User-Story-Implementierung beginnt vor Abschluss dieser Phase.

- [X] T002 Ergänze in `lupe/lupeelement.h` eine rückwärtskompatible, testbare Bestimmung des Kreisstils, die bei deaktivierter Typ-Hervorhebung eine vorhandene Zuordnung stets als `Outline` und keine Zuordnung als `None` liefert; erfülle das Markierungsmodell aus [data-model.md](data-model.md#markierungsmodell)

**Checkpoint**: Der Kreisstil kann aus „zugeordnet“ und „Typ-Hervorhebung erlaubt“ ohne Fensterereignisse bestimmt werden.

---

## Phase 3: User Story 1 - Bestehendes Fahrstraßenelement in „Edit“ bearbeiten (Priority: P1) 🎯 MVP

**Goal**: In „Edit“ die Eigenschaftsliste nur für eine vorhandene Zuordnung anzeigen und die Typauswahl vollständig ausblenden.

**Independent Test**: Eine Fahrstraße auswählen, „Edit“ aktivieren, zugeordnetes und nicht zugeordnetes Element auswählen und die Eigenschaftswerte beziehungsweise Leerlaufregeln gegen den UI-Vertrag prüfen.

### Tests for User Story 1

- [X] T003 [P] [US1] Ergänze in `tests/fahrstrassen_tests.cpp` eine Regression, die in „Edit“ die Typauswahl ausblendet und die Eigenschaftsliste ohne Auswahl sowie mit vorhandener Zuordnung prüft; zitiere den Zustand [data-model.md](data-model.md#bearbeitungszustand) mit `selectedMemberId`
- [X] T004 [US1] Erweitere in `tests/fahrstrassen_tests.cpp` die vorhandenen GUI-Prüfungen um leere beziehungsweise aufgehobene Fahrstraßenauswahl und stelle sicher, dass Typauswahl und Eigenschaftsliste in „Edit“ nicht verfügbar sind

### Implementation for User Story 1

- [X] T005 [P] [US1] Ändere in `toolform.cpp` die zentrale Sichtbarkeitsberechnung, sodass die Auswahl „Fahrstrassenelementtyp“ bei „Edit“ ausgeblendet und deaktiviert wird, während Bearbeitungsart und Eigenschaftsliste gemäß `contracts/fahrstrassenedit-bedienung.md` erhalten bleiben
- [X] T006 [US1] Passe in `toolform.cpp` das Füllen der Eigenschaftsliste so an, dass Name, unveränderlicher Typ und Sollstellung nur für eine gültige vorhandene Zuordnung zugänglich bleiben; entferne keine bestehende Validierungs- oder Aktualisierungslogik
- [X] T007 [US1] Ergänze oder korrigiere in `tests/fahrstrassen_tests.cpp` die Modell-/Auswahlprüfung für einen Klick auf eine nicht zugeordnete Element-ID, damit in „Edit“ weder neue Zuordnung noch Eigenschaftsauswahl entsteht

**Checkpoint**: User Story 1 ist unabhängig testbar; „Edit“ besitzt keine sichtbare Typauswahl und zeigt nur gültige vorhandene Eigenschaften.

---

## Phase 4: User Story 2 - Zwischen „Edit“ und „Löschen“ wechseln (Priority: P1)

**Goal**: Moduswechsel entfernt veraltete Element- und Property-Zustände und zeigt ausschließlich die zulässigen Controls.

**Independent Test**: In „Edit“ eine Zuordnung auswählen, zu „Löschen“ und zurück wechseln; danach beide Controlzustände, Löschwirkung und Leerklick prüfen.

### Tests for User Story 2

- [X] T008 [US2] Ergänze in `tests/fahrstrassen_tests.cpp` einen Übergangstest „Edit → Löschen → Edit“, der Sichtbarkeit und Zurücksetzen von Eigenschaftsliste sowie ausgeblendeter Typauswahl prüft
- [X] T009 [US2] Ergänze in `tests/fahrstrassen_tests.cpp` einen Löschmodus-Test mit vorhandener und nicht vorhandener Zuordnung und prüfe gemäß [data-model.md](data-model.md#fahrstrassen-elementzuordnung) die eindeutige Identität `Fahrstrassen-Elementzuordnung.FahrstrasseId + ElementId`; nur diese Zuordnung darf entfernt werden, nicht Element oder Fahrstraße

### Implementation for User Story 2

- [X] T010 [US2] Verifiziere mit `tests/fahrstrassen_tests.cpp` das Zustandsfeld [data-model.md](data-model.md#bearbeitungszustand) `Bearbeitungszustand.selectedMemberId`: `fahrstrasseneditor.cpp` beziehungsweise der Callback in `lupeform.cpp` muss beim Moduswechsel den Modellzustand leeren, während `toolform.cpp` nur Eigenschaftsanzeige und UI-Auswahl leert; ändere Produktionscode ausschließlich, falls die Regression den bestehenden Reset als fehlerhaft nachweist
- [X] T011 [US2] Verifiziere in `tests/fahrstrassen_tests.cpp` die Aktualisierung nach dem Löschen; korrigiere `lupeform.cpp` nur, falls das gelöschte Element nicht unverzüglich ohne Editor-Kreis erscheint oder ein nicht zugeordnetes Klickziel einen Teilzustand erzeugt

**Checkpoint**: Beide Richtungen des Moduswechsels sind kohärent; „Löschen“ löscht unverändert genau eine Zuordnung und zeigt keine Eigenschafts- oder Typauswahl.

---

## Phase 5: User Story 3 - Markierungen ausschließlich auf die gewählte Fahrstraße beziehen (Priority: P1)

**Goal**: In „Edit“ und „Löschen“ alle Zuordnungen der aktuellen Fahrstraße unabhängig vom Elementtyp als nicht ausgefüllte Kreise markieren.

**Independent Test**: Zwei Fahrstraßen mit verschiedenen Rollen und gemeinsamen sowie exklusiven Elementen prüfen; Markierungen vor und nach Modus- und Fahrstraßenwechsel vergleichen.

### Tests for User Story 3

- [X] T012 [P] [US3] Erweitere `tests/fahrstrassen_tests.cpp` um alle Markierungsfälle aus [data-model.md](data-model.md#markierungsmodell): `None`, `Outline` und `Filled` abhängig von Zuordnung und erlaubter Typ-Hervorhebung
- [X] T013 [US3] Ergänze in `tests/fahrstrassen_tests.cpp` die Regression mit zwei Rollen derselben Fahrstraße und belege, dass „Edit“ sowie „Löschen“ beide Rollen gleichartig als `Outline` behandeln
- [X] T014 [US3] Ergänze in `tests/fahrstrassen_tests.cpp` einen Fahrstraßenwechsel mit A-exklusiven, B-exklusiven und gemeinsamen Elementen; implementiere den vollständigen Neuaufbau gemäß `contracts/fahrstrassenedit-bedienung.md` und [data-model.md](data-model.md#bearbeitungszustand) für `Bearbeitungszustand.selectedRouteId`

### Implementation for User Story 3

- [X] T015 [P] [US3] Ändere in `lupeform.cpp` `refreshLupePresentation()`, sodass das Zustandsfeld [data-model.md](data-model.md#bearbeitungszustand) `Bearbeitungszustand.selectedRoleId` nur im Modus `FahrstrassenElementEditMode::Neu` eine Typ-Hervorhebung beeinflusst; „Edit“ und „Löschen“ verwenden immer die regelkonforme Umrissansicht
- [X] T016 [US3] Verifiziere in `tests/fahrstrassen_tests.cpp`, dass `Bearbeitungszustand.selectedRouteId` aus [data-model.md](data-model.md#bearbeitungszustand) beim Fahrstraßenwechsel die vollständige Neuableitung aller Elementmarkierungen bewirkt; korrigiere `lupeform.cpp` nur, falls alte Stile sichtbar bleiben oder Simulationsmarkierungen betroffen sind
- [X] T017 [US3] Führe in `tests/fahrstrassen_tests.cpp` die Regression für keine oder aufgehobene Fahrstraßenauswahl aus und ergänze fehlende Assertions, dass in Edit/Löschen ausschließlich `None` sichtbar bleibt

**Checkpoint**: Für jede dargestellte Elementposition ist der Markierungsstil exakt aus aktueller Fahrstraße und aktueller Bearbeitungsart ableitbar.

---

## Phase 6: User Story 4 - „Neu“ und übrige Funktionen unverändert nutzen (Priority: P2)

**Goal**: Die neue Darstellung darf Typauswahl, Sollstellung, Zuordnung, Speicherung und übrige Bestandsfunktionen von „Neu“ nicht verändern.

**Independent Test**: Nach einem Edit-/Löschen-Wechsel „Neu“ aktivieren, Typ auswählen, zulässige Zuordnung anlegen und bestehende Speichern-/Prüffunktionen ausführen.

### Tests for User Story 4

- [X] T018 [US4] Ergänze in `tests/fahrstrassen_tests.cpp` einen Rückkehrtest Edit/Löschen → Neu, der sichtbare Typauswahl, Sollstellung und typabhängige `Filled`-/`Outline`-Markierung prüft
- [X] T019 [US4] Sichere in `tests/fahrstrassen_tests.cpp` die bestehenden Button-, Arbeitsdaten- und Validierungsregeln für Speichern, Nur speichern, Verwerfen und Prüfung ohne Erwartungsänderung ab
- [X] T020 [US4] Führe in `tests/fahrstrassen_tests.cpp` bestehende zulässige und unzulässige Zuordnungsfälle im Modus „Neu“ aus und decke gemäß [data-model.md](data-model.md#fahrstrassen-elementzuordnung) die Regel `Fahrstrassen-Elementzuordnung.FahrstrasseId + ElementId` zur eindeutigen Zuordnung ab; ergänze nur fehlende Regressionen für den unveränderten Ablauf

### Implementation for User Story 4

- [X] T021 [US4] Verifiziere in `tests/fahrstrassen_tests.cpp` mit separaten Assertions, dass „Neu“-Bedingungen und -Validierungen sowie Persistenzpfade und Simulationsmarkierungen unverändert bleiben; korrigiere `toolform.cpp`, `lupeform.cpp` oder `fahrstrasseneditor.cpp` ausschließlich bei einer nachgewiesenen Kopplung

**Checkpoint**: „Neu“ und bestehende Editoraktionen sind gegenüber dem Ausgangsstand unverändert nutzbar.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Vollständige Verifikation und getrennte Dokumentation automatisierter und manueller Ergebnisse.

- [X] T022 Führe aus dem Projektverzeichnis `cmake --build build` und anschließend `ctest --test-dir build -R "mrdb_fahrstrassen|validation" --output-on-failure` aus; dokumentiere tatsächliche Befehle und Ergebnisse in `specs/021-fahrstrassenedit-bedienung/quickstart.md`
- [ ] T023 Führe die manuelle Sichtabnahme gemäß `specs/021-fahrstrassenedit-bedienung/quickstart.md` durch und dokumentiere dünne Kreise, Zwischenzustände, unsichtbare Controls und Rückkehr nach „Neu“ als bestanden oder offen
- [X] T024 Aktualisiere bei erfüllten Aufgaben den Implementierungs- und Prüfstand in `specs/021-fahrstrassenedit-bedienung/quickstart.md`; führe ausgeführte automatische Prüfungen und verbleibende manuelle Abnahmen getrennt auf

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Keine Abhängigkeiten.
- **Foundational (Phase 2)**: Hängt von T001 ab und blockiert US1–US3.
- **US1 (Phase 3)**: Hängt von T002 ab.
- **US2 (Phase 4)**: Hängt von T002 ab; nutzt die durch T004/T005 etablierte Edit-Darstellung, bleibt aber über einen eigenen Übergangstest prüfbar.
- **US3 (Phase 5)**: Hängt von T002 ab; kann nach US1 parallel zu US2 umgesetzt werden.
- **US4 (Phase 6)**: Hängt von T004 und T013 ab, weil es deren Nichtbeeinflussung von „Neu“ verifiziert.
- **Polish (Phase 7)**: Hängt von allen gewünschten User Stories ab.

### User Story Dependencies

- **US1 (P1)**: MVP; liefert den modusspezifischen Controlzustand für „Edit“.
- **US2 (P1)**: Nutzt gemeinsame Sichtbarkeitslogik, besitzt aber unabhängige Moduswechsel- und Löschprüfung.
- **US3 (P1)**: Nutzt ausschließlich die Markierungsentscheidung, unabhängig von UI-Eigenschaftswerten.
- **US4 (P2)**: Verifiziert Rückkehr und Nichtregression der bestehenden „Neu“- und Editorfunktionen.

### Within Each User Story

- Prüf- beziehungsweise Regressionsergänzungen vor beziehungsweise zusammen mit der zugehörigen Implementierung ausführen.
- Bestehende Pfade in `fahrstrasseneditor.cpp` nur ändern, wenn US2/US4 einen konkreten Fehler nachweisen.
- Story erst abschließen, wenn ihr Independent Test erfüllt ist.

### Parallel Opportunities

- T003 und T005 können parallel vorbereitet werden, da sie `tests/fahrstrassen_tests.cpp` beziehungsweise `toolform.cpp` betreffen.
- T008–T011 bauen derselbe Test- und Produktionspfad nacheinander auf; Parallelität ist erst nach abgestimmter Testaufteilung möglich.
- T012 und T015 können parallel vorbereitet werden, da sie `tests/fahrstrassen_tests.cpp` beziehungsweise `lupeform.cpp` betreffen.
- T018–T021 werden nach T005 und T015 koordiniert in derselben Testdatei ergänzt.
- Mehrere unmarkierte Testaufgaben innerhalb derselben Datei werden nacheinander eingefügt.

---

## Parallel Example: User Story 3

```text
Task: T012 erweitert die Markierungsfalltabelle in tests/fahrstrassen_tests.cpp
Task: T015 aktiviert Typ-Hervorhebung in lupeform.cpp ausschließlich für Neu
```

T012 und T015 bearbeiten verschiedene Dateien und können parallel umgesetzt
werden; T013/T014 werden anschließend koordiniert in der Testdatei ergänzt.

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. T001 Ausgangsprüfung ausführen.
2. T002 Markierungsentscheidung vorbereiten.
3. T003–T007 vollständig umsetzen und prüfen.
4. Anhalten und „Edit“-Szenario unabhängig validieren.

### Incremental Delivery

1. Foundation abschließen.
2. US1 liefern: Eigenschaftsliste ohne Typauswahl.
3. US2 liefern: Löschmodus und Zustandswechsel.
4. US3 liefern: rollenunabhängige Umrissmarkierungen.
5. US4 nachweisen: „Neu“ und übrige Funktionen unverändert.
6. Build, fokussierte CTests und manuelle Sichtabnahme dokumentieren.

### Parallel Team Strategy

- Entwickler A: US1-Sichtbarkeitslogik und zugehörige Regressionen.
- Entwickler B: US3-Markierungslogik nach T002 und zugehörige Regressionen.
- Gemeinsame Integration: US2-Übergänge sowie US4-Rückkehr nach „Neu“.
- Abschluss: T022–T024 durch einen Verantwortlichen, damit Prüfstand und offene Punkte konsistent dokumentiert werden.

## Notes

- Aufgaben mit `[P]` berühren bevorzugt unterschiedliche Dateien; gemeinsame Testdatei-Anpassungen sind vor dem Schreiben zu koordinieren.
- Keine Aufgabe verändert `.agents/`, Spezifikation, Datenbankfeld oder öffentliche Schnittstelle außerhalb der explizit genannten Feature-Artefakte.
- Bei einem abweichenden Istzustand wird vor Implementierung geprüft, ob die Aufgabe bestehenden Code nur verifizieren statt duplizieren soll.
- Manuelle Sichtabnahme bleibt sichtbar offen, bis T023 tatsächlich durchgeführt und dokumentiert ist.
