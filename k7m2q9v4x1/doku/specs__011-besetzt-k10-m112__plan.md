# Implementation Plan: Belegungszustand mit K10/M112

**Branch**: `master` | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: `specs/011-besetzt-k10-m112/spec.md`

Das Setup-Skript meldet `BRANCH=011-besetzt-k10-m112` als aus dem aktiven Feature abgeleiteten Bezeichner. Der tatsächlich geprüfte Git-Branch ist weiterhin `master`; kein Branch wurde erstellt oder gewechselt. Aktiver Pfad ist `.specify/feature.json`.

## Summary

K10 setzt im Simulationsmodus die vorhandene gemeinsame Elementbelegung auf frei/besetzt. Ein optionaler Basis-Callback meldet tatsächliche Änderungen aller fünf Elementtypen als M112, auch bei lokalen/interne Änderungen und Reset. Bestehende Parser-, FIFO-, Retain-, Thread- und M999-Pfade werden gezielt erweitert. Neue Zustandskopien, Anfangsausgaben unveränderter M112-Werte, K0-Erweiterung und Persistenzänderungen sind nicht vorgesehen.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

Gelesen wurden [Projektanweisungen](../../AGENTS.md), [Katalog](../../.agents/index.md), [Constitution](../../.specify/memory/constitution.md) und die in [spec.md](spec.md#verwendete-quellen) ausgewiesenen Originalabschnitte. Maßgeblich sind [Telegrammformat](../../.agents/telegramme.md#datenaustauschformat) und [K10/M112](../../.agents/telegramme.md#belegungszustand-k10-und-m112), ergänzt durch [MQTT-Grenzen](../../.agents/MQTT.md#grenzen-und-prüfung), [Simulation](../../.agents/lupeform.md#simulation), [Laufzeitmodell](../../.agents/estw.md#29-laufzeitmodell-estw-estwelement-und-fahrstraßen-laufzeitobjekt-fs) und [Stränge/Gleismelder](../../.agents/estw.md#stränge-und-gleismelder). Diese Originale sind fachliche Vorgaben; der Code wurde separat als Iststand untersucht.

Für Sicherheitsfolgen gelten [allgemeine Überwachung](../../.agents/fahrstrasse.md#zyklische-prüfung-der-statusvoraussetzungen), [Zugstraßenbedingungen](../../.agents/zugstrasse.md#weitere-bedingungen) und [Rangierstraßenstatus 4](../../.agents/rangierstrasse.md#status-4--rangierstrasse-eingestellt). [Datenstrukturen](../../.agents/datenstrukturen.md#elemente), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element), `structs.h` und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) ergeben keinen Bedarf für Stammdatenänderungen. Die aktuellen Ergänzungen aus [Feature 009](../009-restliche-telegrammaktionen/spec.md#functional-requirements) und [Feature 010](../010-mqtt-fachablehnung/spec.md#functional-requirements) konkretisieren die veralteten pauschalen PUBLISH-Ablehnungstexte. Historische Prüfberichte sind keine neuen Sollvorgaben.

`telegramme.md` wurde bereits in der Spezifikationsphase ausdrücklich beauftragt ergänzt. Dieser Planungslauf ändert die fachlichen Originale nicht erneut. Die in der Spezifikation dokumentierten Auslegungen gelten unverändert, insbesondere Gesamtbelegung und keine neue Test-Elementklasse.

| Anforderung / Bestandsregel | Betroffener Bereich und Entwurfsentscheidung | Geplante Verifikation |
| --- | --- | --- |
| FR-001; BEST-001 | Vorhandene K10/M112-Tabelle erhalten; Konstanten und Mapping in `mqttmarking`/`mqtttelegram` ergänzen. | Statischer Tabellenabgleich, Serializer-/Topic-/Actiontests. |
| FR-002/003; BEST-003 | Typunabhängiger K10-Dispatcher und gemeinsamer `applyBesetztCommand` setzen ausschließlich `EstwElement::besetzt`. | Fünf-Typen-Matrix über denselben Helfer; Getter und betroffene ID prüfen. |
| FR-004/005; BEST-003 | Optionaler Callback in Basis-Initdaten, Alt-/Neuvergleich im Setter und Reset; Verdrahtung im gemeinsamen Lupe-Initialisierer. | K10, interner Setter, lokale Setterpfade, Reset, zehn Nulländerungen und schnelle Gegenwechsel. |
| FR-006/007; BEST-001/002 | Bestehender Parser erhält genau K10 mit erforderlicher Ganzzahl 0/1; Broker nutzt `allElementIds`. | Raw-MQTT QoS 0/1, anonym, gültige Typen, falsche Felder/Typen/Topic/Retain, M112-Eingabe ausgeschlossen. |
| FR-008; BEST-006 | K10-Mapping und M999-Serializerfreigabe ergänzen; vorhandene Antwortqueue/PUBACK/DUP erhalten. | K10-unbekannt mit QoS 0/1, M999/10, PING/Folgekommando, Eingang-DUP, kein Retain. |
| FR-009; BEST-001 | FIFO-Publish/Retain nutzen; kanonisches `/112` vom periodischen Versand ausschließen. | Live-Folge 1/0, Late Subscribe letzter Wert, mindestens elf Sekunden nach ACK ohne neue Publikation; QoS-DUP separat. |
| FR-010; BEST-002 | Vorhandene 4096er Grenzen, Generation und Lebenszyklus erhalten; Versandfehler im gemeinsamen Adapter diagnostizieren. | Deterministischer Überlauf und Publish-Ausnahme ohne Rollback, Reset-/Stop-/Neustartfälle, Modi getrennt prüfen. |
| FR-003/004; BEST-004 | Bestehende zyklische Stellwerkslogik verarbeitet die neue Belegung unverändert. | Zugstraßenfixture mit K10-Belegung und Freimeldung: Halt/FÜM/keine Wiederfreigabe; Rangierstraßenregression. |
| BEST-005 | Keine Änderung an `structs.h`, Validierung, CSV oder Datenbank-Ladepfaden. | Änderungsumfang prüfen und bestehende `validation`-Regression ausführen. |

## Technical Context

**Language/Version**: C++20, CMake mindestens 3.28; vorhandene PowerShell-Skripte für Spec Kit.

**Primary Dependencies**: Vorhandene Win32Form/CadForm-Werkzeuge, Windows SDK/Winsock/IP Helper, Standardbibliothek und Threads. Keine neue Bibliothek; externe Tools unter `/cpp/tools` nur lesen. Für bestehende Datenquellen erforderliche Importbibliotheken bleiben unverändert.

**Storage**: Gemeinsamer boolescher Laufzeitzustand im Element; begrenzte Brokerqueues und retained Topiczustände ausschließlich innerhalb der Simulation. Keine dauerhafte Belegungsspeicherung.

**Testing**: Bestehende C++-Testprogramme mit CTest: `mqtt`, `mqtt_markierung`, `weiche_melder`, `aufloese_melder`, `zugstrassen`, `rangierstrassen`, `validation`; Raw-MQTT auf temporären Loopback-Ports. Ergänzungen in `tests/mqtt_tests.cpp` und `tests/zugstrassen_tests.cpp`, lokale BES-/Reset-Prüfungen mit echten Lupe-Objekten zusätzlich in `tests/mqtt_marking_tests.cpp` und `tests/weiche_melder_tests.cpp`.

**Target Platform**: Windows-Desktop, vorhandenes Clang-/Ninja-/llvm-rc-Setup.

**Project Type**: Desktopanwendung mit eingebettetem MQTT-3.1.1-Broker.

**Performance Goals**: Zustandswechsel synchron im Modell erkennen, jeden akzeptierten Wechsel in Reihenfolge einreihen und keinen zusätzlichen Timer einführen. Kein neuer Latenz- oder Durchsatzvertrag; bestehender Simulationstakt und Netzwerkworker bleiben erhalten.

**Constraints**: 64 Kommandos je Tick; 4096 ausstehende Kommandos und 4096 Anwendungsausgaben; 64 Byte Topic/512 Byte Kommandonutzlast; bestehende Client-/Puffergrenzen. Kein Socket-I/O im UI-Thread, keine Modellobjekte im Netzwerkthread. M112 ohne periodische Wiederholung oder unbeschränkte Wiederholungsqueue.

**Scale/Scope**: Eine zusätzliche Kommando- und Meldeaction für alle vorhandenen Elemente der aktiven Simulation; fünf bestehende Laufzeitelementtypen. Kein neuer Broker, UI-Dialog oder Datenquellenvertrag.

## Constitution Check

*GATE vor Phase 0 geprüft; nach Phase 1 erneut geprüft.*

| Prinzip | Vor Untersuchung | Nach Entwurf / Nachweis |
| --- | --- | --- |
| I – verbindliche Quellen | PASS: Katalog, Originale, Feature-Spec und Constitution gelesen. | PASS: Quellenstatus, historische Widersprüche und ausdrückliche Telegrammergänzung nachvollziehbar; keine ungeklärte fachliche Entscheidung. |
| II – begrenzte Änderungen | PASS: FR-001–010 und BEST-001–006 vorhanden. | PASS: vorhandene Klassen/Aufrufer untersucht; nur erforderliche projektinterne Callback-/Action-Erweiterung, keine Setter-Signaturänderung oder umfassende Umstrukturierung. |
| III – C++20/RAII | PASS: vorhandene Architektur verwendbar. | PASS: optionale `std::function`, Werttelegramme, bestehende RAII-Besitzverhältnisse und target-basierter CMake-Ausbau; keine manuellen Ressourcen oder neue Compilerfestlegung. |
| IV – Architektur/Datenverträge | PASS: Simulation und Querschnittsthemen geprüft. | PASS: gemeinsame Belegung, FIFO, Threadgrenze und Fahrstraßenfolgen erhalten; keine Persistenzmigration oder externe API-Änderung. |
| V – Verifikation | PASS: Builds und Laufzeittests sind erlaubt und eingeplant. | PASS: [quickstart.md](quickstart.md) trennt Agenten-Build/Regression, tatsächliche Planprüfungen und offene externe/UI-Abnahme. |

Keine unbegründete Gate-Verletzung; Planung kann an die Aufgabenableitung übergeben werden. Die additive Callback-Erweiterung betrifft projektinterne Initdaten und ist auf den ausdrücklich beauftragten Änderungsversand begrenzt. Bereits vorhandene M999-/DUP-/Fahrstraßenfunktionen werden verifiziert und nicht erneut als gesamte Implementierung beauftragt.

## Project Structure

### Documentation (this feature)

```text
specs/011-besetzt-k10-m112/
├── spec.md
├── checklists/requirements.md
├── plan.md
├── tasks.md
├── research.md
├── data-model.md
├── quickstart.md
└── contracts/mqtt-k10-m112.md
```

[tasks.md](tasks.md) wurde mit `$speckit-tasks` am 2026-12-14 abgeleitet. `.agents/index.md` und `AGENTS.md` katalogisieren die Entwurfsartefakte; keine Quellenkopien anlegen.

### Source Code (repository root)

```text
estw/element.h, element.cpp         gemeinsamer Änderungs-Callback/Reset
mqttmarking.h, mqttmarking.cpp      Parser, Action und gemeinsamer Anwendungspfad
mqtttelegram.h, mqtttelegram.cpp    M112-Konstante, K10/M999, Wiederholungsfilter
mqttbroker.cpp                     K10-ID-Menge; bestehende Queuepfade erhalten
lupeform.cpp                       Dispatcher und gemeinsamer Elementinitialisierer
lupe/lupeelement.cpp, lupeweiche.cpp vorhandene lokale Setterpfade verifizieren
mqttsignalqueue.h                  vorhandene begrenzte Zustandsqueue verifizieren
mqttresponsequeue.h                vorhandenen M999-Pfad verifizieren
CMakeLists.txt                     vorhandene Testziele bedarfsgerecht erweitern
tests/mqtt_tests.cpp                Vertrags-, Modell-, Transport-, Fehlerregressionen
tests/zugstrassen_tests.cpp         K10-Wirkung an vorhandener Fahrstraßenfixture
tests/mqtt_marking_tests.cpp        lokales Basis-BES und Elementreset
tests/weiche_melder_tests.cpp       lokales Weichen-BES und Elementreset
```

**Structure Decision**: Bestehende flache Projektstruktur und Testprogramme weiterverwenden. `mqttmarking` trägt historisch den Namen der ersten Action, ist bereits der gemeinsame Kommandovertrag. Keine neue Schicht oder Umbenennung erforderlich.

## Phase 0: Untersuchung abgeschlossen

[research.md](research.md) dokumentiert Entscheidungen, Begründungen und Alternativen zu Änderungspfaden, Initialisierung, Parser/Dispatcher, M999, Retain, Reset und Prüfaufbau. Keine offenen technischen Klärungen verbleiben.

## Phase 1: Entwurf abgeschlossen

[Datenmodell](data-model.md), [MQTT-Vertrag](contracts/mqtt-k10-m112.md) und [Prüfanleitung](quickstart.md) konkretisieren den Plan. Constitution-Gates nach dem Entwurf erneut bestanden. Noch kein Implementierungscode, kein Build und kein Laufzeittest in diesem Planungslauf.


## Umsetzungsstand 2026-12-14

Der Entwurf ist im Code und den vorgesehenen Regressionen umgesetzt. Die Constitution-/Diffprüfung bestätigt den begrenzten Eingriff: gemeinsamer Belegungszustand, optionaler Callback, bestehender Empfangs-/FIFO-/M999-Pfad, unveränderte Fahrstraßen- und Datenquellenlogik. Der separate Anwendungs-/Testbuild und sieben CTests sind bestanden; Einzelheiten und tatsächlich ausgeführte Befehle stehen im [Prüfstand](quickstart.md#abschließender-prüfstand-2026-12-14). Das bestehende MQTT-Timeout von 120 Sekunden reichte aus. T028 bleibt als externe/UI-Abnahme offen; die übrigen 28 Aufgaben sind abgeschlossen.
