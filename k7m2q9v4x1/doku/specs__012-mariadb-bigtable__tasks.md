---

description: "Task list for centralizing MariaDB connection profiles in BigTable"
---

# Tasks: Zentrale MariaDB-Verbindungsdaten

**Input**: Design documents from `/specs/012-mariadb-bigtable/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Required by the specification success criteria and the quickstart validation guide.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Maßgeblich sind [Projektanweisungen](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), die Quellen in [spec.md](./spec.md), [research.md](./research.md) und der [BigTable-Vertrag](./contracts/bigtable-connections.md).

| Anforderung / Bestandsregel | Umsetzung | Verifikation |
|----------------------------|-----------|-------------|
| FR-001 bis FR-005, BEST-001, BEST-004, BEST-005 | T017, T023–T029 | T019–T022, T067 |
| FR-006, FR-009, BEST-006 | T018, T034–T042 | T030–T033, T069 |
| FR-007, FR-008, FR-021, FR-022 | T004–T008, T036–T037, T062 | T008, T016, T032, T067 |
| FR-010, FR-023, BEST-003 | T024, T031, T038–T042 | T031, T033, T067 |
| FR-011 bis FR-014 | T046–T052 | T043–T045, T067 |
| FR-015 bis FR-020 | T053–T062 | T054–T056, T067 |
| FR-002, FR-018, BEST-002 | T009–T011, T024 | T011, T056, T067 |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Parallel ausführbar, sofern keine abhängige Vorgängeraufgabe noch offen ist.
- **[Story]**: User Story `US1` bis `US4`.
- Alle Pfade sind relativ zum Projekt `CPP/estw/estw3/`.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Build- und Testinfrastruktur für isolierte BigTable-Verarbeitung anlegen.

- [X] T001 Ergänze in `CMakeLists.txt` projektlokal die Quellen `bigtableconnectionclient.cpp` und `connectionrepository.cpp` sowie die WinHTTP-Systembibliothek für `estw3`.
- [X] T002 Ergänze in `CMakeLists.txt` eigenständige CTest-Ziele für `tests/bigtableconnectionclient_tests.cpp` und `tests/connectionrepository_tests.cpp`.
- [X] T003 [P] Ergänze in `tests/` gemeinsame synthetische Testdaten und Fake-Transport-Hilfen für BigTable-Profile in `tests/bigtableconnectiontestsupport.h`, ohne reale Schlüssel oder Produktivdaten.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Gemeinsame Daten-, Transport- und Repository-Grundlagen schaffen; blockiert alle User Stories.

- [X] T004 Definiere in `connectionrepository.h` das zentrale Profildokument, Lade-/Upsert-Ergebnis, Fehlerkategorie und Workflowstatus gemäß [data-model.md: Zentrales Verbindungsprofil, Vorgangszustände](./data-model.md).
- [X] T005 Implementiere in `connectionrepository.cpp` die Dokumentvalidierung für [data-model.md: Zentrales Verbindungsprofil.schemaVersion](./data-model.md), [data-model.md: Zentrales Verbindungsprofil.id](./data-model.md) und die Key/ID-Gleichheit.
- [X] T006 Implementiere in `connectionrepository.cpp` die Validierung und Normalisierung für [data-model.md: Zentrales Verbindungsprofil.name](./data-model.md), [data-model.md: Zentrales Verbindungsprofil.host](./data-model.md), [data-model.md: Zentrales Verbindungsprofil.database](./data-model.md), [data-model.md: Zentrales Verbindungsprofil.user](./data-model.md) und [data-model.md: Zentrales Verbindungsprofil.password](./data-model.md).
- [X] T007 Implementiere in `connectionrepository.cpp` Port- und Typprüfung für [data-model.md: Zentrales Verbindungsprofil.port](./data-model.md), einschließlich getrenntem zentralem Speicher- und estw3-Nutzungsbereich.
- [X] T008 Ergänze in `tests/connectionrepository_tests.cpp` Parser-, Unicode-, Pflichtfeld-, Namens-, GUID- und Portgrenztests für T004–T007.
- [X] T009 Ergänze in `configsettings.h` lokale v2-Strukturen gemäß [data-model.md: Lokale estw3-Konfiguration.version](./data-model.md), [data-model.md: Lokale estw3-Konfiguration.dataSource](./data-model.md), [data-model.md: Lokale estw3-Konfiguration.csvPath](./data-model.md), [data-model.md: Lokale estw3-Konfiguration.mqttMode](./data-model.md), [data-model.md: Lokale estw3-Konfiguration.mqttAddress](./data-model.md), [data-model.md: Lokale estw3-Konfiguration.activeMariaProfileId](./data-model.md) und [data-model.md: Lokale estw3-Konfiguration.connectionMigration](./data-model.md).
- [X] T010 Implementiere in `configsettings.cpp` das Laden und Serialisieren von v2 ohne Profile und ohne Zugangsdaten; behalte strikte Erkennung beschädigter Versionen bei.
- [X] T011 Ergänze in `tests/configsettings_tests.cpp` Roundtrip-, Fehler-, CSV/mrdb- und „keine Zugangsdaten im lokalen JSON“-Tests für T009–T010.
- [X] T012 Implementiere in `bigtableconnectionclient.h` und `bigtableconnectionclient.cpp` Endpoint-/Schlüsselkonfiguration aus der Umgebung sowie 15-Sekunden-Timeout nach [contracts/bigtable-connections.md](./contracts/bigtable-connections.md).
- [X] T013 Implementiere in `bigtableconnectionclient.cpp` Action-12-Laden mit Formularfeldern und Antwortprüfung; ein leeres Content-Array bleibt ein erfolgreicher leerer Bestand.
- [X] T014 Implementiere in `bigtableconnectionclient.cpp` Action-21-Upsert mit Formular-URL-Kodierung und Antwortprüfung; implementiere keinen Löschpfad.
- [X] T015 Implementiere in `bigtableconnectionclient.cpp` secretsichere Fehlerkategorien und Fehlermeldungsabbildung ohne Rohantworten, Schlüssel oder Passwörter.
- [X] T016 [P] Ergänze in `tests/bigtableconnectionclient_tests.cpp` Vertragstests für Action, Felder, Sonderzeichen, Timeout, HTTP-/JSON-/Error-Fehler und secretsichere Ausgaben.
- [X] T017 Implementiere in `connectionrepository.cpp` das vollständige Laden, sortierte Profilabbildung und zentrale Auswahlauflösung über aktive ID.
- [X] T018 Implementiere in `connectionrepository.cpp` Diff-Berechnung ausschließlich für neue und geänderte Profile; fehlende Arbeitskopien erzeugen niemals Löschoperationen.
- [X] T019 Ergänze in `tests/connectionrepository_tests.cpp` Tests für Auswahl, keine Ersatzwahl, sortierte Liste, unveränderte Profile und Diff ohne Löschereignisse.

**Checkpoint**: Lokale Konfiguration, transportnaher Client und Repository sind isoliert testbar.

---

## Phase 3: User Story 1 - Gemeinsame Verbindung verwenden (Priority: P1) 🎯 MVP

**Goal**: Eine zentrale Verbindung anhand der lokal gespeicherten aktiven ID bei Bedarf laden und in allen vorhandenen MariaDB-Pfaden verwenden.

**Independent Test**: Mit drei synthetischen Profilen, zwei lokalen Konfigurationen und allen vorhandenen Connectorpfaden ist die ausgewählte ID eindeutig nachweisbar.

### Tests for User Story 1

- [X] T020 [US1] Ergänze in `tests/configconnection_tests.cpp` zentrale Testprofile und Repository-Injektion für sechs MariaDB-Connectorpfade.
- [X] T021 [P] [US1] Ergänze in `tests/configsettings_tests.cpp` die Prüfung unabhängiger aktiver IDs und Neustartauflösung für zwei lokale Konfigurationen.
- [X] T022 [US1] Ergänze in `tests/configconnection_tests.cpp` Negativtests für fehlende ID, leeren Bestand und „kein Fallback auf eine andere Verbindung“.

### Implementation for User Story 1

- [X] T023 [US1] Passe `structs.h` und `configsettings.h` so an, dass lokale Auswahl und zentraler Laufzeitprofilbestand klar getrennt sind und bestehende Aufrufer weiterhin `activeMariaConnection()` verwenden können.
- [X] T024 [US1] Integriere in `main.cpp` den Repository-Ladevorgang ausschließlich beim ersten MariaDB-Bedarf und beim Öffnen der Verbindungsverwaltung; halte CSV/mrdb unabhängig.
- [X] T025 [US1] Passe in `main.cpp` die Fehlerbehandlung an, damit fehlende Auswahl, Dienstfehler und gültig leerer Bestand unterschieden und mit `Win32Form::showMessage` angezeigt werden.
- [X] T026 [US1] Passe `mainform.cpp` an, damit Name, Host und Port aus dem zentral geladenen Laufzeitprofil beziehungsweise die fehlende Auswahl angezeigt werden.
- [X] T027 [US1] Sicher in `configform.cpp` zu, dass ein erneut geladener zentraler Bestand offene Eingaben nicht ohne Rückfrage ersetzt und externe Aktualisierung der aktiven ID bestätigt wird.
- [X] T028 [US1] Aktualisiere bestehende Aufrufer von `activeMariaProfile()` in `aktionen.cpp` und Persistenzdateien nur soweit nötig, damit alle sechs MariaDB-Pfade dieselbe lokal ausgewählte, zentral geladene Verbindung verwenden.
- [X] T029 [US1] Erhalte in `main.cpp` den Cache-Reset nach erfolgreichem Setup-Speichern und dokumentiere den unveränderten Ablauf in `specs/012-mariadb-bigtable/quickstart.md`.

**Checkpoint**: MariaDB kann aus dem gemeinsamen Bestand geladen und unabhängig pro Installation ausgewählt werden.

---

## Phase 4: User Story 2 - Verbindung im Setup anlegen oder bearbeiten (Priority: P1)

**Goal**: Zentrale Profile ausschließlich über Neu und Bearbeiten verwalten und erst beim Setup-Speichern übertragen.

**Independent Test**: Win32-Automation bestätigt Detail-/Test-/Abbruchverhalten, genau einen Bearbeiten-Menüpunkt und Schreibzugriffe nur nach Setup-Speichern.

### Tests for User Story 2

- [X] T030 [US2] Passe `tests/configform_tests.cpp` vom vorhandenen Löschszenario auf „Kontextmenü enthält genau Bearbeiten“ und Tastatur-/Mauszielauflösung um.
- [X] T031 [US2] Ergänze in `tests/configform_tests.cpp` Schreibzähler für Detail-Speichern, Testen, Auswahlwechsel, Setup-Abbruch und bestätigtes Setup-Speichern.
- [X] T032 [US2] Ergänze in `tests/configform_tests.cpp` UI-Prüfungen für leere Liste, erste Neuanlage, Umbenennung mit stabiler ID und maskiertes Pflicht-Passwort.
- [X] T033 [P] [US2] Ergänze in `tests/connectionrepository_tests.cpp` Upsert-Tests, dass unveränderte Profile keinen und bestätigte neue/geänderte Profile genau die erwarteten Schreibvorgänge erhalten.

### Implementation for User Story 2

- [X] T034 [US2] Entferne in `mariaconnectionforms.h` und `mariaconnectionforms.cpp` die Methode `remove()` und alle Löschdialoge, Löschmenüeinträge und Auswahlbefehle.
- [X] T035 [US2] Passe in `mariaconnectionforms.cpp` den Kontextmenüaufbau so an, dass ausschließlich **Bearbeiten** angeboten und per Maus, Kontextmenütaste oder Umschalt+F10 ausgeführt wird.
- [X] T036 [US2] Erzeuge in `mariaconnectionforms.cpp` neue stabile GUIDs statt lokaler Laufnummern und implementiere die Regeln aus [data-model.md: Zentrales Verbindungsprofil.id](./data-model.md).
- [X] T037 [US2] Passe `MariaConnectionEditForm` in `mariaconnectionforms.cpp` für nichtleeres Passwort und getrennten Speicher-/Nutzungs-Portbereich an; behalte Maskierung, Testen und Arbeitskopie bei.
- [X] T038 [US2] Erweitere `configform.h` und `configform.cpp` um den Repository- bzw. Lade-/Speicher-Callback, ohne Transportwissen in den Formularen zu hinterlegen.
- [X] T039 [US2] Implementiere in `configform.cpp` den Bestandsabgleich beim Öffnen der Verwaltung und den bestätigten Diff-Commit beim Setup-Speichern.
- [X] T040 [US2] Implementiere in `configform.cpp` parallele Speichersperre, Fortschrittsstatus und sichere Abbruchmöglichkeit für laufende zentrale Vorgänge.
- [X] T041 [US2] Erhalte in `configform.cpp` bei Speicherfehlern Arbeitskopie und Setup offen; rein lokale Auswahländerungen speichern nur die lokale Konfiguration.
- [X] T042 [US2] Entferne in `configsettings.cpp` dauerhafte Serialisierung kompletter Profile und binde lokale aktive ID sowie lokale Nicht-Verbindungsdaten an den v2-Gesamtsatz.

**Checkpoint**: Neu/Bearbeiten funktioniert vollständig; kein UI- oder Transportpfad kann löschen.

---

## Phase 5: User Story 3 - Lokale Altbestände kontrolliert übernehmen (Priority: P1)

**Goal**: Lokale Gesamtsätze und Einzelschlüssel nach Vorschau und Konfliktentscheidung einmalig in zentrale Profile übertragen.

**Independent Test**: Beide Altformate, Abbruch, Wiederholung, Konflikte, Teilerfolg und abgeschlossener Neustart sind mit temporärem Speicher vollständig prüfbar.

### Tests for User Story 3

- [X] T043 [US3] Ergänze in `tests/configsettings_tests.cpp` Erkennung und Voransicht lokaler `estw3_config_v1`-Profile und alter Einzelschlüssel ohne Schreibzugriff beim Laden.
- [X] T044 [P] [US3] Ergänze in `tests/connectionrepository_tests.cpp` Migrationstests für bestehende inhaltliche Treffer, andere IDs, Namenskollision, ungültige Pflichtfelder und inkompatible Ports.
- [X] T045 [US3] Ergänze in `tests/configsettings_tests.cpp` Wiederanlauf-, Abbruch-, Teilerfolgs- und „abgeschlossen wird nicht erneut importiert“-Tests für Migrationsstatus.

### Implementation for User Story 3

- [X] T046 [US3] Implementiere in `configsettings.cpp` die Erkennung von `estw3_config_v1` und Einzelschlüsseln als temporäre Migrationseingabe, ohne ältere Daten beim bloßen Laden zu überschreiben.
- [X] T047 [US3] Implementiere in `connectionrepository.cpp` die Migrationsplanung gemäß [data-model.md: Migrationszuordnung.legacyReference](./data-model.md), [data-model.md: Migrationszuordnung.targetProfileId](./data-model.md), [data-model.md: Migrationszuordnung.state](./data-model.md) und [data-model.md: Migrationszuordnung.lastKnownMatch](./data-model.md).
- [X] T048 [US3] Implementiere in `connectionrepository.cpp` Zuordnung identischer Inhalte, GUID-Erzeugung, Konfliktentscheidung und idempotente Wiederholung mit denselben IDs.
- [X] T049 [US3] Implementiere in `configform.cpp` eine Migrationsvorschau mit Ziel, Profilnamen und Konflikten; ein Abbruch darf keine zentrale oder lokale Änderung auslösen.
- [X] T050 [US3] Implementiere in `configsettings.cpp` Migrationsabschluss erst nach zentraler Rücklesebestätigung und lokal gespeichertem Marker; verhindere erneute Altimporte nach Abschluss.
- [X] T051 [US3] Ergänze nach bestätigter Migration in `main.cpp` eine gesonderte, opt-in Bereinigung ausschließlich bekannter lokaler Altzugangsdaten; ändere keine fremden KVS-Schlüssel.
- [X] T052 [US3] Dokumentiere in `.agents/MARIADB_VERBINDUNGEN.md` die neue Speicherquelle, Vorschau, Abschlussmarker und ausdrücklich erhaltenen Altbestand gemäß Projektvorgabe.

**Checkpoint**: Bestehende Installationen sind kontrolliert, konfliktfrei und wiederanlauffähig migrierbar.

---

## Phase 6: User Story 4 - Bei Ausfällen sicher weiterarbeiten (Priority: P2)

**Goal**: Dienst-, Konflikt- und Teilerfolgsfälle sicher darstellen, Arbeitskopie erhalten und CSV/mrdb unabhängig nutzen.

**Independent Test**: Simulierter Timeout, HTTP-/Antwortfehler, externer Konflikt, zweiter Schreibfehler und lokaler Speicherfehler führen stets zu nachvollziehbaren Wiederholungszuständen.

### Tests for User Story 4

- [X] T053 [P] [US4] Ergänze in `tests/bigtableconnectionclient_tests.cpp` Timeout-, fehlender-Schlüssel-, falsche-Action-, beschädigte-Antwort- und Zertifikatsfehler-Fälle.
- [X] T054 [P] [US4] Ergänze in `tests/connectionrepository_tests.cpp` Konflikt-, Timeout-nach-POST-, zweiten-Schreibfehler- und Rücklese-Wiederholungsfälle.
- [X] T055 [P] [US4] Ergänze in `tests/configform_tests.cpp` lokale Speicherfehler nach zentralem Erfolg sowie getrennte Anzeige bestätigter, offener und unklarer Vorgänge.
- [X] T056 [P] [US4] Ergänze in `tests/configsettings_tests.cpp` und `tests/configconnection_tests.cpp` Regressionen für CSV/mrdb ohne BigTable-Schlüssel und Start-/Ladepfade ohne zentralen Zugriff.

### Implementation for User Story 4

- [X] T057 [US4] Implementiere in `connectionrepository.cpp` Rücklesen nach unklarem Ergebnis, Wiederholung mit derselben GUID und getrennte Vorgangsstatus gemäß [data-model.md: Vorgangszustände](./data-model.md).
- [X] T058 [US4] Implementiere in `connectionrepository.cpp` Konfliktprüfung für extern geänderte IDs und Namen sowie Erhaltung unbeteiligter externer Ergänzungen.
- [X] T059 [US4] Implementiere in `connectionrepository.cpp` und `bigtableconnectionclient.cpp` Schreibsperre bei fehlerhaft, unvollständig oder beschädigt geladenem Bestand.
- [X] T060 [US4] Passe `configform.cpp` an, damit nach Teilerfolg die Arbeitskopie offen bleibt, bestätigte Änderungen nicht rückgängig dargestellt werden und nur offene/unklare Vorgänge wiederholt werden.
- [X] T061 [US4] Passe `main.cpp` und `configform.cpp` an, damit lokales Konfigurationsspeichern nach zentralem Erfolg gezielt wiederholbar bleibt, ohne eine unklare aktive Verbindung weiterzuverwenden.
- [X] T062 [US4] Stelle in `main.cpp`, `configform.cpp`, `mariaconnectionforms.cpp`, `bigtableconnectionclient.cpp` und `connectionrepository.cpp` sicher, dass keine Ausnahme-, Anfrage- oder Antwortdaten Passwörter beziehungsweise Sicherheitsschlüssel ausgeben.

**Checkpoint**: Fehler und Teilerfolge sind sicher wiederholbar; lokale Quellen bleiben unabhängig nutzbar.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Vollständige Verifikation, Dokumentation und Abschlussnachweis.

- [X] T063 [P] Prüfe in `specs/012-mariadb-bigtable/contracts/bigtable-connections.md` die dokumentierten Aktionen 12/21 gegen Implementierung und Tests und halte die Löschgrenze explizit.
- [X] T064 [P] Aktualisiere `.agents/index.md` und `.agents/MARIADB_VERBINDUNGEN.md` für die zentrale Profilablage, Verbindungsverwaltung ohne Löschen, Migration und Sicherheitszugriff.
- [X] T065 [P] Aktualisiere `specs/012-mariadb-bigtable/quickstart.md` mit tatsächlichen Buildbefehlen, Testzielen, Prüfstand und noch offener manueller Abnahme.
- [X] T066 Führe aus dem Repository-Root einen separaten CMake/Ninja-Build in `build/feature012` für `estw3` und alle Tests aus und behebe ausschließlich durch diese Änderung verursachte Fehler in den betroffenen Dateien.
- [X] T067 Führe `ctest --test-dir build/feature012 --output-on-failure` aus, dokumentiere alle Ergebnisse und offene Testlücken in `specs/012-mariadb-bigtable/quickstart.md`.
- [ ] T068 Führe die manuell mögliche Win32-/Setup-Abnahme gegen einen isolierten Testdienst nach `specs/012-mariadb-bigtable/quickstart.md` aus und trenne tatsächliche Ergebnisse von verbleibenden manuellen Prüfungen.
- [X] T069 Prüfe in `CMakeLists.txt`, Tests und Quellcode per Suche, dass kein Produktivschlüssel, Produktiv-Endpoint-Zugriff in Tests, Profillöschpfad oder Action 22 existiert.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Sofort startbar.
- **Foundational (Phase 2)**: Hängt von T001–T003 ab und blockiert alle User Stories.
- **User Story 1**: Beginnt nach T019.
- **User Story 2**: Beginnt nach T019; basiert zusätzlich auf vorhandener US1-Integration beim Commit über `ConfigForm`.
- **User Story 3**: Beginnt nach T019 und kann parallel zu US2 entwickelt werden, benötigt für UI-Vorschau T038–T040.
- **User Story 4**: Beginnt nach T019; Abschluss hängt vom Repository/Client aus Phase 2 und den UI-Callbacks aus US2 ab.
- **Polish**: Nach den gewünschten User Stories.

### User Story Dependencies

- **US1**: Unabhängiger MVP; ohne Schreibverwaltung kann ein zentraler Testbestand gelesen und verwendet werden.
- **US2**: Nutzt US1-Laden/Auflösen, ist ansonsten unabhängig von Migration.
- **US3**: Nutzt dieselben Upsert- und Konfliktpfade wie US2, bleibt fachlich separat prüfbar.
- **US4**: Querschnittliches Inkrement, das die ersten drei Stories robuster macht.

### Within Each User Story

- Tests vor zugehöriger Implementierung erstellen.
- Modelle/Feldregeln vor Repository- oder UI-Integration.
- Transport und Repository bleiben unabhängig von Win32-Formularen.
- Story erst nach unabhängigem Test und Quickstart-Checkpoint abschließen.

### Parallel Opportunities

- T003 und die CMake-Basis können parallel vorbereitet werden.
- T016, T019 und T020–T022 können nach ihren zugehörigen Implementierungen parallel geprüft werden.
- T030–T032 sind sequenziell in `tests/configform_tests.cpp`; T033 kann parallel in `tests/connectionrepository_tests.cpp` geprüft werden.
- T043–T045 und T053–T056 können in separaten Testdateien parallel entwickelt werden.
- T063–T065 sind unabhängige Dokumentationsabschlüsse.

## Parallel Example: User Story 1

```text
T020: Connectorpfade in tests/configconnection_tests.cpp
T021: Zwei lokale Konfigurationen in tests/configsettings_tests.cpp
T022: Fehlende Auswahl in tests/configconnection_tests.cpp
```

## Parallel Example: User Story 2

```text
T030-T032: Kontextmenü-, Schreib- und Detailprüfung sequenziell in tests/configform_tests.cpp
T033: Upsert-Diff parallel in tests/connectionrepository_tests.cpp
```

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 und Phase 2 abschließen.
2. US1 implementieren und mit zentralem Testbestand, lokaler Auswahl und Connectorpfaden prüfen.
3. Build und `configsettings`, `connectionrepository`, `bigtableconnectionclient`-Tests ausführen.
4. Erst danach Schreibverwaltung freigeben.

### Incremental Delivery

1. Lesen und aktive Auswahl (US1).
2. Neu/Bearbeiten ohne Löschen (US2).
3. Kontrollierte Migration (US3).
4. Konflikt-, Fehler- und Wiederanlaufhärtung (US4).
5. Vollständiger Build, CTest und manuelle isolierte Abnahme.

### Parallel Team Strategy

Mit mehreren Bearbeitern:

1. Team A: BigTable-Client und Vertragstests.
2. Team B: lokale Konfiguration, Migration und Repository.
3. Team C: Setup-/Win32-Integration und UI-Tests.
4. Zusammenführung erst nach den gemeinsamen Repository-Schnittstellen aus Phase 2.

## Notes

- Alle neuen C++-Dateien folgen C++20, RAII, `right const`, trailing return types und lowerCamelCase.
- Dateien unter `../../tools/` werden nicht geändert.
- Keine Aufgabe darf einen BigTable-Löschpfad einführen.
- Produktivdaten und reale Sicherheitsnachweise sind in automatisierten Prüfungen unzulässig.
- Nach Implementierungsaufgaben werden tatsächlich ausgeführte Builds/Tests und manuelle Restprüfungen getrennt dokumentiert.

