# Tasks: MQTT-Kommandos fachlich ablehnen

**Input**: Entwurfsartefakte aus `specs/010-mqtt-fachablehnung/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [MQTT-Vertrag](contracts/mqtt-m999.md), [quickstart.md](quickstart.md).

**Branch**: `master`; Feature-Auswahl `010-mqtt-fachablehnung`. Kein Branchwechsel.

**Tests**: Die Spezifikation fordert explizite unabhängige Tests, Regressionen und messbare Nachweise SC-001–006. Daher sind Testaufgaben enthalten. Neue Verhaltenstests vor der jeweiligen Implementierung schreiben und ihr erwartetes Scheitern nachweisen; bestehende Tests nicht pauschal umschreiben. Alle Aufgaben sind bei Erstellung offen und noch nicht ausgeführt.

**Organization**: Setup → gemeinsame Grundlagen → US1 (P1) → US2 (P1) → US3 (P2) → Abschluss. Die Stories besitzen getrennte Abnahmekriterien, bauen aber im selben Broker aufeinander auf.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

Gelesen wurden [Projektanweisungen](../../AGENTS.md), [Katalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md) und die Originalabschnitte aus dem [Quellenverzeichnis des Plans](plan.md#fachliche-quellen-und-bestandserhaltung-verbindlich): [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat), [Kommandos/Meldungen](../../.agents/telegramme.md#kommandos-und-meldungen), [Aktionen](../../.agents/telegramme.md#aktionen), [MQTT-Vertrag](../../.agents/MQTT.md#telegrammvertrag), [Empfang](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs), [Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung), [Elementtypen](../../.agents/datenstrukturen.md#elementtypen), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element), [Laden](../../.agents/lademechanismus_daten.md), [Lupe-Simulation](../../.agents/lupeform.md#simulation) und [Projektüberblick](../../.agents/estw.md#1-überblick-über-estw3). [Feature 009](../009-restliche-telegrammaktionen/spec.md#functional-requirements) konkretisiert den vorhandenen K1–K8/K13-Umfang.

Originalvorgaben bleiben unverändert. Die bereits dokumentierten älteren Aussagen über vollständige PUBLISH-Abweisung, K1 als einzige Freigabe und Actions 20/21 werden nicht zur neuen Sollvorgabe. M999 ist die ausdrücklich geklärte Erweiterung von Feature 010. Unbekannte IDs werden von bekannten, typfalschen IDs getrennt; nur unbekannte IDs erhalten M999/1. Weitere Fehlercodes und generelle Antworten auf fachliche Sperrbedingungen werden nicht eingeführt. Bestehende Parser-, Modell- und Datenladeimplementierung wird nur auf Erhalt geprüft.

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder bereits vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001 | T006: unbekannte ID ohne Clientabbruch | T005/T008: dieselbe Verbindung verarbeitet Folgekommunikation. |
| FR-002 | T006/T015/T021: Annahmemerkung und PUBACK vor fehlbarer Antwortaufnahme | T005/T018/T024: richtige Paket-ID auch bei Antwortfehlern. |
| FR-003 | T006: QoS 0 ohne PUBACK | T005/T010: keine Bestätigung, Verbindung und Antwort funktionieren. |
| FR-004 | T006; vorhandene ID-Snapshots aus `lupeform.cpp` | T005/T007/T020: kein ausführbares Ereignis bei unbekanntem Ziel; nur aktive Mengen. |
| FR-005 | T013–T015: einmalige Antwortaufnahme und Ereignisversand | T010/T011: genau eine Antwort je neuem Kommando im Normalbetrieb. |
| FR-006 | T004/T012: Antworttyp, Korrelation und explizite Drahtaktionsabbildung | T009/T010: ID und Action korrekt, einschließlich K13. |
| FR-007 | T012/T014; bestehende Eingangs-Allowlist in `mqttmarking.cpp` | T009/T010/T017: Vier-Feld-M999 auf korrektem Topic, nie als Eingabe ausgeführt. |
| FR-008 | T006/T015/T021: bestehende Client-Paket-ID-Merkung erweitern | T011/T018: DUP nur erneut ACK, Nicht-DUP mit gleicher ID neues Ereignis. |
| FR-009 | Bestehende Flags-/Parser-/Freigabeprüfungen in `mqttbroker.cpp` und `mqttmarking.cpp`; T023 sichert Reihenfolge | T017/T020/T024: bestehende Fehlerfälle erzeugen keine M999 und keine Wirkung. |
| FR-010 | T013/T014/T021/T022: Queue, Diagnose, Nicht-Retain und Lebenszyklus | T011/T018/T019/T024: begrenzt, diagnostizierbar, keine alte Antwort nach Sitzungsgrenze. |
| BEST-001 | T004/T012; vorhandenes `Telegram` unverändert | T009/T010/T026: Antwortfelder numerisch und zuordenbar, Zustandsformat erhalten. |
| BEST-002 | T014; bestehende Trennung von Kommando und Meldung | T017: M999-Eingaben erzeugen keine Wirkung oder Antwortschleife. |
| BEST-003 | T006/T015; bestehende QoS-/Inflight-Implementierung | T005/T011/T018/T025: ACK, eingehende DUPs und ausgehende Wiederholung korrekt. |
| BEST-004 | T013/T021/T022; bestehende übrige Puffergrenzen unverändert | T018/T019/T025: Queuegrenzen, Wiederholung, Reset/Stop/Restart. |
| BEST-005 | T006; bestehende Projekt-/Typzuordnung in `structs.h` und `lupeform.cpp` | T005/T007/T020/T026: kein unbekanntes Ziel verändert Modelle oder aktive ID-Zuordnung. |
| BEST-006 | Bestehender Parser in `mqttmarking.cpp`; T023 | T017/T024/T025: retained, nicht freigegebene, ungültige und übergroße Eingaben unverändert abgewiesen. |

## Format und Pfade

Alle Codepfade beziehen sich auf das Repository-Verzeichnis `estw3`, Dokumentpfade auf dasselbe Verzeichnis, sofern ausdrücklich ausgeschrieben. Referenzlinks innerhalb dieses Dokuments sind relativ zum Feature-Verzeichnis. `[P]` kennzeichnet nur voneinander unabhängige Arbeit an verschiedenen Dateien innerhalb des angegebenen Fensters, keine Aufforderung zum Start zusätzlicher Agenten. Gemeinsame Änderungen an `mqttbroker.cpp`, `tests/mqtt_tests.cpp` oder `quickstart.md` erfolgen nacheinander.

## Phase 1: Setup

**Ziel**: Vorhandene Umgebung und verbindliche Quellen bestätigen; keine Projekt-Neuinitialisierung.

- [X] T001 Quellen und Grenzen aus `specs/010-mqtt-fachablehnung/spec.md`, `specs/010-mqtt-fachablehnung/plan.md`, `.agents/index.md` und den oben verlinkten Originalabschnitten erneut abgleichen; Abweichungen vor abhängigen Änderungen in `specs/010-mqtt-fachablehnung/research.md` dokumentieren, vorhandene fachliche Entscheidungen nicht neu definieren.
- [X] T002 Vorhandenes Build-/Testsetup in `CMakeLists.txt` und Ignore-Abdeckung über `.gitignore` beziehungsweise geerbte Git-Regeln prüfen; nur tatsächlich fehlende kritische C++-Buildartefaktmuster im Workspace ergänzen und in `specs/010-mqtt-fachablehnung/quickstart.md` festhalten, wie `build` mit den bestehenden Zielen verwendet wird; externe Werkzeuge und fremde Änderungen unverändert lassen.

**Checkpoint**: Quellen, vorhandene Ziele und Umgebung reichen für die Implementierung; keine ungeklärte fachliche Entscheidung.

## Phase 2: Gemeinsame Grundlagen

**Ziel**: Testhilfen und internen Antworttyp vorbereiten, ohne Verhalten bestehender Zustandsmeldungen zu ändern.

- [X] T003 In `tests/mqtt_tests.cpp` vorhandene Raw-MQTT-Testclienthilfen wiederverwenden beziehungsweise minimal um eindeutiges Lesen von PUBACK/PUBLISH/PINGRESP, gezieltes PUBACK von Antworten und begrenzte Abwesenheitsprüfung ergänzen; keinen externen Broker und keine öffentlichen Broker-Testschalter einführen.
- [X] T004 In `mqtttelegram.h` den projektinternen Antworttyp und Deklarationen für Topic/Serialisierung anlegen; jede Felddefinition aus [data-model.md, CommandRejection.id](data-model.md#geplanter-privater-antwortdatensatz), [data-model.md, CommandRejection.commandAction](data-model.md#geplanter-privater-antwortdatensatz), [data-model.md, CommandRejection.generation](data-model.md#geplanter-privater-antwortdatensatz), [data-model.md, CommandRejection.action](data-model.md#geplanter-privater-antwortdatensatz) und [data-model.md, CommandRejection.value](data-model.md#geplanter-privater-antwortdatensatz) umsetzen; feste Drahtwerte als Konstanten modellieren und vorhandenen Typ `Telegram` unverändert lassen.

**Checkpoint**: Antworttyp ist intern nutzbar; vorhandene Testprogramme bleiben baubar. Alle Stories dürfen erst nach Phase 2 beginnen.

## Phase 3: User Story 1 – Paket trotz unbekannter ID bestätigen (P1)

**Ziel**: Transportseitige Annahme mit unverändert nutzbarer Verbindung, ohne Elementwirkung.

**Unabhängiger Test**: Unbekanntes gültiges K1 mit QoS 1 liefert exakt die gesendete PUBACK-Paket-ID; dasselbe Ziel mit QoS 0 liefert kein PUBACK. Nach beiden Fällen funktionieren PING, SUBSCRIBE und ein bekanntes Folgekommando auf derselben Verbindung. Unbekannte Ziele erzeugen kein ausführbares Elementereignis. Dieser Nachweis benötigt noch keinen M999-Abonnenten.

### Tests vor Implementierung

- [X] T005 [US1] In `tests/mqtt_tests.cpp` den bisherigen unbekannte-K1-ID-Fall mit `expectClosed()` durch QoS-0/1-Fälle mit exakter PUBACK-Prüfung, PING/SUBSCRIBE und bekanntem Folgekommando auf derselben Verbindung ersetzen; keine ausführbaren Ereignisse für das unbekannte Ziel zulassen und den erwarteten Fehler vor T006 in `specs/010-mqtt-fachablehnung/quickstart.md` festhalten (FR-001–004; SC-001/002/004; BEST-003/005).

### Umsetzung und Verifikation

- [X] T006 [US1] In `mqttbroker.cpp` nach bestehenden Formal-/Freigabeprüfungen global unbekannte IDs anhand der Vereinigung aller vier ID-Mengen von bekannten typfalschen Zielen trennen; für unbekannte Ziele Client offen lassen, bei QoS 1 Annahmemerkung und PUBACK vor späterer Antwortaufnahme setzen, bei QoS 0 ohne ACK und bei beiden ohne Kommandoreihung beenden. Dabei geprüfte [data-model.md, ElementCommand.id](data-model.md#bestehendes-kommando), [data-model.md, ElementCommand.value](data-model.md#bestehendes-kommando), [data-model.md, ElementCommand.action](data-model.md#bestehendes-kommando) und [data-model.md, ElementCommand.generation](data-model.md#bestehendes-kommando) aus dem bestehenden Parser weiterverwenden; deren Regeln nicht neu implementieren (FR-001–004/008).
- [X] T007 [P] [US1] Öffentliche Overloads in `mqttbroker.h`, Snapshot-Aufbau und UI-Diagnose-/Modellübergabe in `lupeform.cpp` sowie unveränderte `Element.Id`, `Element.ProjektId` und `Element.TypId` aus [data-model.md](data-model.md#fachliche-adressierung) gegen `structs.h` prüfen; den erhaltenen Thread-/Projektbezug in `specs/010-mqtt-fachablehnung/research.md` dokumentieren, ohne öffentliche Schnittstellen oder Stammdatenschema zu erweitern (BEST-005).
- [X] T008 [US1] Nach T006/T007 `estw_mqtt_tests` über `CMakeLists.txt` bauen und CTest `mqtt` ausführen; Ergebnisse der US1-Fälle und etwaige neue Fehler mit ausgeführten Befehlen in `specs/010-mqtt-fachablehnung/quickstart.md` dokumentieren.

**Checkpoint**: US1 ist transportseitig separat prüfbar. Fachlich vollständige Auslieferung von Feature 010 benötigt zusätzlich US2 und US3.

## Phase 4: User Story 2 – Fachliche Ablehnung separat melden (P1)

**Ziel**: M999 mit korrekter Zuordnung genau einmal als fachliches Ereignis erzeugen; keine Speicherung als Zustandsmeldung.

**Unabhängiger Test**: Für jede freigegebene Action mit unbekannter ID und jeweils QoS 0/1 eine Vier-Feld-M999 auf dem korrekten Antworttopic beobachten. Ein bestätigtes eingehendes DUP erzeugt nur ein neues PUBACK; ein neues Nicht-DUP mit derselben Paket-ID erzeugt eine neue Antwort. Late Subscribe und Leerlauf liefern keine alte M999.

### Tests vor Implementierung

- [X] T009 [US2] In `tests/mqtt_tests.cpp` Vertragstests für Antworttopic, vier numerische JSON-Felder und vollständige Enum-zu-Drahtaktionsabbildung einschließlich K13 und gültiger negativer Nichtnull-ID ergänzen; Aufnahmehelfer zusätzlich leer, bei genau erreichter Kapazität und beim folgenden abgewiesenen Eintrag prüfen, bestehende Zustandsserialisierung als Regression erhalten und erwartetes Scheitern vor T012/T013 dokumentieren (FR-006/007/010; BEST-001/004).
- [X] T010 [US2] In `tests/mqtt_tests.cpp` die unbekannte-ID-Matrix K1–K8/K13 für beide Eingangs-QoS mit passender M999, wirkungsloser Diagnose und anschließender Kommunikation ergänzen; Sender auch selbst abonnieren lassen, mehrere Abonnenten und Topicfilter sowie Fall ohne Abonnenten abdecken; erwartetes Scheitern vor T014 dokumentieren (FR-003–007; SC-001–004).
- [X] T011 [US2] In `tests/mqtt_tests.cpp` Eingang-DUP und Nicht-DUP mit wiederverwendeter Paket-ID, Late Subscribe, mindestens elf Sekunden ohne periodische M999 und die getrennte ausgehende QoS-1-DUP-Wiederholung mit eigener Paket-ID/PUBACK prüfen; Wiederholungen nicht als neue fachliche Antwort zählen und erwartetes Scheitern vor T014/T015 festhalten (FR-008/010; SC-005; BEST-003/004).

### Umsetzung und Verifikation

- [X] T012 [P] [US2] In `mqtttelegram.cpp` Topic und eigenen Vier-Feld-Serializer für den Typ aus T004 implementieren und die explizite Abbildung der bestehenden `ElementCommandAction` auf Drahtaktionen integrieren; die kanonischen Felder [data-model.md, CommandRejection.id](data-model.md#geplanter-privater-antwortdatensatz), [data-model.md, CommandRejection.commandAction](data-model.md#geplanter-privater-antwortdatensatz), [data-model.md, CommandRejection.action](data-model.md#geplanter-privater-antwortdatensatz) und [data-model.md, CommandRejection.value](data-model.md#geplanter-privater-antwortdatensatz) verwenden, `generation` nicht serialisieren und vorhandene Telegrammserialisierung erhalten (FR-006/007).
- [X] T013 [P] [US2] In `mqttresponsequeue.h` privaten typisierten Aufnahmehelfer für Antworten aus T004 mit Kapazität und atomarer Aufnahme-/Verwerfung nach [data-model.md, Antwortqueue und Diagnose](data-model.md#antwortqueue-und-diagnose) implementieren; [data-model.md, CommandRejection.generation](data-model.md#geplanter-privater-antwortdatensatz) im Eintrag mitführen und deterministische Prüfung von voller Queue sowie Aufnahmefehlern ohne laufenden Worker ermöglichen (FR-005/010).
- [X] T014 [US2] In `mqttbroker.cpp` eigene Antwortqueue integrieren und unbekannte-ID-Ergebnisse nach ihrer Transportannahme einmal aufnehmen; Worker über bestehende Subscription-/QoS-Zustellung verteilen lassen, ohne `pending`-Retainpfad, Snapshots oder periodische Zustandswiederholung zu verwenden; letzte Freigabe-/Generationprüfung samt Übergabe an Clientpuffer unter demselben Mutex wie Reset/Stop durchführen und Socket-I/O außerhalb lassen (FR-005–007/010).
- [X] T015 [US2] In `mqttbroker.cpp` den vorhandenen DUP-Frühpfad auch für angenommene unbekannte IDs nutzen und Diagnose des neuen Falls über bestehende `ElementEvent`-Übergabe erzeugen; [data-model.md, ElementEvent.command](data-model.md#antwortqueue-und-diagnose), [data-model.md, ElementEvent.elementId](data-model.md#antwortqueue-und-diagnose) und [data-model.md, ElementEvent.diagnosis](data-model.md#antwortqueue-und-diagnose) so befüllen, dass kein ausführbarer Befehl und auf bekanntem DUP kein weiterer Antwort-/Diagnoseversuch entsteht (FR-004/008).
- [X] T016 [US2] Nach T012–T015 `estw_mqtt_tests` bauen, CTest `mqtt` ausführen und Vier-Feld-Vertrag, Action-Matrix, Einmaligkeit, Nicht-Retain sowie tatsächliche QoS-Wiederholung in `specs/010-mqtt-fachablehnung/quickstart.md` anhand der Ergebnisse dokumentieren.

**Checkpoint**: US1 und US2 funktionieren im Normalbetrieb; Überlast und vollständige Sitzungsinvalidierung werden durch US3 abgesichert.

## Phase 5: User Story 3 – Protokoll- und Fachfehler trennen (P2)

**Ziel**: Bestehende Protokollabweisungen erhalten, Antwortfehler diagnostizieren und Queue-/Sitzungsgrenzen durchsetzen.

**Unabhängiger Test**: Unbekannte ID erzeugt bei funktionierender Antwortaufnahme PUBACK/M999 und lässt den Client offen; ungültiges JSON, Retain und unerlaubte Actions bleiben bestehende Abweisungen ohne M999. Deterministisch volle oder fehlschlagende Antwortaufnahme verändert die Annahme nicht. Reset/Stop verhindern neue Übergabe alter Antworten; Restart übernimmt nichts.

### Tests vor Implementierung

- [X] T017 [US3] In `tests/mqtt_tests.cpp` Negativmatrix für formale Fehler, doppelte/fremde Felder, falsche Werte/Topic-ID, retained, Übergröße, fehlende Freigabe und M999 als Eingabe auf beiden Topicarten ergänzen; bestehende Abweisung und Diagnose ohne ausführbare Ereignisse und ohne M999-Schleife nachweisen (FR-007/009; SC-006; BEST-002/006).
- [X] T018 [US3] In `tests/mqtt_tests.cpp` denselben internen Aufnahmeweg aus `mqttresponsequeue.h` deterministisch an seiner Grenze, mit injiziertem Aufnahmefehler und gleichzeitig voller Diagnosequeue prüfen; weiterhin gesetzte Annahmemerkung, korrekt eingereihtes PUBACK, unveränderten Clientstatus, keine erneute Aufnahme auf DUP sowie begrenzte und saturierende Überlaufdiagnose nachweisen; erwartetes Scheitern vor T021 festhalten (FR-002/008/010).
- [X] T019 [US3] In `tests/mqtt_tests.cpp` Reset/Stop mit vor Drain wartenden Antworten und kontrollierter Übergabekoordination gegen Generationwechsel prüfen, anschließend Brokerneustart mit erneuter Subscription abdecken; keine neu übergebene alte Antwort, geleerte Queue/Zähler und erhaltene Grenze bereits begonnener MQTT-Zustellung nachweisen; erwartetes Scheitern vor T022 dokumentieren (FR-010; BEST-004).
- [X] T020 [US3] In `tests/mqtt_tests.cpp` Ein-/Zwei-/Vier-Mengen-Freigaben und bekannte typfalsche Ziele einschließlich K6/K7/K8/K13 regressiv prüfen; Vereinigung der vorhandenen Mengen statt allein `allElementIds` nachweisen, keine neue M999 für bekannte Typfehler und unveränderte Modellzustände verlangen (FR-004/009; BEST-005/006).

### Umsetzung und Verifikation

- [X] T021 [US3] In `mqttresponsequeue.h` und `mqttbroker.cpp` Antwortaufnahmefehler vom Client-Abbruchpfad fernhalten und Aufnahme nach bereits erfolgter Annahme begrenzt verwerfen; eigenen saturierenden Antwortüberlaufzähler nach [data-model.md, Antwortqueue und Diagnose](data-model.md#antwortqueue-und-diagnose) integrieren, in `takeElementEvents` unabhängig von voller Diagnosequeue aggregiert ausgeben und zurücksetzen; bestehende übrige Puffer-/Clientgrenzen und öffentliche API erhalten (FR-010).
- [X] T022 [US3] In `mqttbroker.cpp` Antwortqueue und Überlauf bei `resetMarkingCommands`/`stopMarkingCommands` löschen, Generation invalidieren und Freigabe stoppen; Verarbeitung von [data-model.md, CommandRejection.generation](data-model.md#geplanter-privater-antwortdatensatz) mit letzter Workerübergabe unter demselben Mutex serialisieren; vorhandene Stop-/Brokerzerstörung aus `lupeform.cpp` weiterverwenden, ohne Clientabbruch bei gewöhnlichem Reset einzuführen (FR-010; BEST-004).
- [X] T023 [US3] In `mqttbroker.cpp` und `mqttmarking.cpp` anhand der neuen Negativfälle Reihenfolge von Formalprüfung, Empfangsfreigabe und fachlicher Klassifikation prüfen und nur erforderliche Regressionskorrekturen vornehmen; ursprüngliche Parser-/Allowlistregeln sowie Abweisung bekannter typfalscher Ziele erhalten und keine zusätzlichen Fehlerwerte oder Antwortrechte einführen (FR-009; BEST-006).
- [X] T024 [US3] Nach T021–T023 `estw_mqtt_tests` bauen, CTest `mqtt` ausführen und Nachweise für Negativmatrix, Überlastdiagnose, unverändertes PUBACK/DUP sowie Reset-/Stop-/Restartgrenzen in `specs/010-mqtt-fachablehnung/quickstart.md` mit Befehlen und tatsächlichen Ergebnissen festhalten.

**Checkpoint**: Alle drei Stories einschließlich Fehler- und Lebenszykluspfaden sind automatisiert prüfbar. Externe UI-/Panelabnahme bleibt gesondert.

## Phase 6: Abschluss und querschnittliche Prüfung

- [X] T025 Gemäß `specs/010-mqtt-fachablehnung/quickstart.md` die vorhandenen Ziele aus `CMakeLists.txt` mit `cmake --build build --target estw3 estw_mqtt_tests estw_mqtt_marking_tests` bauen und `ctest --test-dir build -R '^(mqtt|mqtt_markierung)$' --output-on-failure` ausführen; tatsächliche Resultate und neue Fehler getrennt von nicht ausgeführten Prüfungen in `specs/010-mqtt-fachablehnung/quickstart.md` dokumentieren.
- [X] T026 Änderungen an `mqttbroker.cpp`, `mqtttelegram.h`, `mqtttelegram.cpp`, `mqttresponsequeue.h` und `tests/mqtt_tests.cpp` gegen FR-001–010, BEST-001–006, C++20-/RAII-Regeln und die unveränderte öffentliche API in `mqttbroker.h` prüfen; keinen Zugriff des Netzwerkthreads auf Simulationsobjekte und keinen Persistenz-/Ladeformatwechsel zulassen, Lücken schließen und Ergebnis in `specs/010-mqtt-fachablehnung/quickstart.md` festhalten; nach notwendigen Codekorrekturen betroffene Builds/Tests erneut ausführen.
- [X] T027 Implementierungs-/Prüfstatus und weiterhin offene externe Panel-/UI-Abnahme in `specs/010-mqtt-fachablehnung/quickstart.md` sowie Status des Vertrags in `specs/010-mqtt-fachablehnung/contracts/mqtt-m999.md` aktualisieren; Verweise/Status in `AGENTS.md` und `.agents/index.md` nachführen, erledigte Aufgaben in `specs/010-mqtt-fachablehnung/tasks.md` erst nach Nachweis abhaken, Dokumentationslinks und `git diff --check` prüfen; Checklistenmarker unter `specs/010-mqtt-fachablehnung/checklists/` unverändert lassen.

**Manuelle Abnahme**: Die in [quickstart.md](quickstart.md#manuelle-externe-abnahme-nach-erfolgreichem-build) beschriebene externe Client-/Panelprüfung und sichtbare Simulation sind keine Voraussetzung zum Abhaken der automatischen Implementierungsaufgaben. Sie bleiben ausdrücklich offen, bis sie tatsächlich ausgeführt und dokumentiert wurden; eine dokumentierte Prüflücke ist keine bestandene manuelle Abnahme.

## Abhängigkeiten und Ausführungsreihenfolge

```text
T001 → T002 → T003 → T004
                      ↓
US1: T005 → T006 ─┐
            T007 ─┴→ T008
                      ↓
US2: T009 → T010 → T011 → (T012 || T013) → T014 → T015 → T016
                                                               ↓
US3: T017 → T018 → T019 → T020 → T021 → T022 → T023 → T024
                                                               ↓
                                           T025 → T026 → T027
```

T007 darf nach Phase 2 unabhängig von T005/T006 parallel laufen, da die Prüfung nur `mqttbroker.h`, `lupeform.cpp`, `structs.h` und `research.md` betrifft. T008 wartet auf beide US1-Zweige. T012 und T013 dürfen nach den US2-Tests parallel arbeiten, weil T004 den gemeinsamen Typ und dessen Deklarationen bereits festgelegt hat; T012 ändert ausschließlich `mqtttelegram.cpp`, T013 ausschließlich `mqttresponsequeue.h`. Headeränderungen an `mqtttelegram.h` außerhalb T004 werden vor diesem Fenster serialisiert. Die TDD-Ausführung der Storytests kann in ihrem jeweiligen Testziel vorübergehend scheitern; das erwartete Scheitern ist ein Nachweis, kein Auftrag zum Überspringen anderer Prüfungen.

US2 nutzt die Annahmemerkung aus US1. US3 nutzt den Antwortweg aus US2. Wegen gemeinsamer Broker-/Testdateien werden diese Storyphasen nicht parallel umgesetzt. Bei noch fehlenden Hilfsfunktionen zuerst die spezifischen Tests anlegen; das erwartete Scheitern kann ein Compiler-/Linkerfehler für die deklarierte neue Schnittstelle sein und ist zu dokumentieren. Jeder Story-Checkpoint verlangt anschließend einen erfolgreichen Build und Laufzeittest.

## Parallelbeispiele je Story

| Story | Mögliches Fenster | Grenze |
| --- | --- | --- |
| US1 | T006 in `mqttbroker.cpp` neben T007 (Aufrufer-/Schema-/API-Prüfung und `research.md`). | Beide erst nach Grundlagen; T008 wartet auf beide. |
| US2 | T012 (`mqtttelegram.cpp`) neben T013 (`mqttresponsequeue.h`) nach T009–T011. | Gemeinsamer Typ aus T004 steht fest; T014 wartet auf beide. |
| US3 | Kein unabhängiges Implementierungsfenster vorgesehen. | Tests teilen `tests/mqtt_tests.cpp`; Überlast und Reset teilen `mqttbroker.cpp`/`mqttresponsequeue.h`. T017–T024 nacheinander ausführen. |

## Implementierungsstrategie

1. Setup und gemeinsame Grundlagen abschließen; vorhandene Architektur erhalten.
2. US1 als ersten überprüfbaren MVP-Schritt umsetzen: PUBACK, offene Verbindung und fehlende Elementwirkung. Dies allein ist noch kein vollständiges Feature 010.
3. US2 ergänzen und unabhängig anhand der M999-Matrix abnehmen. Der kleinste fachlich nutzbare Gesamtstand umfasst beide P1-Stories US1 und US2.
4. US3 ergänzt die geforderten Negativ-, Überlast- und Sitzungsnachweise. Erst danach die Gesamtprüfung und Dokumentation abschließen.
5. Erforderliche manuelle Abnahmen separat dokumentieren. Keine nicht ausgeführten Prüfungen als bestanden markieren und keine vorhandenen Checklisten umdeuten.

## Prüfung der Aufgabenliste bei Erstellung

27 offene Aufgaben: Setup 2, Grundlagen 2, US1 4, US2 8, US3 8, Abschluss 3. Jede Aufgabe enthält fortlaufende ID, Checkbox und konkrete Dateipfade; Storyaufgaben tragen das passende US-Label. Alle zehn FR- und sechs BEST-Kennungen sind oben auf Umsetzung oder Bestandsprüfung und Verifikation zurückgeführt. Alle fünf constrained Antwortfelder sind über die kanonische Entität `CommandRejection` mit auflösbaren Verweisen in T004 und den zugehörigen Implementierungsaufgaben belegt; vorhandene Kommando-/Diagnosefelder werden mit ihren Bestandsdefinitionen referenziert. Keine Aufgabe ist durch diese Generierung als erledigt nachgewiesen.


## Implementierungsstand 2026-12-13

Die Implementierung und ihre tatsächlich ausgeführten Prüfungen stehen im [Prüfstand](quickstart.md#abschließender-prüfstand-2026-12-13). Der ursprüngliche Gesamtbuild war durch die laufende `build/estw3.exe` blockiert; der vollständige Build und beide CTests wurden erfolgreich im unabhängigen Verzeichnis `build/feature010` durchgeführt. Die manuelle externe Panel-/UI-Abnahme bleibt gesondert offen. Die ursprünglichen Zahlen im Abschnitt zur Erstellung beschreiben den damaligen Stand, nicht den aktuellen Checkboxstatus.
