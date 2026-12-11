# Tasks: Weichenstellung mit Action 6 melden

**Input**: Entwurfsdokumente aus `specs/004-weichenstellung-melden/`.

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [MQTT-Vertrag](contracts/mqtt-weichenstellung.md) und [quickstart.md](quickstart.md).

**Tests**: Die spezifizierten Abnahmeszenarien werden entsprechend dem verbindlichen Verifikationsentwurf aus plan.md und research.md als gezielte Regressionen ergänzt. Testfälle vor der jeweiligen Implementierung schreiben; der Agent führt nach der Implementierung einen aktuellen Build und die passenden Laufzeittests aus und dokumentiert tatsächliche Ergebnisse.

**Organization**: Drei Anwendergeschichten mit eigenen Abnahmekriterien. T001–T018 betreffen implementierte beziehungsweise statisch geprüfte Code-/Dokumentarbeit; T019 führt der Agent aus; T020 bleibt die manuelle Benutzerabnahme. Build und die vier vorgesehenen automatisierten Laufzeittests sind am 2026-12-07 bestanden; die manuelle UI-Abnahme T020 steht aus.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Verbindliche Originalquellen: [Stellung](../../.agents/weiche.md#stellung), [Zungenstellung](../../.agents/weiche.md#zungenstellung), [Verschluss](../../.agents/weiche.md#verschluss-einer-weiche), [Umlaufmelder](../../.agents/weiche.md#umlaufmelder), [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat), [Aktionen](../../.agents/telegramme.md#aktionen), [Signalzustände](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände), [MQTT-Vertrag](../../.agents/MQTT.md#telegrammvertrag), [Elementtypen](../../.agents/datenstrukturen.md#elementtypen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten). Quellenstatus und Bestandserhaltungsregeln stehen in spec.md und plan.md. Einstieg: [Dokumentationskatalog](../../.agents/index.md); maßgebliche Arbeitsregeln: [AGENTS.md](../../AGENTS.md) und `/cpp/AGENTS.md`.

Originaldokumente bleiben unverändert. Historische Berichte sind keine Sollquellen. Bereits vorhandene Stellungsumrechnung, Schutzregeln, Retain-Verwaltung und Datenvalidierung werden erhalten und geprüft; ihre Erwähnung ist kein Auftrag zur erneuten Implementierung. Vor Änderungen betroffene Klassen und Aufrufer lesen. Neue technische Widersprüche vor abhängigen Arbeiten auflösen.

| Anforderung / Bestandsregel | Umsetzung oder vorhandener Bestand | Verifikation und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001 | T006, T008; bestehendes `Weiche::getStellung()` | T005, T009, T020: jeder Übergang genau einmal, Zwischen-0 auch beim Nachholen erhalten |
| FR-002 | T003, T008; bestehendes `serializeTelegram()` | T004, T009, T013: exaktes Topic, numerische ID/Action/Stellung, richtige Weiche |
| FR-003 | T006, T011 | T005, T010, T013, T020: Motor, Fahrstraßenanforderung, Auffahren, Reset; keine Meldung ohne Änderung |
| FR-004 | T008; Typ-ID, Schutz- und Anzeigelogik bleiben Bestand | T013, T015, T017, T019, T020: nur aktive Simulationsweichen, unveränderte Editor-/Schutzregeln |
| FR-005 | T008 bindet bestehende Retain-Veröffentlichung an; Retain-Map bleibt erhalten | T014, T015, T020: letzter Wert je Weiche, keine alten Werte nach Neustart |
| FR-006 | T008, begrenzte bestehende Brokeraufnahme; T012 nur bei nötiger interner Testextraktion | T012, T015, T017, T020: Diagnose, kein Rückrollen/Abbruch; keine Retainänderung bei fehlgeschlagener Aufnahme |
| FR-007 | T003, T007, T008; Empfangspfad bleibt unverändert | T004, T009, T016, T017, T020: keine Anfangs-/periodische Weichenausgabe, kein neues Kommando |
| BEST-001 | Bestehendes `mqttdetail::Telegram`/JSON; T003, T008 | T004, T009: geltendes Telegrammformat und feste Actionnummer |
| BEST-002 | Bestehendes `getStellung()` unverändert; T006 nutzt Rückgabewert | T005, T010, T020: richtige Werte unabhängig von Zungenrichtung, Rotation und Spiegelung |
| BEST-003 | Bestehende Guards, Verschluss und Melder unverändert | T013, T017, T019, T020: Ablehnung ohne Meldung und unveränderte Schutz-/Anzeigeergebnisse |
| BEST-004 | Bestehender Broker-Lebenszyklus; T008 | T014, T015, T020: nur Simulation, Ende verwirft Zustände, Portkonflikt hält Simulation nicht an |
| BEST-005 | Signalpfad, QoS-Verwaltung und übrige Wiederholung unverändert; T007 enge Ausnahme | T004, T016, T019: Signalwiederholung/Retain/Änderungsfilter erhalten; DUP separat korrekt |
| BEST-006 | Bestehende IDs, `ElementTypId`, `structs.h`, Validierung und Laden | T013, T017, T020: nur richtige Projekt-/Element-ID; keine Datenformat- oder Ladeänderung |

## Format: `[ID] [P?] [Story] Description`

`[P]` kennzeichnet ausschließlich Aufgaben an unterschiedlichen Dateien, die nach den genannten Voraussetzungen parallel bearbeitet werden können. `[US1]` bis `[US3]` ordnen Aufgaben einer Geschichte zu. Kein Storylabel für Vorbereitung, Grundlage und Abschluss. Pfade in Aufgaben gelten relativ zum Repositoryroot; Dokumentlinks relativ zu diesem Featureverzeichnis. Feldkennungen verweisen auf die kanonischen Definitionen in data-model.md und sind keine zusätzlichen C++-Felder.

## Path Conventions

Produktivcode: `estw/weiche.*`, `lupeform.cpp`, `mqtttelegram.*`, geplanter gemeinsamer Adapter `mqttweichenadapter.h`, `mqttbroker.cpp`, bei Bedarf interner Testhelfer in `mqttsignalqueue.h`. Tests: `tests/mqtt_tests.cpp`, bestehende Melder-/Fahrstraßenregressionen. Builddefinition: `CMakeLists.txt`. Keine Projekt-Neuinitialisierung und keine neue Laufzeitabhängigkeit.

## Phase 1: Setup

**Purpose**: Aktuellen Arbeitsstand gegen den Entwurf prüfen; keine vorhandene Infrastruktur neu anlegen.

- [X] T001 Quellen, aktuelle Mutationsstellen und Aufrufer in `estw/weiche.h`, `estw/weiche.cpp`, `lupeform.cpp`, `mqttbroker.cpp` sowie bestehende Tests lesen; Annahmen und FR-/BEST-Matrix mit `specs/004-weichenstellung-melden/plan.md` abgleichen und nur neue relevante Abweichungen dort dokumentieren; Build- und Testzuständigkeit gemäß Benutzerfreigabe vom 2026-12-07 und unveränderte bestehende Methodensignaturen bestätigen.

## Phase 2: Foundational

**Purpose**: Gemeinsame Topic-/Wiederholungshelfer und nutzbare Testübersetzung vorbereiten. Diese Phase blockiert die Storyphasen.

- [X] T002 Das vorhandene Target `estw_mqtt_tests` in `CMakeLists.txt` um `estw/weiche.cpp` erweitern; vorhandene Abhängigkeiten und Compilerwahl beibehalten; aktuellen MQTT-Timeout erfassen und erst bei begründetem Bedarf nach T016 anpassen.
- [X] T003 In `mqtttelegram.h` und `mqtttelegram.cpp` projektinterne Helfer für Element-Topics und die genaue Erkennung von Weichenstellungstopics ergänzen; bestehende Signalhelfer und Serialisierung erhalten; Feldverträge aus [data-model.md: Telegram.id, Telegram.action](data-model.md#meldung-und-brokerzustand) und [data-model.md: Broker.repeatEligible](data-model.md#meldung-und-brokerzustand) umsetzen, ohne öffentliche Broker-API oder Empfangsregeln zu ändern (FR-002, FR-007; BEST-001, BEST-005).

**Checkpoint**: Gemeinsame Helfer vorhanden; Story-Regressionen können geschrieben werden. Dies ist keine Zusicherung erfolgreicher Übersetzung oder ausgeführter Tests.

## Phase 3: User Story 1 — Tatsächliche Stellungswechsel verfolgen (Priority: P1, MVP)

**Goal**: Laufende Empfänger sehen jeden tatsächlichen Übergang bei lokaler und bereits vorhandener Fahrstraßenanforderung.

**Independent Test**: Weiche in beide Richtungen umstellen; Meldungsfolgen `0,1` und `0,-1` prüfen, keine zusätzlichen Nullen während Zwischenbewegung. Ein nachholendes `work()` darf die Zwischenstellung nicht verlieren. Konstruktion bleibt ohne Meldung.

### Tests for User Story 1

- [X] T004 [US1] In `tests/mqtt_tests.cpp` Vertragsfälle für Element-Topics, JSON aller Stellungswerte und den Wiederholungsfilter ergänzen; gültige negative IDs sowie Grenzen des bestehenden int-Typs, nichtkanonische/überlange IDs, zusätzliche Topicsegmente, ähnliche Präfixe und andere Actions abgrenzen; vorhandene Signalvertragsfälle erhalten (FR-002, FR-007; BEST-001, BEST-005).
- [X] T005 [US1] In `tests/mqtt_tests.cpp` echte Weichenmodellfälle für Konstruktion mit/ohne PSSR und ohne Callback, beide Umstellrichtungen, unveränderte Zwischenlage, Richtungswechsel, Motorstart ohne Stellungswechsel, `requestStellung()` und nachgeholte Schritte ergänzen; Capture der Meldungsreihenfolge verwenden und zeitbasierte Fälle begrenzen; keine öffentlichen Testsetter einführen (FR-001, FR-003; BEST-002).

### Implementation for User Story 1

- [X] T006 [P] [US1] In `estw/weiche.h` und `estw/weiche.cpp` den optionalen Init-Callback und eine private Vergleichs-/Benachrichtigungshilfe ergänzen; Vergleich vor/nach jedem einzelnen Motorschritt anschließen, ohne Konstruktoraufruf oder zusätzliche Iststellungsvariable; vorhandene Umrechnung und Zungenbewegung gemäß [data-model.md: Weiche.stellung, Weiche.zungenstellung](data-model.md#laufzeitobjekt-weiche) wiederverwenden, Callback gemäß [data-model.md: Weiche.onStellungChanged](data-model.md#laufzeitobjekt-weiche) typisieren; nach T005 (FR-001, FR-003; BEST-002).
- [X] T007 [P] [US1] In `mqttbroker.cpp` ausschließlich die in T003 erkannten Topics in der periodischen Zustandswiederholung überspringen, gemäß [data-model.md: Broker.repeatEligible, Client.inflight](data-model.md#meldung-und-brokerzustand); Retain, Live-Zustellung, Signalwiederholung und QoS-1-DUP-Verwaltung unverändert lassen; nach T004 (FR-007; BEST-005).
- [X] T008 [US1] Den projektinternen headerbasierten Adapter in `mqttweichenadapter.h` implementieren und in `lupeform.cpp` dessen erzeugten Callback im Weichen-Erzeugungspfad nur für Simulation mit verfügbarem Broker setzen; bestehende Identität gemäß [data-model.md: Weiche.elementId](data-model.md#laufzeitobjekt-weiche) per Wert binden, Telegramm gemäß [data-model.md: Telegram.id, Telegram.action, Telegram.value](data-model.md#meldung-und-brokerzustand) erzeugen und über bestehendes `publish()` sowie [data-model.md: Broker.pending, Broker.retained](data-model.md#meldung-und-brokerzustand) anbinden; Topic-/JSON-Erzeugung und Fehlerbehandlung ausschließlich im gemeinsamen Adapter halten; dieser erhält Veröffentlichungs- und Diagnosefunktionen, die LupeForm an `publish()` und `showSimulationMessage()` bindet; keine Anfangsausgabe; der Adapter fängt `std::exception` aus der Veröffentlichung, ruft die ohne Ausnahme zurückkehrende Diagnosefunktion einmal mit dem Fehlertext auf und kehrt ohne Rollback, Retry oder erneutes Werfen des Veröffentlichungsfehlers zurück; nach T006 und T007 (FR-001, FR-002, FR-004 bis FR-007).
- [X] T009 [US1] In `tests/mqtt_tests.cpp` Modell-zu-Broker-Fälle über den identischen produktiven Adapter aus `mqttweichenadapter.h` ergänzen, keine Adapterlogik im Test nachbauen: Live-Empfang beider Endlagenfolgen und mehrerer nachgeholter Schritte in FIFO-Reihenfolge, korrekte Topic-/Payload-ID und keine Ausgabe vor erster Änderung; vorhandene Protokolltestclients nutzen, Fristen begrenzen; ausschließlich die Bindung der Veröffentlichungs- und Diagnosefunktionen in `lupeform.cpp` zusätzlich statisch abgleichen; nach T008 (FR-001, FR-002, FR-007; BEST-001, BEST-002).

**Checkpoint**: US1 ist als MVP demonstrierbar, vorbehaltlich eines aktuellen Builds und der Abnahme. Retain bleibt bereits als Eigenschaft des bestehenden Brokers aktiv; seine vollständige Abnahme folgt in US3.

## Phase 4: User Story 2 — Sonderfälle ohne falsche Meldungen erkennen (Priority: P2)

**Goal**: Derselbe Versandpfad erfasst Auffahren und Reset und erzeugt bei unveränderter Stellung keine scheinbaren Änderungen.

**Independent Test**: Auffahren aus Endlage und erneut in Zwischenlage; Reset aus abweichender und gleicher Stellung, auch PSSR; gesperrte Anforderungen und zwei Weichen prüfen. Fehler beim Versand ändern den tatsächlichen Zustand nicht.

### Tests for User Story 2

- [X] T010 [US2] In `tests/mqtt_tests.cpp` Modellfälle für Auffahren, wiederholtes Auffahren, Reset aus End-/Zwischenlage, unveränderten Reset und PSSR-Reset ergänzen; bei direktem Endlagenreset keine erfundene Zwischen-0 akzeptieren und im Callback vollständig abgeschlossenen fachlichen Zustand prüfen; nach T006 (FR-003; BEST-002).

### Implementation for User Story 2

- [X] T011 [US2] In `estw/weiche.cpp` Vorher-/Nachher-Vergleich aus T006 an `Auffahren()` und `reset()` anschließen, jeweils erst nach Abschluss sämtlicher fachlicher Mutationen benachrichtigen; vorhandene Wertezuordnung gemäß [data-model.md: Weiche.stellung, Weiche.zungenstellung](data-model.md#laufzeitobjekt-weiche) erhalten und denselben [data-model.md: Weiche.onStellungChanged](data-model.md#laufzeitobjekt-weiche)-Pfad verwenden; nach T010, bestehende Guards und Resetwirkung nicht ändern (FR-003).
- [X] T012 [US2] In `tests/mqtt_tests.cpp` den produktiven Adapter aus `mqttweichenadapter.h` an ein echtes Weichenmodell anschließen; eine kontrollierte Veröffentlichungsfunktion bei einem ausgewählten Übergang `std::runtime_error` werfen lassen, genau einen Diagnoseaufruf mit dem Fehlertext, unveränderte erreichte Iststellung und einen später erfolgreich veröffentlichten Übergang prüfen; denselben Adapter ohne Einbindung von `lupeform.cpp` und ohne kopierte Catch-Lambda testen; separat deterministische Grenz-/Ausnahmefälle für den echten Aufnahmeweg ergänzen; vorhandene interne Helfer aus `mqttsignalqueue.h` verwenden oder nötigenfalls nur die bestehende Aufnahmeoperation aus `mqttbroker.cpp` dorthin als projektinternen Helfer extrahieren, ohne öffentliche Test-API; Aufnahme gemäß [data-model.md: Broker.pending, Broker.retained](data-model.md#meldung-und-brokerzustand) prüfen; die Fehlerdiagnose durch den gemeinsamen Adapter aus T008 nachweisen, keine Zusammenfassung oder Retryliste ergänzen; nach T008 und T011 (FR-006; BEST-004).
- [X] T013 [US2] In `tests/mqtt_tests.cpp` fehlende Fälle für abgewiesene/identische Anforderungen, Änderungen von Verschluss/Motor/Besetztzustand ohne Stellungswechsel und unabhängige IDs zweier Weichen ergänzen; `WU()`, `AWU()` und `requestStellung()` berücksichtigen; vorhandene Schutz-/Typ-ID-Regeln in `estw/weiche.cpp` und `lupeform.cpp` statisch abgleichen, Umbenennung und Editoranzeige als manuelle Fälle in `specs/004-weichenstellung-melden/quickstart.md` zuordnen; nach T011 (FR-003, FR-004; BEST-003, BEST-006).

**Checkpoint**: US2 wird unabhängig über Auffahren/Reset geprüft und nutzt den fertigen Versandpfad von US1. Bereits geschützte Fachlogik bleibt unverändert.

## Phase 5: User Story 3 — Letzte Meldung erneut abrufen (Priority: P2)

**Goal**: Neue Abonnements erhalten den letzten gemeldeten Weichenwert; Ende der Simulation verwirft ihn. Die wiederholungsfreie Weichenausgabe bleibt von QoS-Wiederzustellung getrennt.

**Independent Test**: Erst Live-Empfang einer Änderung nachweisen, dann zweiten Client abonnieren; letzte Werte zweier Weichen mit RETAIN prüfen. Nach Broker-/Simulationsneustart ohne neue Änderung keine alten Meldungen. Bei ruhender Weiche über mehr als zwei Signalintervalle keine neue Action 6, aber weiterhin Signalwiederholungen.

### Tests and integration verification for User Story 3

- [X] T014 [US3] In `tests/mqtt_tests.cpp` Retain-/Wildcard-/Einzeltopicfälle für zwei Weichen sowie Neustart ohne Anfangsausgabe ergänzen; vor Neuabonnement Live-Verarbeitung nachweisen, um Queue-/Subscribe-Rennen auszuschließen; dabei bestehende Umsetzung von [data-model.md: Broker.retained](data-model.md#meldung-und-brokerzustand) in `mqttbroker.cpp` verifizieren und nicht erneut implementieren; nach T008, unabhängig von T011 möglich (FR-005; BEST-004).
- [X] T015 [P] [US3] Timerstopp und Memberzerstörungsreihenfolge in `lupeform.h` und `lupeform.cpp` statisch gegen Callback-Lebensdauer aus `specs/004-weichenstellung-melden/data-model.md` prüfen; sicherstellen, dass kein Modellcallback nach Brokerabbau erfolgt, kein Callback im Modelldestruktor sendet und Edit/FS-Edit keinen Callback erhalten; erhaltenen Bestand und manuelle Prüfzuordnung in `specs/004-weichenstellung-melden/quickstart.md` festhalten, nur einen dabei gefundenen featurebedingten Lebensdauerfehler korrigieren; nach T008 (FR-004 bis FR-006; BEST-004).
- [X] T016 [US3] In `tests/mqtt_tests.cpp` parallele Beobachtung ruhender Weiche und aktiver Signalwiederholung ergänzen; alle QoS-1-Nachrichten bestätigen und zusätzlich DUP mit unveränderter Paket-ID separat prüfen; keine Unterdrückung anderer Topics akzeptieren; bestehende [data-model.md: Client.inflight, Broker.repeatEligible](data-model.md#meldung-und-brokerzustand) verifizieren; nach T007 und T014 die Gesamtlaufzeit mit `CMakeLists.txt` abgleichen und MQTT-Timeout nur begründet anpassen (FR-006, FR-007; BEST-005).

**Checkpoint**: US3 benötigt weder Auffahren noch Reset als Auslöser; ein gewöhnlicher US1-Stellungswechsel genügt. Retain-/Protokollfunktionen werden durch Tests abgesichert, kein neues Speichersubsystem wird eingeführt.

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Gemeinsame statische Prüfung, Dokumentation und klar zugewiesene Benutzerabnahme.

- [X] T017 Produktivdiff in `estw/weiche.h`, `estw/weiche.cpp`, `lupeform.cpp`, `mqtttelegram.h`, `mqtttelegram.cpp`, `mqttweichenadapter.h`, `mqttbroker.cpp`, gegebenenfalls `mqttsignalqueue.h` und `CMakeLists.txt` auf vollständige Mutationsabdeckung, Threadgrenzen, vorhandene Methodensignaturen, Empfangsgrenzen und C++20-/RAII-Regeln prüfen; unveränderte Datenquellen/`structs.h`/Validierung/Ladezeitpunkte sowie bestandserhaltende Melder-/Fahrstraßenpfade bestätigen; `git diff --check` ausführen und Ergebnisse in `specs/004-weichenstellung-melden/quickstart.md` festhalten.
- [X] T018 `specs/004-weichenstellung-melden/quickstart.md`, `specs/004-weichenstellung-melden/plan.md`, `specs/004-weichenstellung-melden/tasks.md`, `AGENTS.md` und `.agents/index.md` mit tatsächlichen Implementierungsdateien und Prüfständen abgleichen; Dokumentlinks und Feldreferenzen prüfen, ausschließlich tatsächlich erledigte Aufgaben markieren; fachliche Originaldokumente unverändert lassen.
- [X] T019 Aktuellen Build einschließlich Tests über bestehendes `CMakeLists.txt` erstellen und die in `specs/004-weichenstellung-melden/quickstart.md` angegebene gezielte CTest-Auswahl `mqtt`, `weiche_melder`, `rangierstrassen`, `zugstrassen` ausführen; tatsächliche Ergebnisse dort dokumentieren. Seit Benutzerfreigabe vom 2026-12-07 durch den Agenten auszuführen.
- [ ] T020 Benutzeraufgabe: Manuelle Ende-zu-Ende-Abnahme aller acht Szenarien aus `specs/004-weichenstellung-melden/quickstart.md` durchführen und SC-001 bis SC-005 gegen `specs/004-weichenstellung-melden/spec.md` bewerten; inklusive Fahrstraßenanforderung, Editor/FS-Edit, Rotation/Spiegelung, Projektidentität, Wiederverbindung, Neustart und Portkonflikt; nach erfolgreichem aktuellem Build verbleibende Prüflücken getrennt dokumentieren.

## Dependencies & Execution Order

### Phase Dependencies

```text
T001 → T002 → T003 → T004 → T005
                              ├─ T006 ─┐
                              └─ T007 ─┴─ T008 → T009 → US1-MVP
                                           ├─ T010 → T011 → T012 → T013 → US2
                                           └─ T014 → T016 ─┐
                                              T015 ───────┴─ US3
US1 + US2 + US3 → T017 → T018 → T019 (Agent) → T020 (Benutzer)
```

T006 benötigt T005; T007 benötigt T004. Die Grafik stellt die konservative Reihenfolge dar, in der beide nach T005 parallel begonnen werden können. T014 und T015 benötigen T008. T016 benötigt T007 und T014. Gleichzeitige Änderungen an `tests/mqtt_tests.cpp` sind zu vermeiden: US2-Testaufgaben und US3-Testaufgaben nacheinander bearbeiten oder explizit koordinieren. Die IDs bilden die empfohlene sequentielle Reihenfolge ab.

### User Story Dependencies

- US1 benötigt ausschließlich Setup/Grundlage und liefert das MVP.
- US2 erweitert den vorhandenen US1-Benachrichtigungs-/Versandpfad; seine Sonderfälle sind anschließend für sich prüfbar.
- US3 verwendet US1 als Auslöser, ist von US2 unabhängig und erfordert keine neue Retain-Implementierung.
- Abschlussprüfung nach allen drei Geschichten. Build und automatisierte Laufzeittests führt der Agent aus; verbleibende manuelle Benutzerabnahme ist getrennt auszuweisen.

### Within Each User Story

Zuerst die aufgeführten Testfälle schreiben, dann modell-/brokerseitige Änderung und Integration. Fehlende APIs dürfen während der Implementierung vorübergehend einen nicht übersetzbaren Teststand ergeben; nach Implementierung einen aktuellen Build und passende Tests durchführen.

### Parallel Opportunities / Examples

- **US1**: Nach T005 können T006 (`estw/weiche.h`, `estw/weiche.cpp`) und T007 (`mqttbroker.cpp`) parallel erfolgen. T003 ist dann abgeschlossen; T008 wartet auf beide. T004 und T005 bearbeiten dieselbe Testdatei und sind nicht parallel markiert.
- **US2**: Nach T010 kann T011 (`estw/weiche.cpp`) zeitgleich mit der unabhängigen US3-Lebensdauerprüfung T015 (`lupeform.h`, `lupeform.cpp`, Prüfanleitung) erfolgen. Innerhalb von US2 selbst besteht wegen gemeinsamer Modell-/Testdateien keine sichere zusätzliche Parallelisierung; T012 und T013 nacheinander.
- **US3**: Nach T008 kann T015 unabhängig von T014 und T016 (`tests/mqtt_tests.cpp`) erfolgen. Retain- und Wiederholungstests untereinander sequentiell, um Dateikonflikte zu vermeiden.

Die Beispiele beschreiben mögliche Arbeitsteilung, keine automatische Aufforderung, weitere Agenten zu starten.

## Implementation Strategy

### MVP First

T001 bis T009 liefern normale Stellungswechsel mit korrektem Telegrammvertrag und ohne künstliche Anfangs-/periodische Weichenausgabe. Vor Demonstration ist ein aktueller Build mit passender US1-Prüfung nötig. Auffahren/Reset und vollständige Wiederverbindungsabnahme bleiben bis US2/US3 offen; das MVP ist noch nicht das abgeschlossene Gesamtfeature.

### Incremental Delivery

US1 implementieren und isoliert prüfen, anschließend US2 für Sonderfälle ergänzen und US3 für Retain/Lebensdauer bestätigen. Schon vorhandene Retain-, Melder-, Schutz- und Datenfunktionen nur bei konkret gefundenem featurebedingtem Fehler ändern. Abschließend statisch prüfen, Build und Laufzeittests und manuelle Abnahme getrennt protokollieren.

## Notes

- Gesamtumfang: 20 Aufgaben; US1: 6, US2: 4, US3: 3; gemeinsame Vorbereitung/Abschluss: 7.
- Drei Aufgaben tragen `[P]`: T006, T007 und T015. Ihre Voraussetzungen und Dateigrenzen sind oben definiert.
- Alle eingeschränkten Felder sind in den umsetzenden Aufgaben mit auflösbaren `data-model.md`-/`Entity.field`-Referenzen verknüpft; unveränderte Bestandsfelder werden dort wiederverwendet statt neu implementiert.
- Keine implizite Genehmigung zum Umbau öffentlicher Methoden, zur Einführung weiterer Actions oder zum Ändern der fachlichen Originalquellen.
- Nicht ausgeführte Builds/Tests bleiben offen. T019 führt der Agent aus; T020 bleibt die gesonderte manuelle Benutzerabnahme.
