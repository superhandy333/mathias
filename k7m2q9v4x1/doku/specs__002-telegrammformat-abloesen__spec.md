# Feature Specification: Bisheriges Telegrammformat ablösen

**Feature Branch**: `master` (bestehender Branch; kein Branch-Hook konfiguriert)

**Created**: 2026-12-06

**Status**: Draft

**Input**: „Die Spezifikationen in telegramme.md ist jetzt maßgeblich für das Verschicken von Telegrammen. Sie lösen das bisherige Übertragungsformat ab.“

## Clarifications

### Session 2026-12-06

- Q: Sollen HSV und VSV jeweils ein eigenes MQTT-Topic erhalten? → A: Ja, Option A: `estw3/signale/<id>/<action>`, beispielsweise `estw3/signale/123/20` für HSV und `estw3/signale/123/21` für VSV; beide Werte bleiben einzeln gespeichert.

## Fachliche Quellen und Bestandserhaltung *(verbindlich)*

**Dokumentationskatalog**: [Projektspezifikationen](../../.agents/index.md)

**Projektanweisungen**: [AGENTS.md](../../AGENTS.md)

### Verwendete Quellen

| Quelle und konkreter Abschnitt | Quellenstatus | Relevanz / zugehörige FR- und BEST-Kennungen |
| --- | --- | --- |
| [Telegramme: Zweck und Geltungsbereich](../../.agents/telegramme.md#zweck-und-geltungsbereich), [Datenaustauschformat](../../.agents/telegramme.md#datenaustauschformat), [Aktionen](../../.agents/telegramme.md#aktionen) und [Ablösung](../../.agents/telegramme.md#ablösung-des-bisherigen-telegrammvertrags) | Maßgebliche aktuelle Versandvorgabe gemäß Benutzerauftrag | FR-001 bis FR-005, FR-008 |
| [MQTT: Telegrammvertrag](../../.agents/MQTT.md#telegrammvertrag) | Altes Nutzlastformat ausdrücklich abgelöst; übrige Betriebsregeln gelten im beschriebenen Umfang fort | FR-003 bis FR-007; BEST-001 bis BEST-003 |
| [Telegramme: Topics und gespeicherte Signalzustände](../../.agents/telegramme.md#topics-und-gespeicherte-signalzustände) | Aktuelle fachliche Vorgabe; Topicentscheidung aus der Klärung vom 2026-12-06 | FR-006, FR-007; BEST-003 |
| [MQTT: Netzwerkbindung](../../.agents/MQTT.md#netzwerkbindung-und-lan-betrieb) und [Grenzen und Prüfung](../../.agents/MQTT.md#grenzen-und-prüfung) | Aktuelle fachliche Vorgaben | BEST-001, BEST-003 |
| [MQTT: Vorbereitung des späteren Telegrammempfangs](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) | Aktuelle fachliche Vorgabe | BEST-004; Versandumfang |
| [Signale: Hauptsignalgeschwindigkeit](../../.agents/signale.md#hauptsignalgeschwindigkeit) und [Vorsignalgeschwindigkeit](../../.agents/signale.md#vorsignalgeschwindigkeit) | Aktuelle fachliche Vorgaben für die Werte | FR-003; BEST-002 |
| [Datenstrukturen: Elemente](../../.agents/datenstrukturen.md#elemente), [Validierung: In Element](../../.agents/rules_isvalid_estwdata.md#in-element) und [Lademechanismus](../../.agents/lademechanismus_daten.md#lademechnismus-daten) | Aktuelle fachliche Vorgaben | BEST-005; Element-ID und unveränderte Datenhaltung |
| [Frühere Dokumentationsspezifikation](../001-mqtt-telegramme/spec.md#assumptions) | Vorheriger Dokumentationsauftrag; dessen Aufschub der Formatumstellung ist durch diesen Auftrag überholt | Kontext zur bewussten Ablösung; keine aktuelle Versandvorgabe |

### Beizubehaltende Bestandsregeln

| Kennung | Regel und genaue Quelle | Prüfbares Akzeptanzkriterium |
| --- | --- | --- |
| BEST-001 | Brokerlebensdauer, Simulationsbindung und [Netzwerkbindung](../../.agents/MQTT.md#netzwerkbindung-und-lan-betrieb) bleiben erhalten. | MQTT startet und endet mit der Simulation; Edit und FS-Edit senden nicht; konfigurierte Adresse und Port bleiben wirksam. |
| BEST-002 | Tatsächliche Signalzustände, Anfangsausgabe, Änderungsanlässe und Fünf-Sekunden-Wiederholung gemäß [MQTT-Vertrag](../../.agents/MQTT.md#telegrammvertrag) sowie [Signalwerte](../../.agents/signale.md#zustandslogik) bleiben erhalten. | Beide Istwerte werden anfangs und alle fünf Sekunden übertragen; gleiche oder fachlich abgewiesene Werte erzeugen keine zusätzliche Änderungsausgabe; HSV bleibt -3 bis 16 und VSV 0 bis 16. |
| BEST-003 | [MQTT-Vertrag](../../.agents/MQTT.md#telegrammvertrag): Zustellqualität, Wiederverbindung, geschützte Übergabe vom UI- an den Netzwerkthread und [Ressourcengrenzen](../../.agents/MQTT.md#grenzen-und-prüfung) bleiben erhalten. | QoS 0/1, PUBACK und DUP funktionieren weiterhin; neu abonnierte Empfänger erhalten beide letzten Signalwerte; Netzwerkthread liest keine Simulationsobjekte. |
| BEST-004 | [Empfangsgrenzen](../../.agents/MQTT.md#vorbereitung-des-späteren-telegrammempfangs) bleiben erhalten. | Fremde PUBLISH-Nachrichten werden weiterhin abgewiesen; keine eingehenden Steuerbefehle werden durch die Formatumstellung ausgeführt. |
| BEST-005 | [Elementidentität](../../.agents/datenstrukturen.md#elemente), [Validierung](../../.agents/rules_isvalid_estwdata.md#in-element) und [Laden](../../.agents/lademechanismus_daten.md#lademechnismus-daten) bleiben erhalten. | Gesendete `id` ist die vorhandene Element-ID; keine Änderungen an Projektdateien, Datenbankschemata, Validierung oder Ladeabläufen. |

### Beabsichtigte Änderungen gegenüber dem Bestand

| Feature-Anforderung | Bisherige Vorgabe mit Quelle | Beauftragte Änderung und Begründung |
| --- | --- | --- |
| FR-001, FR-002, FR-008 | [Alter Vertrag](../../.agents/MQTT.md#telegrammvertrag) mit `element_id`, `hsv`, `vsv`; frühere Dokumentation verschob die Umstellung. | `telegramme.md` wird gemäß aktuellem Auftrag verbindlich; das alte Format wird vollständig ersetzt. |
| FR-003 bis FR-005 | Ein gemeinsames HSV-/VSV-Wertepaar pro Signalnachricht. | Separate Telegramme für Action 20 (HSV) und 21 (VSV), jeweils mit tatsächlichem Wert. |
| FR-006, FR-007 | Retain eines vollständigen Wertepaars auf `estw3/signale/<element_id>`. | Separate Topics `estw3/signale/<id>/20` und `estw3/signale/<id>/21` speichern beide Werte unabhängig; der neue Filter für alle Signalzustände lautet `estw3/signale/+/+`. |

### Widersprüche und offene Entscheidungen

- Zum Spezifikationszeitpunkt sendete `MqttBroker::publishSignal` in `mqttbroker.cpp` das alte Wertepaar. `LupeForm::addElement` in `lupeform.cpp` ruft diesen Pfad bei Initialisierung und Änderungen auf. Der Versandpfad ist inzwischen im Quellcode umgestellt; Build und Laufzeitabnahme stehen noch aus. Das alte Format ist keine fortgeltende Sollvorgabe.
- Die vorherige Spezifikation `001-mqtt-telegramme` beschreibt einen reinen Dokumentationsauftrag. Deren Einschränkung gegen eine Formatumstellung gilt für das neue Feature nicht. Die Aktionstabelle wurde seither vom Benutzer bearbeitet und ist in ihrem aktuellen Stand maßgeblich.
- Der Broker speichert und wiederholt aktuell nur die letzte Nutzlast je Topic (`MqttBroker::Impl::retained` in `mqttbroker.cpp`). Zwei separate Meldungen auf demselben Topic würden einen der beiden gespeicherten Zustände verdrängen.
- **FR-006 / Topicentscheidung geklärt**: HSV und VSV erhalten je ein eigenes Topic `estw3/signale/<id>/<action>`. Damit verdrängen sich die gespeicherten Zustände nicht. Das bisherige gemeinsame Signal-Topic wird abgelöst; keine weitere fachliche Entscheidung ist offen.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Signalzustände im verbindlichen Format empfangen (Priority: P1)

Als Betreiber eines angebundenen Panels möchte ich die tatsächlichen Signalgeschwindigkeiten anhand des verbindlichen Telegrammformats auswerten können.

**Why this priority**: Die bestehende Zustandsausgabe muss nach Ablösung des alten Formats weiter verständlich sein.

**Independent Test**: Für Signal 123 mit HSV 6 und VSV 10 die ausgegebenen Telegramme aufzeichnen und dem Fachvertrag zuordnen.

**Acceptance Scenarios**:

1. **Given** Signal 123 mit HSV 6 und VSV 10, **When** die Anfangszustände gesendet werden, **Then** kommen `{"id":123,"action":20,"value":6}` und `{"id":123,"action":21,"value":10}` an; keine Nutzlast mit `element_id`, `hsv` oder `vsv` wird gesendet.
2. **Given** eine tatsächliche Änderung eines Signalwertes, **When** der bestehende Änderungsanlass auslöst, **Then** wird der geänderte Wert mit der richtigen Action und Element-ID ausgegeben.
3. **Given** eine gemeinsame Halt- oder Resetänderung beider Werte, **When** sie fachlich wirksam wird, **Then** werden beide resultierenden Werte jeweils einmal als zwei getrennte Telegramme ausgegeben.
4. **Given** eine unveränderte oder abgewiesene Anforderung, **When** keine Istzustandsänderung eintritt, **Then** entsteht keine zusätzliche Änderungsausgabe; die regelmäßige Wiederholung bleibt erhalten.

### User Story 2 - Nach Abonnement und Wiederverbindung vollständig informiert werden (Priority: P2)

Als Panelbetreiber möchte ich auch nach einer Wiederverbindung beide aktuellen Signalwerte erhalten.

**Why this priority**: Durch das Aufteilen des bisherigen Wertepaars darf kein Signalwert verloren gehen.

**Independent Test**: Zwei Signale abonnieren, Verbindung trennen und erneut abonnieren; je Signal HSV und VSV mit dem aktuellen Zustand vergleichen.

**Acceptance Scenarios**:

1. **Given** mehrere bereits initialisierte Signale, **When** ein Empfänger `estw3/signale/+/+` neu abonniert, **Then** erhält er für jedes Signal die letzten Werte von `estw3/signale/<id>/20` und `estw3/signale/<id>/21` mit RETAIN, ohne auf die periodische Wiederholung warten zu müssen.
2. **Given** unveränderte Signalwerte, **When** die Fünf-Sekunden-Wiederholung erfolgt, **Then** werden beide Werte je Signal im neuen Format wiederholt.
3. **Given** Signal 123 mit beiden gespeicherten Werten, **When** ausschließlich `estw3/signale/123/20` abonniert wird, **Then** erhält der Empfänger ausschließlich die HSV dieses Signals; ein Abonnement von `estw3/signale/123/21` liefert ausschließlich dessen VSV.

### User Story 3 - Einheitlichen Vertrag nachschlagen (Priority: P3)

Als Entwickler eines angebundenen Programms möchte ich eindeutig erkennen, welches Format gilt und welche bisherigen Annahmen abgelöst sind.

**Why this priority**: Sender und Empfänger müssen dieselben Feld- und Aktionsdefinitionen verwenden.

**Independent Test**: `telegramme.md`, `MQTT.md` und den Dokumentationskatalog auf widerspruchsfreie Verweise prüfen.

**Acceptance Scenarios**:

1. **Given** die Projektdokumentation, **When** ein Leser das Versandformat nachschlägt, **Then** findet er `telegramme.md` als maßgeblichen Vertrag und das alte Format ausdrücklich als abgelöst.

### Edge Cases

- `value = 0` ist ein vorhandener Wert und darf nicht als fehlender Parameter behandelt werden.
- Negative HSV-Werte werden als Ganzzahlen unverändert übertragen; `V` ist ein Platzhalter und wird nicht als Buchstabe gesendet.
- Aktionen ohne Parameter enthalten kein `value`, auch nicht `null`, eine leere Zeichenkette oder einen erfundenen Standardwert.
- Die alte gemeinsame Nachricht begründete keine atomare Zustellung zweier neuer Telegramme; Empfänger müssen einzelne Actions verarbeiten können.
- Bestehende reine Altformat-Empfänger benötigen Anpassungen; ein paralleles Altformat oder automatischer Rückfall ist nicht vorgesehen.
- Neuverbindungen und mehrere Signale dürfen die jeweils anderen Zustände nicht verdrängen.
- Topic und Nutzlast müssen übereinstimmen: Die Topicsegmente `<id>` und `<action>` entsprechen den gleichnamigen JSON-Feldern. Der bisherige Filter `estw3/signale/+` erfasst die neuen Topics nicht und muss durch `estw3/signale/+/+` ersetzt werden.
- Die Tabelle enthält Befehle und Meldungen. Ihre Verbindlichkeit legt keine neue Empfangsfunktion und keine automatischen Sender für bislang nicht ausgegebene Zustandsarten fest.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Für sämtliche ausgehenden Anwendungstelegramme MUSS `telegramme.md` die maßgebliche Quelle für Felder, Aktionsnummern und Parameter sein. Die vorhandenen Nummern werden nicht zur Laufzeit neu erzeugt.
- **FR-002**: Jedes Telegramm MUSS ein JSON-Objekt mit numerischer Element-ID `id`, numerischer Kennung `action` und bei parameterbehafteten Aktionen `value` sein. Ohne Parameter MUSS `value` fehlen. Die bisherigen Nutzlastfelder `element_id`, `hsv`, `vsv` DÜRFEN NICHT weiter ausgegeben werden.
- **FR-003**: Die bestehende Signalzustandsausgabe MUSS HSV als Action `20` und VSV als Action `21` ausgeben. `value` MUSS jeweils den tatsächlichen ganzzahligen Geschwindigkeitswert enthalten.
- **FR-004**: Anfangsausgabe und periodische Wiederholung MÜSSEN je Signal beide Werte im neuen Format umfassen. Jede tatsächliche Änderung MUSS den geänderten Wert ausgeben; ändern sich beide gleichzeitig, MUSS je Wert genau ein Änderungstelegramm entstehen.
- **FR-005**: Parameterwerte einschließlich `0` und zulässiger negativer Zahlen MÜSSEN unverändert übertragen werden. Der Platzhalter `V` MUSS durch den tatsächlichen Wert ersetzt werden.
- **FR-006**: Signaltelegramme MÜSSEN auf `estw3/signale/<id>/<action>` gesendet werden: HSV auf Action-Topic `20`, VSV auf Action-Topic `21`. Die dezimalen Topicsegmente MÜSSEN den Feldern `id` und `action` der Nutzlast entsprechen. Der Filter für alle Signalzustände lautet `estw3/signale/+/+`; auf dem bisherigen gemeinsamen Signal-Topic DARF keine parallele Ausgabe erfolgen.
- **FR-007**: Je Element und Action MUSS der letzte Zustand unabhängig mit Retain gespeichert werden. Ein Neuabonnement beider Action-Topics MUSS beide letzten Werte mit RETAIN liefern, ohne auf eine Änderung oder periodische Wiederholung zu warten. Alle fünf Sekunden MÜSSEN beide Werte auf ihren jeweiligen Topics wiederholt werden; die Zustellqualität bleibt gemäß BEST-003 erhalten.
- **FR-008**: Fachliche Dokumentation und Übersicht MÜSSEN die Verbindlichkeit von `telegramme.md`, die Ablösung des Altformats und den Anpassungsbedarf bestehender Empfänger eindeutig benennen. Istzustand und noch ausstehende Implementierung MÜSSEN unterscheidbar bleiben.

### Key Entities

- **Telegramm**: Einem Element zugeordnete Aktion mit optionalem Parameterwert, gemäß dem maßgeblichen Fachvertrag.
- **Signalzustand**: Bestehende tatsächliche HSV und VSV eines Signals; im neuen Format durch zwei verschiedene Actions repräsentiert.
- **Aktionsdefinition**: Verbindliche Nummer, Name, Parameter und Bedeutung aus der aktuellen Aktionstabelle.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100 % der aufgezeichneten Signalzustandsausgaben entsprechen dem neuen Vertrag; kein Telegramm verwendet das abgelöste Nutzlastformat.
- **SC-002**: Bei der Anfangsausgabe, gemeinsamen Änderung beider Werte und jeder regelmäßigen Wiederholung erhält ein laufend verbundener Empfänger je Signal zwei eindeutig zuordenbare aktuelle Werte.
- **SC-003**: Nach Neuabonnement sind für jedes vorhandene Signal beide letzten Werte als gespeicherte Nachrichten verfügbar, ohne eine manuelle Zustandsänderung oder die nächste regelmäßige Wiederholung abzuwarten.
- **SC-004**: Alle Beispiele für HSV -3 bis 16 und VSV 0 bis 16 behalten ihre Bedeutung bei der Übertragung; kein Nullwert wird ausgelassen oder negativer Wert verändert.
- **SC-005**: Beide Dokumentationseinstiege führen zu einer eindeutig als verbindlich gekennzeichneten Formatbeschreibung; die alte Nutzlast ist als abgelöst erkennbar.

## Assumptions

- Der Spec-Kit-Auftrag erstellt die Ablösungsspezifikation und aktualisiert die widersprechenden fachlichen Aussagen. Die Codeumstellung erfolgt in der anschließenden Implementierungsphase.
- Die Umstellung betrifft die vorhandenen ausgehenden Signalzustände und das allgemeine Versandformat. Aus der vollständigen Aktionstabelle entsteht kein zusätzlicher Auftrag zur Einführung aller Befehle oder neuer Zustandsquellen.
- Die bisherige Netzwerkbindung, Brokerlebensdauer und Zustellqualität gelten mit den ausgewiesenen Änderungen fort.
- Empfang und Befehlsausführung, andere Programme außerhalb dieses Repositories sowie die Einführung einer Altformat-Kompatibilität gehören nicht zum Feature.
- Die ausgehende Nutzlast bleibt UTF-8-JSON; Feldreihenfolge und Leerraum ändern die Bedeutung nicht.
- Build und davon abhängige Regressionstests führt gemäß Projektvorgabe der Benutzer aus; Dokumentationsprüfungen sind ohne Build möglich.
