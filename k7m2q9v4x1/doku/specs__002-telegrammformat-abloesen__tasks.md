---
description: "Ausführbare Aufgaben zur Ablösung des bisherigen MQTT-Telegrammformats"
---

# Tasks: Bisheriges Telegrammformat ablösen

**Input**: Entwurfsdokumente aus `specs/002-telegrammformat-abloesen/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [Schnittstellenvertrag](contracts/mqtt-signaltelegramme.md), [quickstart.md](quickstart.md)

**Tests**: Die Spezifikation verlangt prüfbare Signal-/Wiederverbindungsszenarien und benennt Regressionstests; der Plan konkretisiert sie im bestehenden Target `estw_mqtt_tests`. Deshalb enthält diese Liste gezielte Teständerungen. Testcode kann der Agent erstellen und statisch prüfen; CMake-Konfiguration, Build und Laufzeittests führt ausschließlich der Benutzer aus. Kein TDD-Testlauf durch den Agenten.

**Organization**: Drei Story-Phasen in Prioritätsreihenfolge, gemeinsame Grundlagen davor, Abschlussprüfung danach. Bestehende Funktionen werden nur dort neu implementiert, wo die Formatumstellung es erfordert.

## Fachliche Rückverfolgbarkeit *(verbindlich)*

[Projektanweisungen](../../AGENTS.md), [Dokumentationskatalog](../../.agents/index.md) und die Originalabschnitte aus spec.md/plan.md wurden gelesen. Maßgeblich sind [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat), [Aktionen](../../.agents/telegramme.md#aktionen), [Topics](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände) und [Ablösung](../../.agents/telegramme.md#ablösung-des-bisherigen-telegrammvertrags). [MQTT-Betrieb](../../.agents/MQTT.md#telegrammvertrag), [Bindung](../../.agents/MQTT.md#netzwerkbindung-und-lan-betrieb), [Empfangsgrenzen](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) und [Ressourcengrenzen](../../.agents/MQTT.md#grenzen-und-prüfung) gelten im beschriebenen Umfang fort. Das alte Payload-/Topicformat wird bewusst ersetzt.

Die [Signalwerte](../../.agents/signale.md#zustandslogik), [LupeForm-Simulation](../../.agents/lupeform.md#simulation), [Elementidentität](../../.agents/datenstrukturen.md#elemente), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und der [Lademechanismus](../../.agents/lademechanismus_daten.md#lademechnismus-daten) bleiben erhalten. Die bestehende VSV-Validierungsabweichung ist in research.md dokumentiert und wird nicht in diesem Feature behoben. Die ältere Spezifikation 001 beschreibt einen vorherigen Dokumentationsauftrag und begrenzt diese beauftragte Umstellung nicht.

| Anforderung / Bestandsregel | Umsetzungsaufgaben oder bereits vorhandene Umsetzung | Verifikationsaufgaben und erwartetes Ergebnis |
| --- | --- | --- |
| FR-001 | T002, T007, T008: feste Actions und einheitliches internes Formatmodul | T005, T009, T018: kein Altformat im Anwendungssendepfad |
| FR-002 | T002, T007: numerische Felder und optionaler Parameter | T005: 0 vorhanden, fehlender Parameter ausgelassen, ausschließlich neue Feldnamen |
| FR-003 | T007, T008: Action 20/21 und tatsächliche Werte | T006, T009: korrekte Werte je Topic ohne Umrechnung |
| FR-004 | T008: erster/letzter angenommener Zustand und vollständige Queueaufnahme | T006, T012: Anfang 0/0, Einzel-/Paaränderung, keine Teilaufnahme |
| FR-005 | T007, T008: unveränderte numerische Parameter | T005, T006: alle zulässigen HSV-/VSV-Werte einschließlich 0 und negativer HSV |
| FR-006 | T007, T008: neues Topic aus denselben id-/action-Feldern | T009, T011: genaue Topics, selektive Filter und kein altes Topic |
| FR-007 | Vorhandene `MqttBroker::Impl::retained`, `handle` und `run` in mqttbroker.cpp, angebunden durch T008 | T011 bis T014: vier Retain-Werte für zwei Signale, Wiederverbindung, Wiederholung, PUBACK/DUP |
| FR-008 | Bereits angepasste Fachtexte; T015 bis T017: abschließender Konsistenz-/Statusabgleich | T017, T018: erreichbare, eindeutige Vorgaben; Implementierungsstand und Prüfnachweis getrennt |
| BEST-001 | Brokerkonstruktion in mqttbroker.cpp und Lebensdauer in lupeform.cpp bleiben bestehen | T009, T013, T020: Bindungen, Portkonflikt, Neustart und Edit/FS-Edit unverändert |
| BEST-002 | Signal-Callback und Setter in estw/signal.h und estw/signal.cpp bleiben bestehen | T006, T010, T013: gleiche/abgewiesene Werte und Halt-/Resetpfade korrekt |
| BEST-003 | Bestehende Queue-/Workertrennung, QoS und Limits; T008 sichert vollständige Aufnahme | T012 bis T014, T018: keine Teilergebnisse, Limits nicht erhöht, unabhängige Zustellung |
| BEST-004 | Ablehnung fremder PUBLISH-Nachrichten in mqttbroker.cpp bleibt bestehen | T013, T018: weiterhin keine eingehende Befehlsausführung |
| BEST-005 | structs.h, validate.cpp und Ladepfade unverändert; T008 übernimmt vorhandene ID/Werte | T010, T018: keine Modell-/Schema-/Validierungsänderung, richtige Element-ID |

## Format: `[ID] [P?] [Story] Description`

`[P]` bezeichnet nur nach erfüllten Voraussetzungen gleichzeitig bearbeitbare Aufgaben an getrennten Dateien. Die Beispiele am Ende benennen die konkreten Kombinationen. Storyaufgaben tragen `[US1]`, `[US2]` oder `[US3]`; Grundlagen und Abschluss nicht. Alle Aufgaben sind anfangs offen. Eine geschriebene Testfunktion ist kein bestandener Laufzeittest.

## Path Conventions

Codepfade gelten relativ zur Repositorywurzel; Entwurfslinks relativ zu diesem Feature-Verzeichnis. Das Projekt bleibt flach: `mqttbroker.cpp`, `mqtttelegram.h`, `mqtttelegram.cpp`, `tests/mqtt_tests.cpp`, `CMakeLists.txt`. Keine Projekt-Neuinitialisierung und keine neuen Testframeworks.

## Phase 1: Setup

**Ziel**: Vorhandenen Arbeitsstand und geltende Quellen abgrenzen; keine neue Infrastruktur aufbauen.

- [X] T001 Vor Änderungen Arbeitsstand und Feature-Vorgaben anhand von `AGENTS.md`, `.agents/index.md`, `specs/002-telegrammformat-abloesen/spec.md` und `specs/002-telegrammformat-abloesen/plan.md` abgleichen; bestehende Benutzeränderungen erhalten und die ausgeschlossenen Signal-/Empfangs-/Datenmodelländerungen festhalten.

## Phase 2: Foundational

**Ziel**: Internes Formatmodell, Targeteinbindung und gemeinsame MQTT-Testhilfen vorbereiten. Diese Phase blockiert die Storyarbeit; vorhandene Komponenten werden nicht neu aufgebaut.

- [X] T002 [P] In `mqtttelegram.h` das interne Telegramm-Wertmodell und Format-/Signal-Topic-Funktionsdeklarationen anlegen sowie `mqtttelegram.cpp` als zugehörige Übersetzungseinheit vorbereiten; verbindliche Felddefinitionen: [data-model.md: Telegramm.id](data-model.md#telegramm), [data-model.md: Telegramm.action](data-model.md#telegramm), [data-model.md: Telegramm.value](data-model.md#telegramm). Benannte Signal-Action-Konstanten vorsehen; keine neue öffentliche Brokerfunktion.
- [X] T003 Nach T002 `mqtttelegram.cpp` in `CMakeLists.txt` für die vorhandenen Targets `estw3` und `estw_mqtt_tests` aufnehmen; bestehende C++20-/Link-/CTest-Einstellungen und Compilerwahl erhalten, keine Konfiguration und keinen Build ausführen.
- [X] T004 [P] Gemeinsame Testclient-Hilfen in `tests/mqtt_tests.cpp` für mehrere empfangene Topics, eindeutige Nutzlastzuordnung, vollständige PUBACKs und kurze Negativfenster erweitern; RETAIN und DUP getrennt erfassen, temporäre lokale Ports und vorhandenen Testaufbau erhalten.

**Checkpoint**: T002 bis T004 abgeschlossen; Formatdeklarationen und Testhilfen sind bereit, ohne einen erfolgreichen Build vorzutäuschen.

## Phase 3: User Story 1 – Signalzustände im verbindlichen Format empfangen (P1, MVP)

**Ziel**: Vorhandene Anfangs-/Änderungsausgabe auf neue Nutzlast und Action-Topics umstellen.

**Unabhängige Prüfung**: Signal 123 mit HSV 6 und VSV 10 liefert genau die zugeordneten Nachrichten auf /20 und /21; Anfang 0/0 bleibt vollständig, Einzeländerungen erzeugen nur ihren geänderten Wert. Altformat und gemeinsames altes Topic fehlen.

### Tests vorbereiten

- [X] T005 [US1] In `tests/mqtt_tests.cpp` Vertragsfälle für das deklarierte Formatmodul ergänzen: numerische Felder, vollständiger zulässiger Geschwindigkeitsbereich, optionale Parameterform, Topic-/Nutzlastkonsistenz und Abwesenheit sämtlicher Altformatfelder gemäß `specs/002-telegrammformat-abloesen/contracts/mqtt-signaltelegramme.md`; keine neue Parserbibliothek einführen und Testfälle vor der Formatterimplementierung schreiben.
- [X] T006 [P] [US1] Nach T005 Signal-/Brokerintegrationsfälle in `tests/mqtt_tests.cpp` vorbereiten: erste 0/0-Ausgabe, ausschließlich HSV beziehungsweise VSV geändert, gemeinsame wirksame HaGT-/Resetänderung sowie unveränderte/abgewiesene Anforderungen; bestehende `signalChanges` als Bestandsschutz erhalten, tatsächliche Signalwerte mit der Ausgabe vergleichen und reguläre Wiederholungen von Änderungen unterscheiden.

### Umsetzung und Integration

- [X] T007 [P] [US1] Nach T005 JSON-Serialisierung und Signal-Topicbildung in `mqtttelegram.cpp` implementieren, Deklarationen in `mqtttelegram.h` bei Bedarf präzisieren; Feldregeln ausschließlich aus [data-model.md: Telegramm.id](data-model.md#telegramm), [data-model.md: Telegramm.action](data-model.md#telegramm) und [data-model.md: Telegramm.value](data-model.md#telegramm) übernehmen. C++20, `std::string`, right const und trailing return types verwenden; keine ausführbaren Befehle für die übrige Aktionstabelle ergänzen.
- [X] T008 [US1] Nach T006 und T007 `MqttBroker::publishSignal` und seinen internen Vergleichsstand in `mqttbroker.cpp` umstellen; Werte gemäß [data-model.md: Signalzustand.Element-ID](data-model.md#signalzustand), [data-model.md: Signalzustand.HSV](data-model.md#signalzustand) und [data-model.md: Signalzustand.VSV](data-model.md#signalzustand) aus dem unveränderten Aufruf übernehmen. Übergänge gemäß [letztem erfolgreich eingereihtem Zustand](data-model.md#letzter-erfolgreich-eingereihter-signalzustand) und [Ausgabegruppe](data-model.md#ausstehende-ausgabegruppe) umsetzen: Erstaufruf beide, sonst nur geänderte Felder; Queueaufnahme und Cachefortschritt unter einem Mutex vollständig oder gar nicht, einschließlich Rücknahme bei Ausnahmen. Bestehende `mqttbroker.h`-Signaturen, Rohtransportfunktion und Ressourcenlimits erhalten.
- [X] T009 [US1] Nach T008 die bisherigen Format-/Bindungserwartungen in `tests/mqtt_tests.cpp` auf beide neuen Action-Topics umstellen; beide lokalen IPv4-Testclients müssen beide Nutzlasten erhalten. Unter einem breiten Filter zusätzlich ausschließen, dass der Anwendungssender das alte gemeinsame Topic oder alte Feldnamen weiter ausgibt.
- [X] T010 [US1] Den bestehenden Initialaufruf, Callback und Fehlerpfad in `lupeform.cpp` sowie unveränderte Schnittstellen in `mqttbroker.h` und `estw/signal.h` statisch gegen T008 prüfen; `Element::Id` aus `structs.h` erhalten und weder Setter in `estw/signal.cpp` noch `validate.cpp` oder Ladepfade anpassen. Abweichungen zur geplanten Integration nur im Versandpfad beheben und Prüfergebnis festhalten.

**Checkpoint**: US1 ist als Versand-MVP implementiert und durch vorbereitete Testfälle unabhängig prüfbar. Laufzeitergebnis bleibt bis zum Benutzer-Build offen. Der vorhandene Retainpfad wird bereits genutzt; seine vollständige Regression folgt in US2.

## Phase 4: User Story 2 – Nach Abonnement und Wiederverbindung vollständig informiert werden (P2)

**Ziel**: Zwei unabhängige aktuelle Zustände pro Signal bei Retain, Wiederverbindung und Wiederholung absichern; vorhandene Brokermechanik erhalten.

**Unabhängige Prüfung**: Zwei Signale initialisieren, nur einen Wert ändern und neu `estw3/signale/+/+` abonnieren: vier passende Retain-Nachrichten enthalten die letzten Werte. Ein exaktes Action-Topic liefert nur seinen Wert; Wiederholung erhält alle vier Zustände.

### Tests und Bestandsschutz

- [X] T011 [US2] In `tests/mqtt_tests.cpp` Retain-/Wiederverbindungsfälle gemäß [gespeichertem Netzwerkzustand](data-model.md#gespeicherter-netzwerkzustand) ergänzen: zwei Signale, vier Topics, einseitige Aktualisierung, erneutes Clean-Session-Abonnement sowie Filter `/+/+`, `/123/+`, `/123/20`, `/123/21` und negativer alter Ein-Ebenen-Filter; alle erwarteten Nachrichten vollständig lesen und bestätigen.
- [X] T012 [US2] In `tests/mqtt_tests.cpp` deterministische Grenz-/Ausnahmeprüfungen für T008 ergänzen: kein/für eine Nachricht/für beide Nachrichten freier Platz, fehlgeschlagene Aufnahme ohne verbleibende Teilgruppe und ohne Cachefortschritt, anschließend erfolgreicher erneuter Auftrag. Eine interne Prüfmöglichkeit in `mqttbroker.cpp` bei Bedarf lokal isolieren, ohne öffentliche Testschalter oder Rennen gegen den Worker einzuführen; Definitionen aus [Ausgabegruppe](data-model.md#ausstehende-ausgabegruppe) und [Vergleichszustand](data-model.md#letzter-erfolgreich-eingereihter-signalzustand) verwenden.
- [X] T013 [US2] Bestehende Transportregression in `tests/mqtt_tests.cpp` für vier unabhängig wiederholte Zustände sowie separate QoS-1-IDs, PUBACK und DUP anpassen; Keepalive, fragmentierten CONNECT, Unsubscribe, Portkonflikt und leeren Zustand nach Brokerneustart erhalten und die weiterhin wirksame Ablehnung fremder PUBLISH-Nachrichten prüfen. Wartefenster bündeln, damit der bestehende CTest-Timeout nicht pauschal erhöht wird.

### Integration bestehender Funktionen

- [X] T014 [US2] Vorhandene `MqttBroker::Impl::handle`, `run` und `retained` in `mqttbroker.cpp` gegen die neuen Tests und [gespeicherten Netzwerkzustand](data-model.md#gespeicherter-netzwerkzustand) statisch prüfen: beide Action-Topics unabhängig speichern/nachliefern/wiederholen, kein Zugriff auf Simulationsobjekte und kein Differenzfilter im Wiederholungspfad. Nur konkret erforderliche Anpassungen vornehmen; bereits funktionierende Retain-/QoS-/Empfangslogik nicht neu implementieren.

**Checkpoint**: US1 und US2 sind gemeinsam vorbereitet; beide Zustände bleiben unabhängig abrufbar. Ein fehlgeschlagener Queueauftrag wird nicht fälschlich als angenommener Zustand gespeichert.

## Phase 5: User Story 3 – Einheitlichen Vertrag nachschlagen (P3)

**Ziel**: Verbindliche Originalquelle, neuen Versandvertrag und tatsächlichen Implementierungsstand eindeutig nachschlagbar machen.

**Unabhängige Prüfung**: `AGENTS.md` und `.agents/index.md` führen zu `telegramme.md`; MQTT-Beschreibung, Beispiele und Implementierungsstand widersprechen sich nicht.

- [X] T015 [P] [US3] Nach erfolgter Codeumstellung `.agents/telegramme.md` auf Übereinstimmung mit den umgesetzten Actions/Topics prüfen und ausschließlich überholte Aussagen zum Implementierungsstand berichtigen; bestehende Aktionstabelle nicht umnummerieren oder fachlich erweitern und einen noch ausstehenden Testlauf nicht als bestanden beschreiben.
- [X] T016 [P] [US3] Nach erfolgter Codeumstellung `.agents/MQTT.md` gegen `specs/002-telegrammformat-abloesen/contracts/mqtt-signaltelegramme.md` abgleichen; Altvertrag als abgelöste Referenz erhalten, neuen Filter und unabhängiges Retain klar benennen und fachliche Netzwerk-/Empfangsregeln unangetastet lassen.
- [X] T017 [US3] Links und vollständigen Dokumentationskatalog in `AGENTS.md` und `.agents/index.md` nach T015/T016 prüfen und bei Änderungen aktualisieren; `specs/002-telegrammformat-abloesen/quickstart.md` bei tatsächlichen Abweichungen der Prüfschritte korrigieren, ohne die fachlichen Originale nach specs zu kopieren.

**Checkpoint**: US3 ist durch Dokumentprüfung unabhängig abnehmbar; Dokumentation nennt den richtigen Vertrag und unterscheidet Implementierung von Laufzeitverifikation.

## Phase 6: Polish & Cross-Cutting Concerns

**Ziel**: Anforderungsabdeckung und Umfang abschließend prüfen; Benutzerprüfungen transparent übergeben.

- [X] T018 Statische Abschlussprüfung der Änderungen in `mqtttelegram.h`, `mqtttelegram.cpp`, `mqttbroker.cpp`, `mqttbroker.h`, `lupeform.cpp`, `tests/mqtt_tests.cpp` und `CMakeLists.txt` durchführen: vollständige FR-/BEST-Abdeckung gemäß dieser Liste, kein Altformat im Anwendungssender, unveränderte bestehende öffentliche Signaturen/Modell-/Lade-/Validierungsregeln, keine neuen Empfangspfade sowie keine Änderungen außerhalb des Workspaces; Ergebnisse und Prüflücken im Abschluss festhalten und keinen Build ausführen.
- [ ] T019 Ausschließlich durch den Benutzer nach T018: Anwendung und Testtarget gemäß vorhandenem Setup in `CMakeLists.txt` neu bauen und `ctest --test-dir build -R '^mqtt$' --output-on-failure` nach `specs/002-telegrammformat-abloesen/quickstart.md` ausführen; tatsächliches Ergebnis festhalten. Der Agent startet weder Konfiguration, Build noch diesen Laufzeittest und hakt die Aufgabe ohne Nachweis nicht ab.
- [ ] T020 Ausschließlich durch den Benutzer nach T019: manuelle Abnahme aus `specs/002-telegrammformat-abloesen/quickstart.md` für Simulation, Anfangswerte, Einzel-/Paaränderungen, Neuabonnement, Wiederholung und Brokerneustart durchführen; Edit/FS-Edit ohne Versand prüfen und Abnahmeergebnis beziehungsweise verbleibende Prüflücken mitteilen. Eine LAN-Abnahme bleibt entsprechend der Anleitung optional.

## Dependencies & Execution Order

### Phase Dependencies

```text
T001
  ├─ T002 ─ T003 ─┐
  └─ T004 ────────┴─ Grundlagen fertig
                        └─ US1 (T005–T010)
                              ├─ US2 (T011–T014)
                              └─ US3 (T015–T017)
                                     ↓ beide fertig
                                 T018 → T019 → T020
```

Setup und Grundlagen stehen vor allen Storyphasen. US2 benötigt den neuen Versandpfad aus US1, erweitert aber keine fachliche Signalzustandslogik. US3 kann nach US1 parallel zu US2 bearbeitet werden; der finale Statusabgleich berücksichtigt danach beide. Abschluss T018 wartet auf alle drei Storys. Benutzeraufgaben T019/T020 bleiben ohne Rückmeldung offen und blockieren nicht die Erstellung des Implementierungsabschlusses mit klar ausgewiesenen Prüflücken; sie blockieren eine behauptete vollständige Laufzeitabnahme.

### Within Each User Story

- US1: T005 vor T006/T007; T006 und T007 an getrennten Dateien gleichzeitig möglich; beide vor T008, danach T009 und T010. T006 schreibt Tests vor der Brokerumstellung, T005 vor der Formatterimplementierung. Keine Pflicht, Tests durch den Agenten auszuführen.
- US2: T011 → T012 → T013 wegen gemeinsamer Testdatei, danach T014. Die Tests sichern die bestehende Netzwerkmechanik und neue Übergabe ab; bestehendes Verhalten wird nicht als neue Implementierung aufgeteilt.
- US3: T015 und T016 gleichzeitig; T017 nach beiden.

### Parallel Opportunities und Beispiele je Story

| Bereich | Gleichzeitig mögliche Aufgaben | Voraussetzung |
| --- | --- | --- |
| Grundlagen | T002 (`mqtttelegram.h`, `mqtttelegram.cpp`) und T004 (`tests/mqtt_tests.cpp`) | T001 abgeschlossen; T003 erst nach T002 |
| US1 | T006 (Signal-/Brokerfälle in `tests/mqtt_tests.cpp`) und T007 (Formatter in `mqtttelegram.cpp`) | T005 und Grundlagen abgeschlossen |
| US2 | T011 bis T013 nacheinander; gleichzeitig ist T015 oder T016 aus US3 möglich | US1 abgeschlossen; unterschiedliche Dateien |
| US3 | T015 (`.agents/telegramme.md`) und T016 (`.agents/MQTT.md`) | Codeumstellung aus US1 vorhanden; endgültiger Status ohne erfundene Testaussagen |

Kein Parallelismus zwischen T006/T009/T011/T012/T013, da sie dieselbe Testdatei bearbeiten. Ebenso keine gleichzeitigen Änderungen an `mqttbroker.cpp` durch T008 und T012/T014. Die Beispiele beschreiben Dateikonflikte und Abhängigkeiten; sie beauftragen nicht automatisch zusätzliche Agenten.

## Implementation Strategy

### MVP First

Setup und Grundlagen, danach US1: Formatmodul, neue Signal-Topics, vollständige Anfangsausgabe und präzise Änderungsausgabe bei erhaltenem Callback. Dies ist der kleinste demonstrierbare Versandumfang. Vor einer vollständigen Freigabe müssen US2, Dokumentabgleich und die Benutzerprüfungen folgen; US1 allein ist keine nachgewiesene vollständige Brokerabnahme.

### Incremental Delivery

US1 macht das neue Format sichtbar. US2 sichert gespeicherte Zustände, Wiederverbindung und Ressourcenfehler ab. US3 bestätigt die eindeutige Dokumentation. T018 prüft alle Anforderungen statisch; T019/T020 schließen die tatsächliche Abnahme durch den Benutzer ab. Keine Umsetzung aller 29 Aktionen, keine Befehlsausführung und keine Anpassung des externen SignalPanel-Projekts ableiten.

## Notes

- Insgesamt 20 Aufgaben: 1 Setup, 3 Grundlagen, 6 US1, 4 US2, 3 US3, 3 Abschluss.
- Jede Aufgabe hat Checkbox, fortlaufende ID und konkrete Pfade; Storyaufgaben zusätzlich die passende Kennung.
- Die Feldverweise bei T002/T007/T008 verknüpfen alle eingeschränkten Telegramm- und Signalzustandsfelder mit den kanonischen Definitionen in data-model.md. Bestehende Signalregeln werden übernommen und geprüft, nicht erneut implementiert.
- Vorhandene Änderungen des Benutzers erhalten. Keine Commits, Builds oder Änderungen am externen `/cpp/tools/` aus dieser Liste ableiten.

## Umsetzungsstand 2026-12-06

T001 bis T018 sind erledigt. T019 (Benutzer-Build und CTest) und T020 (manuelle
Benutzerabnahme) sind weiterhin offen. Die erstellten Tests wurden nicht ausgeführt.

- Signalversand erzeugt die neuen JSON-Nutzlasten und getrennten Action-Topics;
  Anfangsausgabe, Änderungsfilter und vollständige Queueaufnahme sind umgesetzt.
- `mqttsignalqueue.h` ist die interne, mit Broker und Tests gemeinsam verwendete
  Ausnahme-/Kapazitätslogik; keine öffentliche Broker-Testfunktion wurde ergänzt.
- `mqtttelegram.cpp` ist in beide bestehenden CMake-Targets eingebunden.
- Cppcheck für `mqtttelegram.cpp`, `mqttbroker.cpp` und `tests/mqtt_tests.cpp`
  mit C++20-/Win64-Einstellungen: Exitcode 0, keine Meldungen.
- `git diff --check`: bestanden. Fachliche Topics, Action-Konstanten und relative
  Linkziele statisch abgeglichen; kein Altformat im Anwendungssendepfad gefunden.
- SHA-256-Abgleich bestätigt unveränderte `mqttbroker.h`, `estw/signal.h`,
  `estw/signal.cpp`, `lupeform.cpp`, `structs.h`, `validate.cpp` und
  `checklists/requirements.md`. Die vorhandenen Callback-/Validierungspfade
  sowie die Qualitätscheckliste wurden nicht geändert.
- Keine CMake-Konfiguration, kein Build und kein Laufzeittest durch den Agenten.
  Es wird kein erfolgreicher Compiler-, Netzwerk- oder Laufzeitnachweis behauptet.
