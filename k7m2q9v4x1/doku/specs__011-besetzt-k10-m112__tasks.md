# Tasks: Belegungszustand mit K10/M112

**Input**: Entwurfsartefakte in `specs/011-besetzt-k10-m112/`.
**Datum**: 2026-12-14 | **Git-Branch**: `master` | **Status**: Umsetzung und automatisierte Verifikation abgeschlossen; T028 externe/UI-Abnahme offen.

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [MQTT-Vertrag](contracts/mqtt-k10-m112.md), [quickstart.md](quickstart.md).

**Tests**: Die Spezifikation verlangt prüfbare Zustands-/Meldungsfolgen und Grenzfälle; Projektanweisungen und Constitution verlangen passende Builds und Laufzeittests nach Umsetzung. Deshalb sind gezielte Regressionen und deren Ausführung enthalten. Neue fehlende Funktionalität zuerst durch die jeweilige Regression belegen und das erwartete Scheitern dokumentieren; bereits erfüllte Bestandsregeln müssen nicht künstlich fehlschlagen. Keine neue Gesamt-Testarchitektur und keine TDD-Pflicht für unverändertes Verhalten ableiten.

**Organization**: Drei Story-Phasen in Spec-Reihenfolge; gemeinsamer Basiscallback in der Grundlage. Jede Story hat ein eigenes beobachtbares Abnahmeszenario. Fachliche Abhängigkeiten und gemeinsame Dateien begrenzen die parallele Umsetzung.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Gelesen wurden [Projektanweisungen](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md) und die Originalabschnitte aus [spec.md](spec.md#verwendete-quellen) und [plan.md](plan.md#fachliche-quellen-und-bestandserhaltung-verbindlich). Maßgeblich sind [K10/M112](../../.agents/telegramme.md#belegungszustand-k10-und-m112), [MQTT-Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung), [Simulation](../../.agents/lupeform.md#simulation), [gemeinsame Belegung](../../.agents/estw.md#29-laufzeitmodell-estw-estwelement-und-fahrstraßen-laufzeitobjekt-fs) und [Stränge/Gleismelder](../../.agents/estw.md#stränge-und-gleismelder). Datenstrukturen, Validierung und Laden sowie die Überwachung von Zug- und Rangierstraßen sind im Plan konkret referenziert und wurden berücksichtigt.

Die Aktionstabelle ist bereits ergänzt. Die existierenden M999-, Queue-, DUP- und Fahrstraßenpfade werden nur um die erforderliche Action ergänzt beziehungsweise regressionsseitig erhalten. Historische Berichte sind kein Nachweis für dieses Feature. Die dokumentierten alten Empfangsverbote und der Katalogtyp Test erzeugen keine neue offene Entscheidung. Keine neuen fachlichen Originaldokumente oder Quellenkopien anlegen.

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder bereits vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001 | `.agents/telegramme.md` enthält K10/M112 bereits; T008/T009 gleichen Codekonstanten an. | T001/T006/T027: Tabelle, Benennung, Richtungen und Codevertrag stimmen überein. |
| FR-002 | T008/T010/T011: gemeinsamer Anwendungspfad und typunabhängige ID-Auflösung. | T007/T012: alle fünf Typen erreichen beide Zielzustände. |
| FR-003 | T005/T008/T011: ausschließlich gemeinsame Elementbelegung ändern. | T004/T007/T020/T025: Getter, Modellfolgen und fachliche Sicherungen bleiben maßgeblich. |
| FR-004 | T005/T011/T016: Änderungscallback in Basis, Lupeverdrahtung und Basisreset. | T007/T013–T015/T017/T021: jede tatsächliche Änderung, schnelle Reihenfolge, interne/lokale Vorgänge und Reset erfasst. |
| FR-005 | T005: Alt-/Neuvergleich; T008 wertet gültige Nulländerung als erfolgreiche Anwendung. | T004/T007/T013: zehn gleiche Setzversuche und freier Reset erzeugen keine zusätzliche Änderungsausgabe. |
| FR-006 | T008–T011: nur K10 zusätzlich freigeben, M112 ausschließlich senden. | T006/T007/T019/T023: anonym, Topics korrekt, andere Actions nicht geöffnet. |
| FR-007 | T008/T011: bestehender strikter Parser plus defensive Anwendung. | T006/T019: Pflichtwert, Ganzzahlen, Feld-/Topicabgleich und retained Ablehnung. |
| FR-008 | T009/T010: K10-Wiremapping/M999-Serializer und `allElementIds`; Antwortpfad bereits vorhanden. | T019/T024: passende M999/10, QoS-ACK-Regel, Verbindung offen, keine Elementwirkung. |
| FR-009 | T009: `/112` im bestehenden Nichtperiodikfilter; FIFO/Retain bereits im Broker. | T007/T021: Live-Reihenfolge, Late Subscribe letzter Wert, keine Periodik nach ACK, Transport-DUP gesondert. |
| FR-010 | T011/T017 erhalten Modus-, Pausen- und Generationgrenzen; vorhandene Queue-/Diagnosewege bleiben bestehen. | T019/T021–T024/T028: Überlauf ohne Rollback, Reset/Stop, keine Wirkung in Edit/FS-Edit. |
| BEST-001 | T008/T009 erhalten bestehende Actionnummern und Nachrichtenrollen. | T006/T019/T025/T026: bestehende Vertragsregressionen bestehen, M112 kein Eingangskommando. |
| BEST-002 | Bestehende Limits in `mqttmarking.h`, `mqttsignalqueue.h`, `mqttresponsequeue.h`, Broker und Lupe-Lebenszyklus erhalten. | T019/T021–T023/T026: Limits, Generation, DUP und Sitzungsende unverändert wirksam. |
| BEST-003 | T005/T008/T011: gemeinsamer Modellzustand, bestehende Strang-/Melderstruktur unverändert. | T004/T007/T013–T015/T025: fünf Typen, leere Callbacks und vorhandene lokale Setterpfade. |
| BEST-004 | `estw/fs.cpp` und `estw/weiche.cpp` enthalten die maßgebliche Folgelogik bereits; keine neue Sicherungslogik. | T020/T024/T026: Halt/FÜM/keine Wiederfreigabe, unveränderte Rangier- und Weichenbedingungen. |
| BEST-005 | `structs.h`, Datenquellen-, Validierungs- und Ladeformate bleiben unverändert. | T025/T026: begrenzter Diff und bestehende `validation`-Regression. |
| BEST-006 | M999-/PUBACK-/Antwortqueuepfad aus Feature 010 wird erhalten, T009/T010 erweitern nur K10. | T019/T021/T024: richtige Wire-Action, bestätigte Eingang-DUPs, Antwort ohne Retain und ohne zweite Wirkung. |

## Format: `[ID] [P?] [Story] Description`

Alle Checkboxen bleiben bis zur tatsächlichen Ausführung offen. `[P]` bezeichnet nach erfüllten Voraussetzungen gleichzeitig bearbeitbare Aufgaben an verschiedenen Dateien. Ein solcher Marker beauftragt keine Agentendelegation. Storyaufgaben tragen `[US1]`, `[US2]` oder `[US3]`; Setup, Grundlagen und Abschluss tragen keine Storykennung.

## Path Conventions

Codepfade gelten relativ zu `D:/csharp/CPP/estw/estw3`, Entwurfslinks relativ zu diesem Featureverzeichnis. Keine `src/`-Struktur anlegen. Bestehende Ziele und externe Tools bleiben an ihren vorhandenen Orten. Die qualifizierten Feldnamen in [data-model.md](data-model.md) sind die kanonischen Verweisnamen; Verweise unten ändern ihre Regeln nicht.

## Phase 1: Setup

**Purpose**: Aktiven Entwurf und getrennten Build vorbereiten, keine Projekt-Neuinitialisierung.

- [X] T001 Prüfe vor Umsetzung erneut die Quellen und Istpfade in `estw/element.cpp`, `mqttmarking.cpp`, `mqtttelegram.cpp`, `mqttbroker.cpp` und `lupeform.cpp` gegen `specs/011-besetzt-k10-m112/plan.md`; bestätige die bereits vorhandenen K10/M112-Einträge in `.agents/telegramme.md` und protokolliere neue Abweichungen sowie den unveränderten tatsächlichen Git-Branch in `specs/011-besetzt-k10-m112/quickstart.md` (FR-001, BEST-001–006).
- [X] T002 Konfiguriere den separaten Buildpfad `build/feature011` mit der vorhandenen Toolchain und `ESTW_BUILD_TESTS=ON` nach `specs/011-besetzt-k10-m112/quickstart.md`; prüfe Rückgabecode und dokumentiere die verwendeten Befehle dort, ohne vorhandene Buildcaches oder `/cpp/tools` zu ändern.

## Phase 2: Foundational – gemeinsamer Änderungsursprung

**Purpose**: Gemeinsame Grundlage für Kommandoänderung und interne Änderungen. Erst nach dieser Phase beginnen die Story-Implementierungen.

- [X] T003 Ergänze in `CMakeLists.txt` beim vorhandenen Ziel `estw_mqtt_tests` die für die Fünf-Typen-Matrix benötigten Quellen `estw/gleis.cpp`, `estw/blind.cpp` und `estw/aufloese.cpp`; erhalte target-basiertes C++20 und vorhandene Testziele, ohne einen neuen Compiler oder Testprozess einzuführen (BEST-003/005).
- [X] T004 Ergänze in `tests/mqtt_tests.cpp` die gemeinsamen Modellregressionen für fünf Typen: keine Initialmeldung, tatsächliche Zustandsübernahme vor Callback, identische Setzversuche ohne weitere Meldung, leere Callbacks und unveränderter Getterzustand; baue das Testziel und dokumentiere das erwartete Scheitern der neuen Callback-Anforderung vor T005 in `specs/011-besetzt-k10-m112/quickstart.md` (FR-003–005, BEST-003).
- [X] T005 Implementiere den optionalen Belegungsänderungs-Callback in `estw/element.h` und `estw/element.cpp` durch additive Init-Erweiterung und Alt-/Neuvergleich in `setBesetzt`; erhalte Setter-/Getter-Signaturen und bisherige Nutzung ohne Callback. Kanonische Felder: `Element.besetzt` und `EstwElementInitData.onBesetztChanged` aus [data-model.md](data-model.md#element-und-gemeinsame-belegung); Reset folgt in T016. Verifiziere anschließend T004 (FR-003–005, BEST-003).

**Checkpoint**: Jeder vorhandene Elementtyp kann eine tatsächliche Setteränderung beobachten; noch kein zusätzlicher Netzempfang wird allein durch diese Grundlage freigegeben.

## Phase 3: User Story 1 – Belegung von außen setzen (Priority: P1) – MVP

**Goal**: Ein vorhandenes Element per K10 gerichtet setzen und seinen neuen Istzustand als M112 erhalten.

**Independent Test**: Für jeden der fünf Typen K10/1, zehnmal denselben Wert und K10/0 senden. Getter und ausgehende M112 ergeben je ID genau die Folge 1/0, andere Elemente bleiben durch das Kommando unverändert.

### Tests for User Story 1

- [X] T006 [US1] Ergänze in `tests/mqtt_tests.cpp` den K10/M112-Vertragsabgleich zu `specs/011-besetzt-k10-m112/contracts/mqtt-k10-m112.md`: Parser-Pflichtwerte, Topic-/Nutzlastidentität, Ganzzahlwerte, explizite Enum-zu-Wire-Abbildung und M112-Serializer; ersetze gezielt die alte negative `/112`-Assertion im Nichtperiodikfilter. Dokumentiere das erwartete Scheitern vor T008/T009 in `specs/011-besetzt-k10-m112/quickstart.md` (FR-001/006/007/009, BEST-001).
- [X] T007 [US1] Ergänze in `tests/mqtt_tests.cpp` echte Raw-MQTT-Integrationsfälle mit anonymem QoS-0/1-Empfang für alle fünf Typen und Produktionscallback zum Broker: keine Anfangs-M112, K10/1, zehn Nulländerungen, K10/0, richtige betroffene ID und Live-Reihenfolge; führe ausgelesene Kommandos über denselben geplanten `applyBesetztCommand` wie LupeForm aus und rekonstruiere keinen eigenen Dispatcher (FR-002–006, SC-001/003, BEST-003).

### Implementation for User Story 1

- [X] T008 [US1] Ergänze in `mqttmarking.h` und `mqttmarking.cpp` die K10-Konstante und `ElementCommandAction::Besetzt`, Topic-/Actionfreigabe, Parameterprüfung sowie den gemeinsamen `applyBesetztCommand(EstwElement &, int) -> bool`; nutze die kanonischen Felder `ElementCommand.id`, `ElementCommand.action`, `ElementCommand.value` aus [data-model.md](data-model.md#k10-kommando-und-übergabe) und `Element.besetzt` aus [data-model.md](data-model.md#element-und-gemeinsame-belegung). Der Helfer setzt den gemeinsamen Zustand und meldet gültige Anwendung auch bei Nulländerung; keine gesonderte Belegungsvariable (FR-002/003/006/007).
- [X] T009 [US1] Ergänze in `mqtttelegram.h` und `mqtttelegram.cpp` die M112-Konstante, K10 in `commandActionNumber` und der `serializeRejection`-Whitelist sowie das kanonische `/112` im bestehenden `isWeichenStateTopic`-Filter; verwende den vorhandenen Adapter und die Felder `Telegram.id`, `Telegram.action`, `Telegram.value` gemäß [data-model.md](data-model.md#m112-meldung-und-gespeicherter-zustand) sowie `ElementCommand.action` gemäß [data-model.md](data-model.md#k10-kommando-und-übergabe). Erhalte bestehende Actionnummern und Transportrollen (FR-001/006/008/009, BEST-001/006).
- [X] T010 [US1] Route K10 in `mqttbroker.cpp` bei `Impl::handlePublish` über die bestehende `allElementIds`-Menge wie K6; erhalte Freigabe-Overloads, unbekannte-ID-Antwortpfad und Wertübergabe ohne Modellzeiger. Übernimm die vorhandene Identität und Typunabhängigkeit von `Element.id` und `Element.typ` aus [data-model.md](data-model.md#element-und-gemeinsame-belegung); keine neuen Typen oder ID-Formate einführen (FR-002/006/008, BEST-002/005/006).
- [X] T011 [US1] Verdrahte in `lupeform.cpp` den neuen Callback im gemeinsamen `initMqttElement` von `createLupeElementFromData` mit `makeElementStateCallback` und generischem Publish, ohne Initialaufruf; ergänze in `processMqttMarkingEvents` K10 vor dem Weichen-Fallback über `getEstwElementById`, defensive Parameterprüfung, den Helfer aus T008 und `lupeWork`. Erhalte Modus-/Pausen-/Reentranzprüfung und `ElementCommand.generation` gemäß [data-model.md](data-model.md#k10-kommando-und-übergabe) sowie die Verdrahtung von `EstwElementInitData.onBesetztChanged` gemäß [data-model.md](data-model.md#element-und-gemeinsame-belegung) (FR-002–006/010, BEST-002/003).
- [X] T012 [US1] Baue `estw3` und `estw_mqtt_tests` in `build/feature011`, führe den CTest `mqtt` aus und dokumentiere Ergebnis, Fünf-Typen-Matrix sowie verbleibende sichtbare Lupe-Abnahme in `specs/011-besetzt-k10-m112/quickstart.md`; scheiternde relevante Fälle vor dem Storyabschluss beheben (FR-001–009, SC-001/003).

**Checkpoint**: US1 ist als durchgängiger Kommando-/Istmeldepfad demonstrierbar. Der MVP ist kein Abschluss des Gesamtauftrags; US2/US3 und die Gesamtverifikation folgen.

## Phase 4: User Story 2 – Interne Belegungsänderungen verfolgen (Priority: P1)

**Goal**: Änderungen ohne K10, lokale BES-Bedienung und Reset müssen denselben Istmeldepfad nutzen; schnelle Zwischenzustände bleiben erhalten.

**Independent Test**: Ohne eingehende Kommandos intern und lokal frei → besetzt → frei auslösen. Besetzten und freien Reset vergleichen. Je tatsächlichem Wechsel erscheint genau eine passende M112.

### Tests for User Story 2

- [X] T013 [P] [US2] Ergänze in `tests/mqtt_tests.cpp` direkte interne Setterfälle, schnelle Gegenwechsel vor einem Anzeigezyklus sowie besetzten/freien Reset aller fünf Typen über den Produktionsadapter; prüfe Reihenfolge, keine Doppelbenachrichtigung in Reset-Ketten und keine Meldung ohne Änderung. Halte den zunächst fehlenden Resetnachweis für T016 fest (FR-004/005, SC-002/003).
- [X] T014 [P] [US2] Ergänze in `tests/mqtt_marking_tests.cpp` echte lokale Basis-BES- und Elementreset-Aufrufe über `LupeElement::ExecuteCommand`, mit beobachtetem Modellcallback und Getter; erhalte die vorhandenen Markierungs-/Auswahlprüfungen (FR-003–005, BEST-003).
- [X] T015 [P] [US2] Ergänze in `tests/weiche_melder_tests.cpp` die lokale Weichen-BES-Bedienung über den vorhandenen Menüpfad und den Elementreset mit beobachtetem Modellcallback; prüfe die eigene Weichen-Kommando-ID und erhalte alle bisherigen Melder-/Menüprüfungen (FR-003–005, BEST-003/004).

### Implementation for User Story 2

- [X] T016 [US2] Führe in `estw/element.cpp` Basisreset durch denselben Belegungsänderungspfad wie `setBesetzt`, ohne zweiten Notify oder Änderung bestehender Sperrenbenachrichtigungen; erhalte `Element.besetzt` und `EstwElementInitData.onBesetztChanged` gemäß [data-model.md](data-model.md#element-und-gemeinsame-belegung) sowie die Übergangsregeln in [data-model.md](data-model.md#zustandsübergänge). Die vorhandenen abgeleiteten Reset-Ketten sollen die Basis weiterhin genau einmal erreichen (FR-004/005).
- [X] T017 [US2] Prüfe die Produktionsreihenfolge in `lupeform.cpp` bei bestätigtem `button_reset_click` und `estwReset` gegen [data-model.md](data-model.md#lebensdauer-und-fehlergrenzen): zuerst Kommandogeneration invalidieren, dann Modellreset mit freier M112-Ausgabe. Erhalte dafür `ElementCommand.generation` aus [data-model.md](data-model.md#k10-kommando-und-übergabe); keine Callback-Unterdrückung wegen `markingPaused` und keinen Brokerneustart hinzufügen. Dokumentiere den Quellpfadnachweis in `specs/011-besetzt-k10-m112/quickstart.md` (FR-004/010, BEST-002).
- [X] T018 [US2] Baue die betroffenen Testziele und führe `mqtt`, `mqtt_markierung`, `weiche_melder` sowie `aufloese_melder` in `build/feature011` aus; dokumentiere interne, lokale und Reset-Prüfungen getrennt von noch offener externer Sichtprüfung in `specs/011-besetzt-k10-m112/quickstart.md` (SC-002/003, BEST-003/004).

**Checkpoint**: Die tatsächlichen Änderungen werden auch ohne K10 zurückgemeldet; keine zweite interne Meldeschicht ist nötig.

## Phase 5: User Story 3 – Empfangsgrenzen und bestehende Sicherung erhalten (Priority: P2)

**Goal**: Fehlerhafte oder veraltete Kommandos bleiben wirkungslos; M999, Versandgrenzen und bestehende Sicherungsreaktionen bleiben nachvollziehbar.

**Independent Test**: Ungültige, retained und unbekannte-ID-K10 unterscheiden; Verbindung und Zustandswirkung prüfen. Eine überwachte Zugstraße per K10 belegen und wieder frei melden, ohne automatische Wiederfreigabe.

### Tests for User Story 3

- [X] T019 [P] [US3] Ergänze in `tests/mqtt_tests.cpp` K10 in Parser-Negativfällen, `commandPayload` und M999-Vertrags-/Transportmatrizen: fehlende/falsche Werte, Felder, Größen, Topicabweichungen, retained, M112 als Eingabe, unbekannte/fremde IDs mit QoS 0/1, Folgekommunikation und bestätigte Eingang-DUPs samt neuem Nicht-DUP bei gleicher Paket-ID; prüfe keine Elementwirkung/M112 und die richtige Wirekorrelation (FR-006–008/010, SC-004, BEST-001/002/006).
- [X] T020 [P] [US3] Ergänze in `tests/zugstrassen_tests.cpp` eine vorhandene überwachte Fixture um K10-Anwendung über denselben Helfer wie LupeForm; prüfe Belegung und anschließende Freimeldung mit Halt/FÜM/erhaltenen eigenen Sicherungsbeiträgen und ausbleibender Wiederfreigabe. Ergänze dafür in `CMakeLists.txt` am bestehenden Zugstraßentestziel nur die nötigen `mqttmarking.cpp`-/`mqtttelegram.cpp`-Quellen; die fachliche Logik in `estw/fs.cpp` bleibt erhalten (FR-003, SC-005, BEST-004).
- [X] T021 [US3] Ergänze in `tests/mqtt_tests.cpp` M112-Lebenszyklusfälle über echte Brokerclients: mehrere IDs/Filter, Late Subscribe nach 1 und 0, mindestens elf Sekunden nach ACK ohne periodische M112, davon getrennte ausgehende QoS-1-DUP-Wiederholung, Resetgeneration mit wartendem K10 sowie Stop/Neustart ohne alte Retainwerte; erhalte bestehende M999-Ereignis- und M107/M108-Wiederholungsprüfungen (FR-009/010, BEST-001/002/006).
- [X] T022 [US3] Ergänze in `tests/mqtt_tests.cpp` deterministische Belegungs-/Adapterfehlerfälle mit dem vorhandenen Produktions-Aufnahmehelfer aus `mqttsignalqueue.h` und `makeElementStateCallback`: volle Ausgangsqueue, Publish-Ausnahme und beendeter Broker müssen diagnostizierbar bleiben, ohne die bereits übernommene Belegung zurückzurollen. Prüfe bestehende Eingangsqueuegrenze auch mit K10 und keine neue unbeschränkte Retryqueue (FR-010, BEST-002).

### Integration und Verifikation für User Story 3

- [X] T023 [US3] Prüfe in `lupeform.cpp`, `mqttbroker.cpp`, `mqttmarking.h` und `mqttresponsequeue.h` anhand der tatsächlichen Aufrufer die Thread-, Modus-, Batch- und Sitzungsgrenzen des erweiterten Pfads; dokumentiere keine Modellobjekte im Netzwerkthread, keine K10-Verarbeitung/Callbackverdrahtung in Edit/FS-Edit und unveränderte Limits in `specs/011-besetzt-k10-m112/quickstart.md`. Vorhandene Schutzpfade nicht erneut implementieren; nur konkret nachgewiesene Integrationsfehler der Erweiterung beheben (FR-010, BEST-002/005/006).
- [X] T024 [US3] Baue die erweiterten Ziele und führe `mqtt`, `zugstrassen` und `rangierstrassen` in `build/feature011` aus; dokumentiere Negative-/M999-/Grenzfälle, die K10-Fahrstraßenwirkung und die unveränderten Rangier-/Weichenbedingungen in `specs/011-besetzt-k10-m112/quickstart.md` (SC-004/005, BEST-004/006).

**Checkpoint**: Alle Storys sind funktional und anhand ihrer Szenarien prüfbar. Vor Abschluss stehen Gesamtbuild, Quellen-/Diffprüfung und gesonderte manuelle Abnahme an.

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Gesamtstand verifizieren und offen gebliebene Abnahmen ehrlich ausweisen.

- [X] T025 Prüfe den vollständigen Änderungsumfang von `estw/element.h`, `estw/element.cpp`, `mqttmarking.h`, `mqttmarking.cpp`, `mqtttelegram.h`, `mqtttelegram.cpp`, `mqttbroker.cpp`, `lupeform.cpp`, `CMakeLists.txt` und den betroffenen Tests gegen `specs/011-besetzt-k10-m112/plan.md`: C++20-/RAII-Regeln, begrenzte projektinterne Init-Erweiterung, gemeinsamer Zustand, keine Strang-/Melderänderung und unveränderte `structs.h`-/Validierungs-/Ladeformate; korrigiere nur nachgewiesene Featurefehler und dokumentiere verbleibende Risiken in `specs/011-besetzt-k10-m112/quickstart.md` (BEST-001–005).
- [X] T026 Führe in `build/feature011` den vollständigen Anwendungs- und Testzielbuild sowie die sieben CTests aus `specs/011-besetzt-k10-m112/quickstart.md` aus; dokumentiere tatsächliche Befehle, Rückgabecodes, Ergebnisse und Laufzeiten dort. Behebe relevante Fehler und passe das MQTT-Timeout in `CMakeLists.txt` nur bei begründetem zusätzlichem Laufzeitbedarf an (FR-001–010, BEST-001–006).
- [X] T027 Gleiche `specs/011-besetzt-k10-m112/spec.md`, `plan.md`, `research.md`, `data-model.md`, `contracts/mqtt-k10-m112.md`, `quickstart.md`, `.agents/index.md`, `AGENTS.md` und den Statusabschnitt in `.agents/telegramme.md` mit dem tatsächlich umgesetzten und geprüften Stand ab; bewahre historische Prüfstände und trenne offene manuelle Abnahmen vom erfolgreichen automatischen Nachweis. Keine unbeauftragte Bereinigung anderer fachlicher Originaltexte (FR-001, BEST-005).
- [ ] T028 Führe die externe MQTT-/UI-Abnahme gemäß `specs/011-besetzt-k10-m112/quickstart.md` am neu gebauten `build/feature011/estw3.exe` aus und protokolliere fünf sichtbare Typen, lokale BES-/Reset-Bedienung, Gesamtreset, M999, Retain, Fahrstraßensicherung und Edit/FS-Edit; bleibt eine tatsächliche Durchführung aus, halte diese Aufgabe offen und nenne die fehlende Abnahme ausdrücklich.
- [X] T029 Prüfe zum Abschluss Links, Abschnittsanker, Aufgaben-/Feld-/FR-/BEST-Zuordnung und `git diff --check` für `specs/011-besetzt-k10-m112/`, `.agents/index.md`, `.agents/telegramme.md` und `AGENTS.md`; aktualisiere erledigte Checkboxen ausschließlich anhand tatsächlicher Ergebnisse in `specs/011-besetzt-k10-m112/tasks.md` und dokumentiere offene Aufgaben sowie den getrennten Prüfstand in `specs/011-besetzt-k10-m112/quickstart.md`.

## Dependencies & Execution Order

### Phase Dependencies

```text
Setup T001–T002
  → Grundlage T003–T005
    → US1 T006–T012 (MVP)
      → US2 T013–T018
        → US3 T019–T024
          → Gesamtprüfung T025–T027
            → externe/UI-Abnahme T028
              → Abschlussstand T029 (T028 ggf. ausdrücklich offen)
```

US2 nutzt die gemeinsame Meldungsverdrahtung aus US1, ist danach ohne K10 unabhängig prüfbar. US3 nutzt den K10-Pfad aus US1 und für Reset-Lebenszyklusprüfungen den Resetpfad aus US2. Die sequentielle Standardreihenfolge vermeidet gleichzeitige Änderungen an `tests/mqtt_tests.cpp` und `lupeform.cpp`. Eine offene externe Abnahme verhindert nicht die ehrliche Dokumentation eines abgeschlossenen automatisierten Prüfstands, bleibt aber eine offene Aufgabe.

### Konkrete Voraussetzungen

| Aufgaben | Voraussetzungen |
| --- | --- |
| T001 | Keine; Quellen und Iststand prüfen. |
| T002 | T001. |
| T003 | T002. |
| T004 | T003. |
| T005 | T004. |
| T006 | T005. |
| T007 | T006; beide ändern dieselbe Testdatei, deshalb nacheinander. |
| T008 | T007. |
| T009 | T008. |
| T010 | T009. |
| T011 | T005 und T008–T010. |
| T012 | T006–T011. |
| T013, T014, T015 | T012; drei disjunkte Testdateien, gemeinsam bearbeitbar. |
| T016 | T013–T015. |
| T017 | T016 und T011. |
| T018 | T013–T017. |
| T019, T020 | T018; unterschiedliche Dateien, gemeinsam bearbeitbar. |
| T021 | T019; gleiche MQTT-Testdatei, deshalb nacheinander. |
| T022 | T021. |
| T023 | T019–T022. |
| T024 | T019–T023. |
| T025 | T024. |
| T026 | T025. |
| T027 | T026. |
| T028 | T026/T027; geeignete externe/UI-Umgebung verfügbar. |
| T029 | T027 und dokumentiertes Ergebnis beziehungsweise offene Abnahme T028. |

Abhängigkeiten gelten auch für `[P]`-Aufgaben: Der Marker hebt ihre Eingangsbedingungen nicht auf. Builds, CMake-Rekonfiguration und Änderungen an gemeinsamem Prüfprotokoll laufen nacheinander. Nach jeder tatsächlichen Fehlerkorrektur passende betroffene Prüfungen erneut ausführen.

## Parallel Example: User Story 1

Innerhalb US1 gibt es wegen gemeinsamer Header-/Test-/Lupe-Dateien keine als `[P]` markierte Implementierungsgruppe. T006/T007 zuerst nacheinander erstellen, dann T008–T011 integrieren und T012 ausführen. Unabhängige lesende Prüfung von `contracts/mqtt-k10-m112.md` und `lupeform.cpp` kann gleichzeitig erfolgen, erzeugt aber keine zusätzliche Implementierungsaufgabe.

## Parallel Example: User Story 2

Nach T012 sind T013 (`tests/mqtt_tests.cpp`), T014 (`tests/mqtt_marking_tests.cpp`) und T015 (`tests/weiche_melder_tests.cpp`) gleichzeitig bearbeitbar. Erst danach T016/T017 ausführen und die zusammengeführten Teststände mit T018 bauen. Keine parallelen Schreibzugriffe auf `quickstart.md` oder dasselbe Buildverzeichnis.

## Parallel Example: User Story 3

Nach T018 sind T019 (`tests/mqtt_tests.cpp`) und T020 (`tests/zugstrassen_tests.cpp` plus `CMakeLists.txt`) gleichzeitig bearbeitbar. T021/T022 folgen T019 in derselben MQTT-Testdatei; T024 baut erst den zusammengeführten Stand. Die beiden parallelen Gruppen betreffen insgesamt fünf `[P]`-Aufgaben; kein allgemeiner Auftrag zum Einsatz von Subagenten entsteht dadurch.

## Implementation Strategy

### MVP First

Setup und Grundlage abschließen, dann US1 bis T012 umsetzen und als eigenständigen K10-/M112-Pfad verifizieren. Bereits der MVP enthält den korrekten strikten Empfang und die Erweiterung des vorhandenen M999-Mappings, statt spätere Grenztests zur Voraussetzung für korrektes Grundrouting zu machen. US2/US3 bleiben für den vollständigen Benutzerauftrag erforderlich.

### Incremental Delivery

US2 ergänzt den Resetpfad und belegt interne/lokale Änderungen ohne Eingangskommando. US3 erweitert die Fehler-/Lebenszyklusnachweise und zeigt die bestehende Sicherungswirkung über den gemeinsamen Anwendungspfad. Gesamtbuild und Regressionen schließen die automatisierte Umsetzung ab; externe/UI-Prüfung bleibt separat nachvollziehbar. Kein automatischer Commit, Branchwechsel oder Deployment ist Teil dieser Liste.

## Notes und Prüfstand der Aufgabenableitung

Die Feldbezeichnungen im Datenmodell wurden zur eindeutigen Zitierbarkeit qualifiziert; Wertebereiche und fachliche Regeln bleiben unverändert. Jede Feldregel wird in mindestens einer Umsetzungsaufgabe explizit verlinkt; unveränderte Felder werden wiederverwendet, nicht neu implementiert.

Am 2026-12-14 wurden die Aufgabenliste erstellt, kanonische Datenfeldnamen ergänzt und Plan/Dokumentationsübersicht verlinkt. Kein Implementierungscode, kein Build und kein Laufzeittest wurden in diesem Aufgabenableitungslauf ausgeführt. Alle 29 Aufgaben bleiben offen; davon US1 sieben, US2 sechs, US3 sechs und zehn übergreifende Aufgaben.

Tatsächlich ausgeführte Dokumentenprüfung: Format und fortlaufende IDs aller 29 Aufgaben, passende Storykennungen, konkrete Dateipfade, fünf Parallelmarker, elf explizite kanonische Feldverweise in Umsetzungsaufgaben, zehn FR-/sechs BEST-Tabellenzeilen, relative Links/Abschnittsanker, geschlossene Codeblöcke, aktiver Featurepfad und beide Katalogeinträge wurden erfolgreich geprüft. Die Abhängigkeiten wurden auf Reihenfolge und gemeinsame Schreibdateien durchgesehen. `git diff --check` für die betroffenen Projektdateien war fehlerfrei. `.specify/extensions.yml` existiert weder vor noch nach der Ableitung; daher waren keine Vor-/Nach-Hooks auszuführen.


## Aktueller Umsetzungsstand 2026-12-14

Code und Regressionen sind umgesetzt. T001–T027 sind erledigt; Gesamtbuild und alle sieben CTests bestanden. T028 bleibt ausdrücklich als nicht ausgeführte externe/UI-Abnahme offen. T029 ist nach abschließender Dokumentenprüfung erledigt. Insgesamt 28/29 Aufgaben abgeschlossen; ausschließlich T028 bleibt offen. Tatsächliche Befehle, Zwischenfehler und korrigierter Endstand stehen im [Prüfstand](quickstart.md#abschließender-prüfstand-2026-12-14).
