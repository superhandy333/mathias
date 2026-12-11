# Feature Specification: MQTT-Telegrammformat dokumentieren

**Feature Branch**: `master` (bestehend; kein Branch-Hook konfiguriert)

**Created**: 2026-12-06

**Status**: Draft

**Input**: `.agents/telegramme.md` für den MQTT-Datenaustausch im JSON-Format mit Element-ID, Action und Value anlegen. Beispiel `id=123,action=1,value=2` aufnehmen und Tabelle mit `action`, `parameter`, `beschreibung` erstellen. Weitere Einträge und Beschreibungen folgen.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [MQTT: Telegrammvertrag](../../.agents/MQTT.md#telegrammvertrag) | Aktuelle fachliche Vorgabe für die bestehende SignalPanel-Ausgabe | BEST-001; FR-006 |
| [MQTT: Vorbereitung des späteren Telegrammempfangs](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) | Aktuelle fachliche Vorgabe | BEST-001; kein Empfangsauftrag |
| [Datenstrukturen: Elemente](../../.agents/datenstrukturen.md#elemente) | Aktuelle fachliche Vorgabe | BEST-002; FR-002 |
| [Validierung: In Element](../../.agents/rules_isvalid_estwdata.md#in-element) | Aktuelle fachliche Vorgabe; Datentypen gemäß `structs.h` | BEST-002 |
| [Lademechanismus](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle fachliche Vorgabe | BEST-002 |
| [Telegramme: Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat) und [Aktionen](../../.agents/telegramme.md#aktionen) | Neue fachliche Vorgabe aus diesem Auftrag | FR-001 bis FR-004 |
| [AGENTS.md: Zusätzliche Dokumente](../../AGENTS.md#zusätzliche-dokumente) | Verbindliche Projektanweisung | FR-005 |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | Bestehender [MQTT-Vertrag](../../.agents/MQTT.md#telegrammvertrag) und [Empfangsgrenzen](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) bleiben im Dokumentationsauftrag erhalten. | Keine Änderungen an Programmcode oder bisherigem MQTT-Vertrag; neue Dokumentation behauptet keine erfolgte Umstellung. |
| BEST-002 | Die [Element-ID](../../.agents/datenstrukturen.md#elemente) bezeichnet das bestehende Element; [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) bleiben erhalten. | `id` bezeichnet die Element-ID; Datenmodell, Validierung und Ladepfade bleiben unverändert. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001 bis FR-004 | [SignalPanel-Vertrag](../../.agents/MQTT.md#telegrammvertrag) verwendet `element_id`, `hsv`, `vsv`. | Zusätzliches Dokument mit der beauftragten Struktur `id`, `action`, `value` und erweiterbarer Aktionstabelle. |
| FR-005 | [Dokumentationskatalog](../../.agents/index.md#daten-und-anbindungen) listet vorhandene Dokumente. | Neues Dokument registrieren und verlinken. |
| FR-006 | Bestehender Vertrag und neuer Auftrag unterscheiden sich in ihren Feldern. | Unterschied ausdrücklich benennen, damit Leser den Umstellungsstand erkennen. |

### Widersprüche und offene Entscheidungen

JSON wird bereits verwendet. Die gewünschten Feldnamen unterscheiden sich jedoch vom bisherigen Vertrag und von `MqttBroker::publishSignal` in `mqttbroker.cpp`, das `element_id`, `hsv`, `vsv` ausgibt. Dieser Auftrag erstellt die neue Beschreibung; eine Programmumstellung ist nicht beauftragt. Die Bedeutung der Aktionen sowie Migration, Topics und Kompatibilität der neuen Struktur werden später festgelegt. Diese Punkte blockieren die Dokumentation des Beispiels nicht, müssen aber vor davon abhängigen Programmänderungen geklärt werden.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Telegrammformat nachschlagen (Priority: P1)

Als Entwickler eines angebundenen Programms möchte ich Datenelemente und Beispiel nachschlagen können, um den vorgesehenen Telegrammaufbau zu verstehen.

**Why this priority**: Der dokumentierte Aufbau ist der Kern des Auftrags.

**Independent Test**: Dokument öffnen und Felder, Beispiel sowie Tabelle prüfen.

**Acceptance Scenarios**:

1. **Given** die neue Dokumentation, **When** ein Leser das Format nachschlägt, **Then** findet er `id` als Element-ID, `action` als Aktionskennung, `value` als Parameterwert und das gültige JSON-Beispiel `{"id":123,"action":1,"value":2}`.
2. **Given** das Beispiel, **When** ein Leser die Aktionstabelle betrachtet, **Then** sieht er die Spalten `action`, `parameter`, `beschreibung` und die Zeile mit `1`, `2` und leerer Beschreibung.

### User Story 2 - Dokument finden und ergänzen (Priority: P2)

Als Dokumentationsautor möchte ich das Dokument über die Projektübersicht finden und später weitere Aktionen und Beschreibungen ergänzen können.

**Why this priority**: Der Benutzer kündigt weitere Einträge ausdrücklich an.

**Independent Test**: Links aus `AGENTS.md` und `.agents/index.md` sowie Hinweise auf spätere Ergänzungen prüfen.

**Acceptance Scenarios**:

1. **Given** die Projektübersicht, **When** ein Leser dem Telegrammlink folgt, **Then** öffnet sich `.agents/telegramme.md`.
2. **Given** die noch unbeschriebene Aktion, **When** ein Leser die Hinweise liest, **Then** erkennt er, dass Beschreibungen und weitere Einträge folgen und keine fachliche Bedeutung für Aktion `1` festgelegt ist.

### Edge Cases

- Eine leere Beschreibung ist ausdrücklich zulässig und wird nicht erfunden.
- `parameter` ist die Tabellenspalte für `value`, kein zusätzliches Telegrammfeld.
- Die Kurzschreibweise ist kein JSON; das gesonderte JSON-Beispiel verwendet gültige JSON-Syntax.
- Der bisherige SignalPanel-Vertrag bleibt vom neuen Dokument unterscheidbar.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `.agents/telegramme.md` MUSS den vorgesehenen JSON-Datenaustausch mittels MQTT zwischen estw3 und angebundenen Programmen beschreiben.
- **FR-002**: Das Dokument MUSS `id`, `action`, `value` als Element-ID, Aktionskennung und Parameterwert erläutern.
- **FR-003**: Das Dokument MUSS `id=123,action=1,value=2` und das entsprechende gültige JSON-Beispiel enthalten.
- **FR-004**: Das Dokument MUSS eine Tabelle mit genau den Spalten `action`, `parameter`, `beschreibung`, der Beispielzeile `1`, `2`, leere Beschreibung und einem Hinweis auf spätere Ergänzungen enthalten. Es MUSS `parameter` dem Feld `value` zuordnen.
- **FR-005**: `AGENTS.md` MUSS das Dokument aufführen; `.agents/index.md` MUSS es unter Daten und Anbindungen verlinken.
- **FR-006**: Das Dokument MUSS den Unterschied zum bisherigen Vertrag und die noch ausstehende Programmumstellung benennen.

### Key Entities

- **Telegramm**: Austauschdatensatz mit Element-ID, Aktionskennung und Parameterwert.
- **Aktionseintrag**: Tabellenzeile mit Aktion, Parameter und später zu ergänzender fachlicher Beschreibung; die Element-ID gehört zum konkreten Telegramm.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Leser finden alle drei Datenelemente und ein vollständiges Beispiel in einem Dokument.
- **SC-002**: Die Aktionstabelle enthält genau drei vorgegebene Spalten und zunächst genau eine Beispielzeile mit leerer Beschreibung.
- **SC-003**: Das Dokument ist von beiden Einstiegen (`AGENTS.md` und Dokumentationsübersicht) erreichbar.
- **SC-004**: Leser können anhand eines ausdrücklichen Hinweises zwischen neuer Formatvorgabe und bisherigem Programmverhalten unterscheiden.

## Assumptions

- Der Auftrag umfasst Dokumentation; Programmcode, Empfangslogik und bestehende MQTT-Ausgabe werden nicht geändert.
- Das Zahlenbeispiel definiert keine allgemeingültigen Typ- oder Wertebereiche für zukünftige Aktionen.
- Weitere Aktionen und fachliche Beschreibungen werden durch spätere Aufträge ergänzt.
- Der Fachtext liegt unter `.agents/`; diese Spezifikation beschreibt den Auftrag und referenziert den Fachtext.
